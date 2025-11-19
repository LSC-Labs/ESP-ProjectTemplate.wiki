## Test (and develop) the Web Pages

To test the Web frontend, with your pages included, the template offers you a 
simple mechanism to simulate the communication between your device and the frontend with two mechanism.

- A simple live server, that simulates the html communication.
- A service that simulates the websocket communication.

### Prepare
- If you are using Visual Code, you can install the extension "Live Server" to enable the web html communication - this is the recommendation. Otherwise use a small webserver as an external app.
- In the project subdirectory `tools/wsemulator` run the command `npm install` to install all necessary components for the nodeJS socket emulator. If you are using the Visual Code environment, you can run the `install` NPM script from the Explorer menu.

Next prepare the data files used for testing in the project subdirectory `test`. As the runtime has 2 main interfaces, "Status" and "Config", the exchange of data consists of these two streams in json format. Prepare this 2 files, "status.json" and "config.json" in this directory to fit your needs.

The template offers you samples for these files and you can adapt your module section inside.

### Run a test
The main entry point of the frontend is "src/web/index.html".
You have to ensure, that all components are on the right place.

- Run the project script "build-Pages" to ensure all of your changes are compiled into the "_pages.html" and "js/_pages.js" files.
- Ensure the testfiles are up to date and in place => test folder.
- Start the websocket service with the "run" script of "/tools/wsemulator"
- Start the "index.html" from the folder "src/web" with the "Live Server" by going live or with your prefered (and installed) webserver.

If your webserver, like "Live Server" supports the detection of changes, you will see changes immediatly in the web frontend, otherwise you have to refresh the browser page.

To signin with the wsemulator running, you have to use the password "EMU".

Everytime a change comes in place, the page will be loaded again and the credentials are dropped, so you have to repeat the signin again.
