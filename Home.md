# Installation

Preferably to install this script on Linux. Whet it works as daemon.
Before install necessary packages

`pip install cherrypy psycopg2 qrcode pillow`

Install this script

`git clone https://github.com/kuleshovdv/datacollector-webservice`

## Linux

`chmod +x datacollector-webservice/*.py`

# Configuration

Create PostgreSQL data base.

`$ sudo -u postgres psql`

`# CREATE DATABASE datacollector_base;`

`# CREATE USER datacollector_user WITH password 'dDlRkX9gfG8tnBUfYJavN';`

`# GRANT ALL ON DATABASE datacollector_base TO datacollector_user;`

Edit config.ini file - setup data base connection parameters and web service URL.

# Run
## Linux

`.\dcwebservice.py`

## Windows

`python dcwebservice.py`

# Stop

## Linux

`kill $(cat webservice.ini)`

## Windows

Ctrl-C