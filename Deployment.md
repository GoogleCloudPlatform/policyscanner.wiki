## Local Server
To run Policy Scanner locally, you must first proxy your user account/identity for the application default credentials. (This saves an access token for your application so it can access the Dataflow and Resource Manager APIs.) You can use the same Google account that you used previously.

```
$ gcloud auth application-default login
```

Your account (or the group your account is in) must be added to the project IAM and requires "Storage Object Creator" access to write to the output bucket.

Next, use the `run_devserver.py` script. The script requires libyaml and pyyaml (you can create a virtualenv for pyyaml if you prefer).

Ubuntu:
```
$ apt-get install libyaml-dev
$ pip install pyyaml
```

OS X:
```
$ brew install libyaml
$ pip install pyyaml
```

Then run the devserver script:

```
$ python run_devserver.py
```

This will launch a local server listening on port 8080. Start the scanner by accessing this url:

```
http://localhost:8080/check_states
```

## Google Cloud
If you want to have access to things like cron and scalable Dataflow jobs, you should deploy Policy Scanner to Cloud Platform:

```
$ mvn appengine:deploy
```

Note that this deploys a new version of your app to App Engine. After the command completes, go to the Cloud Console under "App Engine", then click on the "Versions" section to see your most recently deployed version. Click the link for that version to access it.

To run the scanner, you would access `/check_states`, e.g.

```
https://policyscanner-projectid.appspot.com/check_states
```

## Checking Output

The pipeline will write the output of the job to the file specified in the environment variables in app.yaml.