# Startup Script for App

## Install VS Code:

<a href="https://youtu.be/ITxcbrfEcIY">
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Visual_Studio_Code_1.35_icon.svg/2048px-Visual_Studio_Code_1.35_icon.svg.png" width="100" height="100" href="https://youtu.be/ITxcbrfEcIY">
</a> <br>

`Click image for VS installation tutorial video`

## Install Nodejs: <br>
<a href="https://nodejs.org/en/download/">
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d9/Node.js_logo.svg/1200px-Node.js_logo.svg.png" width="150" height="100">
</a> <br>

`Click on the image for download link` <br>
1. Download Nodejs and run installer
2. Launch VS Code and verify Node install with `node -v`
3. Nodejs is now installed


## Install MongoDB:
1. Open the Extensions View. In Visual Studio Code, click the Extensions icon in the left navigation.
    * Alternatively, you can open the Extensions view by pressing:
`Control + Shift + X or`
`Command + Shift + X.`
2. Search "MongoDB for VS Code" in the extension marketplace.
3. Click Install on the "MongoDB for VS Code" extension. Once the installation is complete, the Install button changes to the Manage gear button.

## Install Express:
1. Install the Express Generator by running the following from a terminal:
`npm install -g express-generator`

   * The `-g` switch installs the Express Generator globally on your machine so you can run it from anywhere.

2. We can now scaffold a new Express application called myExpressApp by running:
`express myExpressApp --view pug`
   * This creates a new folder called myExpressApp with the contents of your application. The `--view pug` parameters tell the generator to use the pug template engine.

3. To install all of the application's dependencies (again shipped as npm modules), go to the new folder and execute npm install:
`cd myExpressApp` <br>
`npm install`

4. At this point, we should test that our application runs. The generated Express application has a `package.json` file which includes a start script to run `node ./bin/www`. This will start the Node.js application running.

5. From a terminal in the Express application folder, run:
`npm start`
