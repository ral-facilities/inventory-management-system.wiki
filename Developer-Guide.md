## Workflow
1. Select a issue from the [IMS issues](https://github.com/ral-facilities/inventory-management-system/issues).
1. Pull the latest version of the `develop` branch
1. Create a branch from there called `#{insert label (e.g feature or bug)}/{insert general name of story}-#{story number}`
1. Put the issue into `In Progress`
1. Repeatedly during development:
    1. Develop code/write tests
    1. Ensure all tests pass
    1. Run linter and fix issues
    1. Commit - ideally, each commit message should have the issue number included, so that we can track the code related to resolving the issue
    1. (optionally) push to origin
1. Merge `origin/develop` into your feature branch.
1. Run unit tests
1. Check impact on coverage
1. Run e2e tests
1. Push to `origin`
1. Make a pull request - the PR description should also point to the relevant issue
1. Put the issue into `In Review`
1. Get the pull request reviewed, if more work needs to be done go back to step 4.
1. Wait for the automated build (if it exists, otherwise the reviewer should do these steps)
1. Once a pull request is approved then it can be merged back into `origin/develop`
1. Wait for the automated build for the merge in to `develop` to pass.
1. Move the issue to `Done` and close the issue.

## Branching Strategy
When working on a new feature the branch should follow the naming convention `feature/{insert general name of story}-#{story number}`. This indicates it is new functionality as well as linking it to the story (for potential future requirement tracing)

If working on a bug from a previous story then the branch should follow the pattern `bugfix/{general name of bug}-#{story/bug number}`.

## Required Tools
To develop the Inventory management system you will need the following tools:
- Node.js (https://nodejs.org/en/) - (LTS version at the time of writing is 20.17.0)
- NPM (comes with the node.js installation)
- An IDE for developing with JavaScript (VS Code is a good cross-platform suggestion)
- [Yarn](https://yarnpkg.com/lang/en/docs/install/)
- [Docker](https://docs.docker.com/engine/install/)
- [Docker Compose](https://docs.docker.com/compose/install/)

Installation instructions are available on the sites for each tool and depend on your operating system, e.g. node can be installed as an msi on a windows machine

Note: if installing Node.js on Linux machines please read https://nodejs.org/en/download/package-manager/ as these detail how to ensure you are able to get the most recent version of Node.js on your machine, rather than an old version in the default package.

## Helpful tools

- React Dev Tools extension: [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en) [Firefox](https://addons.mozilla.org/en-GB/firefox/addon/react-devtools/)
- Redux Dev Tools extension: http://extension.remotedev.io/
- Interactive e2e testing tools: [PuTTY and PuTTYgen](https://www.putty.org/), [Xming and XLaunch](https://sourceforge.net/projects/xming/)
- Useful VSCode extensions:
  - JavaScript development:
    - [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) - displays eslint errors in the editor
    - [npm Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.npm-intellisense) - autocompletes npm import statements
    - [npm](https://marketplace.visualstudio.com/items?itemName=eg2.vscode-npm-script) - validates that dependencies are installed and adds NPM commands to command pallete
    - [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) - can format files using Prettier - I have it set to format on save ;)
  - Git:
    - [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) - enhances VSCode git support
  - General:
    - [Code Coverage](https://marketplace.visualstudio.com/items?itemName=markis.code-coverage) - highlights uncovered lines of code in the editor

## E2E interactive Testing
### Initial Configuration
#### PuTTYgen
- Generate a public/private key pair with default parameters (RSA, 2048 bits), saving both public and private keys.
- Copy the public key to your VM, under `.ssh/authorized_keys` in the format `ssh-rsa PUBLIC_KEY rsa-key-YYYYMMDD` filling in the rsa-key-date from the Comment in the key file.
#### PuTTY
- Under the category: **Session**, under `host name` enter `your-fed-id@VM-IP-ADDRESS`
- Under the category: **Connection -> SSH -> X11**, make sure that `Enable X11 forwarding` is enabled.
- Under the category: **Connection -> SSH -> Auth -> Credentials**, add your private key (from the PuttyGen step).
- Return to category: **Session**, under `Saved Sessions` enter a name to save your VM settings as (i.e Dev VM) and press Save.

**IMPORTANT**: Make sure to always select the saved session settings and press load whenever starting up Putty.
### Usage
#### XLaunch
- Open XLaunch, and select **Multiple Windows** and continue.
- Select Start no client and continue.
- Select Disable Server Access Control and continue.
![image](https://github.com/user-attachments/assets/e2d63f6a-c8b8-479e-aeec-bddc77603371)
- Select Finish
#### PuTTY
- Load Saved session settings and select open.
#### IDE
- Return to your IDE, connect to your VM, and open the terminal.
- enter `export DISPLAY=localhost:10.0`, or any other unused localhost
- run `xeyes` to make sure everything is working (should open a new window).

You can now run interactive tests with `yarn:e2e:interactive` and `yarn:e2e:interactive:api`

## New developer tutorials

Here's a list of useful tutorials to help new developers learn the technologies required:

- Javascript: [Intro to Javascript](https://www.codecademy.com/learn/introduction-to-javascript), [Async Javascript](https://www.codecademy.com/learn/asynchronous-javascript), [JS Handbook](https://flaviocopes.com/page/ebooks/)
- ES6 Javascript: [The ES6 Guide](https://flaviocopes.com/es6/)
- React: [Official Tutorial](https://reactjs.org/tutorial/tutorial.html), [codecademy](https://www.codecademy.com/learn/react-101), [React Handbook](https://flaviocopes.com/page/ebooks/)
- Redux: [Official Tutorial](https://redux.js.org/basics/basic-tutorial), [What is a Redux reducer?](https://daveceddia.com/what-is-a-reducer/)
- Typescript: [Official Typescript docs](https://www.typescriptlang.org/docs/home.html), [React & Redux in TypeScript - Static Typing Guide](https://github.com/piotrwitek/react-redux-typescript-guide/blob/master/README.md)
- React/Redux, JavaScript, CSS (and more): [freeCodeCamp Curriculum](https://www.freecodecamp.org/)

## Starting the Inventory Management System for development
First of all, you will need to clone the repository and navigate to the project directory:
   ```bash
   git clone git@github.com:ral-facilities/inventory-management-system.git
   cd inventory-management-system
   ```
Create a inventory-management-system-settings.json file
   ```bash
   cp public/inventory-management-system-settings.example.json public/inventory-management-system-settings.json
   ```

Run install all the dependancies
   ```bash
   yarn install
   ```

When switching branches you may need to run `yarn install` if the branch you are on has installed extra dependencies

If you get errors about dependencies not being met, especially after switching branches, then this may be due to yarn having mismatching versions and getting stuck and unable to upgrade. This can usually be fixed by deleting the `node_modules` folder and running `yarn install` freshly 

### Starting Dev serve with Mock data (MSW)
#### Local
Start the website
   ```bash
   yarn dev
   ```
#### Docker 


Build and start the Docker containers:
   ```bash
   docker-compose up
   ```
The website should now be running at http://localhost:3000.

### Starting the Dev serve with IMS API

Start IMS API (using docker-compose.yml)
 -  https://github.com/ral-facilities/inventory-management-system-api?tab=readme-ov-file#docker-setup
 -  Make sure to set `AUTHENTICATION__ENABLED` set to `false` in the `.env` file as Scigateway (the parent application) deals with authentication 

IMS API should be running http://localhost:8000. To check if it is running correctly you access the open api docs.
 - http://localhost:8000/docs 

Edit the `apiUrl` in the `inventory-management-system-settings.json` to be 
 - `'http://localhost:8000'`

#### Local  
Start the website
   ```bash
   yarn dev
   ```
#### Docker 

Build and start the Docker containers:
   ```bash
   docker-compose up
   ```
The website should now be running at http://localhost:3000.

### Starting IMS with Scigateway with authentication

Start IMS API (using docker-compose.yml)
 -  https://github.com/ral-facilities/inventory-management-system-api?tab=readme-ov-file#docker-setup
 -  Make sure to set `AUTHENTICATION__ENABLED` set to `true` in the `.env` 

IMS API should be running http://localhost:8000.

Edit the `apiUrl` in the `inventory-management-system-settings.json` to be 
 - `'http://localhost:8000'`

Start ldap-jwt-auth (using docker-compose.yml)
 -  https://github.com/ral-facilities/ldap-jwt-auth?tab=readme-ov-file#docker-setup
 -  For local setup you want to change port to 8001 so it doesn't clash with IMS API (change in docker-compose.yml)

ldap-jwt-auth should be running http://localhost:8001.

Start Scigateway(on react-18 branch `react-18-#1205`)
 - https://github.com/ral-facilities/scigateway/wiki/Setting-up-a-dev-environment/_edit#starting-parent-app-development
 - Make sure to copy over the `inventory-management-system-settings.json` to the public folder in scigateway
 - In the `settings.json` change the plugins, auth-provider and authUrl settings match the example below 

```bash

{
   "plugins": [
     {
      "name": "inventory-management-system",
      "src": "http://localhost:5001/main.js",
      "enable": true,
      "location": "main"
     }
   ],
   "auth-provider": "jwt",
   "authUrl":"http://localhost:8001"
}
``` 
Starting IMS 

Start the website
   ```bash
   yarn preview:build
   ```

This should build the `main.js` on http://localhost:5001.

#### Without authentication 

* Skip these step `Start ldap-jwt-auth (using docker-compose.yml)`

* Make sure that `AUTHENTICATION__ENABLED` set to `false` in the `.env` in IMS API

* The scigateway `setting.json` should look like this

```bash

{
   "plugins": [
     {
      "name": "inventory-managment-system",
      "src": "http://localhost:5001/main.js",
      "enable": true,
      "location": "main"
     }
   ],
   "auth-provider": null,
   "authUrl":""
}
```

## Using Authorisation with the Inventory Management System

IMS utilises authorisation to enable extra functionality for `privileged` (currently just `admin`) users. A banner is shown to users if they are currently a privileged role.

The extra functionality of an admin includes 
- Creating and deleting units and usage statuses
- Ability to bypass rules when creating, editing, deleting or moving items.


During development, you can enable admin functionality using several different methods. The available options are outlined below.

### Via the toggle in development mode

A `Privileged user` toggle is available in development mode (positioned in the top right of the screen), which switches between an `admin` and `default` user.


### Using `ldap-jwt-auth`

By following the instructions in ldap-jwt-auth [here](https://github.com/ral-facilities/ldap-jwt-auth?tab=readme-ov-file#how-to-add-or-remove-a-user-from-the-system), you can create an `admin` user, and then generate an access token which contains a privileged role. Following this you can then either

a) Follow the Scigateway setup instructions [above](https://github.com/ral-facilities/ldap-jwt-auth?tab=readme-ov-file#how-to-add-or-remove-a-user-from-the-system) and login with the admin credentials specified.

b) Follow the IMS API setup instructions [above](https://github.com/ral-facilities/ldap-jwt-auth?tab=readme-ov-file#how-to-add-or-remove-a-user-from-the-system) and use the generated access token.

This will grant you privileged functionality in the Inventory Management System.

## Common commands
Here is a list of common commands used in development and a short description of what they do

- `yarn dev` - start the development server that does hot reloading
- `yarn build` - build the final bundled javascript
- `yarn test` - run the tests and calculate the coverage
- `yarn lint` - lint (and fix as much as possible) the typescript/javascript code
- `yarn e2e` - run the end-to-end tests in a headless mode with mock data (useful for CI systems)
- `yarn e2e:interactive` - run the end-to-end tests interactively with mock data (useful for debugging e2e tests)
- `yarn e2e:api` - run the end-to-end tests in a headless mode using the api (useful for CI systems)
- `yarn e2e:interactive:api` - run the end-to-end tests interactively using the api (useful for debugging e2e tests)

More commands can be found in `package.json` - specifically in the `scripts` section











