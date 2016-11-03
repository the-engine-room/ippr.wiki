Welcome to a tour of the code! Below is an explanation of the file structure of the website and how to find what you need on the Github repository.


#Branches

<img src="https://github.com/namibmap/IPPR/blob/develop/wiki/images/Branches.png?raw=true" width="300">


There are five branches currently but the only one that really matters is [develop](https://github.com/namibmap/IPPR/tree/develop). The latest version of the platform code lives here. This is the main development branch where all the changes are being applied. 

#[develop](https://github.com/namibmap/IPPR/tree/develop)
<img src="https://github.com/namibmap/IPPR/blob/develop/wiki/images/updated%20develop.png?raw=true" width="900">

Within the develop branch there are several files and folders:

###[data](https://github.com/namibmap/IPPR/tree/develop/data)

Contains data on concessions that was gathered from 
http://portals.flexicadastre.com/Namibia/. This is only part of the data on the website and is linked with the company data stored in the [CartoDB](https://github.com/namibmap/IPPR/wiki/Glossary/#cartodb) database. 

###[mockups](https://github.com/namibmap/IPPR/tree/develop/mockups)

Contains the mockups [(definition here)](https://github.com/namibmap/IPPR/wiki/Glossary/#website-mockups) for the site.  

###[public](https://github.com/namibmap/IPPR/tree/develop/public)

<img src="https://github.com/namibmap/IPPR/blob/develop/wiki/images/Public%20folder.png" width="900">

Contains the [css](https://github.com/namibmap/IPPR/tree/develop/public/css), [fonts](https://github.com/namibmap/IPPR/tree/develop/public/fonts), and [js](https://github.com/namibmap/IPPR/tree/develop/public/js) folders.  

* [css:](https://github.com/namibmap/IPPR/tree/develop/public/css) contains the styling files for the [front-end](https://github.com/namibmap/IPPR/wiki/Glossary/#front-end)   
* [fonts:](https://github.com/namibmap/IPPR/tree/develop/public/fonts) contains icons and fonts for the [front-end](https://github.com/namibmap/IPPR/wiki/Glossary/#front-end)  
* [js:](https://github.com/namibmap/IPPR/tree/develop/public/js) contains helper files that process data on the [front-end](https://github.com/namibmap/IPPR/wiki/Glossary/#front-end). display-concessions-map.js is used to process the [JSON](https://github.com/namibmap/IPPR/wiki/Glossary/#json) file into a visual map using the [CartoDB](https://github.com/namibmap/IPPR/wiki/Glossary/#cartodb) API.

###[views](https://github.com/namibmap/IPPR/tree/develop/views)

<img src="https://github.com/namibmap/IPPR/blob/develop/wiki/images/Views.png?raw=true" width="900">

Contains the [pages](https://github.com/namibmap/IPPR/tree/develop/views/pages) and [partials](https://github.com/namibmap/IPPR/tree/develop/views/partials) folders, which contain all of the [front-end](https://github.com/namibmap/IPPR/wiki/Glossary/#front-end) files (in [html](https://github.com/namibmap/IPPR/wiki/Glossary/#html) and [javascript](https://github.com/namibmap/IPPR/wiki/Glossary/#javascript)) for displaying data on the webpages.

* [pages](https://github.com/namibmap/IPPR/tree/develop/views/pages): contains the main page (home page)
* [partials](https://github.com/namibmap/IPPR/tree/develop/views/partials): contains the rest of the pages

###[wiki](https://github.com/namibmap/IPPR/tree/develop/wiki/images)

Contains the files used in the wiki, including a folder for images. 

###[.gitignore](https://github.com/namibmap/IPPR/blob/develop/.gitignore)

Specifies intentionally untracked files that [Git](https://github.com/namibmap/IPPR/wiki/Glossary/#git) should ignore.

###[README.md](https://github.com/namibmap/IPPR/blob/develop/README.md)

Contains information about the current state of the code and how to contribute.

###[data-service.js](https://github.com/namibmap/IPPR/blob/develop/data-service.js)

Pulls all the data from the [CartoDB](https://github.com/namibmap/IPPR/wiki/Glossary/#cartodb) backend and writes it to a [JSON](https://github.com/namibmap/IPPR/wiki/Glossary/#json) file, which is then used to feed the website company data, license data, and the geo referenced data so that it can create the maps. It creates a file called GeoData.json. 

###[package.json](https://github.com/namibmap/IPPR/blob/develop/package.json)

Contains descriptions for the [JSON](https://github.com/namibmap/IPPR/wiki/Glossary/#json) file (not very important). 

###[server.js](https://github.com/namibmap/IPPR/blob/develop/server.js)

Initializes the [webserver](https://github.com/namibmap/IPPR/wiki/Glossary/#webserver) (based on the [node.js](https://github.com/namibmap/IPPR/wiki/Glossary/#node.js) framework). The main configuration here is the port numbers which can be changed.

