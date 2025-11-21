## Test the web frontend

To test the web frontend, with your pages included, the template offers you a 
simple mechanism to simulate the communication between your device and the frontend.

- A simple live server, that simulates the html communication.
- A service that simulates the websocket communication.

### Prepare
- If you are using Visual Code, you can install the extension "_Live Server_" to enable the web html communication - this is the recommendation. Otherwise use a small web server as an external app.
- In the project subdirectory `tools/wsemulator` run the command `npm install` to install all necessary components for the nodeJS socket emulator. If you are using the Visual Code environment, you can run the `install` NPM script from the Explorer menu.

Next prepare the data files used for testing. As the runtime has 2 main interfaces, "Status" and "Config", the exchange of data consists of these two streams in json format. Prepare this 2 files, "src/web/apiV1/status" and "test/config.json" in this directories to fit your needs.
As the interface for the status updates has changed from socket to REST interface, it is necessary to have the status json data in the subdirectory "_apiV1_", relativ to the index.html.

The template offers you samples for these files and you can adapt your module section inside.

### Run
The main entry point of the frontend is "src/web/index.html".
You have to ensure, that all components are on the right place.

- Run the project script "build-Pages" to ensure all of your changes are compiled into the "_pages.html" and "js/_pages.js" files.
- Ensure the testfiles are up to date and in place => test folder.
- Start the websocket service with the "run" script of "/tools/wsemulator"
- Start the "index.html" from the folder "src/web" with the "_Live Server_" by going live or with your preferred (and installed) web server.

If your web server, like "_Live Server_" supports the detection of changes, you will see changes immediately in the web frontend, otherwise you have to refresh the browser page.

To sign in with the _wsemulator_ running, you have to use the password "EMU".

When a change comes in place, the page will be loaded again and the credentials are dropped, so you have to repeat the sign in again.

## Configuration files
The test files, config.json and status.json, used to simulate the config and the status are stored in the `_test_` directory of the project.

### config.json
The file will not be changed while running the device simulation. If you change and save the configuration during the test, the settings
will be cached, but not written back to the file (!).

As the data is cached, it will be used again as long as the web socket service is up and running.
If you want to "reset" your settings to test file content, you have to stop and start the web socket service again.

### status.json
This file will always be read from the file system when status is requested from the web frontend.

If you wan't to simulate status changes in the web frontend, you have to change the status.json test file during web socket simulation phase.

