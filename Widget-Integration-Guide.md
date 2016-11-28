This guide gives an example of widget integration to a web site. In order to perform sample integration please download example package from [our repository](https://github.com/appsngen/developers-documentation/tree/master/examples/integration).

***Prerequisite:*** Example requires nodejs installed. Please go to [https://nodejs.org/en/download/](https://nodejs.org/en/download/) and install the latest version. 

***Run sample web site:***

1. Download integration example to some folder
2. Launch terminal/console and go to the folder with example (package.json should be in the root of this folder)
3. Install package dependencies via command:   
   `> npm install`
4. Launch server via command:   
   `> node server`
5. Open your browser and go to **http://localost:8888/**
6. Now you could see sample web site


***Integrate widget to the sample web site:***

1. Go to AppsNgen portal and preview widget which you want to integrate
2. Go to **integration** section
3. In order to integrate widget you should create at least one integration tag. Integration tag usually associated with target page or website and concrete widget version. This allows you to update integrated widget version separately for different pages.
4. Go to **Tags** section and click **ADD TAG** button
    ![integration](https://raw.githubusercontent.com/appsngen/developers-documentation/master/images/WidgetIntegration/add-tag.png)
5. Write name of tag and choose one of available widget versions.
    ![integration](https://raw.githubusercontent.com/appsngen/developers-documentation/master/images/WidgetIntegration/create-tag.png)
6. Go to **Web** integration section
7. Enter external site url. For security reasons widget will be able to work only with specified url, in our case it is **http://localost:8888/**
8. Select integration tag. In our case it's **localhost**
9. Set expiration date for the integration script. 
10. Click **EXPORT** button. Integration script source should appear.
    ![integration](https://raw.githubusercontent.com/appsngen/developers-documentation/master/images/WidgetIntegration/generate-script.png)
11. Go to example web site folder, in **content** folder you will find **index.html** file. Open it in your favorite text editor.
12. Copy integration script from AppsNgen portal and paste below the comment:
    ![integraton](https://raw.githubusercontent.com/appsngen/developers-documentation/master/images/WidgetIntegration/index.png)
13. Save **index.html** file and refresh the page in browser.
14. Widget should appear.