## Local build

See Software and Versions for software to install locally. Only have an Ansible AWS build script so far for AWS Linux 2 so you can create one for your local machine whatever it is if you want using that script as a guide.

### Software to Install

* python3
* git
* postgres10
* python-psycopg2
* pip

### Python Packages to install

* Django
* psycopg2
* django-address
* djangorestframework
* rest-pandas
* requests
* django-crispy-forms
* django-extensions

### Database

Create soil database in postgres

`create database soil;`

Create soiladmin user in postgres and give it ALL privileges including CREATEDB

`create user soiladmin with password 'soiladmin';`

`grant all privileges on database soil to soiladmin;`

`alter user soiladmin createdb;`

Edit /var/lib/pgsql/data/pg_hba.conf file 
Make sure authentication method is set to 'md5'

### Clone soilmoisture project from github

1. mkdir dev
1. cd dev
1. git clone https://github.com/mahalsnz/soilmoisture/soil
1. cd soilmoisture/soil
1. python manage.py migrate
1. Either (for clean db) python manage.py createsuperuser or python manage.py loaddata skeleton/dumps/latest.json (for canned test data)
1. python manage.py runserver

## Building in AWS

1. Login to malah AWS accout as the username given to you
1. Create a key pair using AWS your own that you have already generated.
1. Set it up properly with right permissions

Clone project from github

1. mkdir dev, cd dev
1. git clone https://github.com/mahalsnz/soilmoisture
1. cd ansible
1. Edit provisioning script and change the keypair variable to your keypairs name
vars
    instance_type: t2.micro
    security_group: launch-wizard-1
    image: ami-0fb7513bcdc525c3b
    _keypair: fruition_
    region: ap-southeast-2
    count: 1
1. ansible-playbook -i hosts -vv aws_provisioning.yml --ask-vault-pass aws_keys.yml
1. Enter password