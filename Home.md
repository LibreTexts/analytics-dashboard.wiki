## Project File Structure:
```
/analytics-dashboard  
  /LibreTextAnalyticsDash 
    /src - contains all of the frontend code (React)
      App.js - contains the initial state variables, calls the tabs and the different views
      /components
      /functions
      /css  
    /api - contains all of the backend code (Node)
      app.js - sets up the server, calls the routes
      /config - sets up the database variables
      /helper - adds filtering, encrypting/decrypting, calculating percentile, finding ADAPT enrollment
      /queries - contains all database queries
      /routes - contains all routes to send data to the frontend
      /upload_data - contains functions to upload data to MongoDB
```