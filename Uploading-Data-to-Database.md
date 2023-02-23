```
uploadData.js
adaptDataUpload.js 
enrollmentDataUpload.js
gradebookDataUpload.js
metatagDataUpload.js
pageInfoUpload.js
```
All functions to upload data to the database can be called through uploadData.js.
The following command can be run on the command line with any function from the file:
```
node -e 'require("./uploadData.js").uploadAdaptData()'
```
See uploadData.js for more function options and details.  The functions can also be called through a script.
The adapt, enrollment, and gradebook data uploads all pull data from ADAPT endpoints.  
The metatag and pageinfo uploads pull data from the MindTouch api.  

  These functions will work best when run separately due to them being asynchronous.
The ADAPT data upload can happen every day, but most other uploads really only need to happen once at the beginning of a quarter.
The gradebook data upload may happen multiple times during a quarter to have a more accurate picture of current grades, but best practice would be to pass an array of specific courses to be updated as a parameter in the data uploading function so that past courses are not overwritten.  This upload should also be run after the ADAPT upload, as the gradebook upload pulls data from the ADAPT database collection to be able to use in its own data.