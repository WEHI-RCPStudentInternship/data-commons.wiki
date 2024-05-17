**Problem with npm/node:**
1. Try to run ```npm i``` for any missing dependencies
2. Try deleting node modules and run ```npm i```
3. Check package.json for any missing scripts
4. Check npm, node version is compatible

**Problem with React:**
1. Check that components have been imported.
2. Check that required packaged, library, module have been imported.
3. Check npm, react version
4. If run into too many re rendering, check useState, could rewrite using variable if possible to avoid infinite loop
5. If map is not a function, check the mapping object, as ```.map()``` is only for array, try ```[object].map()```

**Known issues:**
1. Copy code function required bypass from chrome to work - needs to change to https if needed this function to work properly

**Problem with VM:**
1. Ensure correct metadata is set up
2. If problem with ssh key, check .ssh folder on local to see if there exist multiple copies of ssh, run ssh using
```$ ssh -i /path/to/my/non-standard-key-name ubuntu@ip```
3. If permission issue or key is too open, try ```chmod 600 ~/.ssh/id_rsa.pub``` or ```chmod 700 ~/.ssh``` - search online for full command

**Problem with Ubuntu:**
1. Try ```sudo apt update``` and/or ```sudo apt upgrade```
2. Check version of module and run ```sudo apt-get install "module"```
3. If desired version is not available on default, check online on how to get newer version on ubuntu and then run ```sudo apt-get install```

**Problem with NGINX, HTTP, pm2:**

To check nignx error log or access log, ```cd /var/log/nginx``` then ```sudo nano error.log``` or ```sudo nano access.log```

To check pm2 status: ```pm2 status```, to stop: ```pm2 stop [index]```

To check if the server is working independently, open another terminal run ```curl http://yo.ur.ip.add -v``` or ```curl http://yo.ur.ip.add/api/yourapi -v``` and check for desired output or status 200.

1. Error 403 forbidden: ```var/www/html/``` is empty should be checked for
2. Error 404 not found: location and $uri issue, or build/dist folder not in ```var/www/html``` or default 404 page didn't set up to point to react index.html. Also check ```nginx/sites-enabled/default``` for ```location / { try_files $uri /index.html``` and not ```$uri $uri 404``` - because $uri $uri result in a loop and 404 needs to be redirect to /index.html for browser side routing.
3. Error 502: ensure that pm2/ node is running, ```cd server``` -> ```pm2 start index.js```
4. Error 400: check for missing header in fetch, check if json object is paaed correctly in body of fetch or check for data validity requirement from back end
5. If port in use error, or EADDRESS, check process that is using the port by ```lsof -i :portnumber```, probably easier to use another port but can also kill process.
6. In ```/etc/nginx/sites-enabled/default```, change proxy_pass from localhost:portnumber to 127.0.0.1/portnumber in case of 111 connection to upstream refused
7. If encounter cross-origin issue, check for ```Access-Control-Allow-Origin``` in sites-enabled
8. If encounter ```net::ERR_CONNECTION_TIMED_OUT```, check fetch URL for port number and remove them

