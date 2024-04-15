## Contents

1. [Preface](#preface)
2. [Origin branch and destination branch](#origin-branch-and-destination-branch)
3. [Is `settings.py` a suitable location for sensitive data storage?](#is-settingspy-a-suitable-location-for-sensitive-data-storage)
4. [Where sensitive data should be stored?](#where-sensitive-data-should-be-stored)
5. [Transferring volatile values into .env file](#transferring-volatile-values-into-env-file)
6. [Separating static and media content](#separating-static-and-media-content)
7. [Improved CORS configuration](#improved-cors-configuration)
8. [Various environments may require different settings](#various-environments-may-require-different-settings)
9. [Various environments may require different sources for setting parameters](#various-environments-may-require-different-sources-for-setting-parameters)
10. [Are the dependencies consistent across different environments?](#are-the-dependencies-consistent-across-different-environments)
11. [Conclusion](#conclusion)

## Preface

In this tutorial, I am going to explain the challenges associated with managing multiple environments, outline the
issues that developers encountered during the project's development, describe their attempts to address these issues,
and propose potential improvements for a more efficient solution.

## Origin branch and destination branch

1. If you want to follow the steps described in this tutorial, you should start from
   the [origin](https://github.com/JeyKip/legacy-lobotomy/tree/running-the-project) branch.
2. If you want to only see final code state after all changes from this tutorial are applied, you can check
   the [destination](https://github.com/JeyKip/legacy-lobotomy/tree/multi-environment-configuration) branch.

## Is `settings.py` a suitable location for sensitive data storage?

No, it is not a good practice to store sensitive data, such as secret keys, passwords, or API tokens, directly in the
`settings.py` module of a Django project. Here are some reasons why:

1. **Security risk**: Storing sensitive data in plain text within the `settings.py` module poses a significant security
   risk. If someone gains access to your codebase or if it gets exposed, all your sensitive information will be easily
   accessible. The `settings.py` module is typically part of your version control system (e.g., Git). This implies that
   anyone with access to the repository can view this data. Typically, access to such sensitive information is
   restricted to a select few individuals, and it is not advisable to expose it to everyone working with the code.
2. **Scalability**: When you work on projects with multiple developers or deploy to various environments (development,
   staging, production), each environment may require different configurations. Hardcoding these configurations in
   `settings.py` can be cumbersome to manage. To manage settings for various environments within the `settings.py`
   module, you'll need to implement intricate conditional logic to override parameters that vary across each
   environment. As an illustration, let's consider how we can address the issue of configuring database settings:

    ```python
    DATABASES = {}
    
    if ENVIRONMENT == 'development':
        DATABASES['default'] = {
            "ENGINE": "django.db.backends.postgresql_psycopg2",
            "NAME": "legacy-lobotomy-db-development",
            "USER": "legacy-lobotomy-user-development",
            "PASSWORD": "legacy-lobotomy-password-development",
            "HOST": "address-development",
            "PORT": "5432",
        }
    if ENVIRONMENT == 'staging':
        DATABASES['default'] = {
            "ENGINE": "django.db.backends.postgresql_psycopg2",
            "NAME": "legacy-lobotomy-db-staging",
            "USER": "legacy-lobotomy-user-staging",
            "PASSWORD": "legacy-lobotomy-password-staging",
            "HOST": "address-staging",
            "PORT": "5432",
        }
    if ENVIRONMENT == 'production':
        DATABASES['default'] = {
            "ENGINE": "django.db.backends.postgresql_psycopg2",
            "NAME": "legacy-lobotomy-db-production",
            "USER": "legacy-lobotomy-user-production",
            "PASSWORD": "legacy-lobotomy-password-production",
            "HOST": "address-production",
            "PORT": "5432",
        }
    ```
   Honestly, it doesn't look great. The more parameters we need to add and the more environments we need to support,
   the more complex and hard to understand this module. Consequently, it becomes more susceptible to errors.

The individuals who worked on this project addressed the scalability issue in an interesting and original manner.
Initially, they exclusively utilized the development environment and encountered no issues during the initial months.
However, as the project progressed, they found the need to incorporate a staging environment, which required distinct
database credentials and the domain name. Consequently, they created a separate branch and named it 'staging.' This
branch contained several commits that were not present in the development branch. The picture below illustrates all the
distinctions between the development and staging branches.

![Distinctions between development and staging](images/multi_environment_configuration/distinctions_between_development_and_staging.png)

As you can observe, they created an additional branch and modified several hardcoded values required for the staging
environment. Consequently, it became increasingly challenging to successfully merge any of these branches with one
another. The problem with settings we will discuss in this tutorial below. A comprehensive guide on resolving the issue
related to the password reset email template and testing it will be presented
in [another](https://github.com/JeyKip/legacy-lobotomy/wiki/Refactoring-of-Password-Reset-Request-Endpoint) tutorial.

## Where sensitive data should be stored?

Let's think about requirements for storing such data:

1. It should not be part of source code
2. It should not be stored in version control systems
3. It should be accessible to a highly restricted number of people

Now let's talk about options we have:

1. **Environment variables**: Such variables are usually declared in a special `.env` file. It's recommended to exclude
   such files from source code and populate with data either manually, when a DevOps guy fills the file with all
   required configurations and uploads it to the server, or as part of CI/CD pipeline, where such a file can be
   populated with secrets stored on the CI/CD server. Subsequently, the application can read this file during its
   startup process.
2. **A secret manager**: There are plenty of such services available: AWS Secrets Manager, Azure Key Vault, Google
   Secret Manager and others. The application can connect to such a service using given credentials and read required
   secrets. In this case it's needed to store credentials for connecting to the service, and environment variables are
   usually used for this purpose.

## Transferring volatile values into `.env` file

To transfer all volatile settings from the `settings.py` module to the `.env` file, we must follow a series of steps:

1. Create an empty `.env` file in the root directory of the project
2. Add ".env" line into `.gitignore` file if it's not there yet
3. Fill the `.env` file with all needed variables

    ```dotenv
    # Details about this parameter can be found here https://docs.djangoproject.com/en/4.2/ref/settings/#secret-key.
    SECRET_KEY='django-insecure-pjvmsh^ru68$x%m0lw_@rz354=6#dy3=$g3esy&hh!=_f&@zxi'

    # A value of this parameter may vary depending on the environment. For example, it's not recommended to set it to True
    # in the production environment. More information about it can be found here https://docs.djangoproject.com/en/4.2/ref/settings/#debug.
    DEBUG=True

    # It's not needed to specify this parameter for local or testing environments. But it's needed for other environments
    # and it will have different values.
    # More information about this parameter can be found here https://docs.djangoproject.com/en/4.2/ref/settings/#allowed-hosts.
    # Add asterisk to make sure the settings after refactoring remain the same.
    ALLOWED_HOSTS=*

    # Since this project uses the "sites" framework, we need to keep this parameter in .env file as well.
    # More information about this parameter can be found here https://docs.djangoproject.com/en/4.2/ref/settings/#site-id.
    # More information about the "sites" framework can be found here https://docs.djangoproject.com/en/4.2/ref/contrib/sites/.
    SITE_ID=1

    # This parameter is used by the django-cors-headers library and can be empty.
    # If this parameter is empty, all origins will be allowed to send cross-HTTP requests.
    # More details about this parameter and the library itself can be found here https://pypi.org/project/django-cors-headers/.
    CORS_ALLOWED_ORIGINS=

    # These parameters are used to connect to the database.
    DATABASE_NAME=legacy-lobotomy-db
    DATABASE_USER=legacy-lobotomy-user
    DATABASE_PASSWORD=legacy-lobotomy-password
    DATABASE_HOST=localhost
    DATABASE_PORT=5432

    # These parameters are used for sending emails.
    EMAIL_HOST=smtp.gmail.com
    EMAIL_USE_TLS=True
    EMAIL_PORT=587
    EMAIL_HOST_USER=legacy-lobotomy@gmail.com
    EMAIL_HOST_PASSWORD=legacy-lobotomy-mail-host-password
    DEFAULT_FROM_EMAIL=legacy-lobotomy@gmail.com
    EMAIL_SENDER_NAME='Legacy Lobotomy'
   
    FILE_RESUBMIT_LOCATION=/tmp/file_resubmit/
    ```

   **Attention:** A value of the `SECRET_KEY` variable contains `#` sign which is considered as beginning of a comment
   by `django-environ` package. Thus, after parsing the `.env` file with such a value, it will be cut and
   the `SECRET_KEY` parameter in the `settings.py` module will be initialized with an incorrect
   value `django-insecure-pjvmsh^ru68$x%m0lw_@rz354=6`. That's why it's important to enclose the whole value into single
   quotes.

   **Attention:** It's considered a good practice to store an example of the actual `.env` file in the version control
   system so that other developers can copy and adjust it for their own local environments or a DevOps engineer can
   adjust it for different environments. So I created the `.env.example` file in the root directory. This file shouldn't
   contain any sensitive information.
4. Create a copy of current `settings.py` module and call it `settings_old.py`. We need it to be able to compare
   settings after replacing volatile settings with values from the `.env` file.
5. From the root of the project run the
   command `python src/manage.py diffsettings --default app.settings_old --output unified`. This command will show us
   all the differences between current settings module, `app.settings`, and the one we've specified as
   default (`app.settings_old` which is an identical copy of the `app.settings` at the moment).

   ![diffsettings result for identical settings modules](images/multi_environment_configuration/diffsettings_result_for_identical_settings_and_settings_old_modules.png)

   From the output, we can see that values of `DATABASES` and `SETTINGS_MODULE` are different. But after a quick look at
   the differences, we can see that `DATABASE` contains some default parameters appended by Django and `SETTINGS_MODULE`
   parameter has different names of the settings module. Our goal is to make changes without breaking anything, that's
   why we need to verify that the output of this command looks the same after we are done with all needed changes.
6. Install `django-environ` package: add `django-environ==0.11.2` into the `requirements.txt` file and run
   `pip install -r requirements.txt` command. This package provides functionality for populating environment variables
   from `.env` files and a set of methods for more convenient work with them.
7. At the top of the `settings.py` module, import the `environ` package
    ```python
    import environ
    ```
8. Then, put the following code snippet right after initialization of the BASE_DIR variable. This will read all
   environment variables from the `.env` file and initialize an instance of the `environ.Env` class which provides
   scheme-based lookups of environment variables.
    ```python
    environ.Env.read_env(BASE_DIR.parent / '.env')
    env = environ.Env()
    ```
9. Once it's done, we are ready to use `env` object to populate parameters in the `settings.py` module with the
   environment variables declared in the `.env` file.
    ```python
    SECRET_KEY = env.str('SECRET_KEY')
    DEBUG = env.bool('DEBUG')
    ALLOWED_HOSTS = env.list('ALLOWED_HOSTS')
    SITE_ID = env.int('SITE_ID')
    CORS_ALLOW_ALL_ORIGINS = not env.list('CORS_ALLOWED_ORIGINS')
    DATABASES = {
       'default': {
          'ENGINE': 'django.db.backends.postgresql_psycopg2',
          'NAME': env.str('DATABASE_NAME'),
          'USER': env.str('DATABASE_USER'),
          'PASSWORD': env.str('DATABASE_PASSWORD'),
          'HOST': env.str('DATABASE_HOST'),
          'PORT': env.str('DATABASE_PORT'),
       }
    }
    EMAIL_HOST = env.str('EMAIL_HOST')
    EMAIL_USE_TLS = env.bool('EMAIL_USE_TLS')
    EMAIL_PORT = env.int('EMAIL_PORT')
    EMAIL_HOST_USER = env.str('EMAIL_HOST_USER')
    EMAIL_HOST_PASSWORD = env.str('EMAIL_HOST_PASSWORD')
    CACHES = {
        ...
        'file_resubmit': {
            ...
            'LOCATION': env.str('FILE_RESUBMIT_LOCATION')
        },
    }
    ```
10. Run `python src/manage.py diffsettings --default app.settings_old --output unified` command again and make sure
    it outputs the same result as the previous run of this command.

We could delete the `settings_old.py` module after all previous steps are done, but let's keep it until the end of this
tutorial since we still need to do some important changes.

## Separating static and media content

If we take a look at the `MEDIA_ROOT` variable, we will notice that it points to the `/static/media` directory. This is
always a bad idea to mix static (files like CSS, JavaScript, and images that are part of the project's design and
functionality) and media (typically consist of user-generated content such as uploaded images, videos, or documents)
content, and it's recommended to keep them separately. Let's take the `media` directory out of the `static` one. To do
this, just replace assignment with the next line:

```python
MEDIA_ROOT = os.path.join(os.path.dirname(BASE_DIR), 'media')
```

Run `python src/manage.py diffsettings --default app.settings_old --output unified` command again, and you will see that
now the output shows that the `MEDIA_ROOT` parameter has differences, and currently points to the `media` directory in the
root of the project.

![media_root changed](images/multi_environment_configuration/media_root_changed.png)

**Attention**: Such changes in production environment require additional changes for transferring the entire `media`
directory outside the `static` one. It's not enough to just change a value of the `MEDIA_ROOT` setting parameter.

## Improved CORS configuration

Currently, we have only a boolean parameter `CORS_ALLOW_ALL_ORIGINS` to configure CORS policy for the system. It's not
a good practice to allow all sites to access API from a web browser and the list should be restricted to a few which you
trust. The `django-cors-headers` package provides a special parameter called `CORS_ALLOWED_ORIGINS` which allows to set
the list of allowed origins. Let's add a declaration of this parameter right above `CORS_ALLOW_ALL_ORIGINS` one:

```python
CORS_ALLOWED_ORIGINS = env.list('CORS_ALLOWED_ORIGINS')
CORS_ALLOW_ALL_ORIGINS = not CORS_ALLOWED_ORIGINS
```

This way, if `CORS_ALLOWED_ORIGINS` has at least one origin, only this origin will be allowed
and `CORS_ALLOW_ALL_ORIGINS` will be set to `False`. If this list is empty, all origins will be allowed.

Rerun the `python src/manage.py diffsettings --default app.settings_old --output unified` command once more, ensuring
that the output remains consistent with the previous results, but with the addition of a new
parameter: `CORS_ALLOWED_ORIGINS = []`.

![cors_allowed_origins added](images/multi_environment_configuration/cors_allowed_origins_added.png)

## Various environments may require different settings

Depending on the environment, it may be necessary to create distinct `settings.py` modules tailored to specific
environmental requirements. Here are a few illustrative examples:

1. In our testing environment, when we execute automated tests, it's typically advisable to avoid the use of third-party
   services, such as mail servers, Twilio, AWS S3 buckets, and so on. Otherwise, we may inadvertently incur substantial
   expenses if we fail to properly mock these services throughout our testing processes. Allow me to share an
   illustrative experience from a past project: In this particular project, both local development and testing
   environments utilized the same `settings.py` module and `.env` configuration file. While most tests effectively
   mocked interactions with Twilio, there was a single test that sent real requests to Twilio, resulting in the
   reservation of a new phone number with each test run. Consequently, the company incurred additional costs of several
   hundred dollars each month due to the creation of these phone numbers. This incident underscores the importance of
   excluding unnecessary settings from environments where they are not required.
2. In the local development environment, where we are working on the project locally, we might want to store
   user-uploaded files locally, and use an S3 bucket for the development, staging and production environments. In first
   case, we need to configure `MEDIA_ROOT` and `MEDIA_URL` parameters. In second case, we don't need these parameters
   and have to specify AWS secrets and a S3 bucket name we want to use.
3. In local and testing environments, we find it acceptable to write logs either to the console or a file. However, in
   other environments, we may prefer utilizing a third-party service that offers a convenient solution for storing and
   managing our logs, such as Sentry.

This is not a full list of all settings which may vary based on the environment, but it shows the real need for
separating settings efficiently. Of course, the problem can be solved using if-else logic. But as it was shown above,
it's not a very good decision since it makes the code dirty and hard to maintain.

Let's start with refactoring:

1. Create a new package `settings` inside the `app` application, on the same level where `settings.py` module is
   located.
2. Create a new package `environments` inside the `settings` package.
3. Add `local.py`, `testing.py`, `development.py`, `staging.py` and `production.py` modules into the `environments`
   package.
   Each of these modules will contain settings for specific environment as it can be seen from their names.
4. Create a new package `configs` inside the `settings` package.
5. Add `base.py`, `smtp.py` and `media.py` modules inside the `configs` package:
    1. `base.py` - this module will contain common settings for all environments such as `SECRET_KEY`, `INSTALLED_APPS`
       etc.
    2. `smtp.py` - this module will contain SMTP settings for sending emails.
    3. `media.py` - this module will contain settings for storing user-uploaded files locally.
6. Add the following instruction into the settings.py module which will contain a location of the root directory. This
   line should be added right after all the imports.
   ```python
   ROOT_DIR = Path(os.path.dirname(os.path.realpath(__name__)))
   ```
7. Replace `BASE_DIR = Path(__file__).resolve().parent.parent` with `BASE_DIR = ROOT_DIR / 'src'`
8. Replace `environ.Env.read_env(BASE_DIR.parent / '.env')` line with another
   one `environ.Env.read_env(ROOT_DIR / '.env')`.
9. Move all the code from `settings.py` module into `base.py` one in the `configs` package.
10. Put the following code into the `smpt.py` module in the `configs` package and remove all moved extracted parameters
    from the `base.py` module.

     ```python
     from .base import env
    
     EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
     EMAIL_HOST = env.str('EMAIL_HOST')
     EMAIL_USE_TLS = env.bool('EMAIL_USE_TLS')
     EMAIL_PORT = env.int('EMAIL_PORT')
     EMAIL_HOST_USER = env.str('EMAIL_HOST_USER')
     EMAIL_HOST_PASSWORD = env.str('EMAIL_HOST_PASSWORD')
     ```

11. Put the following code into the `media.py` module in the `configs` package and remove all moved extracted parameters
    from the `base.py` module.

    ```python
    from .base import ROOT_DIR
    
    MEDIA_URL = '/media/'
    MEDIA_ROOT = str(ROOT_DIR / 'media')
    ```

12. Put the following code into `local.py`, `development.py`, `staging.py` and `production.py` modules:

    ```python
    from ..configs.base import *
    from ..configs.smtp import *
    from ..configs.media import *
    ```

    This way we preserve the settings as they were before these changes. All these 4 environments will be using the same
    set of settings for now.

13. Put the following code into the `testing.py` module:

    ```python
    from ..configs.base import *
    from ..configs.media import *
    ```

    This way we remove the SMTP settings from the testing environment.

14. Replace

    ```python
    os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'app.settings')
    ```

    with

    ```python
    os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'app.settings.environments.local')
    ```

    everywhere in the system: `manage.py`, `asgi.py` and `wsgi.py` modules.
15. Delete the `settings.py` module.
16. Run the `python src/manage.py diffsettings --default app.settings_old --output unified` command again. Make sure
    that the output remains the same. The only thing which should have changed - a new `ROOT_DIR` parameter was added.
    
    ![root_dir added](images/multi_environment_configuration/root_dir_added.png)

## Various environments may require different sources for setting parameters

_Although this approach allows for the separation of reading secrets and the initialization of project settings, in the
majority of projects, such separation is not necessary because only one source is used for all environments. It may seem
overcomplicated to organize setting files in this way, but it's a matter of preferences._

As previously mentioned, parameter settings can originate from various sources, including the CI/CD pipeline, `.env`
files, and secret managers, or any combination thereof (in many cases, to retrieve values from a secret manager, you'll
need to store the necessary credentials as environment variables). To accommodate the use of multiple sources for
parameter settings, we can keep the code responsible for retrieving these values separate from the setting modules.

Each of the configuration modules, like `base.py`, `smtp.py`, and `media.py`, shouldn't have knowledge of the source
of the environment variables they use to initialize specific settings. They should solely depend on the environment
variables available to the running process. Instead, a particular environment should determine the source of these
values. When configuring a specific environment, we have complete information about the infrastructure it utilizes,
allowing us to set up the appropriate method for populating environment variables.

Let's refactor existing code to satisfy these criteria:

1. Create a new package `sources` on the same level with `configs` and `environments` packages.
2. Add `env.py` module into this package.
3. Put the following code into this module:

    ```python
   import os
   from pathlib import Path
   
   import environ
   
   
   def read_env(env_file_path=None):
       if not env_file_path:
           root_dir = Path(os.path.dirname(os.path.realpath(__name__)))
           env_file_path = root_dir / '.env'
   
       environ.Env.read_env(env_file_path)
    ```

   The `read_env` method allows to pass a path to the desired `.env` file. By default, it tries to find and read
   a `.env` file in the root of the project. Everything this method does, reads a `.env` file and populates environment
   variables of the current process. Using the same approach we might add one more method for populating environment
   variables with the values from a secret manager.
4. Put the following code into the top of `local.py`, `development.py`, `staging.py` and `production.py` modules, 
   before all the imports:

    ```python
    from ..sources.env import read_env
    
    read_env()
    ```

   Each of these modules should have the following code:

    ```python
    from ..sources.env import read_env
    
    read_env()
    
    from ..configs.base import *
    from ..configs.smtp import *
    from ..configs.media import *
    ```

   After these changes are done, the system will read environment variables of a specific environment, and then use
   them to initialize the settings.
   
   The `testing.py` module should not be changed. The environment variables for running tests will be passed during the
   process running and there will be no `.env` file for storing them.
5. Remove the following instruction from the `configs/base.py` module:
   
   ```python
   environ.Env.read_env(ROOT_DIR / '.env')
   ```
6. Run the `python src/manage.py diffsettings --default app.settings_old --output unified` command one more time and
   verify that the output is identical to the previous one.
7. Finally, we can remove `settings_old.py` module.

The picture below shows how the `settings` package looks after refactoring.

![final_look_of_settings_package](images/multi_environment_configuration/final_look_of_settings_package.png)

## Are the dependencies consistent across different environments?

Similar to having specific settings for each environment, we can want to install specific packages for different
environments. For example, for local development environment we may want to install such packages
as `django-debug-toolbar` or `django-silk` for profiling our application. For running tests in testing environment we
may want to install specific packages such as `pytest-django` for testing a Django application with `pytest` package.
In the development, staging and production environments we may need to install packages such as `boto3` to interact with
AWS services or `gunicorn`, a popular WSGI HTTP server.

There are much more examples for differences between requirements in different environments, but these examples should
give a good understanding of the problem. Fortunately, all popular dependency management tools in Python allow to
configure dependencies for each environment separately.

This project uses pip as a package manager. It allows us to describe all required packages in a txt file. Also, it
supports some kind of inheritance for such files. Let's prepare txt files with requirements for each environment.

1. Create a new directory `requirements` in the root of the project.
2. Add `base.txt`, `local.txt`, `testing.txt`, `development.txt`, `staging.txt` and `production.txt` files into this
   directory.
3. Copy all the content from the `requirements.txt` into the `base.txt` file.
4. Put `-r base.txt` line into all files but `base.txt`.
5. Run `pip install -r requirements/local.txt` command to make sure that it can be handled by pip.
6. Remove `requirements.txt` file.

The picture below shows how the `requirements` directory looks after refactoring.

![final_look_of_requirements_directory](images/multi_environment_configuration/final_look_of_requirements_directory.png)

## Conclusion

In this tutorial we've discussed how to configure the project for using with different environments. Now we're ready
for configuring a testing environment and writing and running a first test. It's an essential step in the process of
improving the project without breaking any part of it.
The [next](https://github.com/JeyKip/legacy-lobotomy/wiki/Configuring-Running-Tests-With-PyTest) tutorial is dedicated
to this topic.