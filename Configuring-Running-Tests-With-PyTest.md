## Contents

1. [Preface](#preface)
2. [Origin branch and destination branch](#origin-branch-and-destination-branch)
3. [Configuring a testing environment](#configuring-a-testing-environment)

## Preface

In this tutorial, I will demonstrate how to set up a testing environment for an existing Django project and initiate
the process of writing tests for legacy code. When embarking on a new project and incorporating tests from the outset,
there are no questions about what we should cover with tests first - every new component of the future system is being
developed through the tests. However, in the case of an existing project lacking comprehensive test coverage, it is not
feasible to stop development until the entire project is thoroughly covered with tests. Such a strategy would result in
wasted time and client's disappointment by the development team. Therefore, it is more sensible to continue working on
requested features or bug fixes while simultaneously implementing tests for the specific components we plan to modify.
Over time, as we introduce new functionality or fix issues, a substantial portion of the codebase will be covered by
tests.

## Origin branch and destination branch

1. If you want to follow the steps described in this tutorial, you should start from
   the [origin](https://github.com/JeyKip/legacy-lobotomy/tree/multi-environment-configuration) branch.
2. If you want to only see final code state after all changes from this tutorial are applied, you can check
   the [destination](https://github.com/JeyKip/legacy-lobotomy/tree/configuring-running-tests-with-pytest) branch.

## Configuring a testing environment

First and foremost, we need to configure testing environment in order to be able to write and run tests. The most
important part is a testing framework. There
are [plenty options](https://www.browserstack.com/guide/top-python-testing-frameworks) which can be used. For this
project I choose [pytest](https://pytest.org/) because it's powerful, flexible and extensible testing framework which
suits well for large, complex projects. Some features provided by pytest:

1. Powerful fixture mechanism.
2. Built-in support for tests parametrization.
3. Running tests concurrently with very easy configuration.
4. Simplified assertion with built-in assert method.
5. Rich plugin ecosystem, large and active community.

For this we need to set up a few new packages:

1. [pytest-django](https://pypi.org/project/pytest-django/) - allows to test a Django project
   with [pytest testing tool](https://pytest.org/), provides some useful fixtures. This package depends
   on [pytest](https://pypi.org/project/pytest/), so it's not needed to install it additionally.
2. [pytest-factoryboy](https://pypi.org/project/pytest-factoryboy/) - allows to
   integrate [factory_boy](https://factoryboy.readthedocs.io/) capabilities with pytest runner, makes it possible to
   inject factories and factory objects into tests which simplifies the "Arrange" part.
3. [pytest-xdist](https://pypi.org/project/pytest-xdist/) - allows to run tests in parallel.
4. [pytest-cov](https://pypi.org/project/pytest-cov/) - produces coverage reports and compatible with xdist.

Let's make some changes in the project to make it possible to start utilizing automated tests:

1. Put new requirements into the `requirements/testing.txt` file

   ```shell
   pytest-django==4.5.2
   pytest-factoryboy==2.6.0
   pytest-xdist==3.3.1
   pytest-cov==4.1.0
   ```

2. Run the `pip install -r requirements/testing.txt` command from the project root directory to install all new packages
3. Create a new file `.env.testing` in the project root directory with the content below

   ```dotenv
   SECRET_KEY=ab05d287-23d5-41f9-933c-88768b7252bf
   DEBUG=True
   ALLOWED_HOSTS=*
   SITE_ID=1
   CORS_ALLOWED_ORIGINS=
   
   DATABASE_NAME=legacy-lobotomy-db
   DATABASE_USER=legacy-lobotomy-user
   DATABASE_PASSWORD=legacy-lobotomy-password
   DATABASE_HOST=localhost
   DATABASE_PORT=5432
   
   FILE_RESUBMIT_LOCATION=/tmp/file_resubmit/
   ```

4. At the beginning of the `~/src/app/settings/environments/testing.py` file, add the loading of environment variables
   from the `.env.testing` file

   ```python
   import os
   from ..sources.env import read_env
   
   read_env(f'{os.path.dirname(os.path.realpath(__name__))}/.env.testing')
   ```

5. Create a new file `pytest.ini` in the project root directory with the content below

   ```shell
    [pytest]
    pythonpath = ./src
    DJANGO_SETTINGS_MODULE = app.settings.environments.testing
    python_files = test_*.py
    addopts = -p no:warnings -n auto --reuse-db
   ```

   It makes sense to clarify settings specified in this file:
    1. `pythonpath = ./src` - here we specify the directory where `manage.py` file is located
    2. `DJANGO_SETTINGS_MODULE = app.settings.environments.testing` - this line tells pytest where needed settings
       module is located
    3. `python_files = test_*.py` - this line defines patterns of the files with tests pytest should be looking for
    4. `addopts = -p no:warnings -n auto --reuse-db` - this line defines extra command line arguments
        1. `-p no:warnings` - suppresses printing warnings while tests are running
        2. `n auto` - tells xdist to run tests in several processes (the exact number will be determined automatically
           based on the number of CPU cores on the machine the tests are running on)
        3. `--reuse-db` - testing databases will not be deleted and can be reused for the next tests run, that allows to
           save some time on running the tests during development

6. Delete `tests.py` file from the `~/src/users` package
7. Create `tests` package inside the `~/src/users` package
8. Create `api` package inside the `~/src/users/tests` package
9. Create a new `test_password_reset.py` file inside the `~/src/users/tests/api` package. We will write tests for
   password reset functionality a bit later, so we can use this file then.
10. Put the following code into the `test_password_reset.py` file. The goal of this test for now is just verify that
    pytest can run tests, test databases can be created, and we can access standard fixtures provided by pytest plugins.

    ```python
    import pytest
    
    
    @pytest.mark.django_db
    def test_admin_user_fixture(admin_user):
        assert admin_user.is_superuser
    ```

11. From the root directory, run the `pytest` command
12. If everything configured successfully, the output should look like on the screenshot below

    ![first_run_of_pytest_command](images/configuring_running_tests_with_pytest/first_run_of_pytest_command.png)

    What is important to notice here:
    1. We can see, that 12 workers were run. It's unique for my laptop because I have 12 CPU cores and xdist created a
       worker per each core.
    2. Our first test were discovered by pytest, run and successfully passed.

13. We can also verify that a test database was created. Since there are currently only one test to run, xdist used only
    one worker to run it and created a single database. Later there will be more database created - 1 database per
    worker. As you can see, the original name of the database specified in the `.env.testing` file was extended with two
    prefixes, `test_` and `_gw0`. Such naming allows to use multiple databases for tests running in multiple workers, so
    that each worker can use its own database instance and simultaneously running tests don't affect each other.

    ![first_testing_database](images/configuring_running_tests_with_pytest/first_testing_database.png)

That's all for setting up a testing environment, and now we can start writing tests, fix bugs and refactor the code with
no stress. In the [next](https://github.com/JeyKip/legacy-lobotomy/wiki/Refactoring-of-Auth-API) tutorial I will start
creating tests for some auth endpoints which were customized for the project needs, that's why should be carefully
tested and fixed if needed.
