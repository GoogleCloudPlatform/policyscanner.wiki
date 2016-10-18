# Sync a git repo

NOTE: this is an experimental feature and only works for public git repos.
We do NOT recommend using it for your actual policies!

If you store all of your known-good policies in a git repo, you can
sync it to a GCS bucket and use the above workflow to run the scanner.
To set-up the git sync for Policy Scanner, you'll need to change
some environment variables in `src/main/webapp/WEB-INF/appengine-web.xml`:

1. `POLICY_SCANNER_GIT_REPOSITORY_URL` - the URL of the git repository
    that stores your known-good policies that you wish to sync.
2. `POLICY_SCANNER_GIT_REPOSITORY_NAME` - the name of the repository.
3. `POLICY_SCANNER_GIT_SYNC_DEST_BUCKET` - the name of the of the
    destination GCS bucket (i.e. where the known-good policies get synced).

To initiate the sync, navigate to the `/git_sync` endpoint. The files
will be synced to the GCS bucket you specified.