Here you have the steps needed to set everything to test and deploy the project accurately. The error ```java.lang.IllegalArgumentException``` was shown because we did not have Datastore set up!
The first step is to log this to the console:
```gcloud config set project [PROJECT_ID]```

It will change the environment of the console: https://drive.google.com/file/d/1D3hBqJBPzJPy6UXSHgrDLsGy5lL0KisV/view?usp=sharing

It is also necessary to create an account service to authenticate, as it is explained here https://cloud.google.com/docs/authentication/getting-started

Once it is all set up in the editor, we must enable the Datastore API: https://cloud.google.com/datastore/?hl=es

We also have to enable the App Engine here https://console.cloud.google.com/cloud-build/settings/service-account