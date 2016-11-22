## My scanner output only shows one project
If your scanner output shows only one project and you expect to see more, check that you've authed your application-default account using this command:

```
$ gcloud auth application-default login
```

Login with your Google account that has access to the project where Policy Scanner is deployed. Also, make sure that the `<PROJECTNUMBER>-compute@developer.gserviceaccount.com` service account has been added onto your Organization IAM with "Browser" role.

## I'm getting a DataflowJobExecutionException
There's a problem in the Dataflow job. To check the logs, go to the [Dataflow dashboard](https://console.cloud.google.com/dataflow) and look at the most recent job. Also, you can go to the [Stackdriver Logging](https://console.cloud.google.com/logs/viewer) in the Google Cloud Console and look at the logs. Change the "App Engine, All services, All versions" to "Dataflow" to see the complete Dataflow logs.

## I'm seeing errors about quota limits on Resource Manager
Contact Google Cloud customer support to request a quota limit increase. (This section is a work in progress.)

## Other
File an [issue](https://github.com/GoogleCloudPlatform/policyscanner/issues)