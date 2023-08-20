## home/soil/src/soil/config/uwsgi.ini

`[uwsgi]`
`# variables`
`projectname = soil`
`base = /home/soil/src/soil`
`# configuration`
`master = true`
`processes = 8`
`pythonpath = %(base)`
`chdir = %(base)`
`env = DJANGO_SETTINGS_MODULE=%(projectname).settings.prod`
`module = %(projectname).wsgi:application`
`socket = /tmp/%(projectname).sock`
`chmod-socket = 666`

## /home/soil/src/soil/config/nginx.conf

`# Default nginx config at /etc/nginx/nginx.conf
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


}`

