# Building
Building the Open Data Service (ODS) is easy, just run the following command inside the main directory:

    ./gradlew build

This command uses the Gradle wrapper to build the ODS and run some unit tests.

# Deployment
In order to deploy and run the ODS you first need to install [CouchDB](http://docs.couchdb.org/). You can download and install CouchDB from [http://docs.couchdb.org/en/2.0.0/install/index.html](http://docs.couchdb.org/en/2.0.0/install/index.html) or just install via package manager:

    sudo apt-get install couchdb

CouchDB needs a new Admin, which will later be used by the ODS to access CouchDB. Run the following command to create a new Admin user in CouchDB:

    curl -X PUT http://localhost:5984/_config/admins/admin -d ‘“admin”’

Now we're ready to set up the ODS by creating a new configuration file. Copy the template configuration from `server/ods-configuration.yml.template` to `server/ods-configuration.yml` and edit the file:

* Edit CouchDB URL and Admin username/password

        couchDb:
          url: http://localhost:5984/
          dbPrefix: ods
          maxConnections: 100
          admin:
            username: admin
            password: admin

* Edit authentication paragraph and enter new OAuth2 web client id (for authorizing users on log in) and possible OAuth2 client Ids (for authorizing apps) for each client application

        auth:
          users:
            - name: Admin
              email: admin@adminland.com
              role: ADMIN
              password: admin123
              type: basic
          googleOAuthWebClientId: xxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com
          googleOAuthClientIds:
            - xxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com


* (Optional) Edit Google Cloud Messaging (GSM) API key to allow clients to receive updates and notifications

Now you have to rebuild the project to apply and test the new created configuration. Finally you can run the ODS by using the Gradle wrapper. The following commands will build and deploy the ODS on the machines localhost:

    ./gradlew clean build
    ./gradlew run

To check if the ODS is running just open your browser and type [http://127.0.0.1:8080/ods/api/v1/version](http://127.0.0.1:8080/ods/api/v1/version). This should produce some output about which version and build of the ODS you're currently using.