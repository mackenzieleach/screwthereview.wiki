Welcome to the Screw the Review Developer Guide! This guide is indented for developers that would like to contribute to the client code base for our application. After completing this guide, you be able to run all tests in the repository and deploy the website to http://localhost:3000/ from your computer. If you chose, you will also be able to spin up a local server <https://github.com/luuuk/screwthereview-server>, although this is not necessary to interact with the client code in this repository. 

&nbsp; 

## Server Repository
**Screw the Review Server:**  Screw the Review has a server with repository code hosted at <https://github.com/luuuk/screwthereview-server>. There are two options:
- **Option 1**: You can follow the Developer Guide hosted at <https://github.com/luuuk/screwthereview-server/wiki> to spin up the server. This is recommended for developers who would like to make changes to the code in the server repository. 
- **Option 2**: You can enter development mode and use the local development server by following the instructions in "Building and Running the Software" below. This is the best option for developers interested in only making changes to the client code base. 

&nbsp; 

## Source Code 
To obtain the source code for this repository:
1. **Create a GitHub Account:** If you do not have a GitHub Account, you will need to create one to be able to clone the repository. Navigate to <https://github.com/> and create an account. You will want to save your username and password as these will be needed later in cloning a repository. 
1. **Clone the Repository:** You will need to clone the repository to your local machine. Open the command line and change to the directory you would like the repository code to be placed in. Once in the directory, run the command `git clone https://github.com/mackenzieleach/screwthereview.git`. If this is your first time cloning a repository from GitHub, you will be prompted to enter your username and password before proceeding. 

&nbsp; 

## Repository Structure
This section provides more details about each component of the client code repository. For more information about the sever repository, please visit the developer guide located at <https://github.com/luuuk/screwthereview-server/wiki>   
  - **.github/workflows**: This folder contains the YAML scripts that run this GitHub Actions for this repository. 
  - **Mockups:** This directory contains our team's official UI Mockups for each page that we will be building for the application. It includes the landing page, search, category wheel, about, account and experience result pages.   
  - **Reports:** This directory contains our team's weekly status reports for the course as well as a status report template.   
  - **__mocks__:** This directory contains files that allow the testing CI to properly handle CSS and JSX formatting.
  - **__tests__:** This directly contains all of the testing files for this application written with the Jest testing framework.    
  - **node_modules:** These provide our build system with vital information about dependencies. These are automatically generated.    
  - **public:** This folder contains the index.html file that allows the React application to be rendered during deployment. It also holds our static category data used in the category wheel features.    
  - **src**: This folder contains all of the backend and frontend UI code. Under the React framework, each feature has its own Node.js class where both backend and frontend code are written. It also currently contains a sample test file, which will likely change and we implement a CI testing framework. 
  - **.babelrc:** This file sets the Babel configurations to allow the testing CI to read files with JSX formatting.
  - **netlify.toml::** This file contains one command that disables deployment on push to limit deployment via webhook only when all tests successfully pass.  
  - **package.json**: This file specifies all of the dependencies that are required and allows them to be automatically built when the website is deployed without manual installation scripts. 
  - **setupJest.js:** This file acts as a configuration for tests that require mocking in Jest. 
  - **yarn.lock:** This file is auto-generated as dependencies are added and should not be edited.

&nbsp; 

