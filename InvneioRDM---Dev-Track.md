## Setup environment

1. Create a virtual environment and activate it (You can use any tool of your convenience, but make sure it does not create nested environments).

1.1. Make sure you have `virtualenv` installed

``` console
which virtualenv
```

1.2. Create the virtualenv

``` console
virtualenv local-invenio-rdm
```

1.3. Activate it

``` console
source local-invenio-rdm/bin/activate
```

2. Install invenio CLI

``` console
pip install invenio-cli
```

## Create a local (development) instance

All commands will be run in verbose mode so you can see the output (logs) in the console, instead of having to e.g. `tail` the logs file (`logs/invenio-cli.log`)

1. Initialize the instance file system:

``` console
invenio-cli init --flavour=RDM --verbose
```
2. Install the dependencies

``` console
invenio-cli build --pre --local --verbose
```

3. Build assets 

``` console
invenio-cli assets --local --verbose
```

4. Setup services (e.g. create DB, indexes, etc.)

``` console
invenio-cli setup --local --verbose
```

5. (Optional) Add some demo data

``` console
invenio-cli demo --local --verbose
```

6. Run the server

``` console
invenio-cli server --local --verbose
```
7. Browse your instance! --> https://localhost:5000