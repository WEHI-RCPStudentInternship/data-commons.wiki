## Requirement

Clone the project repo from github onto virtual machine instance

Install nginx ```sudo apt install nginx```

Install pm2 ```sudo npm install -g pm2```

Remove apache2 if its running on the VM instance ```sudo apt-get remove apache2*```, might need to nuke apache2 landing page also ```cd /var/www/html/``` then use ```ls``` to check if there's anything there, if there is ```rm [the file name]```

Make sure that the instance metadata has webserver enabled for port 80 HTTP and port 443 HTTPS

## Build React + Vite
Make sure that there is ```"scripts": "build": "vite-build"``` in package.json, if there isn't, add it.

Copy the build folder into ```/var/www/html```, using vite the build folder will named "dist"

Command for copying: ```sudo cp -r ~/your-project/client/dist/ /var/www/html/```

## NGINX Config **very important

Ensure that your ```/etc/nginx/sites-enabled/default``` file looks like this

```
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        root /var/www/html/dist;

        index index.html index.htm index.nginx-debian.html;

server_name _;
        
        # very important otherwise cant access backend at all
        add_header 'Access-Control-Allow-Origin' '*';
        add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri /index.html;
        }

        location /api {
                proxy_pass http://127.0.0.1:3001;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }
```

## Deploy and test run

Start server ```cd project/server/``` -> ```pm2 start index.js```

Start nginx ```sudo nginx -t``` -> ```sudo service nginx restart```
