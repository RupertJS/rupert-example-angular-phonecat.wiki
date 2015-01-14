# *Step 0* - A Project Is Born

Welcome to the Angular Phonecat tutorial using the Rupert application framework. By combining best practices and established technologies, Rupert makes developing Web applications a breeze. Using straightforward configuration options, Rupert handles nearly all the infrastructure and automated project management portions of your application, allowing you to focus on writing code that makes your application more useful, rather than code to just start a web server.

In this step, we are going to 1) start a new project on Github, 2) download an absolute minimum Rupert setup, 3) fill in the few pieces that are specific to your project, and finally 4) get an overview of the commands you'll use to test and run your project.

Let's start by creating a new project on Github. Give it a name and a description, and let Github generate a README and LICENSE.

![New Project on Github](./step-00/new_repo.png)

Clone your project locally.

![git clone](./step-00/clone_repo.png)

`cd` into the new directory, and download the Rupert Bare example project.

```
curl https://raw.githubusercontent.com/RupertJS/rupert-grunt/master/dist/bare.tgz | tar x
```

![Curl bare project](./step-00/extract_rupert.png)

Run `npm init`, to set up your initial project configuration. Most defaults should be correct.

![npm init](./step-00/npm_inut.png)

![npm about to write](./step-00/npm_init_continued.png)

Install the required dependencies, then install two Rupert plugins - Angular and Bootstrap.

```
npm install
npm install --save rupert-plugin-angular rupert-plugin-bootstrap
```

![npm install dependencies](./step-00/npm_install.png)

Edit `./src/client/index.html`. Add `ng-app="phonecat"` to the `<html>` tag. Add "`Rupert Phonecat`" to the `title` tag. Remove the `bootstrap` line, and uncomment the `bootstrap-responsive` line. Remove the lines for Cordova and Sockets. Your final index file should look like this:

```html
<!DOCTYPE html5>
<html lang="en" ng-app="phonecat">
<head>
  <meta charset="utf-8"/>
  <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1"/>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <title>Rupert Phonecat</title>
  <link rel="stylesheet" href="/vendors.css"/>
  <link rel="stylesheet" href="/all.css"/>
  <link rel="stylesheet" href="/screen.css" media="screen"/>
  <link rel="stylesheet" href="/print.css" media="print"/>
</head>
<body>
  <h1 class="title"></h1>
  <div class="container-fluid"></div>

  <script src="/vendors.js"></script>
  <script src="/templates.js"></script>
  <script src="/application.js"></script>
</body>
</html>
```

Run `npm test` and `npm run features` to verify nothing in the dependencies has become an issue or outdated.

![npm tests running](./step-00/unit_tests.png)

![npm feature tests run](./step-00/feature_tests.png)

Run `npm start` to see your nascent project in the browser.

![npm start](./step-00/npm_start.png)

![The project](./step-00/blank_app.png)

Create a new commit, with the genesis of the project!

```
git status
git add .
git commit -m 'Phonecat application with bare Rupert'
```

![First commit!](./step-00/git_commit.png)

Congratulations! You've gone from an empty folder to a complete working HTML5 application! Now it just needs some features ;)

Remember these commands:

```
npm test
npm run features
npm start
npm run watch
```

The first command, `npm test`, will perform linting and run any unit tests in the project. Unit testing is discussed throughout the tutorial. Linting is a technique to check for common coding mistakes in a project. The linter (in Rupert, a program called `jshint`), will examine all source code for inconsistencies. The default settings can be configured - see the [linting documentation](https://github.com/RupertJS/rupert/wiki/Cookbook:-Configure-Linting)

The second command, `npm run features`, will run feature tests. Feature tests are written as user stories, with beginning middle and end describing the actions a user of the application would take to achieve some goal. Feature tests provide a guarantee that the complete application works the way intended, allowing users to achieve their goals. The first feature tests come in step 3, and are scattered throughout the tutorial.

The third command, `npm start`, will start the Rupert server. It will print a message with the URL to visit the site.

The fourth command, `npm run watch`, is a variation on and combination of the first two commands. It will start the server as in `npm start`, and will also enter a mode where if any files in the application source directory change, linting and unit testing will get executed on those files.

Keep these command in mind, but they will be repeated again a few times throughout the tutorial.

Time now to write actual project code! [Step 1](./step-1)
