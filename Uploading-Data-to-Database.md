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