Update DNS Route to correct IP address


As ubuntu

```
sudo snap install --classic certbot
sudo vim /etc/nginx/nginx.conf
remove include /home/soil/src/soil/config/nginx.conf; from file
sudo certbot --nginx
Requesting a certificate for staging.terraprobe.mahal.co.nz

Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/staging.terraprobe.mahal.co.nz/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/staging.terraprobe.mahal.co.nz/privkey.pem
This certificate expires on 2023-11-18.
These files will be updated when the certificate renews.
Certbot has set up a scheduled task to automatically renew this certificate in the background.

Deploying certificate
Could not install certificate
NEXT STEPS:
- The certificate was saved, but could not be installed (installer: nginx). After fixing the error shown below, try installing it again by running:
  certbot install --cert-name staging.terraprobe.mahal.co.nz

Could not automatically find a matching server block for staging.terraprobe.mahal.co.nz. Set the `server_name` directive to use the Nginx installer.
```

```
sudo -su soil
cd /home/soil
source ~/.profile
soil@staging:~/src/soil$ vim config/nginx.conf
Add
ssl_certificate /etc/letsencrypt/live/staging.terraprobe.mahal.co.nz/cert.pem; ssl_certificate_key  
ssl_certificate_key /etc/letsencrypt/live/staging.terraprobe.mahal.co.nz/privkey.pem; server_name  
```

As ubuntu
```
sudo vim /etc/nginx/nginx.conf
add include /home/soil/src/soil/config/nginx.conf;
certbot install --cert-name staging.terraprobe.mahal.co.nz
```

## home/soil/src/soil/config/uwsgi.ini

```
[uwsgi]
# variables
projectname = soil
base = /home/soil/src/soil
# configuration
master = true
processes = 8
pythonpath = %(base)
chdir = %(base)
env = DJANGO_SETTINGS_MODULE=%(projectname).settings.prod
module = %(projectname).wsgi:application
socket = /tmp/%(projectname).sock
chmod-socket = 666
```

## /home/soil/src/soil/config/nginx.conf

```
# Default nginx config at /etc/nginx/nginx.conf
# the upstream component nginx needs to connect to
upstream soil {
    server      unix:///tmp/soil.sock;
}
server {
    listen               443 ssl;
    server_name  terraprobe.mahal.co.nz;
    access_log   off;
    error_log    /home/soil/logs/nginx_error.log;
    location / {
        include      /etc/nginx/uwsgi_params;
        uwsgi_pass   soil;
    }

    location /static/ {
        alias /home/soil/src/soil/static/;
    }
    location /media/ {
        alias /home/soil/src/soil/media/;
    }

    ssl_certificate /etc/letsencrypt/live/terraprobe.mahal.co.nz/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/terraprobe.mahal.co.nz/privkey.pem; # managed by Certbot

    proxy_read_timeout 300;
    proxy_connect_timeout 300;
    proxy_send_timeout 300;
}

server {
    if ($host = terraprobe.mahal.co.nz) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen       80;
    server_name  terraprobe.mahal.co.nz;
    return 404; # managed by Certbot


}
```

