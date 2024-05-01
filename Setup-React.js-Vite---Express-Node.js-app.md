**Framework decision made:** Firstly the app was set up using create-react-app (CRA) with an express backend server. This initial setup has several issues, mainly associated with CRA on the client side. The client side then moved to use Vite after futile attempts to fix issues relating to multiple copies of React being in one project and local path issues. 

 

## Server-side setup 

 

To run the server: ```cd server -> npm run dev```

 

The backend server was set up by initialising a project directory with a client folder and a server folder.  

Next run ```npm init`` in the server folder to set up a node.js backend.  

Answer the displayed prompts or press Enter to accept default values. 

Install express framework dependencies by running ```npm install express```

 

Organise files and folders in server side: 

 
**server:** 
```
|_ server/index.js 

|_ routes.js                      

|_ controller (folder) 

|_ data 

|_ package.json 

|_ package-lock.json 

|_ .gitignore
```

 

Add dev dependencies to package.json to allow for ```npm run dev```, also ensure that nodemon is installed or run ```npm i nodemon --global```

```
"scripts": {
        "test": "echo \"Error: no test specified\" && exit 1",
        "start": "node server",
        "dev": "nodemon server"
    }
```
```
"devDependencies": {
        "nodemon": "^3.1.0"
    }
```

Next in server/index.js, setup express server, define routes and; specify port and listen. This project server is running on port 3000. In server/index.js, write: 

```
import express from 'express';
import cors from 'cors';
import dotenv from 'dotenv';
import api from "./routes.js"
import datasets from "./data/datasets.js" <--- this is a static "database" for demo purpose, when connect to a proper db, remove this"

const app = express();
app.use(cors({
    origin: "http://localhost:5173",
    methods: "GET,HEAD,PUT,P"
}))

app.use("/api", api);


app.get("/", (req, res) => {
    res.send("Successful response")
});

app.listen(3000, () => {console.log("Server started on port 3000")})
```
 

### API endpoints setup 

In controller folder, write get request methods that pass data as json using api. Currently, there are two get methods:  

* GET all datasets via ```/datasets/```

* GET specific dataset by id via ```/datasets/:id```

* POST specific dataset via ```/datasets/```


Import the controller file in routes.js to use the api. 

The project currently uses a static js file to store data objects and this should be imported in the controller files. If connected to an external database, connection to the db should be handled in server/index.js 

 

## Client-side setup  

 

To run the client render on browser: ```cd client``` -> ```npm run dev```


In client folder, run ```npm create vite@latest “project-name”```

 
Select React framework and Javascript language.  

 
In the same folder, run ```npm i``` to install all dependencies. 


Boiler code from main.jsx and app.jsx were removed. 

### Page routing setup 

 

To use page routing in React, run ```npm i -D react-router-dom``` in the root directory of the project. 


In App.jsx, create router using ```createBrowserRouter``` from ```react-router-dom``` and add paths with their respective page elements. Return router in app function. Every page component will need to be added here to be rendered. 

 

Organise files and folders in client side: 

 

**client: **
```
|_ public 

|_ logo.svg 

|_ src  

|_ assets 

|_ components 

|_ pages 

|_ layouts 

|_ main.jsx (default rendering – where header component belongs to) 

|_ App.jsx 

|_ index.css (root styling for the entire front end) 

|_ main.jsx                  

|_ vite.config.js 

|_ package.json 

|_ package-lock.json 

|_ .gitignore 

|_ README.md 

|_ .eslintrc.cjs 
```