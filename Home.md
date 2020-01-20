## Setup environment

1. Create a virtual environment and activate it (You can use any tool of your convenience, but make sure it does not create nested environments).

    1.1. Make sure you have `virtualenv` installed

    ``` console
    $ which virtualenv
    ```

    1.2. Create the virtualenv

    ``` console
    $ virtualenv local-invenio-rdm
    ```

    1.3. Activate it

    ``` console
    $ source local-invenio-rdm/bin/activate
    ```

2. Install invenio CLI

``` console
(local-invenio-rdm)$ pip install invenio-cli
```

## Create a local (development) instance

All commands will be run in verbose mode so you can see the output (logs) in the console, instead of having to e.g. `tail` the logs file (`logs/invenio-cli.log`)

1. Initialize the instance file system:

``` console
(local-invenio-rdm)$ invenio-cli init --flavour=RDM --verbose
```
2. Install the dependencies
 
    2.1. Get into the instance directory

    ``` console
    (local-invenio-rdm)$ cd <your project folder>
    ```

    2.2. Install!

    ``` console
    (local-invenio-rdm)$ invenio-cli build --pre --local --verbose
    ```

3. Build assets (to be sure they built)

``` console
(local-invenio-rdm)$ invenio-cli build --pre --skip-lock --local --verbose
```

4. Setup services (e.g. create DB, indexes, etc.)

``` console
(local-invenio-rdm)$ invenio-cli setup --local --verbose
```

5. (Optional) Add some demo data

``` console
(local-invenio-rdm)$ invenio-cli demo --local --verbose
```

6. Run the server

``` console
(local-invenio-rdm)$ invenio-cli server --local --verbose
```

7. Browse your instance! --> https://localhost:5000

## Add your extension

Get out of the project directory

``` console
(local-invenio-rdm)$ cd ..
```

### Create your own extension using the cookiecutter template

1. (Optional, It should be installed already) Install cookiecutter: Make sure you are in the instance virtualenv

``` console
(local-invenio-rdm)$ pip install cookiecutter
```

2. Use cookiecutter to cut the module

``` console
(local-invenio-rdm)$ cookiecutter https://github.com/inveniosoftware/cookiecutter-invenio-module
```

### OR Use the existing demo one:

https://github.com/ppanero/invenio-rdm-extension-demo

``` console
(local-invenio-rdm)$ git clone https://github.com/ppanero/invenio-rdm-extension-demo.git
```

### Install it

1. Get into the *instance directory* (NOT the just cloned extension directory)

``` console
(local-invenio-rdm)$ cd invenio-rdm-local-instance
```

2. Install it

``` console
(local-invenio-rdm)$ pipenv install --pre -e ../invenio-rdm-extension-demo
```

3. Check it has been installed

``` console
(local-invenio-rdm)$ cat Pipfile
```

4. Run the server again

``` console
(local-invenio-rdm)$ invenio-cli server --local --verbose
```

5. Browse to it --> https://localhost:5000/rdm-ext-demo

## Contribute

Invenio Guidelines: https://invenio.readthedocs.io/en/latest/community/contribution-guide.html