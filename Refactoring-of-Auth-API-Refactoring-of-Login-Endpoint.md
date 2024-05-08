## Contents

1. [Preface](#preface)
2. [Origin branch and destination branch](#origin-branch-and-destination-branch)
3. [Preparing tests](#preparing-tests)
    1. [Validation tests](#validation-tests)
    2. [Successful path tests](#successful-path-tests)
4. [Refactoring](#refactoring)

## Preface

In this tutorial I will be working on creating tests and refactoring of the login functionality. The endpoint is
provided by the `django-rest-auth` package, but it was slightly changed in order to satisfy the project needs. Here is
the list of custom changes for this functionality:

1. The original implementation trims all leading and trailing whitespaces for the value passed in the `password` field.
   For this project this rule was changed to allow a user to enter a password with leading and trailing whitespaces. It
   was implemented this way to let a user know if they have whitespaces in their password, and it's not allowed. For
   this purpose a new `LoginSerializer` serializer inherited from the original `rest_auth.serializers.LoginSerializer`
   serializer was created.
2. In order to make the view use the custom serializer, another view `LoginView` inherited from the
   original `rest_auth.views.LoginView` view was created.
3. To make the new view handle incoming requests, a new path was added to the URL patterns.

As we can see, there are not so many changes comparing to the out-of-the-box solution. But we should follow a simple
rule that we need to prepare tests for everything we change or create to make sure everything works as expected.

## Origin branch and destination branch

1. If you want to follow the steps described in this tutorial, you should start from
   the [password-reset-confirm-refactoring](https://github.com/JeyKip/legacy-lobotomy/tree/password-reset-confirm-refactoring)
   branch.
2. If you want to only see final code state after all changes from this tutorial are applied, you can check
   the [login-refactoring](https://github.com/JeyKip/legacy-lobotomy/tree/login-refactoring) branch.

## Preparing tests

Let's start from creating a new `test_login.py` file with the content as below in the `~/src/users/tests/api` directory.

```python
import pytest
from rest_framework import status


class TestLogin:
    login_endpoint = '/auth/login/'
```

### Validation tests

As in the previous tutorials, let's start from creating tests to check endpoint validation.

Current endpoint can accept 3 fields: `email`, `username` and `password`. For this project `username` field was removed
from the `User` model and `email` is used instead. On the code snippet below, you can see how these changes were made.

```python
class User(AbstractUser):
    # 1. Use email field as a username
    USERNAME_FIELD = 'email'
    
    # 2. Get rid of username field
    username = None
```

When we send a request to this endpoint, the system checks that `password` field has a valid value at first. Only if
password is valid, it validates `username` and `email`, depending on what's passed in the request.

Let's first check that request with missing or blank password fails:

```python
class TestLogin:
    # ---------- Other content is omitted for simplicity ------------ #
    @pytest.mark.parametrize('body, expected_error', [
        pytest.param({}, 'This field is required.', id='request body is empty'),
        pytest.param({'email': 'fake-user-email@fake.com'}, 'This field is required.', id='password is missing'),
        pytest.param({'password': ''}, 'This field may not be blank.', id='email is missing, password is blank'),
        pytest.param(
            {'email': 'fake-user-email@fake.com', 'password': ''},
            'This field may not be blank.',
            id='password is blank'
        ),
    ])
    def test_when_password_is_missing_or_invalid_then_400_bad_request_status_should_be_returned(
            self, body, expected_error, client
    ):
        response = client.post(self.login_endpoint, body)

        assert response.status_code == status.HTTP_400_BAD_REQUEST
        assert response.json() == {
            'password': [expected_error]
        }
```

If we run tests, we should see that all 4 subtests pass. Now we need to verify that when `email` isn't passed, it's
blank or a user with specified email does not exist, the endpoint should return a validation error. Here is the test
which is parametrized to check all these 3 cases:

```python
class TestLogin:
    # ---------- Other content is omitted for simplicity ------------ #
    @pytest.mark.django_db
    @pytest.mark.parametrize('body', [
        pytest.param({'password': '123456'}, id='email field is missing'),
        pytest.param({'password': '123456', 'email': ''}, id='email field is blank'),
        pytest.param({'password': '123456', 'email': 'fake-user-email@fake.com'}, id='user with email does not exist'),
    ])
    def test_when_email_field_is_missing_and_password_valid_then_400_bad_request_status_should_be_returned(
            self, body, client
    ):
        response = client.post(self.login_endpoint, body)

        assert response.status_code == status.HTTP_400_BAD_REQUEST
        assert response.json() == {'non_field_errors': ['Unable to log in with provided credentials.']}
```

If we run tests again, they should also pass successfully. Now we need to make sure that if at least email or password
are incorrect, a user should not be logged in. Since we have overridden the `LoginSerializer` and removed trimming of
the whitespaces from the password value, we need to check also that it should be impossible for a user to log in if the
entered password is valid but starts or ends with a whitespace. The following test covers all these 4 cases:

```python
class TestLogin:
    # ---------- Other content is omitted for simplicity ------------ #
    @pytest.mark.django_db
    @pytest.mark.parametrize('user_email, user_password, login_email, login_password', [
        pytest.param('user-1@fake.com', 'user-1-pass', 'user-1@fake.com', 'invalid-password', id='invalid password'),
        pytest.param('user-2@fake.com', 'user-2-pass', 'invalid-email@fake.com', 'user-2-pass', id='invalid email'),
        pytest.param(
            'user-3@fake.com', 'user-3-pass', 'user-3@fake.com', ' user-3-pass', id='password starts with a whitespace'
        ),
        pytest.param(
            'user-4@fake.com', 'user-4-pass', 'user-4@fake.com', 'user-4-pass ', id='password ends with a whitespace'
        ),
    ])
    def test_when_credentials_are_invalid_then_400_bad_request_status_should_be_returned(
            self, user_email, user_password, login_email, login_password, user_factory, client
    ):
        user_factory(email=user_email, password=user_password)
        response = client.post(self.login_endpoint, {'email': login_email, 'password': login_password})

        assert response.status_code == status.HTTP_400_BAD_REQUEST
        assert response.json() == {
            'non_field_errors': ['Unable to log in with provided credentials.']
        }
```

### Successful path tests

The only thing we need to check is a user with valid password can successfully log in. Let's add one more test to check
this:

```python
class TestLogin:
    # ---------- Other content is omitted for simplicity ------------ #
    @pytest.mark.django_db
    def test_when_credentials_are_valid_then_token_and_user_details_should_be_returned(
            self, faker, user_factory, client
    ):
        # 1. Generate a random password every time the test runs
        password = faker.pystr()
        
        # 2. Create a new user with a generated password
        user = user_factory(password=password)

        # 3. Send a request with valid user email and password
        response = client.post(self.login_endpoint, {'email': user.email, 'password': password})

        # 4. Verify that the request was successfully processed and the result contains a valid token and user details
        assert response.status_code == status.HTTP_200_OK
        assert response.json() == {
            'key': user.auth_token.key,
            'user': {
                'pk': user.pk,
                'email': user.email,
                'first_login': user.first_login,
                'accepted_terms_cond': user.accepted_terms_cond,
            }
        }
```

This test also should pass.

## Refactoring

Now we see that all validation rules work as expected, server responds as expected and that
a user can log in with valid credentials. We added tests for the custom changes, and we ensured that these changes
didn't break the inherited functionality. We didn't discover any issues with this endpoint, so we have nothing to fix.
But we can refactor the login functionality a bit and make it simpler.

As was already mentioned, there is a custom `LoginView` class which was created only for overriding a default serializer
used by the `django-rest-auth` package for this endpoint. We don't need to create a new view if we only need to replace
a serializer, `django-rest-auth` package allows us to do that in the project settings.

1. Delete `LoginView` class from the `~/src/users/views.py` file. Also, delete `LoginSerializer` and `RALoginView` from
   imports.
2. Delete the line from the `~/src/app/urls.py` file and `LoginView` from imports.

   ```python
   path('auth/login/', LoginView.as_view(), name='rest_login'),
   ```

3. If we run tests at this moment, we will see that 2 tests don't pass. They all are intended for checking different
   cases related to not trimming leading and trailing spaces from the password value. It's very good sign for 2 reasons:
   we know that after removing view and route definition, we still can use the path `/auth/login/` for logging in, and
   that we haven't updated the serializer yet and the default one is being used.
4. Extend `REST_AUTH_SERIALIZERS` property in the `~/src/app/settings/configs/base.py` file with this new item:

   ```python
   'LOGIN_SERIALIZER': 'users.serializers.LoginSerializer'
   ```

5. Let's also rename `RALoginSerializer` to `RestAuthLoginSerializer` as we did before with other serializers from
   the `django-rest-auth` package.
6. Run tests once again and make sure they all pass.