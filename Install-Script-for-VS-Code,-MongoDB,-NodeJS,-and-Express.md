***

***
https://code.visualstudio.com/download

[!(https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Visual_Studio_Code_1.35_icon.svg/2048px-Visual_Studio_Code_1.35_icon.svg.png)](https://youtu.be/ITxcbrfEcIY)


<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Visual_Studio_Code_1.35_icon.svg/2048px-Visual_Studio_Code_1.35_icon.svg.png" width="100" height="100" href="https://youtu.be/ITxcbrfEcIY">

***

Install MongoDB:<br>
1:<br>
Open the Extensions View.
In Visual Studio Code, click the Extensions icon in the left navigation.

Alternatively, you can open the Extensions view by pressing:

Control + Shift + X or
Command + Shift + X.
<br>
2:<br>
Search "MongoDB for VS Code" in the extension marketplace.
<br>
3:<br>
Click Install on the "MongoDB for VS Code" extension.
Once the installation is complete, the Install button changes to the Manage gear button.
<br>

***

Install Express 
1:<br>

Install the Express Generator by running the following from a terminal:

npm install -g express-generator
<br>
The -g switch installs the Express Generator globally on your machine so you can run it from anywhere.

We can now scaffold a new Express application called myExpressApp by running:

express myExpressApp --view pug

<br>

This creates a new folder called myExpressApp with the contents of your application. The --view pug parameters tell the generator to use the pug template engine.

To install all of the application's dependencies (again shipped as npm modules), go to the new folder and execute npm install:

cd myExpressApp
npm install

<br>

At this point, we should test that our application runs. The generated Express application has a package.json file which includes a start script to run node ./bin/www. This will start the Node.js application running.

From a terminal in the Express application folder, run:

npm start

<br>

***


