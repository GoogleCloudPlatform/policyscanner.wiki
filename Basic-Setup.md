# Installation

You will need to deploy this app to App Engine to use it. Also, you will
need to [create an
organization](https://cloud.google.com/resource-manager/docs/creating-managing-organization),
if you have not already.

1. Set-up Google Cloud to deploy the scanner.
  1. Create a new project by going to the Google Cloud Console and
  clicking on "Create Project". Note your [project number and ID](https://support.google.com/cloud/answer/6158840?hl=en).
  2. Enable [Billing](https://support.google.com/cloud/answer/6158867?hl=en) for your project.
  3. Enable the following [APIs](https://support.google.com/cloud/answer/6158841?hl=en&ref_topic=6262490):
     * Cloud Resource Manager
     * Google Dataflow
     * Cloud Storage
  4. Add the ["Compute Engine default service account"](https://developers.google.com/identity/protocols/application-default-credentials)
     (`PROJECT_NUMBER-compute@developer.gserviceaccount.com`) to the
     Organization-level IAM settings and give it the "Browser" role.

2. Check your policies into Google Cloud Storage (GCS).
  1. Create a bucket in GCS (or use an existing one).
     This is where your known-good policies will reside.
  2. Create a folder with the same name as your organization in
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

3. Customize the scanner for your org before deploying.
  1. Clone the git repository by running
     `git clone https://github.com/GoogleCloudPlatform/policyscanner.git`
  2. Enter your project ID in the `<app.id>` field in the pom.xml file
      in the root of the git directory.
  3. Enter a version for your app in the `<app.version>` field in the
     pom.xml file. This is set to 1 by default.
  4. If you are running one of the built-in pipelines, make sure you
     update all the environment variables needed by it in
     `src/main/webapp/WEB-INF/appengine-web.xml`. The following
     variables need to be set.
    1. `POLICY_SCANNER_ORG_NAME` - the name of the org you want to scan.
    2. `POLICY_SCANNER_ORG_ID` - the numeric ID of the org you want to scan.
    3. `POLICY_SCANNER_INPUT_REPOSITORY_URL` - the name of the GCS bucket that
       contains the checked-in policies, e.g. "sample-project-879.appspot.com".
    4. `POLICY_SCANNER_SINK_URL` - the url of the file to which the output of
       the scanner will be written, e.g.
       `gs://sample-project-879.appspot.com/OUTPUT`.
    5. `POLICY_SCANNER_EXECUTE_ON_CLOUD` - "TRUE" if you are running the
        pipeline on Google Cloud; otherwise, "FALSE" if you are running
        the local Dataflow runner.
    6. `POLICY_SCANNER_DATAFLOW_TMP_BUCKET` - a GCS bucket where Dataflow
        will store temporary files during the execution of the pipeline.
        Only used when running the pipeline on Google Cloud. Can be the
        same as `POLICY_SCANNER_INPUT_REPOSITORY_URL`.

4. Deploy the app.
  1. If you haven't already, install the [Google Cloud SDK](https://cloud.google.com/sdk/downloads).
  2. Authenticate with Google Cloud by running `gcloud auth login`.
     Make sure you login with the same account that you created
     the project under.
  3. Once you are logged in, you can deploy the app to App Engine by
     navigating to the root of this git repo and running
     `mvn appengine:update`.
  4. Once the app has deployed, you can point your browser to the
     check_states endpoint
     (e.g. `https://PROJECT_ID.appspot.com/check_states`) to see the
     result of executing the scanner on your organization's projects.


# Checking Output

The pipeline will write the output of the job to the file specified in the
environment variables in appengine-web.xml. When running the App Engine
development server, the variables need to be set manually in the shell and
must match what's in the appengine-web.xml.