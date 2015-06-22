## Download the API
1. Navigate to the [esri downloads page](https://developers.arcgis.com/en/downloads/) and download the API selecting the version you want to create a module list for.

## Create the expected folder structure
1. Within the `esrislurp` module, create a `jsapi` folder that is a sibling with `esrislurp.js`.
1. Create a folder that matches the version number of the api within the `jsapi` folder. eg `3.13`.
1. Create a folder within the version number called `js`.
1. Open the zip file and extract the contents of the `library\{version}\esri` folder into this `js` folder. 
   - This path will vary with versions so look for the esri package folder.

_Sorry about this folder path, this is what the convention was in older versions. I would like to be able to just extract the newer api zip folders and have it run but have not done that yet._ 

## Run the grunt task
1. `grunt [esri_slurp_modules](https://github.com/steveoh/grunt-esri-slurp/blob/master/tasks/index.js#L58)`
