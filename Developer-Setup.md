Before you get started, please make sure you have a functional git, python with pip and virtualenv, as well as Java, and can use them from the command line. We will require a bash command line, so Linux and Mac work best. Feel free to use a virtual machine to make this easier.

To install git, pip, and virtualenv on apt-based systems (Debian, Ubuntu, Mint, etc.), do the following:

```bash
> sudo apt-get install git python-pip python-virtualenv python-setuptools libssl-dev python-dev
```

Once these have been installed, fork this repository and clone it to your computer. Then, to install the RDF database and setup the needed packages, simply run:

```bash
> setup.sh
```

To start the RDF database (Blazegraph) in the background (that's what the ampersand is for) run:

```bash
> java -jar blazegraph.jar & 
```

To run Graphene itself, activate your virtualenv:

```bash
> source venv/bin/activate
```

And finally, run the graphene server:

```bash
> python manage.py runserver
```

You will need to register for an account to interact with Graphene.