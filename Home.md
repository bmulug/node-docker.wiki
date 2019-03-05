Welcome to the node-docker wiki!

To install brew - https://brew.sh/

## * For Mac - install brew in to /usr/local
```* https://docs.brew.sh/Installation```
```* installing a software : brew install node```
```* few other commands - brew list ```
```* brew cask list```
```* brew bundle```

## Objective: Building a sample Node.js app
1. brew install node - this installs node in /usr/local/Cellar
1. Node.js is a platform for building fast and scalable server applications using JavaScript. Node.js is the runtime and npm is the Package Manager for Node.js modules.
1. Install Visual Studio Code - support for the JavaScript and TypeScript languages out-of-the-box as well as Node.js debugging
1. The Node Package Manager is included in the Node.js distribution. You'll need to open a new terminal (command prompt) for the node and npm command line tools to be on your PATH.

## Project 1 :Creating a sample node app
1. cd /usr/local/Cellar/node/test-node
1. create app.js with 
1. var msg = 'Hello World';
1. console.log(msg);
1. run the following "node app.js"

## Project 2 :Creating a new Express App 
1. Express is a very popular application framework for building and running Node.js applications
1. The Express Generator is shipped as an npm(Node Package Manager) & installed using the npm command line
1. npm --help to verify npm is installed correctly
1. npm install -g express-generator will create express in /usr/local/bin/express
1. cd /usr/local/Cellar/node/test-node
1. express test-node-app - this step creates an app "test-node-app"
1. cd test-node-app
1. npm install - The generated Express application has a package.json file which includes a start script to run node ./bin/www. 
1. npm start - This will start the Node.js application running
1. verify the application running : http://localhost:3000
1. Also if you have any "console.log" within app.js , will see with command run "node app.js"

## Project 3 : Dockerize
### Create a Dockerfile with the following entries
1. FROM node:8
1. WORKDIR /usr/local/Cellar/node/test-node - Creates app directory
1. Install app dependencies, A wildcard is used to ensure both package.json AND package-lock.json are copied where available (npm@5+)
1. COPY package*.json ./
1. RUN npm install
1. If you are building your code for production, RUN npm ci --only=production then # Bundle app source
1. COPY . .
1. EXPOSE 3000
1. CMD [ "npm", "start" ]

### Create a .dockerignore
1. node_modules
1. npm-debug.log           

### Build Docker image  - Ensure Docker is running 
1. cd /usr/local/Cellar/node/test-node/test-node-app
1. docker build -f Dockerfile -t repo:test-node-app .
1. docker images - run this command to ensure the docker image is created under repo and with tag

### Run the docker
1. docker run -p 49160:3000 -d repo:test-node-app
1. Docker ps - to check process status

### Test : 
1. curl -i localhost:49160