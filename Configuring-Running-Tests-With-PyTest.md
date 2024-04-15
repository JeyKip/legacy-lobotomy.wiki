## Contents

1. [Preface](#preface)
2. [Origin branch and destination branch](#origin-branch-and-destination-branch)
3. [Configuring a testing environment](#configuring-a-testing-environment)
4. [Running a first test](#running-a-first-test)
5. [Verifying test databases were created](#verifying-test-databases-were-created)
6. [Creating a PyCharm configuration for running all tests](#creating-a-pycharm-configuration-for-running-all-tests)
7. [Creating PyCharm configurations for granular test running](#creating-pycharm-configurations-for-granular-test-running)
8. [Utilizing pytest-cov to generate test coverage report](#utilizing-pytest-cov-to-generate-test-coverage-report)
9. [Conclusion](#conclusion)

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
project I choose [pytest](https://pytest.org/) because it's a powerful, flexible and extensible testing framework which
suits well for large, complex projects. Some features provided by pytest:

1. Powerful fixture mechanism.
2. Built-in support for tests parametrization.
3. Running tests concurrently with very easy configuration.
4. Simplified assertion with built-in assert method.
5. Rich plugin ecosystem, large and active community.

For this we need to set up a few new packages:

1. [pytest-django](https://pypi.org/project/pytest-django/) - allows to test a Django project
   with pytest, provides some useful fixtures. This package depends on the [pytest](https://pypi.org/project/pytest/)
   package, so it's not needed to install it additionally.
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

4. At the beginning of the `~/src/app/settings/environments/testing.py` module, before all the imports, add the loading
   of environment variables from the `.env.testing` file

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
    2. `DJANGO_SETTINGS_MODULE = app.settings.environments.testing` - this line tells pytest which settings module to
       use
    3. `python_files = test_*.py` - this line defines patterns of the files with tests pytest should be looking for
    4. `addopts = -p no:warnings -n auto --reuse-db` - this line defines extra command line arguments
        1. `-p no:warnings` - suppresses printing warnings while tests are running
        2. `n auto` - tells xdist to run tests in several processes (the exact number will be determined automatically
           based on the number of CPU cores on the machine the tests are running on)
        3. `--reuse-db` - testing databases will not be deleted and can be reused for the next tests run, that allows to
           save some time on running the tests during development

## Running a first test

1. Delete `tests.py` file from the `~/src/users` package
2. Create `tests` package inside the `~/src/users` package
3. Create `api` package inside the `~/src/users/tests` package
4. Create a new `test_password_reset.py` module inside the `~/src/users/tests/api` package. We will write tests for
   password reset functionality a bit later, so we can use this file then.
5. Put the following code into the `test_password_reset.py` module. The goal of this test for now is just verify that
   pytest can run tests, test databases can be created, and we can access standard fixtures provided by pytest plugins.

   ```python
   import pytest
   
   class TestPasswordReset:
       @pytest.mark.django_db
       def test_admin_user_fixture_1(self, admin_user):
           assert admin_user.is_superuser
   ```

   Here I used pytest.mark.django_db marker which is needed for all tests which require database access. Here is how
   it's explained in the
   official [documentation](https://pytest-django.readthedocs.io/en/latest/helpers.html#pytest-mark-django-db-request-database-access):

   > This is used to mark a test function as requiring the database. It will ensure the database is set up correctly for
   the test. Each test will run in its own transaction which will be rolled back at the end of the test. This behavior
   is the same as Django's
   standard [TestCase](https://docs.djangoproject.com/en/5.0/topics/testing/tools/#django.test.TestCase) class.

6. From the root directory, run the `pytest` command. If everything configured successfully, the output should look like
   on the screenshot below.

   ![first_run_of_pytest_command](images/configuring_running_tests_with_pytest/first_run_of_pytest_command.png)

   What is important to notice here:
    1. We can see, that 12 workers were run. It's unique for my laptop because I have 12 CPU cores and xdist created a
       worker per each core.
    2. Our first test were discovered by pytest, run and successfully passed.

## Verifying test databases were created

We can also verify that a test database for running the test was created. Since there are currently only one test to
run, xdist used only one worker to run it and created a single database. Let's connect to the database server using the
credentials specified in the .env.testing file. I use DBeaver as a database client, but you can use any other client.
The screenshot below shows what I see when I connect to the database server.

![first_testing_database](images/configuring_running_tests_with_pytest/first_testing_database.png)

As you can see, the original name of the database, legacy-lobotomy-db, specified in the `.env.testing` file was extended
with two prefixes, test_ and _gw0. Such naming allows to use multiple databases for tests running in multiple workers,
so that each worker can use its own database instance and simultaneously running tests don't affect each other.

Let's add one more test into the test_password_reset.py module and check what will happen when we run tests one more
time.

```python
@pytest.mark.django_db
def test_admin_user_fixture_2(self, admin_user):
    assert admin_user.is_superuser
```

When we run the `pytest` command again and refresh the database list in the database client, we will see that another
database was created.

![running_pytest_command_with_two_tests](images/configuring_running_tests_with_pytest/running_pytest_command_with_two_tests.png)

If I add 12 or more tests and run the `pytest` command again, xdist will create 12 different test databases using the
naming format described above.

![running_pytest_command_with_twelve_tests](images/configuring_running_tests_with_pytest/running_pytest_command_with_twelve_tests.png)

## Creating a PyCharm configuration for running all tests

Although running tests from the command line works pretty well, a more convenient way is to use PyCharm configurations.
There are some benefits of using such configurations:

- They allow us to reuse previously configured commands
- We can share configurations with other developers
- They provide more convenient way to run tests in debug mode

Let’s add a configuration for running all the tests.

1. In the “Run/Debug Configurations” menu on the PyCharm toolbar, select “Edit Configurations” option.

   ![edit_configurations_popup](images/configuring_running_tests_with_pytest/edit_configurations_popup.png)

2. Click on the “+” button and from the appeared menu select “pytest”.

   ![selecting_pytest_configuration](images/configuring_running_tests_with_pytest/selecting_pytest_configuration.png)

3. Enter a desired configuration name (1), enable “Store as project file” option (2), select “Custom” target (3) and
   click “OK” button (4) to save the changes.

   ![runtests_configuration](images/configuring_running_tests_with_pytest/runtests_configuration.png)

   If the “Store as project file” option was enabled, you should see that a new “.run” directory and a file
   “runtests.run.xml” (the name of the file depends on the configuration name) were created.

   ![run_directory_with_runtests_configuration](images/configuring_running_tests_with_pytest/run_directory_with_runtests_configuration.png)

   **Caution**: If the “Store as project file” option was enabled but the configuration file was not created, then try
   to invalidate cache and restart PyCharm: File -> Invalidate Caches -> Invalidate and Restart.

4. Now we can select the “runtests” configuration from the toolbar (1) and run it (2).

   ![runtests_configuration_in_toolbar](images/configuring_running_tests_with_pytest/runtests_configuration_in_toolbar.png)

   On the “Run” panel we should see a list of all executed tests, their status and logs.

   ![runtests_configuration_run_result](images/configuring_running_tests_with_pytest/runtests_configuration_run_result.png)

## Creating PyCharm configurations for granular test running

It’s fine to run all tests at once every time we change something as long as there aren’t too many tests, and they run
quickly. But as the project grows, and we add more and more tests, the running time increases. Usually, when we work on
a specific feature, we put all the tests related to this feature into a separate test class. In this case, it’s great to
be able to run all the tests from a specific test class. In order to do this, we have to specify the path to the test
module + name of the class within the module which we want to run in the format: `path_to_module::test_class_name`. For
running tests from the `TestPasswordReset` class, we need to
paste `src/users/tests/api/test_password_reset.py::TestPasswordReset` in the “Additional Arguments” input under the
“Target -> Custom” tab.

![test_password_reset_configuration](images/configuring_running_tests_with_pytest/test_password_reset_configuration.png)

If we run this configuration, we will see that all tests from the specified class were executed.

In order to run a specific test, we need to append `::test_name` to the previous string in the “Additional Arguments”.
The full format in this case is `path_to_module::test_class_name::test_name`.

![test_password_reset_configuration_specific_test](images/configuring_running_tests_with_pytest/test_password_reset_configuration_specific_test.png)

If we run this configuration, we will see that only test `test_admin_user_fixture_4` was executed.

![test_password_reset_configuration_specific_test_run_result](images/configuring_running_tests_with_pytest/test_password_reset_configuration_specific_test_run_result.png)

We can also run a configuration in debug mode. All we need to do is just choose a desired configuration from the list
and click the button shown on the screenshot below. As you can see, debugger reached a breakpoint, and we can see a call
stack and all variables set up in the test. A configuration for running a single test is helpful for debugging issues
when test fails.

![debugging_of_the_test](images/configuring_running_tests_with_pytest/debugging_of_the_test.png)

## Utilizing pytest-cov to generate test coverage report

The `pytest-cov` package provides a powerful tool for building test coverage reports, and it’s straight forward to
configure. We could add extra settings into the `pytest.ini` file, but in this case a test coverage report will be built
every time we run tests, even if we run a single test. It’s not what we usually want. It slows down tests execution and
produces wrong results when a subset of tests run. So, it makes sense to build a test coverage report only when we run
all tests. Let’s update the configuration for running all tests which we’ve created above.

![runtests_with_test_coverage](images/configuring_running_tests_with_pytest/runtests_with_test_coverage.png)

All the changes I made have added the `--cov src --cov-report html` options to the “Additional Arguments” field.
The `--cov src` option says to analyze test coverage in the `src` directory and `--cov-report html` says to build a
report in HTML format. All supported formats can be found in the `pytest-cov`
official [documentation](https://pytest-cov.readthedocs.io/en/latest/reporting.html).

After running the “runtests” configuration, we can see that a new folder `htmlcov` was created in the root of the
project. There we can find many `*.html` files, one per each analyzed `*.py` file. We can find and open `index.html`
file which contains all the links to other files and coverage statistics. On the screenshot below you can see a part of
the generated report.

![coverage_report_index_html](images/configuring_running_tests_with_pytest/coverage_report_index_html.png)

If we click on any of the links, we will see detailed information about test coverage of a particular module. For
example, here is how this page looks for the `src/app/utils.py` module.

![utils_coverage_report](images/configuring_running_tests_with_pytest/utils_coverage_report.png)

Although we have only one test, the report shows that the coverage percentage is 44%. Some modules have coverage of
100%. It happens because some modules are loaded during running the project. It just means that Python interpreter read
the code in those modules, and it doesn't mean that all the places are covered by tests. That's why test coverage does
not give us complete information about state of our tests. It just shows how much of the code was executed during tests
run, and highlights the code that wasn't run with red.

## Conclusion

That's all for setting up a testing environment, and now we are ready for writing tests, fixing bugs and refactoring the
code with no stress. In the next tutorials we will take a look at existing auth endpoints, how they are organized,
what's wrong with them and how to make the code better.
