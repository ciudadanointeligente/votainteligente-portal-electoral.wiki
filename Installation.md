VotaInteligente depends on 3 parts candideit.org, popit and write-it. You might choose to use all of them or just part. In the following document it is described how to install.

# Assumptions

This guide was made using an ubuntu 13.10 just installed.

# Requirements

Before the installation process is started a number of requirements is needed

- [virtualenv](https://pypi.python.org/pypi/virtualenv)
- [virtualenvwrapper](http://virtualenvwrapper.readthedocs.org/en/latest/)
- [Git](http://git-scm.com/)
- The requirements that [sorl-thumbnail has](http://sorl-thumbnail.readthedocs.org/en/latest/requirements.html)

## Installation process

1. Clone votainteligente somewhere in your system.

`git clone https://github.com/ciudadanointeligente/votainteligente-portal-electoral.git`

Enter the installation directory
`cd votainteligente-portal-electoral`

2. Create a virtual environment

`mkvirtualenv votainteligente`

Here you can optionally give the command the full path to the installation directory by adding -a <full_path>.
3. If you didn't use the -a option you'll have to cd into the directory.

`cd votainteligente-portal-electoral`

4. Install the requirements that votainteligente needs in the current virtualenvironment

`pip install -r requirements.txt`

It might take some time to get all installed

5. Create the database and tables.

`python manage.py syncdb`

Update the tables with migrations

`python manage.py migrate`