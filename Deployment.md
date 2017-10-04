# Deployment

The current infrastructure consists of three server:
- owsdev: development server -- use this server when developing features and fixes
- owsqas: testing server -- use this server when testing releases before merging/deploying
- owsprod: production server -- do not touch unless you're deploying fully tested and stable software

```
# SSH into the server
$ ssh openwebslides@owsdev.ugent.be -i /path/to/keyfile

# You're now in /opt/openwebslides. The app is located in /opt/openwebslides/OpenWebslides
$ cd OpenWebslides

# This is basically just the cloned git repository. You can now navigate to any branch/commit you want to
$ git branch
* (detached from 038655f)
  master
  no-cas

$ git fetch --all && git checkout b5c3912
...

# Build the application image
$ docker build -t openwebslides/openwebslides:latest .

# Bring down the running application and restart it with the new image
$ docker-compose down; docker-compose up -d
```