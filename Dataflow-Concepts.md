## Dataflow Essentials

At the heart of Policy Scanner is [Google Cloud Dataflow](https://cloud.google.com/dataflow/), which executes parallel batch processing jobs to join policies and handle the input and output. These jobs are called ["pipelines"](https://cloud.google.com/dataflow/model/pipelines) in Dataflow.

The two essential building blocks for a pipeline are data (both input and output) and data transforms.

1. Input and Output: Dataflow can accept input and output in different formats, e.g. reading from Cloud Storage and writing to Datastore.
2. [Dataflow Transforms](https://cloud.google.com/dataflow/model/transforms): Also known as DoFns, these take input data (such as a policy file) and transform it to some output (e.g. extract more information, change the format).

You can chain transforms to make a pipeline and execute it in the cloud.
Policy Scanner has several built-in actions in
`com.google.cloud.security.scanner.actions`.

## Developing your own pipelines
If you need a custom action or pipeline, you can write your own and combine it
with the provided actions.

There are two pre-built pipelines which can be found in `com.google.cloud.security.scanner.pipelines`.

- `LiveStateChecker`: This compares the IAM policies of all the projects
  in your organization with their known-good policies and writes
  the diff results in an output file.
- `DesiredStateEnforcer`: This compares the IAM policies of all the projects
  in your organization with their known-good policies in
  GCS and automatically resets any policies that deviate from the known-good.
  Additionally, a log of all the policies changed is written to an output file.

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

