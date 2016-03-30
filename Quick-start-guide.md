In order to create your first widget you can use [appsngen-cli](https://github.com/appsngen/appsngen-cli)

###3 steps guide how to create first widget:

_Prerequisites_: You should have installed **npm** and **node**(https://nodejs.org). 
 
1. Run `npm install -g appsngen-cli`(for Mac and Linux add `sudo`)
2. Login to the _appsngen-cli_ with `appsngen login` command. Enter your AppsNgen credentials
3. Go to the working folder and run `appsngen widget create [widget-name]`. You should run this command as _administrator_ at Windows or with `sudo `at Mac and Linux. Wait until the command is completed. New folder with widget sources will be created

### Preview working widget:
There are two options to preview widget:

1. Preview widget locally. Run `appsngen widget [widget-name] preview`.
2. Preview widget at AppsNgen website:
   * Run `appsngen widget [widget-name] deploy` it will deploy your widget to the AppsNgen cloud
   * Run `appsngen widget [widget-name] preview web`. After that link to the widget preview will be opened in default browser

### Widget structure overview
* `bower_components`
* `dist`. Contains widget build result output
* `documentation`
* `node_modules`
* `src`. Folder with widget sources
* ---`fonts`
* ---`images`
* ---`js`
* ---`styles`
* --- index.html
* --- application.xml
* README.md
* LICENSE
* Gruntfile.js
* package.json
* bower.json