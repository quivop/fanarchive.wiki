# fanarchive Installation

## Instructions

These are barebones for now, but should be sufficient to get you started.

### Table of contents

- [Install the archive on Windows](#windows)
	1. [Installing Python](#win-python) 
	2. [Installing Django](#win-django)
	3. [Installing `django_jinja`](#win-django-j)
	4. [Cloning `fanarchive` from github](#win-git)
	5. [Spinning up](#win-spin) your local version of the archive
- [Installing the archive on Mac](#mac)
- [Installing the archive on Linux](#linux)

### Windows {#windows}

#### Step 1: Install Python {#win-python}
First, install Python 3.6. If you have a package manager (e.g. Chocolatey) or some certain types of IDEs (e.g. one of the many versions of Visual Studio) installed, or have already previously installed this version of Python, you may be able to skip this step.

- To check if Python is installed properly, and has been added to your `PATH`:
	- open Command Prompt (search for 'cmd' or 'command prompt' in the Start menu)
	- type in `python` and hit enter
	- python should tell you its version and offer you an interpreter prompt.
- If Python has not been added to your `PATH`:
	- find Python on your system. You may have this on hand already if you've just installed it, or may need to dig through `C:\`. Either way, once you find `python.exe`, note down the path of the folder that program it is in. Examples: `C:\Program Files (x86)\Microsoft Visual Studio\Shared\Python36_64\`, `C:\python`, `C:\Program Files (x86)\Python36_64\`, etc. 
	- add Python to your `PATH` by:
		- searching the Start menu for `environment variables`
		- choose "Edit environment variables for your account" under Settings. A window titled "Environment Variables" will pop up.
		- under "User variables for `username`" look for the variable named PATH
			- if that variable doesn't exist, click on "New" to make a new variable. For the variable name, enter `PATH`; for the variable value, enter your Python path and click "OK".
			- if that variable *does* exist, click on "Edit", then click on the "New" button on the screen that comes up, and paste in your Python path.
		- once you're done editing your path, click "OK" on the Environment Variables window.
	- try running `python` from the Command Prompt again. You may need to start a new Command Prompt to make sure the settings are loaded.

#### Optional: Virtual Environment

If you want to use virtual environments to do your work, this is the time to set them up. Follow [this tutorial](http://timmyreilly.azurewebsites.net/python-pip-virtualenv-installation-on-windows/ "Python virtualenv installation on Windows") (omitting the Flask-related stuff) and you should be all set. NB: If you get a permissions error during the process e.g. trying to update pip, you need to run the command prompt as administrator (right-click on icon in start menu > Run as administrator).

#### Step 2: Install Django {#win-django}
- To install Django 2.0.3:
	- Go to Command Prompt
	- (optional) type in `workon project_name` and hit enter to start your virtual environment, if needed
	- type `pip install django` and hit enter
	- typing in `pip list` should show that pytz and Django have been installed.
- To check that Django is correctly installed:
	- type `python -m django --version` and hit enter
	- You should see the version number of Django that you installed.

#### Step 3: Install django_jinja {#win-django-j}
- To install django_jinja, the django app we use to make Jinja2 templating work:
	- Go to Command Prompt
	- (optional) type in `workon project_name` and hit enter to start your virtual environment, if needed
	- type `pip install django_jinja` and hit enter
	- typing in `pip list` should show that django_jinja, Jinja2 and MarkupSafe have been installed.

#### Step 4: cloning the fanarchive repo {#win-git}

This step assumes you already have git installed, and have a github account set up with SSH or HTTPS authentication, *and* have all of that working with your favorite git client. 

##### With the Command Prompt

- Go to Command Prompt
- Type `cd C:\CodingDirectoryPath` to change to the directory you usually put coding projects in. Which can be whatever you like, e.g `C:\Users\username\coding`, `C:\projects` or `C:\Users\username\Documents`. 
- Clone the repository:
	- for SSH, type `git clone git@github.com:quivop/fanarchive.git fanarchive` and hit enter.
	- for HTTPS, type `git clone https://github.com/quivop/fanarchive.git fanarchive` and hit enter.
	- Note that you can change `fanarchive` to whatever folder name you want.

##### With other GUI clients

TBD

#### Step 5: Spin up the archive {#win-spin}

If you've got everything installed properly, you should be able to spin up the site using Django's test server, like so:

- Go to Command Prompt
- Change to the directory you cloned the fanarchive repository into. E.g. if you cloned the repo to the default `Documents` folder for your username, with the default `fanarchive` folder name, you would do something like: `cd C:\Users\username\Documents\fanarchive`.
- Type: `cd archive` and hit enter.
- Type: `python manage.py runserver` and hit enter. 
- The Django test server should end by saying something like:
```	
Django version 2.0.3, using settings 'archive.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C. 
```
- You can now navigate to [http://127.0.0.1:8000/](http://127.0.0.1:8000/). You should see whatever default page `fanarchive` is currently set up to use.

Before you do any testing or make changes to the archive software, you will likely want to make sure your local db is set up properly. To do that, simply:

- Open up Command Prompt again
- Change to your local clone of the repo
- `cd archive` and hit enter.
- `python manage.py migrate` and hit enter. This will run all stored db migrations in `$project_root\archive\fanarchive\migrations\`, as well as elsewhere in the project.
- `python manage.py loaddata <fixture_name>`, where `<fixture_name>` will be the current path to the current load of test data, which is currently stored in `$project_root\archive\fanarchive\fixtures\`.

### Mac {#mac}

TBD

### Linux {#linux}

TBD