## Getting Started
There are a few important things that you will need to do before you start making changes to the code:
1. **Install Node.js:** In order to use this application, you will need to have Node installed. You can do this by navigating to <https://nodejs.org/en/download/> and selecting the appropriate installer for your operating system. 
1. **Install Yarn via NPM:** Running the command `npm install yarn` will add the yarn package manager that is used in this project to install all dependencies.
1. **Install Dependencies:** Running `yarn install` will install all dependencies listed in the package.json file that will be needed for development. If you are using Mac, you will need to run the command `brew install yarn`. For information about yarn's command line interface, visit their documentation: <https://classic.yarnpkg.com/en/docs/cli/>.
1. **Checkout a New Branch:** You will need to checkout a new branch by using the command `git checkout -b <branch-name>`. On this branch you can edit, commit and push your code. You will need to run the command `git push -set-upstream origin branch-name` the first time you push changes to your new branch. 
1. **Airbnb Style Guide:** This repository uses the [Airbnb Style Guide](https://github.com/airbnb/javascript) for JavaScript. It is recommended to use [Eslint](https://eslint.org/) to automatically enforce this style guide as you code. You can follow the steps in [Eslint's User Guide](https://eslint.org/docs/user-guide/getting-started) to set up your environment and select the Airbnb Style guide.

&nbsp; 

## Building & Running the Software
Building the system can be done directly from the command line using Yarn. Building the project builds production for the app to the `build` folder and optimizes the build. Execute the following command: `yarn build`.

&nbsp; 

At this point, you are ready to deploy the application to a web browser using `localhost`. First, you will need to change to the `src` directory of the repository and run either `REACT_APP_DEV_MODE=1 yarn start` (Mac) or `REACT_APP_DEV_MODE=1 && yarn start` (Windows). The command line will print out any errors or warnings during complication and connect to the server in development mode. If successful, your default web browser will open `http://localhost:3000/` and you will be able to navigate all aspects of the website. If you would prefer to run on another port, you can use the command `PORT=XXXX yarn start` and specify the port number. The application supports being run on ports 3000, 3001 and 3002 in order for Auth0 log in and log out functionality to be supported. This application will automatically compile saved changes and render them on `http://localhost:3000/`.

&nbsp; 

For more information about how to navigate Screw the Review and its features, please visit the Screw the Review User Guide located in this repository's Wiki.

&nbsp; 

## Testing the Software
Yarn offers the ability to run Jest via the yarn command line interface. The most common commands to run tests are listed below:  
- Run All Tests: `yarn test`
- Run Specific Test: `yarn test __tests__/my-test.js`

&nbsp;  

There are many options that you can run these tests with. The most common include
- `--debug`: prints debugging information about the Jest configuration.
- `--collectCoverage`: Test coverage information should be collected and reported in the output.
- `--help`: Shows help information about Jest and options
- `--verbose`: Displays individual tests results in the test suite.

&nbsp; 

For a full list of options and their descriptions, visit <https://jestjs.io/docs/cli#running-from-the-command-line>.

&nbsp; 

## Adding Tests
Adding tests with the Jest Testing Framework is a very simple process. The `__tests__` folder is where all tests are located and `yarn test` is configured to run all files in this folder. 
- To add a new class for testing, navigate to the `__tests__` folder and create a new `.js` file with the name of the component you will be adding tests for.
- To add tests for an existing component, navigate to the `__tests__` folder and open the file for the component you would like to add tests for. You should follow the existing style in the file as you add new tests.

&nbsp; 

For more information on how to write tests with Jest, you can visit their documentation at <https://jestjs.io/docs/getting-started>.

&nbsp; 

## Building a Release
Building a new release for Screw the Review is very simple and only requires a few steps.
1. **Test Locally:** You should run `yarn test` locally to ensure all tests you have written for your code are passing. Pull requests that contain untested code will be rejected. 
1. **Pull Request:** You will need to push your changes to your local branch and create a pull request to the main branch. It must include a descriptive title and a description of the specific changes you made and how it resolved the bug. Once the pull request has been created, a GitHub Action will again run the test suite and report any errors found. The pull request will be reviewed by a repository maintainer and changes may be requested if needed.
1. **Netlify CI:** If your pull request is approved, a repository maintainer will merge the changes. On merge, a GitHub Action is triggered and will request a web-hook from Netlify where the changes to the code base will be automatically deployed. After a few minutes, the changes will be live and you can visit the website at <https://screwthereview.netlify.app/>. 

&nbsp; 

## Issues & Pull Requests
If you encounter a bug, you may create a [GitHub Issue](https://github.com/mackenzieleach/screwthereview/issues) to report the bug. Your issue should include a descriptive title, the exact steps you took to encounter the bug, what operating system and browser you are using, and any applicable screenshots of the bug. 

&nbsp; 

This repository also welcomes pull requests for bug fixes. Prior to editing the code base to correct a bug, you should follow the steps above to create a [GitHub Issue](https://github.com/mackenzieleach/screwthereview/issues). Click the green icon `New pull request` and set `compare:` to your branch. It must include a descriptive title and a description of the specific changes you made and how it resolved the bug. The [pull request](https://github.com/mackenzieleach/screwthereview/pulls) will be reviewed by a repository maintainer and changes may be requested if needed. 

&nbsp; 
