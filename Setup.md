# Requirements

* Google Cloud account - Policy Scanner will be deployed to AppEngine
* [Google Cloud SDK](https://cloud.google.com/sdk/downloads) - For running commandline tools related to your project
* Google Cloud Organization - [Create an organization](https://cloud.google.com/resource-manager/docs/creating-managing-organization), if you have not already
* [JDK 1.7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html) - Check what Java Development Kit (JDK) version you have by going to your terminal and running `javac -version`. If you don't have it already, you'll need to install it. Make sure to get JDK, not just Java SE.
* [Apache Maven](https://maven.apache.org/download.cgi) - for deploying the scanner
* [xmlstarlet](http://xmlstar.sourceforge.net/doc/UG/) - If you are using the `export_devserver_env.sh` script for running the project locally


# Installation

1. Login to Google Cloud.

  1. In your Terminal, run `gcloud auth login`. This should open a browser window and take you to Google to log in.
  2. Login with the same account that you created the project under.

2. Set up Google Cloud to deploy the scanner.
  1. In Terminal, create a new project with a unique PROJECT_ID:  
     `gcloud alpha projects create PROJECT_ID`
  2. Then create an AppEngine app in your chosen region:  
     `gcloud app regions list`  
     `gcloud app create --region=SOME_REGION`
  3. After you create your project, note your [project number and ID](https://support.google.com/cloud/answer/6158840?hl=en).
  4. Enable [Billing](https://support.google.com/cloud/answer/6158867?hl=en) for your project.
  5. Enable the following in [API Manager](https://support.google.com/cloud/answer/6158841?hl=en&ref_topic=6262490):
     * Cloud Resource Manager
     * Cloud Storage
     * Google Dataflow
  6. Add the ["Compute Engine default service account"](https://developers.google.com/identity/protocols/application-default-credentials)
     (`PROJECT_NUMBER-compute@developer.gserviceaccount.com`) to the
     Organization-level IAM settings and give it the "Browser" role.

3. Upload your policies into Google Cloud Storage (GCS).
  1. Create a bucket in GCS (or use an existing one, like the default `PROJECTID.appspot.com`).
     This is where your known-good policies will reside.
  2. Create a folder and name it your organization name (case and punctuation sensitive) in
     the bucket that you just created.
  3. For every project in the organization whose policy you wish to
     check in, create a folder with the same ID as the project.
  4. Inside every project folder that you created, create a file named
     "POLICY" (has to be all uppercase) which contains a list of
     bindings that define that policy in JSON form.
    1. Make sure that the type of this file is set to "text/plain" in GCS.
    2. A sample policy file has been provided in `resources/examples/policies`.
    3. The standard url for a project's policy would be  
       `gs://bucket-name/org-id/project-id/POLICY`.
  5. For more information about policy file format, refer to this [documentation](https://cloud.google.com/iam/docs/granting-changing-revoking-access).

4. Configure the project.
  1. Clone this repository:  
     `git clone https://github.com/GoogleCloudPlatform/policyscanner.git`
  2. Enter your project ID in the `<app.id>` field in the pom.xml file
      in the root of the git directory.
  3. Enter a version for your app in the `<app.version>` field in the
     pom.xml file. This is set to 1 by default.
  4. If you are running one of the built-in pipelines, make sure you
     update the environment variables in
     `src/main/webapp/WEB-INF/appengine-web.xml`. The following
     variables need to be set.
    1. `POLICY_SCANNER_ORG_NAME` - the name of the org you want to scan.
    2. `POLICY_SCANNER_ORG_ID` - the numeric ID of the org you want to scan.
    3. `POLICY_SCANNER_INPUT_REPOSITORY_URL` - the name of the GCS bucket that
       contains the checked-in policies, e.g. "sample-project-879.appspot.com".
    4. `POLICY_SCANNER_SINK_URL` - a prefix for your output files (must start with "gs://"), e.g.  
       `gs://sample-project-879.appspot.com/OUTPUT`.
    5. `POLICY_SCANNER_EXECUTE_ON_CLOUD` - "TRUE" if you are running the
        pipeline on Google Cloud; otherwise, "FALSE" if you are running
        the local Dataflow runner.
    6. `POLICY_SCANNER_DATAFLOW_TMP_BUCKET` - the name of the GCS bucket where Dataflow
        will store temporary files during the execution of the pipeline.
        This is only used when running the pipeline on Google Cloud. Can be the
        same as `POLICY_SCANNER_INPUT_REPOSITORY_URL`.

5. Deploy to Google Cloud.
  1. In your Terminal, run `gcloud auth login`. This should open a browser window and
     take you to Google to log in. Make sure you login with the same account that 
     you created the project under.
  2. Once you are logged in, you can deploy the app to App Engine by going to your terminal,
     navigating to the root directory of your project, and running  
     `mvn appengine:update`.
  3. Once the app has deployed, you can point your browser to the
     `check_states` endpoint
     (e.g. `https://PROJECT_ID.appspot.com/check_states`) to see the
     result of executing the scanner on your organization's projects.


# Checking Output

The pipeline will write the output of the job to the file specified in the environment variables in appengine-web.xml.


# Run Policy Scanner Locally

When running the App Engine development server, the variables need to be set as environment variables in the shell and must match what's in the appengine-web.xml. You may use the convenience script, `export_devserver_env.sh`, by sourcing it (see below). Note that the script depends on [xmlstarlet](http://xmlstar.sourceforge.net/doc/UG/xmlstarlet-ug.html#idm47077139681232).

```
$ . export_devserver_env.sh
$ mvn appengine:devserver
```

Also make sure that you set `POLICY_SCANNER_EXECUTE_ON_CLOUD` to `FALSE` in your appengine-web.xml.


# Cron configuration

In `src/main/webapp/WEB-INF/cron.xml`, you can change the frequency at which to run the scanner. You can find more information about [cron in the Google Cloud documentation](https://cloud.google.com/appengine/docs/java/config/cron).