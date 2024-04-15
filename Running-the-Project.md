## Contents

1. [Preface](#preface)
2. [Origin branch and destination branch](#origin-branch-and-destination-branch)
3. [Clone the repository locally](#clone-the-repository-locally)
4. [Select the initial-codebase branch](#select-the-initial-codebase-branch)
5. [Choose a Python interpreter version to use for the project](#choose-a-python-interpreter-version-to-use-for-the-project)
6. [Configure a virtual environment for the project](#configure-a-virtual-environment-for-the-project)
7. [Install project dependencies](#install-project-dependencies)
8. [Run the external services upon which the project relies](#run-the-external-services-upon-which-the-project-relies)
9. [Run database migrations to create and update the database schema](#run-database-migrations-to-create-and-update-the-database-schema)
10. [Run the project](#run-the-project)
11. [Create a superuser](#create-a-superuser)
12. [Access Django admin panel](#access-django-admin-panel)
13. [Conclusion](#conclusion)

## Preface

This tutorial offers a detailed, step-by-step guide to the process of setting up and running an existing Django project
on your local development environment. This walkthrough will help you get your project running smoothly on your local
machine, ensuring a seamless development experience.

## Origin branch and destination branch

1. If you want to follow the steps described in this tutorial, you should start from
   the [initial-codebase](https://github.com/JeyKip/legacy-lobotomy/tree/initial-codebase) branch.
2. If you want to only see final code state after all changes from this tutorial are applied, you can check
   the [running-the-project](https://github.com/JeyKip/legacy-lobotomy/tree/running-the-project) branch.

Alright, let's break this down step by step. For this illustration, I'll be using the repository of the current project.
However, it's worth noting that all the steps I'm about to describe are applicable to any other Django project as well.
I prefer to use PyCharm as my integrated development environment (IDE), so I will demonstrate everything using it.

## Clone the repository locally

1. Copy HTTPS/SSH address of the repository

   For this purpose open the repository page, e.g. [Legacy Lobotomy](https://github.com/JeyKip/legacy-lobotomy)
   and copy a desired address as shown on the screenshot below

   ![Copy repository address from GitHub](images/running_the_project/find_and_copy_repository_url.png)

2. Open PyCharm, click on "Git" -> "Clone" from the top level menu.

   ![Select Git Clone command](images/running_the_project/select_git_clone_command.png)

3. In the opened window put a copied repository address (1), choose a destination directory where the repository
   will be cloned to (2) and click on "Clone" button (3).

   ![Clone repository using PyCharm](images/running_the_project/clone_repository_in_pycharm.png)

4. After the repository has been successfully cloned, PyCharm will ask if the project should be open.
   Click on "This Window" button, and the project will be opened in the same PyCharm window.

   ![Open project in this window](images/running_the_project/open_project_after_repository_has_been_cloned.png)

## Select the initial-codebase branch

Once the repository is cloned, PyCharm checks out the main branch by default. In order to proceed with the steps
described in this tutorial, we need to check out the _initial-codebase_ branch instead.

1. On the right bottom corner click on the Git Branch menu.

   ![Main branch selected](images/running_the_project/main_branch_selected.png)

2. From the popped up menu, select the _origin/initial-codebase_ branch and click on the “Checkout” button as shown
   below.

   ![Checking out initial_codebase branch](images/running_the_project/checking_out_initial_codebase_branch.png)

## Choose a Python interpreter version to use for the project

When working with an existing project, it is advisable to select the same version of the Python interpreter that was
originally used on the server where the system is deployed. In the case of this project, it was initially run using
Python 3.7, so I intend to maintain compatibility by using the same Python version. Later in this process, I will
illustrate how to upgrade both Django and Python. However, it's important to note that such changes within the project
require thorough testing to ensure that nothing has been disrupted by these modifications.

Since there are currently no automated tests in place for this system, embarking on these upgrades carries a degree of
risk. This undertaking would entail a substantial amount of manual testing and a deep understanding of the system's
intricacies. The primary objective of any refactoring effort is to enhance specific components of the system while
preserving the functionality of others.

With this in mind, let's commence with Python 3.7, as it was the original version used for this project. This approach
ensures that the system maintains its previous functionality and stability. Later on it will be updated to a newer
version.

## Configure a virtual environment for the project

Upon opening a project in PyCharm, you may encounter a scenario where no Python interpreter is configured. In such
cases, you have two viable options: either utilize a global Python interpreter that is already installed on your system
or establish a dedicated virtual environment tailored specifically for the project at hand.

Using a global Python interpreter for a project instead of creating a virtual environment has several disadvantages:

- **Version Conflicts**: Global Python interpreters are often shared among multiple projects and system utilities. This
  can lead to version conflicts, where one project relies on a specific version of a library or Python itself, while
  another project may need a different version. This conflict can cause compatibility issues and break your projects.
- **Dependency Management**: With a global interpreter, it's challenging to manage project-specific dependencies. You
  may inadvertently install or update packages that are essential for one project but detrimental to others.
- **Isolation**: Global interpreters lack isolation. When you use a virtual environment, you create a controlled
  environment for your project, keeping its dependencies separate from the system and other projects. This isolation
  minimizes the risk of unintentional interference.
- **Security**: Using global interpreters can introduce security risks. If your project requires certain packages with
  known vulnerabilities, they could affect other projects or system components, potentially compromising your system's
  security.

In summary, while using a global Python interpreter might be convenient for simple scripts or quick tests, it is
generally advisable to create virtual environments for your projects to ensure better isolation, dependency management,
portability, security, and overall project organization.

That being said, let's proceed with configuring a new virtual environment for the project, as it is the recommended
approach.

1. PyCharm shows information about currently selected Python interpreter at the bottom. If an interpreter is not
   configured for the project yet, there will be "No interpreter" label.

   ![Interpreter is not configured yet](images/running_the_project/interpreter_is_not_configured.png)

2. Click on the "No interpreter" label. In the appeared popup click "Add New Interpreter" (1) and then
   "Add Local Interpreter" (2) as shown on the image.

   ![Choose creating a new interpreter](images/running_the_project/open_add_interpreter_window.png)

3. After that PyCharm will open a window for configuring a new Python interpreter.
    1. In the left panel click on "Virtual Environment"
    2. Choose "New" environment
    3. By default, PyCharm suggests to create venv folder in the project's root directory, but this location can be
       changed
    4. Select Python 3.7 as a base interpreter. If there is no Python of such version in the list, you don't have
       this version of Python installed in the system. In this case you need to install it first.
    5. Click "OK" button and PyCharm will prepare a new virtual environment using selected parameters.
       It may take a few seconds to complete.

   ![Configure a new virtual environment](images/running_the_project/configure_interpreter_dialog.png)

4. Once it's finished, PyCharm will show a currently configured interpreter at the bottom and the project will contain
   a new folder called **venv** which contains Python interpreter, pip and some other packages.

   ![Interpreter is configured](images/running_the_project/configured_interpreter_is_shown_at_the_bottom_panel.png)

   ![The structure of venv folder](images/running_the_project/venv_folder_structure.png)

## Install project dependencies

All dependencies of this project can be found in
the [requirements.txt](https://github.com/JeyKip/legacy-lobotomy/blob/initial-codebase/requirements.txt) file. Follow
the steps below in order to install them:

1. The project works with PostgreSQL database. As an adapter for Python
   language, [Psycopg](https://pypi.org/project/psycopg2/2.9.1/) package is used. It requires some
   additional [configurations](https://www.psycopg.org/docs/install.html#build-prerequisites) to be done on the local
   machine in order to be able to install it. The next two sections are dedicated to configuring and running a
   PostgreSQL server. This server will be used for running the system locally and handling databases used by automated
   tests.
2. Also, the project uses [python-magic](https://pypi.org/project/python-magic/) which requires specific libraries to be
   installed in the system. Check the official [documentation](https://pypi.org/project/python-magic/) for more details
   about dependencies and how to configure everything on a specific operating system.
3. Open a terminal in PyCharm by clicking on the "Terminal" panel at the bottom
4. Make sure that the virtual environment created on the previous step was activated (you should see **venv** label in
   front of the current system username). If it's not shown, close the terminal window and open it again. Most probably
   terminal had been activated before a virtual environment was created. By closing and opening it again, we make sure
   that PyCharm will recreate an instance of the terminal and automatically activate a virtual environment associated
   with a configured interpreter.
5. Enter `pip install -r requirements.txt` command in the terminal and press Enter

   ![Open terminal and install requirements](images/running_the_project/open_terminal_and_enter_install_requirements.png)

6. If dependencies were installed successfully, you should see no error and that all packages have been installed.

   ![Requirements successfully installed](images/running_the_project/requirements_successfully_installed.png)

   Also, you can see all the packages installed in the venv/lib folder. This means that all project dependencies are
   isolated from other projects and globally installed packages.

   ![venv folder after installing requirements](images/running_the_project/venv_after_installing_requirements.png)

## Run the external services upon which the project relies

As evident from the `settings.py` file, our project relies on a PostgreSQL database. Consequently, local installation
of PostgreSQL is required. While you certainly have the option to install it manually, there's a more efficient
alternative that I strongly recommend - employing Docker.

Here are several compelling benefits of opting for Docker to configure the working environment instead of installing
all dependencies on the local machine:

1. **Isolation**: Docker containers encapsulate the application and its dependencies, ensuring a clean and isolated
   environment for your project. This eliminates potential conflicts with other software on your local machine. Also, it
   allows you to use different versions of the same software for different projects.
2. **Consistency**: Docker ensures that the development environment remains consistent across different systems,
   ensuring that your project behaves the same way on every developer's machine.
3. **Easy Replication**: With Docker, you can easily share your project's environment with teammates, allowing for
   effortless replication of the setup across various development environments. It means that all team members can
   replicate needed configuration locally with just a single Docker Compose command. All they need to do is install
   Docker.
4. **Version Control**: Docker enables you to version control your environment configurations, making it easier to track
   changes and roll back to previous states if needed.
5. **Portability**: Docker containers are highly portable, which means you can move them between different environments,
   such as from development to production, with ease.
6. **Cleanup**: When you're done with a project or want to switch to a different environment, you can easily remove
   Docker containers and images, ensuring that there are no leftover dependencies or configurations on your system.

Although we only need PostgreSQL, I prefer using Docker Compose because it makes configuring easier, allows to add more
services when needed with ease, simplifies working with environment variables and volume management.

Let's configure PostgreSQL instance we can work with:

1. Create a new file called `docker-compose.yml` in the root directory of the project with the following configuration:

   ```yaml
   version: "3.8"
   
   services:
     db:
       image: postgres:latest
       volumes:
         - db:/var/lib/postgresql/data
       environment:
         - POSTGRES_DB=legacy-lobotomy-db
         - POSTGRES_USER=legacy-lobotomy-user
         - POSTGRES_PASSWORD=legacy-lobotomy-password
       ports:
         - "5432:5432"
   
   volumes:
     db:
   ```

   Here is what we've just configured:
    1. `services` section contains a list of all services we want Docker Compose to run
    2. `volumes` **top-level** section lets you configure named volumes to use with services
    3. `db` - a name of a database service
    4. `image: postgres:latest` tells Docker Compose which image to use for creating a container
    5. `volumes` **service level** section allows to specify volumes which will be used with the service
    6. `db:/var/lib/postgresql/data` tells Docker Compose to create a named volume with name `db` on the local
       machine and map it to the directory `/var/lib/postgresql/data` inside the container
    7. `environment` section contains a list of environment variables used by the image:
        1. `POSTGRES_DB` - a name of the default database that is created when the image is first started
        2. `POSTGRES_USER` - this variable will create the specified user with superuser power
        3. `POSTGRES_PASSWORD` - this variable sets the superuser password for PostgreSQL

       **Caution!** While these credentials will be used in the project, it's crucial to emphasize that utilizing
       superuser credentials in a production environment is strongly discouraged.
    8. `ports` section comprises a list of port mappings, where the first number represents a port on the host machine,
       and the second number signifies a port within the container. In this example, the default PostgreSQL port, 5432,
       is mapped to the local machine's port 5432. We need it to be able to connect to the database outside the Docker
       network (default network will be created if not defined directly).
2. In the terminal, run `docker compose up` command from the root of the project where `docker-compose.yml` file
   located. By default, this command finds a file with this name in the same directory. But it's possible to specify a
   path and/or name of the *.yml file with instructions with `-f` parameter. Let's say, our `*.yml` file is
   called `db.yml` and located in `src` directory. In this case we might use command `docker compose -f src/db.yml up`
   to run needed services.
3. If all ran successfully, you should see that there was an attempt to create a database and that it's ready to accept
   connections.

   ![PostgreSQL started and database created](images/running_the_project/postgres_started_and_database_created.png)

   ![Database is ready to accept connections](images/running_the_project/database_ready_to_accept_connections.png)

## Run database migrations to create and update the database schema

After the database is up and running, we can run Django migrations in order to create a database schema. In the
terminal, run `python src/manage.py migrate` command from the root of the project. If everything ran successfully, you
should see a list of all migrations which were applied.

![List of executed migrations](images/running_the_project/list_of_executed_migrations.png)

Next run of this command will show a message that nothing to apply.

![No migrations to run](images/running_the_project/no_migrations_to_run.png)

## Run the project

In order to be able to run and debug the project in PyCharm, it's needed to configure a command which would run Django
test server.

1. PyCharm has a command panel at the top. Click on the configuration selector and then "Edit Configurations...".

   ![Empty command select](images/running_the_project/empty_command_select.png)

2. In the open window click on "+" button and then choose "Django Server"

   ![Add Django server configuration](images/running_the_project/add_django_server_configuratoin.png)

3. After adding a new configuration, you will see a red cross in front of the configuration name and the error
   "Please enable Django support for this project". In order to fix this issues, click on "Fix" button.

   ![Enable Django support error](images/running_the_project/enable_django_support_error.png)

4. In the open window we need to do a couple of changes:
    1. Turn on "Enable Django Support" checkbox
    2. Specify a path to the Django project root
    3. Choose a path to the `settings.py` file
    4. Select a path to the `manage.py` file
    5. Click on "Save" button

   ![Enable Django support window](images/running_the_project/enable_django_support_window.png)

5. Now there is no red cross in front of the configuration name which means the issues was fixed. Specify a desired
   name and click on "Save" button.

   ![Specify configuration name](images/running_the_project/specify_configuration_name.png)

6. Now we can see this configuration name selected and can click on "Run" button to run Django server

   ![Selected runserver command](images/running_the_project/selected_runserver_command.png)

7. If a server ran successfully, you will see a log in the "Run" panel at the bottom of PyCharm window and URL
   of the development server

   ![Runserver command log](images/running_the_project/runserver_command_log.png)

## Create a superuser

If Django admin panel is used, we should create a superuser and verify that we can access it. Here is how to do this:

1. Run `python src/manage.py createsuperuser` command from the root of the project
2. Specify a username and password
3. If password doesn't satisfy requirements of the project, it will suggest to bypass the validation
4. If a superuser was successfully created, you will see a message "Superuser created successfully."

The fields which `createsuperuser` command asks to fill may vary depending on the project's configuration. For instance,
default `User` model used by Django has both `username` (required) and `email` (optional) fields. This project has
a custom `User` model which doesn't have `username` field and use `email` field instead. So `createsuperuser` command
asks to specify Email and Password instead of Username and Password. Here is how creating a superuser looks in this
project:

![Create superuser](images/running_the_project/create_superuser.png)

## Access Django admin panel

When a superuser is created and development server run, we can access the admin panel.

1. Navigate to http://localhost:8000/admin in your browser, and you will be redirected to the login page
2. Enter email and password of the created superuser

   ![Django admin panel login](images/running_the_project/django_admin_panel_login.png)

3. If everything was entered right, you will be redirected to the Django admin panel, and you should see a menu

   ![Django admin panel menu](images/running_the_project/admin_panel_menu.png)

4. Try to navigate between sections and add some data to verify that it works well

## Conclusion

In this tutorial, we've covered essential steps: cloning the repository, configuring a virtual environment, installing
necessary packages, setting up the database, initializing its structure through migrations, creating a superuser,
configuring the Django development server, and accessing the admin panel. However, it's important to note that all
project settings, including database credentials, mail account credentials, and more, are hardcoded within
the `settings.py` file. This approach is not recommended, and in
the [next](https://github.com/JeyKip/legacy-lobotomy/wiki/Multi-Environment-Configuration) tutorial, I'll explain why
it's considered a bad practice and provide solutions to address this issue.
