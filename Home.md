# How it work

Install [mobile application](https://goo.gl/muH3zp).
Run it and scan QR-code below:

![scan it](https://barcode.tec-it.com/barcode.ashx?translate-esc=off&data=http%3A%2F%2Fdatacollector.lineris.ru%3A8080%2F6ba9f4c0-8197-4a5c-a5b0-7e156e563118%2Fjson&code=MobileQRCode&unit=Fit&dpi=96&imagetype=Gif&rotation=0&color=%23000000&bgcolor=%23ffffff&qunit=Mm&quiet=0&eclevel=L)

Try to collect this barcodes:

![scan it](https://barcode.tec-it.com/barcode.ashx?translate-esc=off&data=640522710850&code=UPCA&unit=Fit&dpi=96&imagetype=Gif&rotation=0&color=%23000000&bgcolor=%23ffffff&qunit=Mm&quiet=0)
![scan it](https://barcode.tec-it.com/barcode.ashx?translate-esc=off&data=725211167020&code=UPCA&unit=Fit&dpi=96&imagetype=Gif&rotation=0&color=%23000000&bgcolor=%23ffffff&qunit=Mm&quiet=0)
![scan it](https://barcode.tec-it.com/barcode.ashx?translate-esc=off&data=4960371004716&code=EAN13&unit=Fit&dpi=96&imagetype=Gif&rotation=0&color=%23000000&bgcolor=%23ffffff&qunit=Mm&quiet=0)
![scan it](https://barcode.tec-it.com/barcode.ashx?translate-esc=off&data=2000000000015&code=EAN13&unit=Fit&dpi=96&imagetype=Gif&rotation=0&color=%23000000&bgcolor=%23ffffff&qunit=Mm&quiet=0)

Try this barcode for collecting products with serial id (for example mobile phones):

![scan it](https://barcode.tec-it.com/barcode.ashx?translate-esc=off&data=6456813472345&code=EAN13&unit=Fit&dpi=96&imagetype=Gif&rotation=0&color=%23000000&bgcolor=%23ffffff&qunit=Mm&quiet=0)

GS1-Datamatrix: GTIN and Serial

![scan it](https://barcode.tec-it.com/barcode.ashx?data=0102000000000015218147621746883475&code=DataMatrix&multiplebarcodes=false&translate-esc=false&unit=Fit&dpi=96&imagetype=Gif&rotation=0&color=%23000000&bgcolor=%23ffffff&codepage=&qunit=Mm&quiet=0&dmsize=Default)

How to unload the collected data into your business-application read more.

# Installation

PostgreSQL 9.6 or higher and Python 2.7 is required.

Preferably to install this script on Linux. Whet it will working as daemon.

Install necessary Python modules:

    pip install cherrypy psycopg2 qrcode pillow configparser requests

Install this script

    git clone https://github.com/kuleshovdv/datacollector-webservice

Remove .ini file from git index

    git rm --cached config.ini

### For Linux only

    chmod +x datacollector-webservice/*.py
    sudo apt install libpq-dev

# Configuration

Create PostgreSQL data base. Run **psql** console and type this commands:

    CREATE DATABASE datacollector_base;
    CREATE USER datacollector_user WITH password 'dDlRkX9gfG8tnBUfYJavN';
    GRANT ALL ON DATABASE datacollector_base TO datacollector_user;

Edit `config.ini` file - setup data base connection parameters and web service URL.

# Run
### Linux

`./dcwebservice.py`

Also you can create [systemd](https://freedesktop.org/wiki/Software/systemd/) unit for launch daemon on system start.

### Windows

`python dcwebservice.py`

# Stop

### Linux

`kill $(cat webservice.pid)`

### Windows

Ctrl-C

Unfortunately, this Python script can't be run as Windows service.

# Deploy

If you need to working only in your LAN we recommend run our script as daemon in Linux machine. Just type in config.ini file 
`run_as_daemon = True`
and create service in [systemd](https://systemd.io/) for autorun. Example:

    [Unit]
    Description=dcweb
    After=postgresql.service
    [Service]
    ExecStart=/usr/bin/python /opt/datacollector-webservice/dcwebservice.py
    Type=forking
    WorkingDirectory=/opt/datacollector-webservice
    PIDFile=/opt/datacollector-webservice/webservice.pid
    User=kuld
    Group=kuld
    [Install]
    WantedBy=multi-user.target

Don't run this script with root privilege. If you want get access via http 80 port just remap iptables like this:

    iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080

For deploy in Internet we recommend [reverse-proxing via Nginx](https://docs.cherrypy.dev/en/latest/deploy.html#id4). Also you can configure SSL and HTTPS protocol in Nginx server.

# Keys and tokens

Security and access delimitation in this web service is based on keys and tokens.
Keys and tokens are unique identifiers in the UUID format.
Key provides access to your business-application from the web service for sending and receiving data.
Token is issued by a web service for each transaction and the transmission or reception of data.

The first key for your business-application must be specified in parameter `masterkey` of .ini file. In the future, if necessary, add new keys into `keys` table.

`INSERT INTO keys (key, tokens_limit) VALUES ({your_UUID}, 0);`

The `tokens_limit` parameter sets a limit on the number of tokens given out by the web service to this key. Unlimited in case of zero.

# REST API

### Upload master-data from your business-application

Method: `POST`

Path: `/download`

Headers: `Content-type = application/json, access-key = {Your_key_UUID}`

Body: JSON Array

    [{"barcode" : "Barcode value",
      "name" : "Name value",
      "advanced_name" : "Not required. For example color, size, etc.",
      "unit" : "Not required. For example pcs.",
      "serial" : true, // Not required. Set in true if you need to collect serial numbers
      "serials_valid" : ["serial numbers", "that mark", "green color"]
      }
     ]

Return: PNG image with QR-code for mobile application. Show it in your business-application.

### Get collected data from mobile application

First you need to get uploads token from the web service.

Method: `GET`

Path: `/new/upload`

Headers: `access-key = {Your_key_UUID}`

Optional parameter: `webhook = http://url.for/your_service/get/method`

Return: PNG image with QR-code for mobile application. Show it in your business-application.

Response headers: `Token = {UUID_Token}`

When mobile application will post collected data this service call webhook URL by GET method with `token` parameter.

Collected data can be picked up after the mobile application user scans this QR-code.

Method: `GET`

Path: `/{UUID_Token}/upload`

Headers: `access-key = {Your_key_UUID}`

Return: JSON Array

    [{"barcode" : "Barcode value",
      "quantity" : 2,
      "serials" : [ // Only when serial numbers is collected
                   {"serial" : "Serial number",
                    "quantity" : 1},
                   {"serial" : "Serial number",
                    "quantity" : 1}
                   ]
      }
     ]
