This guide gives an example of widget integration to a web site. In order to perform sample integration please download example package from here <link>.

**Prerequisite:** Example requires nodejs installed. Please go to [https://nodejs.org/en/download/](https://nodejs.org/en/download/) and install the latest version. 

In order to run sample server:

1. Unpack example to some folder

2. Launch terminal/console and go to the folder with example

3. Install package dependencies via command:

    `> npm install`

4. Launch server via command:

    `> node server`

5. Open your browser and go to **http://localost:8888/**

6. Now you could see sample web site


In order to integrate widget to the sample web site:

1. Go to AppsNgen portal and preview widget which you want to integrate

2. Go to **integration** section

3. Enter external site url. For security reasons widget will be able to work only with specified url, in our case it is **http://localost:8888/**

4. Set expiration date for the integration script. 

5. Click export button. Integration script source should appear.

6. Go to example web site folder, in **content** folder you will find **index.html** file. Open it in your favorite text editor.

7. Copy integration script from AppsNgen portal and paste below the comment:

    `<!-- paste integration script below this comment -->
     
     <div id='urn:app:tr:currency-matrix'></div>`

    `<script type="text/javascript">`

    `    (function () {`

    `        var createApplication = function() {`

    `    .........`

    `</script>`

8. Save **index.html** file and refresh the page in browser.

9. Widget should appear.