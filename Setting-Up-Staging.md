staging.terraprobe.mahal.co.nz

Install uwsgi

pip install uwsgi==2.0.18

Edit the config/uwsgi.ini then run 

uwsgi --ini config/uwsgi.ini

Install ngnix

sudo apt-get install nginx

Edit the config/ngnix.conf

Edit /etc/nginx/nginx.conf and add 
http {
    include /home/projects/educa/config/nginx.conf;

manage.py migrate --noinput --settings=soil.settings.staging --pythonpath=/home/soil/src/soil

Collect static files after adding to settings STATIC_ROOT = os.path.join(BASE_DIR, 'static/')

python manage.py collectstatic

Update config/ngnix.conf

Add ssl certificate
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ssl/soil.key -out ssl/soil.crt

Ensure you common name is correct: staging.terraprobe.mahal.co.nz

Update config/ngnix.conf

adding to settings SECURE_SSL_REDIRECT = True
CSRF_COOKIE_SECURE = True

## Running

python manage.py collectstatic --settings=soil.settings.staging

uwsgi --ini config/uwsgi.ini

sudo service nginx start
