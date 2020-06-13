<h1 align="center">Done</h1>

<p align="center">Technologies that I learned enough to integrate into the project.</p><br />

<h2 align="center">NodeJS and npm</h2>

> Node.js is an open-source, cross-platform, JavaScript runtime environment. It executes JavaScript code outside of a browser.

* https://nodejs.org/en/
* https://github.com/nodejs/node

NodeJS is your runtime, npm your package manager.

### Setup

You can download NodeJS [here](https://nodejs.org/pt-br/download/).<br />
NodeJS comes with npm.

### Using NodeJS and npm

You can run these commands in the command line:<br />
`npm init` - Initializes a node project by creating a `package.json` file in the current folder.<br />
`npm install` - Adds dependencies to the `package.json` file and install them at the `node_modules` folder.<br />
`node index.js` - Runs the `index.js` file in NodeJS.

The `package.json` file is where your project settings are, you can create custom Node commands by editing the `scripts` part.<br /><br />

<h2 align="center">Yarn</h2>

> Yarn is a package manager that doubles down as project manager. Whether you work on one-shot projects or large monorepos, as a hobbyist or an enterprise user, we've got you covered.

* https://yarnpkg.com/
* https://github.com/yarnpkg/yarn

Well, I just think Yarn is easier to use than npm.

### Setup

Open Windows PowerShell as Admin and run `Get-ExecutionPolicy`, if it returns `Restricted`, run `Set-ExecutionPolicy RemoteSigned`.<br />
Now you can run `npm install yarn -g` to install Yarn globally.

### Using Yarn

Yarn commands:<br />
`yarn init` - Creates the package.json file.<br />
`yarn add` - Adds dependencies to the project.<br />
`yarn` - Followed by the name of a script from your `packge.json` file to run it.<br />
`yarn add -D`- You can use the flag `-D` to install as devDependencies.

If you ever use npm in your project by accident, just delete the `package-lock.json` file and run `yarn` on the root folder
