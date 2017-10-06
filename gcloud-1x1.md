This is a short wiki page about gcloud SDK handling with ViUR applications.

# Initialization

This is only done once for a new App Engine application. The project needs to be created (https://console.cloud.google.com/)[here] before `gcloud app create` can be invoked.

```
gcloud app create --project=myproject-viur
```

# Deployment

Deployment is done using `gcloud app deploy`:

## Basic deployment
```
gcloud app deploy --project=myproject-viur --no-promote
```
Automatically deploys to a new version without promotion.

## Shortcuts

Some shortcuts for easier handling. They do *not* ask for confirmation and provide an automatic version naming schema.

Deploy to development version named after username and postfixed "-dev":
```
gcloud app deploy --no-promote -q --project=myproject-viur --version=$USER-dev
```

Deploy to live version named after date and username, and promote it. Use this carefully!

```
gcloud app deploy -q --project=myproject-viur --version=`date +"%Y-%m-%d"-$USER`
```

## Updating datastore index

Sometimes datastore index info needs to be rebuilt or updated. This is also required right after a new app initialization before the app can run properly.

```
gcloud app deploy -q --project=myproject-viur index.yaml
```

Thats it for now! ;-)