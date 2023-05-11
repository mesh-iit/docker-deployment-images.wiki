## How to use the local version

### Installation

Robot Bazaar is a web application with an Angular frontend and a Node.js backend. To install the dependencies on your local system, you need the following:
- **Node.js**

    Angular requires an [active LTS or maintenance LTS](https://nodejs.org/en/about/releases/) version of Node.js. 

    For more information on installing Node.js, see [nodejs.org](https://nodejs.org/en/). If you are unsure what version of Node.js runs on your system, run `node -v` in a terminal window.

- **npm package manager**

    Angular, the Angular CLI, and Angular applications depend on npm packages for many features and functions. To download and install [npm packages](https://docs.npmjs.com/about-npm), you need an npm package manager. To check that you have the npm client installed, run `npm -v` in a terminal window.

- **Angular CLI**: a command-line interface tool that you use to initialize, develop, scaffold, and maintain Angular applications directly from a command shell.

    To install the Angular CLI, open a terminal window and run the following command:

    `npm install -g @angular/cli`

### Run the application
Clone `icub-tech-iit/code` and run `npm install` (if this command fails, you can also try `npm install --legacy-peer-deps`)

```
git clone https://github.com/icub-tech-iit/code.git
cd code/icub-tech-apps
npm install
```

Import the database by executing `reset_database.sh` script:
```
cd scripts/
./reset_database.sh
```


Now build and run the backend of the application:
```
docker-compose build
docker-compose up nginx express database
```

If you perform some changes involving the backend, in order to see those changes you need to recompile the application:

```
docker-compose down
docker-compose build
docker-compose up nginx express database
```

To run the frontend of the application, open another terminal and run the following commands:
```
cd client/
ng serve --open
```
The `ng serve` command launches the server, watches your files, and rebuilds the app as you make changes to those files.

The `--open` (or just `-o`) option automatically opens your browser to `http://localhost:4200/`. 

### Configure the /etc/hosts file
Be sure to have set in your `/etc/hosts` file, the association between localhost and the _robot-bazaar_ domain: 
 - open the `/etc/hosts` file with `sudo` permissions 

   ```
    sudo gedit /etc/hosts
    ```
 - in the opened file add a new line with: `127.0.0.1    robot-bazaar.iit.it`

Once the association has been done, you can browse directly to `https://robot-bazaar.iit.it/homepage` to refer directly to `http://localhost:4200/`.

## How to use the test version

### Configure the /etc/hosts file
Be sure to have set in your `/etc/hosts` file, the association between the test server IP and the _robot-bazaar_ domain: 
 - open the `/etc/hosts` file with `sudo` permissions 

   ```
    sudo gedit /etc/hosts
    ```
 - in the opened file add a new line with: `10.240.101.23    robot-bazaar.iit.it`

**Note**: you have also to be connected to the IIT VPN in order to display the test server version running on `10.240.101.23`.

Once the association has been done, you can browse directly to `https://robot-bazaar.iit.it/homepage` to refer directly to `http://10.240.101.23:4200/`. 

You'll notice that you are in the test server and not in the official one by checking the title of the left navbar which should say **Robot Bazaar - TEST SERVER**.

## Develop new feature

Starting from `icub-tech-iit/code` (`master`) you can create your own branch and use it to develop new features. While developing, you can easily test your changes using a local version of the website running on `http://localhost:4200/`.

<img src="https://user-images.githubusercontent.com/60427731/139454350-542d6226-693e-4b65-873b-946350599c18.png" width="50%" align="right">

Once you're ready to submit your changes, you can open a new pull request set as **Draft** directly on `icub-tech-iit/code` into `master`. This event will trigger a GitHub Action which copies the entire `icub-tech-apps` folder from your branch to a forked [`code`](https://github.com/vtikha/code) repository placed in `vtikha`'s account and which acts as source code for our test server. The GitHub Action will create also the `trigger.me` file which automatically rebuilds the website on the test server. 

Browse to `robot-bazaar.iit.it` - after setting the `/etc/hosts` file as explained above - to check the correct deployment of your changes in the test server. 

You can continue developing and adding or removing files from the pull request in order to update the content displayed in the test server. When all the changes have been successfully tested, you can convert the status of the pull request from **Draft** to **Ready for review** in order to submit them. 

The changes merged with the pull request will be available on the official `robot-bazaar.iit.it` at the rebuild of the website (typically midnight or immediately if you set a `trigger.me` file in `code/icub-tech-apps/dist/express/trigger/`). 




