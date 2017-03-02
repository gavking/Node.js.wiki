##Node is single-threaded but non-blocking
Node is single threaded but works asynchronously. So the one process deals can deal with many requests. It is referred to as non-blocking because the process moves on to the next request and doesn’t wait for the downstream stuff to finish. When the downstream stuff completes the thread returns it to the original requester. By comparison, Apache is single threaded and must launch a new thread for each connection (high resourceoverhead) and the threads can be blocked waiting for a downstream stuff to complete. This is explained well in this [video](https://www.youtube.com/watch?v=kWTTcTmPSi0).

##Working with Modules
Modules are a way to include libraries or other .js scripts in the application. Third Party Modules can be installed using the Node Package Manager (NPM). To include modules in your app the module has to be “required” in the main .js file and the desired component “exported” from the source/module .js file:  

'var m1 = require(‘./folder1/module1’)' //this means include the script “module1.js” from the directory “folder1”. Note that you don’t need to append .js to the script name.

'var a = 1;'
'module.exports.a = a;' //this makes the variable “a” available outside the module file

## Installing modules  

`npm install module_name --save`  

Use Node Package Manager (NPM) to install modules. Use the --save option to append the dependency to the package.json file. In local mode modules are installed into the folder “node-modules” in the project folder.  Modules can be saved globally. This [video](https://www.sitepoint.com/beginners-guide-node-package-manager/) a good guide to modules and NPM.
 
##Initialising a project

`npm init` or `npm init -f`

Will ask a serious of questions about the project. It creates the package.json file. This file lists stuff about the application including dependencies. Using the "-f" flag will accept all defaults.

##Creating an HTTP Web Server for testing

var http = require(‘http’);
var server = http.createServer(function(request, response){
  console.log(‘got a response!’);
  response.write(‘hi’);
  response.end();
});
server.listen(3000);  

Open browser and go to http://localhost:3000 to see server output

##Running the server

`node file.js` //will need to manually restart server when changes are made

or install "nodemon", `npm install nodemon` and run “nodemon” inside the project folder which will automatically restart the server when file changes are detected


