1. Copy code function required bypass from chrome to work - needs to change to https if needed this function to work properly
2. Currently there is no authorisation/ SSO implemented for login and no user database
3. The datasets created via registration are only stored in array in memory and not actually write into a file/ database, which will be lost upon restarting the server
4. Datasets created via registration can not be rendered in view dataset page due to them not being actually written in the database/ json file