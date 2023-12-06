## Contents

1. [Preface](#preface)
2. [Origin branch and destination branch](#origin-branch-and-destination-branch)
3. [Extending of UserFactory class with extra fields](#extending-of-userfactory-class-with-extra-fields)
4. [Preparing a class for testing profile management API](#preparing-a-class-for-testing-profile-management-api)
5. [Writing tests and fixing issues with current implementation](#writing-tests-and-fixing-issues-with-current-implementation)
    1. [Anonymous user access tests](#anonymous-user-access-tests)
    2. [Authenticated user access tests](#authenticated-user-access-tests)
    3. [Fixing problems with retrieving profile details and profile updating](#fixing-problems-with-retrieving-profile-details-and-profile-updating)
    4. [Fixing problems with changing readonly fields](#fixing-problems-with-changing-readonly-fields)
    5. [Fixing problems with validation](#fixing-problems-with-validation)
6. [Making profile management API even better](#making-profile-management-api-even-better)
7. [Cleaning out redundant code](#cleaning-out-redundant-code)
8. [Conclusion](#conclusion)

## Preface

After [analysis](https://github.com/JeyKip/legacy-lobotomy/wiki/Profile-Management-API-Analysis) of the profile
management API and finding issues in how it's set up, we need to start fixing it. The main goal of this fixing process
is to make sure everything that used to work still works, and we solve the problems we found. So, after we're done, the
system should work better than it did before.

The plan is as follows:

1. Implement tests for current implementation of profile management API
2. While implementing tests, fine-tune the target functionality to align with our predefined expectations
3. Replace existing endpoints with the ones provided by `django-rest-auth` package out-of-box
4. Adjust new endpoints to make all written tests pass

## Origin branch and destination branch

1. If you want to follow the steps described in this tutorial, you should start from
   the [origin](https://github.com/JeyKip/legacy-lobotomy/tree/profile-management-api-analysis) branch.
2. If you want to only see final code state after all changes from this tutorial are applied, you can check
   the [destination](https://github.com/JeyKip/legacy-lobotomy/tree/profile-management-api-refactoring) branch.

## Extending of UserFactory class with extra fields

In one of
the [previous](https://github.com/JeyKip/legacy-lobotomy/wiki/Refactoring-of-Auth-API-Refactoring-of-Password-Reset-Request-Endpoint#create-userfactory-class-user-and-user_factory-fixtures)
tutorials we added `UserFactory` class which allows us to generate a user for using in tests. But this class allows us
to create only the simplest user, with `email` and `password` fields filled. The rest fields are either not set or have
default values. In order to test GET endpoint properly we should add some randomness to our data to ensure it returns a
real data.

1. Add a new import into the `~/src/users/factories/user.py` file

   ```python
   import faker
   ```

2. Right after all imports add the line

   ```python
   fake = faker.Faker()
   ```

3. Add the following fields into the `UserFactory` class

   ```python
    first_name = factory.Faker('first_name')
    last_name = factory.Faker('last_name')
    age = factory.Faker('pyint', min_value=13, max_value=99)
    gender = factory.Faker('random_element', elements=[item[0] for item in User.GENDER_CHOICES])
    guardian_email = factory.Faker('email')
    accepted_terms_cond = factory.Faker('pybool')
    activity = factory.Faker('random_element', elements=[item[0] for item in User.ACTIVITY_CHOICES])
    total_points = factory.Faker('pyint')
    first_login = factory.Faker('pybool')
    is_superuser = False  # by default this factory should create regular users
   ```

4. Run the tests and make sure they all pass

## Preparing a class for testing profile management API

In the [previous](https://github.com/JeyKip/legacy-lobotomy/wiki/Profile-Management-API-Analysis) tutorial I
added [test_users_viewset.py](https://github.com/JeyKip/legacy-lobotomy/blob/profile-management-api-analysis/src/users/tests/api/test_users_viewset.py)
file with a set of tests to demonstrate vulnerabilities of the current implementation of the profile management API. Now
we can delete it, since we are going to implement detailed tests for the expected behavior.

Now let's add a new file `test_profile_management.py` into the `~/src/users/tests/api/` directory with the following
content:

```python
import pytest
from django.contrib.auth import get_user_model
from rest_framework import status

User = get_user_model()


class TestProfileManagement:
    def user_details_url(self, user):
        return f'/api/users/{user.pk}/'

    def update_user_payload(self, user):
        return {
            'email': user.email,
            'first_name': user.first_name,
            'last_name': user.last_name,
            'age': user.age,
            'gender': user.gender,
            'guardian_email': user.guardian_email,
            'accepted_terms_cond': user.accepted_terms_cond,
            'activity': user.activity,
            'total_points': user.total_points,
            'first_login': user.first_login,
            'is_superuser': user.is_superuser,
        }
```

We added `user_details_url` method which returns a URL for accessing the currently signed-in user details. This method
will be removed later, when we get rid of the `UserViewSet` class and replace it with another viewset.

Also, there is `update_user_payload` method which returns a dictionary object with all fields defined in
the `UserSerializer` class except for `pk`. We will be using this helper method to build a default payload for the PUT
method in the tests.

## Writing tests and fixing issues with current implementation

In this section, I will be implementing several test groups to evaluate the expected behavior. Each time a test fails, I
will modify the corresponding code to ensure the successful completion of the tests.

### Anonymous user access tests

As the tested API is designed for retrieving and modifying user details, it is evident that none of the endpoints should
be accessible to anonymous users. Let's include the following parametrized test to verify if the API functions as
expected.

```python
    @pytest.mark.django_db
    @pytest.mark.parametrize('method', ['get', 'put', 'delete'])
    def test_when_user_is_not_authenticated_then_401_unauthorized_code_should_be_returned(self, method, user, client):
        method_callable = getattr(client, method)
        response = method_callable(self.user_details_url(user))

        assert response.status_code == status.HTTP_401_UNAUTHORIZED
```

In this test we want to make HTTP client to send GET, PUT and DELETE requests to the user details endpoint. We expect
that all three calls will result in a 401 Unauthorized HTTP code. We don't pass any payload with the PUT method. This
omission is deliberate, as the server's validation process involves checking if the request is made on behalf of an
authorized user before validating the request payload.

If we run tests, they all should pass. It means that all three HTTP methods are accessible and protected from the
anonymous access.

### Authenticated user access tests

[Earlier](https://github.com/JeyKip/legacy-lobotomy/wiki/Refactoring-of-Profile-Management-API-Introduction#should-superusers-really-be-disallowed-to-manage-their-profile-in-the-app)
we discussed that the profile management API should enable the retrieval of user details for both ordinary users and
superusers. However, only ordinary users should have the capability to modify their details and delete their profiles.
Let's add the following tests to cover the described behavior.

```python
    @pytest.mark.django_db
    @pytest.mark.parametrize('user__is_superuser', [
        pytest.param(True, id='user is a superuser'),
        pytest.param(False, id='user is an ordinary user'),
    ])
    def test_get_method_with_authenticated_user(self, user, auth_client):
        response = auth_client.get(self.user_details_url(user))

        assert response.status_code == status.HTTP_200_OK
        assert response.json() == {
            'pk': user.pk,
            'email': user.email,
            'first_name': user.first_name,
            'last_name': user.last_name,
            'age': user.age,
            'gender': user.gender,
            'guardian_email': user.guardian_email,
            'accepted_terms_cond': user.accepted_terms_cond,
            'activity': user.activity,
            'total_points': user.total_points,
            'first_login': user.first_login,
            'is_superuser': user.is_superuser,
        }
```

In this test we verify that ordinary users and superusers can request the details of their profiles and can see correct
information. Here we specified `user__is_superuser` parameter which should change for each test run. This way we can
override `is_superuser` property of the `user` instance created by the `user` fixture. This cool feature is provided by
the [pytest-factoryboy](https://pytest-factoryboy.readthedocs.io/en/latest/#integration) package.

```python
    @pytest.mark.django_db
    @pytest.mark.parametrize('user__is_superuser, expected_status', [
        pytest.param(True, status.HTTP_403_FORBIDDEN, id='a superuser should not be able to update the profile'),
        pytest.param(False, status.HTTP_200_OK, id='an ordinary user should be able to update the profile'),
    ])
    def test_put_method_with_authenticated_user(self, expected_status, user, auth_client):
        response = auth_client.put(self.user_details_url(user), self.update_user_payload(user))

        assert response.status_code == expected_status
```

With this test we verify that only ordinary users can update their profiles. Here we use two
parameters, `user__is_superuser` and `expected_status`. The last one contains the expected status which the endpoint
should return for each specific test case. With using the `update_user_payload` method we build a default payload for
the PUT method.

```python
    @pytest.mark.django_db
    @pytest.mark.parametrize('user__is_superuser, expected_status', [
        pytest.param(True, status.HTTP_403_FORBIDDEN, id='a superuser should not be able to delete the profile'),
        pytest.param(False, status.HTTP_204_NO_CONTENT, id='an ordinary user should be able to delete the profile'),
    ])
    def test_delete_method_with_authenticated_user(self, expected_status, user, auth_client):
        response = auth_client.delete(self.user_details_url(user))

        assert response.status_code == expected_status
```

This test is very similar to the previous one, but intended for verifying that only ordinary users can delete their
profiles.

If we run the tests now again, we will see that subtest `user is a superuser` of
the `test_get_method_with_authenticated_user` test doesn't pass. The reason for this is the permissions are defined for
the whole `UserViewSet` class, so they are the same for all endpoints provided by the viewset class.

If we run the tests several times, we can also notice that
subtest `an ordinary user should be able to update the profile` of the `test_put_method_with_authenticated_user` test
doesn't pass sometimes. Here is how the result of running tests looks in this case.

![An ordinary user should be able to update profile test do not pass](images/profile_management_api_refactoring/an_ordinary_user_should_be_able_to_update_profile_test_do_not_pass.png)

### Fixing problems with retrieving profile details and profile updating

As we can see, the issue is caused by the line `data['first_login'] = False`. It is a part of the `update` method of
the `UserViewSet` class:

```python
    def update(self, request, *args, **kwargs):
        data = request.data
        instance = self.get_object()
        if instance.first_login:
            data['first_login'] = False
```

Here we try to override the `first_login` property of the `request.data` object. This object is not mutable, so we
cannot change it. An attempt to override it happens only when the `first_login` property of the updated user (`instance`
variable) is evaluated for truthiness. When a new user is being created with the `UserFactory` class, its `first_login`
field is randomly assigned either `True` or `False`. That's the reason of the unstable passing of this test. This is the
first test we need to take care about. But before changing the code of the `update` method, we need to add tests for the
next things:

1. If the `first_login` property of the updated user is `True`, it should become `False`
2. If the `first_login` property of the updated user is `False`, it should remain unchanged
3. The result shouldn't depend on the value passed for the `first_login` field
4. The result shouldn't depend on whether the `first_login` field is passed with the request or not

```python
    @pytest.mark.django_db
    @pytest.mark.parametrize('updated_first_login', [
        pytest.param(True, id='updated_first_login = True'),
        pytest.param(False, id='updated_first_login = False'),
    ])
    @pytest.mark.parametrize('user__first_login', [
        pytest.param(True, id='user__first_login = True'),
        pytest.param(False, id='user__first_login = False'),
    ])
    def test_put_method_first_login_value_should_become_false_regardless_of_the_request_value(
            self, user, auth_client, updated_first_login
    ):
        payload = {**self.update_user_payload(user), 'first_login': updated_first_login}
        auth_client.put(self.user_details_url(user), payload)

        user.refresh_from_db()

        assert user.first_login is False
```

This test covers requirements 1-3. It creates a user with `first_login = True` and `first_login = False`, and calls the
PUT method with passing values `True` and `False` for the `first_login` field.

```python
    @pytest.mark.django_db
    @pytest.mark.parametrize('user__first_login', [
        pytest.param(True, id='user__first_login = True'),
        pytest.param(False, id='user__first_login = False'),
    ])
    def test_put_method_first_login_value_should_become_false_even_if_request_does_not_contain_first_login_field(
            self, user, auth_client
    ):
        payload = self.update_user_payload(user)
        payload.pop('first_login')
        auth_client.put(self.user_details_url(user), payload)

        user.refresh_from_db()

        assert user.first_login is False
```

This test checks the case when the `first_login` property of the updated user is either `True` or `False` and such
a field wasn't passed with the request.

If we run the tests, we will see that 4 of 6 subtests of these 2 tests don't pass.

![First login failed tests](images/profile_management_api_refactoring/first_login_failed_tests.png)

Here is the list of all subtests:

1. `first_login` passed with the request is `True`, `first_login` of the user profile is `True` - fails because of
   attempt to modify a non-mutable dictionary
2. `first_login` passed with the request is `False`, `first_login` of the user profile is `True` - fails because of
   attempt to modify a non-mutable dictionary
3. `first_login` passed with the request is `True`, `first_login` of the user is `False` - fails because the test
   expects that after the update a user's `first_login` field will be `False`, but it was `True` as it was passed with
   the request
4. `first_login` passed with the request is `False`, `first_login` of the user profile is `False` - passes because we
   update a user with the same value of the `first_login` field
5. `first_login` of the user profile is `True` - fails because of attempt to modify a non-mutable dictionary
6. `first_login` of the user profile is `False` - passes because we update a user with the same value of
   the `first_login` field

As we now have tests to cover all possible combinations of updating the `first_login` field value, we can change the
code to make the tests pass. Since we want this field to be `False` regardless of the current and passed values, we can
replace this code

```python
        data = request.data
        instance = self.get_object()
        if instance.first_login:
            data['first_login'] = False
        serializer = UserSerializer(instance, data=data, partial=True)
```

with the code below

```python
        data = {**request.data.dict(), 'first_login': False}
        serializer = UserSerializer(self.get_object(), data=data, partial=True)
```

Now, if we run tests, all these 6 tests should pass. Instead of modifying the original `data` object, we create a copy
of it and override the `first_login` field with `False` value. Also, if we run all tests again, we will notice that
subtest `an ordinary user should be able to update the profile` of the `test_put_method_with_authenticated_user` test
always passes. So the only test which doesn't pass now is the subtest `user is a superuser` of
the `test_get_method_with_authenticated_user` test. To make this test pass, we need to check different permissions
depending on the action triggered by the request. In order to do this, we need to remove the following property of
the `UserViewSet` class

```python
    permission_classes = (IsAuthenticated, IsNotSuperuser)
```

and add the following method

```python
    def get_permissions(self):
        if self.action == 'retrieve':
            self.permission_classes = [IsAuthenticated]
        else:
            self.permission_classes = [IsAuthenticated, IsNotSuperuser]

        return super().get_permissions()
```

This method is defined in the `APIView` base class and its code looks as follows.

```python
    def get_permissions(self):
        return [permission() for permission in self.permission_classes]
```

As we can see, the original method just loops over the `permission_classes` collection and creates an instance of each
permission class. Our implementation assigns `[IsAuthenticated]` value to this property if the `retrieve` action is
triggered. Otherwise, `[IsAuthenticated, IsNotSuperuser]` value is assigned. Once the `permission_classes` property is
set up, we call the method of the parent class.

Now all tests should pass.

### Fixing problems with changing readonly fields

Now, let's ensure that users can update their profiles. We'll focus on supporting only the PUT method since the app
doesn't use PATCH. When we examine the instantiation of the `UserSerializer` class in the update method, we notice that
both PUT and PATCH requests supported and function identically. This is because `partial=True` instruction indicates a
partial update, allowing some fields to be absent. For a PUT request, we anticipate all fields to be included in the
request, and if any are missing, a validation error should be generated.

```python
serializer = UserSerializer(self.get_object(), data=data, partial=True)
```

Also, we need to understand which fields users should be able to update. Based on the app's code, these fields are:

1. `first_name`
2. `last_name`
3. `age`
4. `gender`
5. `guardian_email`
6. `activity`

The following fields should be readonly:

1. `pk` - this is a primary key field, it's readonly by default
2. `email` - creating new users and changing the email address is delegated to admins in the system, it's a specific
   requirement
3. `accepted_terms_cond` - there is another API endpoint for accepting terms and conditions
4. `total_points` - a user cannot change the total number of earned points
5. `first_login` - we already created a set of tests for this field, so it's already not possible to change it via API
6. `is_superuser` - obviously, a user shouldn't be able to make themselves a superuser

Let's add the following test which will check that a user cannot update these fields via API. Since we already have
tests for the `first_login` field and `pk` is also readonly by default, we need to check how system behaves with the
rest fields.

```python
    @pytest.mark.django_db
    @pytest.mark.parametrize('field_name, current_value, new_value', [
        pytest.param('email', 'fake-user.old-email@fake.com', 'fake-user.new-email@fake.com', id='email'),
        pytest.param('accepted_terms_cond', False, True, id='accepted_terms_cond: False -> True'),
        pytest.param('accepted_terms_cond', True, False, id='accepted_terms_cond: True -> False'),
        pytest.param('total_points', 0, 100, id='total_points'),
        pytest.param('is_superuser', False, True, id='is_superuser: False -> True'),
        pytest.param('is_superuser', True, False, id='is_superuser: True -> False'),
    ])
    def test_put_method_readonly_fields_should_not_be_updated(
            self, field_name, current_value, new_value, user_factory, auth_client_factory
    ):
        user = user_factory(**{field_name: current_value})
        payload = {**self.update_user_payload(user), field_name: new_value}

        auth_client = auth_client_factory(user)
        auth_client.put(self.user_details_url(user), payload)

        user.refresh_from_db()

        assert getattr(user, field_name) == current_value
```

This test is parametrized with `field_name`, `current_value` and `new_value` parameters. Every time we create a user
with the `current_value` value of the property `field_name`, try to update this field with the `new_value` value via API
method and verify that the value wasn't changed. If we run tests now, we will see that all these 6 tests fail. It means
that it's possible to change each of these readonly fields.

![Readonly fields were updated](images/profile_management_api_refactoring/readonly_fields_were_updated.png)

To fix this problem we need to update the `UserSerializer` class with the list of fields which should be readonly. There
are several options to do this, but the simplest one for our case is to add `read_only_fields` property
into `UserSerializer.Meta` class:

```python
class UserSerializer(serializers.ModelSerializer):
    class Meta:
        # original code of the serializer is here
        read_only_fields = ('email', 'accepted_terms_cond', 'total_points', 'first_login', 'is_superuser')
```

If we run tests now, we will see that 3 of them fail.

![Failed tests after adding readonly fields](images/profile_management_api_refactoring/failed_tests_after_adding_readonly_fields.png)

In all these tests a user was created with the `True` value of the `first_login` field, and we expected it to be `False`
after API method call, but it remains `True` after we defined the list of readonly fields. The problem is that we
added `first_login` field into this list as well, but we update its value by
passing `data = {**request.data.dict(), 'first_login': False}` object into serializer. Since this field is defined as
readonly, serializer ignores it. To fix this problem we need to change this field else ever. Fortunately, we have a
simple way to do this.

Let's remove `data = {**request.data.dict(), 'first_login': False}` declaration, replace `data=data`
with `data=request.data` in the `UserSerializer` constructor and call the serializer's `save` method with passing in
the `first_login` parameter with `False` as a value. When we pass parameters directly into the serializer's `save`
method, we avoid the validation phase and such values will be used as is.

The final look of the `update` method of the `UserViewSet` class should look as follows:

```python
class UserViewSet(viewsets.ModelViewSet):
    # other methods omitted for simplicity

    def update(self, request, *args, **kwargs):
        serializer = UserSerializer(self.get_object(), data=request.data, partial=True)
        serializer.is_valid(raise_exception=True)
        serializer.save(first_login=False)
        return Response(serializer.data)
```

Now we can safely remove all readonly fields from the `update_user_payload` method and make it simpler:

```python
    def update_user_payload(self, user):
        return {
            'first_name': user.first_name,
            'last_name': user.last_name,
            'age': user.age,
            'gender': user.gender,
            'guardian_email': user.guardian_email,
            'activity': user.activity,
        }
```

After that we need to remove `payload.pop('first_login')` line from
the `test_put_method_first_login_value_should_become_false_even_if_request_does_not_contain_first_login_field` test
method.

Let's run all tests again and make sure they all pass.

### Fixing problems with validation

Now we need to verify that validation works as expected. Here is the code from the app which is responsible for
validation:

```javascript
  const checkTextInput = () => {
    if (!profileInformation.first_name && profileInformation.first_name.trim().length === 0) {
      Alert.alert('Error', 'Please enter First Name');
    }
    else if (!profileInformation.last_name && profileInformation.last_name.trim().length === 0) {
      Alert.alert('Error', 'Please enter last name')
    }
    else if (!profileInformation.gender) {
      Alert.alert('Error', 'Please select your gender')
    }
    else if (!profileInformation.guardian_email) {
      Alert.alert('Error', 'Please enter your guardian email')
    }
    else if (!profileInformation.age) {
      Alert.alert('Error', 'Please enter your age')
    }
    else if (!validator.isEmail(profileInformation.guardian_email)) {
      Alert.alert('Error', 'Please enter valid email')
    }
    else if (!profileInformation.activity) {
      Alert.alert('Error', 'Please choose your activity')
    }
    // proceed when entered data is valid
  }
```

Based on this code, the validation is the following:

1. `first_name` field is required and cannot be blank
2. `last_name` field is required and cannot be blank
3. `gender` field is required
4. `guardian_email` field is required and should be a correct email address
5. `age` field is required
6. `activity` field is required

The app currently doesn't have these validation rules in place, however, it's important that the `gender` and `activity`
fields only accept values from a predefined list, while the `age` field should only allow integer values between 13 and
99, inclusive. Also, the `first_name` and `last_name` can consist of at most 150 characters (such rules are defined in
the `AbstractUser` class provided by Django and which is inherited by our `User` class). It's necessary to make sure
these validation rules are functioning correctly on the backend. To ensure this, we need to implement 3 different tests:

1. A one which checks how the system behaves when request doesn't contain a required field
2. A one which checks how the system behaves when one of the fields in the request has an invalid value
3. A one which checks how the system behaves when a valid request sent

We could combine tests #1 and #2 into a single test with different parameters, but in this case we would need to add
conditional logic into the test to remove a specific field. It would make a test overcomplicated and harder to read. So
I prefer to split into 2 tests with simpler parametrization.

Here is the first test which sends a request without one required field:

```python
    @pytest.mark.django_db
    @pytest.mark.parametrize('field_name', [
        'first_name', 'last_name', 'gender', 'guardian_email', 'age', 'activity'
    ])
    def test_put_method_when_required_field_is_not_passed_then_400_bad_request_status_should_be_returned(
            self, field_name, user, auth_client
    ):
        payload = self.update_user_payload(user)
        payload.pop(field_name)

        response = auth_client.put(self.user_details_url(user), payload)

        assert response.status_code == status.HTTP_400_BAD_REQUEST
        assert response.json() == {field_name: ['This field is required.']}
```

Another test which sends invalid values for one of the fields at each run:

```python
    @pytest.mark.django_db
    @pytest.mark.parametrize('field_name, value, expected_error', [
        pytest.param('first_name', None, 'This field may not be null.', id='first_name is null'),
        pytest.param('first_name', '', 'This field may not be blank.', id='first_name is empty'),
        pytest.param('first_name', '   ', 'This field may not be blank.', id='first_name is blank'),
        pytest.param(
            'first_name',
            'a' * 151, 'Ensure this field has no more than 150 characters.',
            id='first_name is too long'
        ),
        pytest.param('last_name', None, 'This field may not be null.', id='last_name is null'),
        pytest.param('last_name', '', 'This field may not be blank.', id='last_name is empty'),
        pytest.param('last_name', '   ', 'This field may not be blank.', id='last_name is blank'),
        pytest.param(
            'last_name',
            'a' * 151, 'Ensure this field has no more than 150 characters.',
            id='last_name is too long'
        ),
        pytest.param('gender', None, 'This field may not be null.', id='gender is null'),
        pytest.param('gender', '', '"" is not a valid choice.', id='gender is empty'),
        pytest.param('gender', '   ', '"   " is not a valid choice.', id='gender is blank'),
        pytest.param('gender', 'invalid', '"invalid" is not a valid choice.', id='gender value is not allowed'),
        pytest.param('guardian_email', None, 'This field may not be null.', id='guardian_email is null'),
        pytest.param('guardian_email', '', 'This field may not be blank.', id='guardian_email is empty'),
        pytest.param('guardian_email', '   ', 'This field may not be blank.', id='guardian_email is blank'),
        pytest.param(
            'guardian_email', 'invalid-email', 'Enter a valid email address.', id='guardian_email is invalid 1'
        ),
        pytest.param(
            'guardian_email', 'invalid-email@', 'Enter a valid email address.', id='guardian_email is invalid 2'
        ),
        pytest.param(
            'guardian_email', 'invalid-email@fake', 'Enter a valid email address.', id='guardian_email is invalid 3'
        ),
        pytest.param(
            'guardian_email',
            'email' + 'a' * (255 - len('email@fake.com')) + '@fake.com',
            'Ensure this field has no more than 254 characters.',
            id='guardian_email is too long',
        ),
        pytest.param('age', None, 'This field may not be null.', id='age is null'),
        pytest.param('age', '', 'A valid integer is required.', id='age is empty'),
        pytest.param('age', '   ', 'A valid integer is required.', id='age is blank'),
        pytest.param('age', 12, 'Ensure this value is greater than or equal to 13.', id='age is below minimum allowed'),
        pytest.param('age', 100, 'Ensure this value is less than or equal to 99.', id='age exceeds maximum allowed'),
        pytest.param('age', 45.28, 'A valid integer is required.', id='age is not an integer'),
        pytest.param('activity', None, 'This field may not be null.', id='activity is null'),
        pytest.param('activity', '', '"" is not a valid choice.', id='activity is empty'),
        pytest.param('activity', '   ', '"   " is not a valid choice.', id='activity is blank'),
        pytest.param('activity', 'invalid', '"invalid" is not a valid choice.', id='activity value is not allowed'),
    ])
    def test_put_method_when_invalid_value_passed_then_400_bad_request_status_should_be_returned(
            self, field_name, value, expected_error, user, auth_client
    ):
        payload = {**self.update_user_payload(user), field_name: value}

        response = auth_client.put(self.user_details_url(user), payload)

        assert response.status_code == status.HTTP_400_BAD_REQUEST
        assert response.json() == {field_name: [expected_error]}
```

And the last one which updates one field at the time and checks that this field was really changed and response contains
a new value as well:

```python
    @pytest.mark.django_db
    @pytest.mark.parametrize('field_name, current_value, new_value', [
        pytest.param('first_name', 'John', 'Jack'),
        pytest.param('last_name', 'Dou', 'Carter'),
        pytest.param('gender', 'Male', 'Female'),
        pytest.param('guardian_email', 'guardian-fake-email-old@fake.com', 'guardian-fake-email-new@fake.com'),
        pytest.param('age', 99, 13),  # edge case
        pytest.param('age', 25, 45),  # any normal value in the allowed range
        pytest.param('age', 13, 99),  # edge case
        pytest.param('activity', None, 'Law Explorers'),
    ])
    def test_put_method_when_valid_data_passed_then_user_data_should_be_updated(
            self, field_name, current_value, new_value, user_factory, auth_client_factory
    ):
        user = user_factory(**{field_name: current_value})
        payload = {**self.update_user_payload(user), field_name: new_value}

        auth_client = auth_client_factory(user)
        response = auth_client.put(self.user_details_url(user), payload)

        user.refresh_from_db()

        assert response.status_code == status.HTTP_200_OK

        # verify that both response and user entry have a new value of the field
        assert response.json()[field_name] == new_value
        assert getattr(user, field_name) == new_value
```

If we run the tests, we will see that 18 of them fail because all these tests expect that the server
returns `400 Bad Request` HTTP error, but it returns `200 OK` HTTP code which means that the request was successfully
processed.

![Validation tests failed](images/profile_management_api_refactoring/validation_tests_failed.png)

This happens because all the fields necessary for our PUT method are marked as optional in the `User` model, and leaving
them blank is permitted. Since no extra rules have been added in the `UserSerializer` class, the ones defined at the
model level will be applied. We can verify that by inspecting the `UserSerializer` this way:

1. Run the following command from the `~/src` directory to open Django shell

   ```shell
   python manage.py shell
   ```

2. In the opened shell run the following commands:

   ```shell
   from users.serializers import UserSerializer
   ```

   ```shell
   serializer = UserSerializer()
   ```

   ```shell
   print(repr(serializer))
   ```

3. Check the result which should look like below:

   ```shell
   UserSerializer():
       pk = IntegerField(label='ID', read_only=True)
       email = EmailField(read_only=True)
       first_name = CharField(allow_blank=True, max_length=150, required=False)
       last_name = CharField(allow_blank=True, max_length=150, required=False)
       age = IntegerField(allow_null=True, max_value=99, min_value=13, required=False)
       gender = ChoiceField(allow_blank=True, allow_null=True, choices=(('Male', 'Male'), ('Female', 'Female'), ('Non-Binary', 'Non-Binary'), ('Transgender', 'Transgender'), ('Other', 'Other')), required=False)
       guardian_email = EmailField(allow_blank=True, allow_null=True, max_length=254, required=False)
       accepted_terms_cond = BooleanField(read_only=True)
       activity = ChoiceField(allow_blank=True, allow_null=True, choices=(('Law Explorers', 'Law Explorers'),), required=False)
       total_points = IntegerField(read_only=True)
       first_login = BooleanField(read_only=True)
       is_superuser = BooleanField(help_text='Designates that this user has all permissions without explicitly assigning them.', label='Superuser status', read_only=True)
   ```

   As we can see, the `first_name`, `last_name`, `age`, `gender`, `guardian_email` and `activity` fields declared as
   optional. It's permitted to leave the `first_name`, `last_name`, `gender`, `guardian_email` and `activity` fields
   blank. It's also allowed to pass `null` value for the `gender`, `guardian_email` and `activity` fields.

Thus, we need to override the validation rules for these fields. We can declare all needed fields as serializer
properties and specify all needed attributes for them. In this case we will need to specify all other attributes of each
field including choices, length and so on. In order to override some specific attributes we are interested in, we can
use the `extra_kwargs` property of the `Meta` class. This property is a dictionary with keys equal to field names and
values are also dictionaries with keys equal to attribute names we want to override.

```python
class UserSerializer(serializers.ModelSerializer):
    class Meta:
        # other methods and properties are omitted for simplicity
        
        extra_kwargs = {
            'first_name': {'required': True, 'allow_blank': False},
            'last_name': {'required': True, 'allow_blank': False},
            'gender': {'required': True, 'allow_blank': False, 'allow_null': False},
            'guardian_email': {'required': True, 'allow_blank': False, 'allow_null': False},
            'age': {'required': True, 'allow_null': False},
            'activity': {'required': True, 'allow_blank': False, 'allow_null': False},
        }
```

Here is a breakdown of all overridden attributes for 6 properties:

1. `required` specifies if it's required for a field to be included into the request or not. If the value of this
   attribute is `False`, a field can be not included into request.
2. `allow_blank` applicable for fields of string type. If its value is `False`, empty strings are not allowed. If
   the `trim_whitespace` is also set to `True` (default value), all strings consisted of only whitespaces will also not
   be allowed.
3. `allow_null` allows to specify if a request can contain `null` value for the field.

If we inspect the serializer one more time (we need to close the shell and open it again), we will see that now all
fields have desired values of the attributes:

```shell
UserSerializer():
    pk = IntegerField(label='ID', read_only=True)
    email = EmailField(read_only=True)
    first_name = CharField(allow_blank=False, max_length=150, required=True)
    last_name = CharField(allow_blank=False, max_length=150, required=True)
    age = IntegerField(allow_null=False, max_value=99, min_value=13, required=True)
    gender = ChoiceField(allow_blank=False, allow_null=False, choices=(('Male', 'Male'), ('Female', 'Female'), ('Non-Binary', 'Non-Binary'), ('Transgender', 'Transgender'), ('Other', 'Other')), required=True)
    guardian_email = EmailField(allow_blank=False, allow_null=False, max_length=254, required=True)
    accepted_terms_cond = BooleanField(read_only=True)
    activity = ChoiceField(allow_blank=False, allow_null=False, choices=(('Law Explorers', 'Law Explorers'),), required=True)
    total_points = IntegerField(read_only=True)
    first_login = BooleanField(read_only=True)
    is_superuser = BooleanField(help_text='Designates that this user has all permissions without explicitly assigning them.', label='Superuser status', read_only=True)
```

If we run tests, only these 6 should fail:

![Absent field validation tests failed](images/profile_management_api_refactoring/absent_field_validation_tests_failed.png)

We can see that the reason is the same - we expect the server to return `400 Bad Request` HTTP error, but it
returns `200 OK` status code when a required field is not present in the request. But we specified in the serializer
that these fields are all required. What's the problem? The evil is in details. If to be more precise, in
the `partial=True` attribute used for instantiating the `UserSerializer` class. Let's remove this attribute at all and
run tests again. Now all the tests should pass. Creating a new instance of the serializer should look like below:

```python
serializer = UserSerializer(self.get_object(), data=request.data)
```

## Making profile management API even better

When dealing with a production system that includes a mobile application relying on a given API, it's not as simple as
swapping out one set of endpoints for another. In this scenario, we must address the existing API methods, ensuring they
are fixed. It's crucial to verify if the current user undergoing updates or deletions is the one who performs the
action. This measure prevents a user from making changes or deleting another user unintentionally or not.

Moreover, a new set of API endpoints needs implementation, and these should be integrated into the latest versions of
the application. Merely altering the API in the actual system poses a problem; earlier versions of the app won't be
compatible with these updates, resulting in operational failures.

As this system isn't currently in use for production, we can overlook this caution and simply modify the API endpoints
to ensure they appear as intended from the start.

The `django-rest-auth` package provides API methods for profile management. These endpoints can handle GET, PUT and
PATCH requests and use a default user serializer provided by this package as well. All these endpoints are already
available in the system - they were included with the next instruction:

```python
path('auth/', include('rest_auth.urls'))
```

We will need to do some tiny changes in order to make it work. First of all, we need to replace the `user_details_url`
method with the `profile_endpoint` property. So we need to change this

```python
class TestProfileManagement:
    def user_details_url(self, user):
        return f'/api/users/{user.pk}/'
```

with this

```python
class TestProfileManagement:
    profile_endpoint = '/auth/user/'
```

Also, we need to replace all `self.user_details_url(user)` calls with `self.profile_endpoint`.

If we run tests at this point, we will see that majority of the tests don't pass. Mostly because of issues with
validation, updating user details and expectations regarding returned data. But at least we can see that such API
endpoints really exist and can handle requests from users. As was mentioned, the viewset which provides functionality
for these endpoints uses a default serializer which we need to replace with our own implementation. To do this we need
to add the following key-value pair into the `REST_AUTH_SERIALIZERS` property in
the `~/src/app/settings/configs/base.py` file:

```python
'USER_DETAILS_SERIALIZER': 'users.serializers.UserSerializer'
```

If we run the tests one more time, we will see that only these 6 tests don't pass.

![Fallen tests after replacing profile management viewset](images/profile_management_api_refactoring/fallen_tests_after_replacing_profile_management_viewset.png)

All they fail due to 3 different reasons which we need to explain and fix:

1. A test from the 1st group fails because it expects that a superuser cannot change their profile data. In our custom
   viewset we use a custom permission class called `IsNotSuperuser` to control this situation.
2. Tests from the 2nd group fail because they expect the DELETE request to return different statuses for regular users
   and superusers. But such method is not provided by the viewset from the `django-rest-auth` package.
3. Tests from the 3rd group don't pass because they all expect that if the `first_login` field of the user is `True`, it
   will be changed to `False`. This is also a custom logic implemented in our custom viewset `UserViewSet`.

So we need to override the `UserDetailsView` class available in the `django-rest-auth` package and implement all custom
changes.

We need to import the default viewset in the `~/src/users/views.py` file:

```python
from rest_auth.views import UserDetailsView as RestAuthUserDetailsView
```

Then add a custom `UserDetailsView` class:

```python
class UserDetailsView(RestAuthUserDetailsView):
    pass
```

In the `~/src/app/urls.py` file we need to import our custom class and add a custom path into the `urlpatterns` list:

```python
urlpatterns = [
    # .................... #
    path('auth/user/', UserDetailsView.as_view()),  # <-- it should be here, above 'auth/'
    path('auth/', include('rest_auth.urls')),
    # .................... #
]
```

If we run the tests now, nothing's going to change, and we will see the same 6 tests fail. Let's copy
the `get_permissions` method overridden in the `UserViewSet` class with a tiny change. The
condition `self.action == 'retrieve'` which we used to check if a single user details were requested will not work here
because this property exists only in the classes inherited from the `ViewSetMixin` base class. But the `UserDetailsView`
class provided by the `django-rest-auth` package inherits `APIView` base class. So we need to replace this check
with `self.request.method.lower() == 'get'`. This view doesn't provide both list and retrieve functionality, so when a
GET method sent, the server should return the details of the current user.

```python
class UserDetailsView(RestAuthUserDetailsView):
    def get_permissions(self):
        if self.request.method.lower() == 'get':
            self.permission_classes = [IsAuthenticated]
        else:
            self.permission_classes = [IsAuthenticated, IsNotSuperuser]

        return super().get_permissions()
```

If we run tests again, we will see that only 4 tests don't pass. One of them needs a DELETE method handler to be
supported. We can easily add its support into our `UserDetailsView` class.

At first, we need to import `DestroyModelMixin` mixin in the `~/src/users/views.py` file:

```python
from rest_framework.mixins import DestroyModelMixin
```

Then we need to update our `UserDetailsView` class as follows:

```python
class UserDetailsView(DestroyModelMixin, RestAuthUserDetailsView):
    def delete(self, request, *args, **kwargs):
        return self.destroy(request, *args, **kwargs)
    
    # other methods are omitted for simplicity
```

If we run the tests once again, we will see that only 3 fallen tests left. All they belong to the 3rd group and will
pass once we have added resetting of the `first_login` field after a user details has been updated. To do this, we can
override the `perform_update` method provided by the `UpdateModelMixin` mixin:

```python
class UserDetailsView(DestroyModelMixin, RestAuthUserDetailsView):
    def perform_update(self, serializer):
        serializer.save(first_login=False)
        
    # other methods are omitted for simplicity
```

The final look of the `UserDetailsView` should be as follows:

```python
class UserDetailsView(DestroyModelMixin, RestAuthUserDetailsView):
    def get_permissions(self):
        if self.request.method.lower() == 'get':
            self.permission_classes = [IsAuthenticated]
        else:
            self.permission_classes = [IsAuthenticated, IsNotSuperuser]

        return super().get_permissions()

    def perform_update(self, serializer):
        serializer.save(first_login=False)

    def delete(self, request, *args, **kwargs):
        return self.destroy(request, *args, **kwargs)
```

Let's run all the tests and ensure they all pass.

## Cleaning out redundant code

Now we can safely delete the `UserViewSet` class:

1. Delete it from imports and routes registration `router.register('users', UserViewSet)` in the `~/src/app/urls.py`
   file
2. We can delete the file `~/src/users/urls.py` which imports this viewset class since it's not used anywhere
3. Delete the `UserViewSet` class itself from the `~/src/users/views.py` file
4. Delete unused imports
5. Run all the tests again and make sure they all pass

## Conclusion

In conclusion, this tutorial has highlighted the simplicity and efficiency of system changes when accompanied by
automated tests. These tests prove to be an indispensable component in the realm of refactoring, serving as guardians to
ensure that as we address issues or introduce new features, we don't inadvertently disrupt the well-functioning aspects
of the system. This tutorial underscores the pivotal role of automated tests in maintaining system integrity and
reliability.