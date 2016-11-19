# Local Server
You can use the `run_devserver.py` script to run the Policy Scanner locally.

```
$ python run_devserver.py
```

This will launch a local server listening on port 8080. You can run the scanner by accessing this url:

```
http://localhost:8080/check_states
```

# Google Cloud
  1. Once your project is set up, you can deploy the app to App Engine by going to your terminal,
     navigating to the root directory of your project, and running  
     `mvn appengine:update`.
  2. After deploying your app, you can access the `check_states` endpoint
     (e.g. `https://PROJECT_ID.appspot.com/check_states`) to run the scanner
     on your organization's projects.

# Checking Output

The pipeline will write the output of the job to the file specified in the environment variables in appengine-web.xml.
