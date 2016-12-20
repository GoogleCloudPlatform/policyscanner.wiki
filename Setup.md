## Requirements

* Google Cloud account - Policy Scanner will be deployed to AppEngine
* [Google Cloud SDK](https://cloud.google.com/sdk/downloads) - For running commandline tools related to your project
* Google Cloud Organization - [Create an organization](https://cloud.google.com/resource-manager/docs/creating-managing-organization), if you have not already
* [JDK 1.7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html) - Check what Java Development Kit (JDK) version you have by going to your terminal and running `javac -version`. If you don't have it already, you'll need to install it. Make sure to get JDK, not just Java SE.
* [Apache Maven](https://maven.apache.org/download.cgi) - for building, running, and deploying this project
* Python - for running the setup/local devserver script


## Installation

1. Make sure everything in [[Requirements|Setup#requirements]] is installed/setup. You might need to put your maven installation (the executable name is `mvn`) location on your path, e.g.

  ```
  $ PATH=$PATH:/path/to/maven/installation
  $ export $PATH
  ```

2. Login to Google Cloud.

  1. In your Terminal, run `gcloud auth login`. This should open a browser window and take you to Google to log in.
  2. Login with the Google account that you'll use to create your project.

3. Set up Google Cloud to deploy the scanner. We HIGHLY RECOMMEND creating or using a SEPARATE project for Policy Scanner.
  1. In Terminal, create a new project with a unique PROJECT_ID:  
     `gcloud alpha projects create PROJECT_ID`
  2. Also initialize your gcloud environment to know about your new project:
     `gcloud init`
  3. Then create an AppEngine app:  
     `gcloud app create`
  4. After you create your project, note your [project number and ID](https://support.google.com/cloud/answer/6158840?hl=en).
  5. Enable [Billing](https://support.google.com/cloud/answer/6158867?hl=en) for your project.
  6. Enable the following in [API Manager](https://support.google.com/cloud/answer/6158841?hl=en&ref_topic=6262490):
     * Resource Manager
     * Dataflow
  7. Add the ["Compute Engine default service account"](https://developers.google.com/identity/protocols/application-default-credentials)
     (`PROJECT_NUMBER-compute@developer.gserviceaccount.com`) to the
     Organization-level IAM settings and give it the "Browser" role.

4. Upload your policies into Google Cloud Storage (GCS).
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

5. Configure the project.
  1. Clone this repository:  
     `git clone https://github.com/GoogleCloudPlatform/policyscanner.git`
  2. Enter your project ID in the `<app.id>` field in the pom.xml file
      in the root of the git directory.
  3. Enter a version for your app in the `<app.version>` field in the
     pom.xml file. This is set to 1 by default.
  4. Update the following environment variables in
     `src/main/webapp/WEB-INF/appengine-web.xml`:
    1. `POLICY_SCANNER_ORG_NAME` - the name of the org you want to scan.
    2. `POLICY_SCANNER_ORG_ID` - the numeric ID of the org you want to scan.
    3. `POLICY_SCANNER_INPUT_REPOSITORY_URL` - the name of the GCS bucket that
       contains the checked-in policies, e.g. "sample-project-879.appspot.com". You can use the default or specify your own.
    4. `POLICY_SCANNER_SINK_URL` - a prefix for your output files (must start with "gs://"), e.g.  
       `gs://sample-project-879.appspot.com/OUTPUT`. You can use the default or specify your own.
    5. `POLICY_SCANNER_DATAFLOW_TMP_BUCKET` - the name of the GCS bucket where Dataflow
        will store temporary files during the execution of the pipeline.
        This is only used when running the pipeline on Google Cloud. Can be the
        same as `POLICY_SCANNER_INPUT_REPOSITORY_URL`. You can use the default or specify your own.

## Running the Scanner
After finishing your setup and configuration, it's time to [[deploy|Deployment]].

## Other Configuration

### IAM Roles
See the [[full table|IAM-Role-Matrix]] of IAM roles.

### Cron
In `src/main/webapp/WEB-INF/cron.xml`, you can change the frequency at which to run the scanner. You can find more information about [cron in the Google Cloud documentation](https://cloud.google.com/appengine/docs/java/config/cron).

