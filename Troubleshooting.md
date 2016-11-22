## My scanner output only shows one project.
If your scanner output shows only one project and you expect to see more, check that you've authed your application-default account using this command:

```
$ gcloud auth application-default login
```

Login with your Google account that has access to the project where Policy Scanner is deployed. Also, make sure that the `<PROJECTNUMBER>-compute@developer.gserviceaccount.com` service account has been added onto your Organization IAM with "Browser" role.


## Other
File an [issue](https://github.com/GoogleCloudPlatform/policyscanner/issues)