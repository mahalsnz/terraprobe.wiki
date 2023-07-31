### staging.terraprobe.mahal.co.nz

Ansible command from deployment directory.

`cd deployment/staging/ansible`

`ansible-playbook -i hosts aws.yml -e 'ansible_python_interpreter=/usr/bin/python3' --ask-vault-pass aws_keys.yml -vv`



Edit the config/uwsgi.ini then run 

uwsgi --ini config/uwsgi.ini

## Install ngnix

sudo apt-get install nginx

## Install certbot

See below

This will take you through generating an ssl certificate and installing them to /etc/letsencrypt/live/

## Edit the config/ngnix.conf

Edit /etc/nginx/nginx.conf and add where the soil projects nginx configuration is. If this is there before you generate the ssl certs you are in trouble.

`http {
    /home/soil/src/soil/config/nginx.conf;
    include /home/projects/educa/config/nginx.conf;`

manage.py migrate --noinput --settings=soil.settings.staging --pythonpath=/home/soil/src/soil

Collect static files after adding to settings STATIC_ROOT = os.path.join(BASE_DIR, 'static/')

python manage.py collectstatic --settings=soil.settings.staging

Update config/ngnix.conf

Add ssl certificate
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ssl/soil.key -out ssl/soil.crt

Ensure you common name is correct: staging.terraprobe.mahal.co.nz

Update config/ngnix.conf

adding to settings SECURE_SSL_REDIRECT = True
CSRF_COOKIE_SECURE = True

## Certificates with Certbot

`sudo snap install --classic certbot`

`sudo certbot --nginx`

Then updated /home/soil/src/soil/config/nginx.conf

`server {`

`listen       80;`

`listen               443 ssl;`
    `ssl_certificate      /etc/letsencrypt/live/staging.terraprobe.mahal.co.nz/cert.pem;`
    `ssl_certificate_key  /etc/letsencrypt/live/staging.terraprobe.mahal.co.nz/privkey.pem;`
    `server_name  staging.terraprobe.mahal.co.nz;`
.....

Also see https://certbot.eff.org/instructions?ws=nginx&os=ubuntufocal

## Running

python manage.py collectstatic --settings=soil.settings.staging

uwsgi --ini config/uwsgi.ini > /dev/null 2>&1 &

Need to get commands for starting and stopping

ps -aux | grep uwsgi

sudo pkill -f uwsgi -9

sudo service nginx start

### Running SQL files

psql --host=prod-terraprobe.cqa7v3kttxp3.ap-southeast-2.rds.amazonaws.com --port=5432 --username=soiladmin --password --dbname=soil -f update_strategy_view.sql

### Getting CSV
postgres=# \c soil
soil=# \copy (Select * From skeleton_season) To '/tmp/test.csv' With CSV
