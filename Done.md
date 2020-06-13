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

If you ever use npm in your project by accident, just delete the `package-lock.json` file and run `yarn` on the root folder<br /><br />

<h2 align="center">Git and GitHub</h2>

> Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

* https://git-scm.com/
* https://github.com/git/git

Git is the ultimate version control tool for your source code. GitHub is used to host your repository online. GitHub desktop is the fastest and easiest way to use Git and GitHub together.

### Setup

Git can be downloaded [here](https://git-scm.com/download).<br />
GitHub Desktop can be downloaded [here](https://desktop.github.com/)

### Using Git

`.gitignore` is a file that you can create in the root folder of your project that tells Git the files that should be ignored.

`git init` - Initializes a git repository locally.<br />
`git add .` - Stores snapshot temporary in the index.<br />
`git commit` - Permanently stores index contents.<br />
`git log` - Logs commits.

`git branch feature/name` - Creates a branch named **feature/name**.<br />
`git checkout feature/name` - Switches to the branch named **feature/name**.<br />
`git merge feature/name` - Merges the branch named **feature/name** to the master.<br />
`git branch -D feature/name` - Deletes the branch named **feature/name**.

`git remote add origin {github repo url}` - Syncs to your GitHub repo.<br />
`git push -u origin master` - Pushes master branch to GitHub.<br />
`git pull origin master` - Pulls from GitHub to the master branch.

### GitHub Desktop

GitHub desktop is so easy to use, just log in and start committing.

### How I learned

* https://git-scm.com/docs/gittutorial
* https://www.youtube.com/watch?v=MW7hrQe6aYo
* https://www.youtube.com/watch?v=2T2l2rGRzXs&t<br /><br />

<h2 align="center">Express</h2>

> Express is a minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications.

* https://expressjs.com/pt-br/
* https://github.com/expressjs/express

Fast, unopinionated, minimalist web framework for node. Meaning, real fast and easy way to make web applications.

### Setup

Run `yarn add express` to install it.

### How to use it

This is a basic code that makes your app listen on port 3000 and send the message `'Hello World'` to the route `/`
```js
const express = require('express')
const app = express()

app.get('/', function (req, res) {
  res.send('Hello World')
})

app.listen(3000)
```