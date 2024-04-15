## Contents

1. [Preface](#preface)
2. [Auth functionality with django-rest-auth package](#auth-functionality-with-django-rest-auth-package)
3. [Do we really need tests for endpoints provided by 3rd party package?](#do-we-really-need-tests-for-endpoints-provided-by-3rd-party-package)
4. [Analysis of the password reset functionality](#analysis-of-the-password-reset-functionality)

## Preface

The current project no longer constitutes a live system with a stream of upcoming features the client's waiting for.
Therefore, we have the flexibility to select any piece of functionality to start with. This is why I have opted to
initiate the process by refactoring the authentication API methods, for a few important reasons:

1. This is a relatively straightforward functionality that should be familiar to every backend developer. Therefore,
   it is not necessary to delve into the intricacies of the system's business logic to comprehend the refactoring
   process.
2. The current implementation introduces some disorder into the system, particularly within the
   [urls.py](https://github.com/JeyKip/legacy-lobotomy/blob/configuring-running-tests-with-pytest/src/app/urls.py) file.
3. The "Password Reset" template has
   a [problem](https://github.com/JeyKip/legacy-lobotomy/wiki/Multi-Environment-Configuration#is-settingspy-a-suitable-location-for-sensitive-data-storage)
   which makes it impossible to reuse it in multiple environments.

## Auth functionality with django-rest-auth package

The project uses the [django-rest-auth](https://django-rest-auth.readthedocs.io/) package for solving problems with
authentication and password reset functionality. This package provides a set of generic endpoints and allows to override
their behavior easily. For instance, we don't want `/login` endpoint to trim value passed in the password field (default
behavior). To achieve this we need to do the following changes:

1. Override `LoginSerializer` class provided by `django-rest-auth` package

    ```python
    from rest_auth.serializers import LoginSerializer as RestAuthLoginSerializer
   
    class LoginSerializer(RestAuthLoginSerializer):
        password = serializers.CharField(style={'input_type': 'password'}, trim_whitespace=False)
    ```

2. Update project settings

    ```python
    REST_AUTH_SERIALIZERS = {
        # django-rest-auth will prioritize value specified in this setting over default serializer it uses by default
        'LOGIN_SERIALIZER': 'users.serializers.LoginSerializer',
    }
    ```

That's it, we are done. Now `django-rest-auth` package will use our custom serializer for `/login` endpoint.

## Do we really need tests for endpoints provided by 3rd party package?

No, it doesn't make sense to create a set of tests for the functionality which we get with the 3rd party packages. But
if we need to override some of this functionality, we should create a set of tests to make sure we don't break anything
and the behavior of the components was changed according to our expectations.

Although, all auth functionality is provided by `django-rest-auth` package, there are 3 endpoints which were overridden
for this project, and we should create tests for them:

1. Password reset request endpoint
2. Password reset confirm endpoint
3. Login endpoint

## Analysis of the password reset functionality

If we look inside the `~/src/app/urls.py` module, we will notice that it looks quite messy. For instance, the endpoint
defined with the line

```python
path('auth/password-reset/', PasswordResetView.as_view())
```

uses the `PasswordResetView` view class shipped with the `django-rest-auth` package. Also, there is another line

```python
path('auth/', include('rest_auth.urls'))
```

which includes all endpoints provided by the `django-rest-auth` package. If we navigate inside the `urls.py` file of
this package, we will see that it also uses the same view class with another endpoint

```python
url(r'^password/reset/$', PasswordResetView.as_view(),
    name='rest_password_reset'),
```

So it gives us 2 different endpoints which provide identical functionality:

1. `POST /auth/password/reset/` - this endpoint is declared in the `django-rest-auth` package
2. `POST /auth/password-reset/` - this is a custom endpoint

The same situation is with the password reset confirm functionality. Let's take a look at the next 2 lines - they both
use the same custom `PasswordResetConfirmView` view class, thus they provide the same functionality.

```python
path('auth/password/reset/confirm/', PasswordResetConfirmView.as_view(),
     name='rest_password_reset_confirm')

# ---------- Other endpoints are omitted for simplicity ------------ #

path('auth/password-reset-confirm/<uidb64>/<token>/',
     PasswordResetConfirmView.as_view(), name='password_reset_confirm')
```

These instructions declare 2 different endpoints for password reset confirm functionality:

1. `POST /auth/password/reset/confirm/` - this endpoint just overrides the endpoint available in the `django-rest-auth`
   package
2. `POST /auth/password-reset-confirm/<uidb64>/<token>/` - this is a custom endpoint

It doesn't look nice, so I checked the code of the mobile app which uses this API. I discovered that it uses the
following endpoints:

1. `POST /auth/password/reset/` is called when a user initiates a password reset request and the system sends an email
   with a password reset link
2. `POST /auth/password/reset/confirm/` is called when a user confirms password reset request and sets up new password

It means that we don't need the following custom endpoints:

1. `POST /auth/password-reset/`
2. `POST /auth/password-reset-confirm/<uidb64>/<token>/`

Our goal is to make sure that the following endpoints work as expected:

1. `POST /auth/password/reset/`
2. `POST /auth/password/reset/confirm/`

The [next](https://github.com/JeyKip/legacy-lobotomy/wiki/Refactoring-of-Password-Reset-Request-Endpoint) tutorial will
demonstrate the process of creating first tests for a real endpoint, fixing bugs and refactoring.