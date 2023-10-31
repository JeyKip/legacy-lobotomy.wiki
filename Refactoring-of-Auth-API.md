## Contents

1. [Preface](#preface)
2. [Auth functionality with django-rest-auth package](#auth-functionality-with-django-rest-auth-package)
3. [API Client](#api-client)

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

The project uses [django-rest-auth](https://django-rest-auth.readthedocs.io/) package for solving problems with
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

## API Client

For testing API endpoints we need to be able to send HTTP requests from our tests. Django REST Framework provides a
great class called `APIClient` which contains an implementation of an API client which can be used for testing purposes.
We will need an instance of this class in all our API tests, so it makes sense to create a custom fixture which can be
used later from everywhere.

For this purpose, let's add a new `conftest.py` file into the `~/src` directory with the following content:

```python
import pytest


@pytest.fixture
def client():
    from rest_framework.test import APIClient
    return APIClient()
```

The [next](https://github.com/JeyKip/legacy-lobotomy/wiki/Refactoring-of-Password-Reset-Request-Endpoint) tutorial will
demonstrate the process of creating first tests for a real endpoint, fixing bugs and refactoring.