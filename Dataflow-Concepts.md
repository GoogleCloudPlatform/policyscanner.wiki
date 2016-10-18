# Concept

The functional unit of the processing for this tool is an action.
An action is just a Dataflow DoFn transform that accepts some input,
processes it, and produces an output, with some caveats.
An action can accept multiple inputs, and have multiple outputs,
which is realized through side inputs and side outputs.
For more information on this, read
[Dataflow Transforms](https://support.google.com/cloud/answer/6158840?hl=en)


You can chain actions to make a pipeline and execute it in the cloud.
You can find built-in actions in
`com.google.cloud.security.scanner.actions`.

If you need a custom action, you can write your own and combine it
with the provided actions.

There are pre-built pipelines which can be found in
`com.google.cloud.security.scanner.pipelines`. To use the built-in
pipelines, you have to modify the hardcoded bucket and organization IDs
parameters in the servlets that use these pipelines.

The servlets are located in `com.google.cloud.security.scanner.servlets`.
There are two pipelines that are provided:

- `LiveStateChecker`: This compares the policies of all the projects in
  your organization with their checked-in counterparts in GCS and writes
  the output, which consists of all the discrepancies, in a file called
  `checkedStateOutputMessages.txt-00000-of-00001` in the root of the
  bucket specified in the code.
- `DesiredStateEnforcer`: This compares the policies of all the projects
  in your organization with their checked-in counterparts in
  GCS and automatically fixes the policy of the project
  to the one specified in repository in Google Cloud Storage.
  Additionally, a log of all the policies changed is written to a file
  called `checkedStateOutputMessages.txt-00000-of-00001` in the root of
  the bucket specified in the code.

Once you have made the desired changes, make sure that the App Engine
configuration file in `src/main/webapp/WEB-INF/appengine-web.xml` reflects
the project ID for the project you wish to deploy the scanner under.
Additionally, make sure all the URL routing is setup in
`src/main/webapp/WEB-INF/web.xml`. There are some sample routes that you
can use to write your own.

The file `src/main/webapp/WEB-INF/cron.xml` contains the cron job
description which describes how often your job is supposed to run. You
can [configure it](https://cloud.google.com/appengine/docs/java/config/cron)
to hit your desired URL endpoints at regular intervals.

Once you have made your changes, navigate to the root of the project and run
`mvn appengine:update` to deploy the app.

Make sure that you are logged into Google Cloud on your system by
running `gcloud auth login`. This will open a browser window where you
can login to your Google account.
