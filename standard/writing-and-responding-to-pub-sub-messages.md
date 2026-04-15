<!--
 Copyright 2021 Google LLC

 Licensed under the Apache License, Version 2.0 (the "License");
 you may not use this file except in compliance with the License.
 You may obtain a copy of the License at

     https://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
-->

# Writing and responding to {{pubsub_name}} messages

[{{pubsub_name}}](https://cloud.google.com/pubsub/docs/) provides reliable,
many-to-many, asynchronous messaging between applications. Publisher
applications can send messages to a *topic*, and other applications can
subscribe to that topic to receive the messages.

This document describes how to use the
[{{client_lib_name}}](https://cloud.google.com/pubsub/docs/reference/libraries)
to send and receive {{pubsub_name_short}} messages in an App Engine app.

## Prerequisites

* Follow the instructions to
[build an app for your selected
runtime](https://cloud.google.com/appengine/docs/standard) to set up your
environment and project, and to understand how App Engine apps are structured.
* Write down and save your project ID, because you will need it to run the
sample application described in this document.
*  [Create a service account and service account key](https://cloud.google.com/appengine/docs/flexible/access-control#service_account)
to use with your application. *

## Cloning the sample app

Copy the sample apps to your local machine, and navigate to the `pubsub`
directory:

*   **Java:**

    No example available for this runtime.

    Note that Java demo apps are available in the
    [flexible environment](https://cloud.google.com/appengine/docs/flexible/writing-and-responding-to-pub-sub-messages?tab=java).

## Create a topic and subscription

Create a topic and subscription, which includes specifying the endpoint to which
the {{pubsub_name}} server should send requests:

to verify requests.

    To use {{pubsub_name}} with authentication, create another subscription:

```sh
# Configure the push subscription
    gcloud pubsub subscriptions create *YOUR_SUBSCRIPTION_NAME* \
        --topic=*YOUR_TOPIC_NAME* \
        --push-auth-service-account=*YOUR-SERVICE-ACCOUNT-EMAIL*\
        --push-auth-token-audience=*OPTIONAL_AUDIENCE_OVERRIDE*\
        --push-endpoint=https://*YOUR_PROJECT_ID*.<a href="#pubsub-urls"
          style="border-bottom: 1px dotted #999" class="devsite-dialog-button"
          data-modal-dialog-id="regional_url" track-type="progressiveHelp"
          track-name="modalHelp"
          track-metadata-goal="regionalURL">REGION_ID</a>.r.appspot.com/push-handlers/receive_messages?token=*YOUR_TOKEN* \
        --ack-deadline=10

    # Your service agent
    # `service-{PROJECT_NUMBER}@gcp-sa-pubsub.` needs to have the
    # `iam.serviceAccountTokenCreator` role.
    PUBSUB_SERVICE_ACCOUNT="service-${PROJECT_NUMBER}@gcp-sa-pubsub."
    gcloud projects add-iam-policy-binding ${PROJECT_ID} \
        --member="serviceAccount:${PUBSUB_SERVICE_ACCOUNT}"\
        --role='roles/iam.serviceAccountTokenCreator'
```

    Replace `YOUR-SERVICE-ACCOUNT-EMAIL` with your [service account](https://cloud.google.com/appengine/docs/flexible/configure-service-accounts) email.

*   **Java:**

```sh
# Configure the topic
    gcloud pubsub topics create *YOUR_TOPIC_NAME*

    # Configure the push subscription
    gcloud pubsub subscriptions create *YOUR_SUBSCRIPTION_NAME* \
        --topic=*YOUR_TOPIC_NAME* \
        --push-endpoint=https://*YOUR_PROJECT_ID*.<a href="#pubsub-urls"
          style="border-bottom: 1px dotted #999" class="devsite-dialog-button"
          data-modal-dialog-id="regional_url" track-type="progressiveHelp"
          track-name="modalHelp"
          track-metadata-goal="regionalURL">REGION_ID</a>.r.appspot.com/push-handlers/receive_messages?token=*YOUR_TOKEN* \
        --ack-deadline=10
```

    Replace `YOUR_TOKEN` with a secret random token. The push endpoint uses this
to verify requests.

    To use {{pubsub_name}} with authentication, create another subscription:

```sh
# Configure the push subscription
    gcloud pubsub subscriptions create *YOUR_SUBSCRIPTION_NAME* \
        --topic=*YOUR_TOPIC_NAME* \
        --push-auth-service-account=*YOUR-SERVICE-ACCOUNT-EMAIL*\
        --push-auth-token-audience=*OPTIONAL_AUDIENCE_OVERRIDE*\
        --push-endpoint=https://*YOUR_PROJECT_ID*.<a href="#pubsub-urls"
          style="border-bottom: 1px dotted #999" class="devsite-dialog-button"
          data-modal-dialog-id="regional_url" track-type="progressiveHelp"
          track-name="modalHelp"
          track-metadata-goal="regionalURL">REGION_ID</a>.r.appspot.com/push-handlers/receive_messages?token=*YOUR_TOKEN* \
        --ack-deadline=10

    # Your service agent
    # `service-{PROJECT_NUMBER}@gcp-sa-pubsub.` needs to have the
    # `iam.serviceAccountTokenCreator` role.
    PUBSUB_SERVICE_ACCOUNT="service-${PROJECT_NUMBER}@gcp-sa-pubsub."
    gcloud projects add-iam-policy-binding ${PROJECT_ID} \
        --member="serviceAccount:${PUBSUB_SERVICE_ACCOUNT}"\
        --role='roles/iam.serviceAccountTokenCreator'
```

    Replace `YOUR-SERVICE-ACCOUNT-EMAIL` with your [service account](https://cloud.google.com/appengine/docs/flexible/configure-service-accounts) email.

to verify requests.

    To use {{pubsub_name}} with authentication, create another subscription:

```sh
# Configure the push subscription
    gcloud pubsub subscriptions create *YOUR_SUBSCRIPTION_NAME* \
        --topic=*YOUR_TOPIC_NAME* \
        --push-auth-service-account=*YOUR-SERVICE-ACCOUNT-EMAIL*\
        --push-auth-token-audience=*OPTIONAL_AUDIENCE_OVERRIDE*\
        --push-endpoint=https://*YOUR_PROJECT_ID*.<a href="#pubsub-urls"
          style="border-bottom: 1px dotted #999" class="devsite-dialog-button"
          data-modal-dialog-id="regional_url" track-type="progressiveHelp"
          track-name="modalHelp"
          track-metadata-goal="regionalURL">REGION_ID</a>.r.appspot.com/push-handlers/receive_messages?token=*YOUR_TOKEN* \
        --ack-deadline=10

    # Your service agent
    # `service-{PROJECT_NUMBER}@gcp-sa-pubsub.` needs to have the
    # `iam.serviceAccountTokenCreator` role.
    PUBSUB_SERVICE_ACCOUNT="service-${PROJECT_NUMBER}@gcp-sa-pubsub."
    gcloud projects add-iam-policy-binding ${PROJECT_ID} \
        --member="serviceAccount:${PUBSUB_SERVICE_ACCOUNT}"\
        --role='roles/iam.serviceAccountTokenCreator'
```

    Replace `YOUR-SERVICE-ACCOUNT-EMAIL` with your [service account](https://cloud.google.com/appengine/docs/flexible/configure-service-accounts) email.

to verify requests.

    To use {{pubsub_name}} with authentication, create another subscription:

```sh
# Configure the push subscription
    gcloud pubsub subscriptions create *YOUR_SUBSCRIPTION_NAME* \
        --topic=*YOUR_TOPIC_NAME* \
        --push-auth-service-account=*YOUR-SERVICE-ACCOUNT-EMAIL*\
        --push-auth-token-audience=*OPTIONAL_AUDIENCE_OVERRIDE*\
        --push-endpoint=https://*YOUR_PROJECT_ID*.<a href="#pubsub-urls"
          style="border-bottom: 1px dotted #999" class="devsite-dialog-button"
          data-modal-dialog-id="regional_url" track-type="progressiveHelp"
          track-name="modalHelp"
          track-metadata-goal="regionalURL">REGION_ID</a>.r.appspot.com/push-handlers/receive_messages?token=*YOUR_TOKEN* \
        --ack-deadline=10

    # Your service agent
    # `service-{PROJECT_NUMBER}@gcp-sa-pubsub.` needs to have the
    # `iam.serviceAccountTokenCreator` role.
    PUBSUB_SERVICE_ACCOUNT="service-${PROJECT_NUMBER}@gcp-sa-pubsub."
    gcloud projects add-iam-policy-binding ${PROJECT_ID} \
        --member="serviceAccount:${PUBSUB_SERVICE_ACCOUNT}"\
        --role='roles/iam.serviceAccountTokenCreator'
```

    Replace `YOUR-SERVICE-ACCOUNT-EMAIL` with your [service account](https://cloud.google.com/appengine/docs/flexible/configure-service-accounts) email.

to verify requests.

    To use {{pubsub_name}} with authentication, create another subscription:

```sh
# Configure the push subscription
    gcloud pubsub subscriptions create *YOUR_SUBSCRIPTION_NAME* \
        --topic=*YOUR_TOPIC_NAME* \
        --push-auth-service-account=*YOUR-SERVICE-ACCOUNT-EMAIL*\
        --push-auth-token-audience=*OPTIONAL_AUDIENCE_OVERRIDE*\
        --push-endpoint=https://*YOUR_PROJECT_ID*.<a href="#pubsub-urls"
          style="border-bottom: 1px dotted #999" class="devsite-dialog-button"
          data-modal-dialog-id="regional_url" track-type="progressiveHelp"
          track-name="modalHelp"
          track-metadata-goal="regionalURL">REGION_ID</a>.r.appspot.com/push-handlers/receive_messages?token=*YOUR_TOKEN* \
        --ack-deadline=10

    # Your service agent
    # `service-{PROJECT_NUMBER}@gcp-sa-pubsub.` needs to have the
    # `iam.serviceAccountTokenCreator` role.
    PUBSUB_SERVICE_ACCOUNT="service-${PROJECT_NUMBER}@gcp-sa-pubsub."
    gcloud projects add-iam-policy-binding ${PROJECT_ID} \
        --member="serviceAccount:${PUBSUB_SERVICE_ACCOUNT}"\
        --role='roles/iam.serviceAccountTokenCreator'
```

    Replace `YOUR-SERVICE-ACCOUNT-EMAIL` with your [service account](https://cloud.google.com/appengine/docs/flexible/configure-service-accounts) email.

to verify requests.

    To use {{pubsub_name}} with authentication, create another subscription:

```sh
# Configure the push subscription
    gcloud pubsub subscriptions create *YOUR_SUBSCRIPTION_NAME* \
        --topic=*YOUR_TOPIC_NAME* \
        --push-auth-service-account=*YOUR-SERVICE-ACCOUNT-EMAIL*\
        --push-auth-token-audience=*OPTIONAL_AUDIENCE_OVERRIDE*\
        --push-endpoint=https://*YOUR_PROJECT_ID*.<a href="#pubsub-urls"
          style="border-bottom: 1px dotted #999" class="devsite-dialog-button"
          data-modal-dialog-id="regional_url" track-type="progressiveHelp"
          track-name="modalHelp"
          track-metadata-goal="regionalURL">REGION_ID</a>.r.appspot.com/push-handlers/receive_messages?token=*YOUR_TOKEN* \
        --ack-deadline=10

    # Your service agent
    # `service-{PROJECT_NUMBER}@gcp-sa-pubsub.` needs to have the
    # `iam.serviceAccountTokenCreator` role.
    PUBSUB_SERVICE_ACCOUNT="service-${PROJECT_NUMBER}@gcp-sa-pubsub."
    gcloud projects add-iam-policy-binding ${PROJECT_ID} \
        --member="serviceAccount:${PUBSUB_SERVICE_ACCOUNT}"\
        --role='roles/iam.serviceAccountTokenCreator'
```

    Replace `YOUR-SERVICE-ACCOUNT-EMAIL` with your [service account](https://cloud.google.com/appengine/docs/flexible/configure-service-accounts) email.

### Setting environment variables

*   **Java:**

    Edit the `app.yaml` file to set the environment variables for your topic and
    verification token:

        env_variables:
          PUBSUB_TOPIC: <your-topic-name>
          PUBSUB_VERIFICATION_TOKEN: <your-verification-token>

## Code review

The sample app uses the [{{pubsub_name}} Client
Library](https://cloud.google.com/pubsub/docs/reference/libraries).

*   **Java:**

    No example available for this runtime.

    Note that a Java demo app is available in the
    [flexible environment](https://cloud.google.com/appengine/docs/flexible/writing-and-responding-to-pub-sub-messages?tab=java).

## Running the sample locally

When running locally, you can use the gcloud CLI to provide authentication to
use Google Cloud APIs. Assuming you set up your environment as described in
[Prerequisites](#prerequisites), you have already run the `gcloud init` command,
which provides this authentication.

*   **Java:**

    Set environment variables before starting your application:

        export PUBSUB_VERIFICATION_TOKEN=[your-verification-token]
        export PUBSUB_TOPIC=[your-topic]

    To run your application locally, use the development tools that you
    usually use.

If you have installed the gcloud CLI, you should already have Python 2.7
installed, typically in `C:\python27_x64\` (for 64-bit systems). Use PowerShell
to run your Python packages.

<ol>
    <li>Locate your installation of
      <a href="https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-windows" target="_blank">PowerShell</a>.
    </li>

    <li>Right-click on the shortcut to PowerShell and start it as an administrator.</li>

    <li>
      Try running the `python` command. If it's not found,
      add your Python folder to your environment's `PATH`.

```sh
$env:Path += ";C:\python27_x64\"
```

    </li>

    <li>If you don't have
        <a href="https://virtualenv.pypa.io/en/latest/" target="_blank">virtualenv</a>, install it
        system-wide using <a href="http://www.pip-installer.org/" target="_blank">`pip`</a>:

```sh
python -m pip install virtualenv
```

     </li>

    <li>Create an
      <a href="/python/docs/setup#installing_and_using_virtualenv">isolated Python environment</a>.

```sh
`python -m virtualenv env`
`. env\Scripts\activate`
```

```sh
`python -m venv env`
`.\env\Scripts\activate`
```

       At the end of the tutorial, you can exit your `virtualenv`
       by typing `deactivate`.
    </li>
     <li>Navigate to your project directory and install dependencies. If you're not in the directory
       that contains the sample code, navigate to the directory that contains the
       `hello_world` sample code. Then, install dependencies:

```sh
<code>cd *YOUR_SAMPLE_CODE_DIR*</code>
`python -m pip install -t lib -r requirements.txt`
```

     </li>

    <li>Run the application:

```sh
python main.py
```

       </li>
       <li>In your web browser, enter the following address:

```sh
http://localhost:8080
```

       </li>

</ol>
</section>
</div>

    Then set environment variables before starting your application:

        export GOOGLE_CLOUD_PROJECT=[your-project-id]
        export PUBSUB_VERIFICATION_TOKEN=[your-verification-token]
        export PUBSUB_TOPIC=[your-topic]
        python main.py

### Simulating push notifications

The application can send messages locally, but it is not able to receive push
messages locally. You can, however, simulate a push message by making an HTTP
request to the local push notification endpoint. The sample includes the file
`sample_message.json`.

*   **Java:**

    You can use `curl` or
    a [`httpie`](https://github.com/jkbrzt/httpie) client to
    send an HTTP `POST` request:

        curl -H "Content-Type: application/json" -i --data @sample_message.json "localhost:8080/push-handlers/receive_messages?token=[your-token]"

    Or

        http POST ":8080/push-handlers/receive_messages?token=[your-token]" < sample_message.json

    After the request completes, you can refresh `localhost:8080` and see the
    message in the list of received messages.

## Running on App Engine

To deploy the demo app to App Engine using the `gcloud` command-line tool:

*   **Java:**

    Run the `gcloud` command from the directory where your `app.yaml` file is
    located:

        gcloud app deploy

    To deploy your app using Maven, run the following:

```
mvn package appengine:deploy -Dapp.deploy.projectId=*PROJECT_ID*
```

Replace *PROJECT_ID* with the ID of your Google Cloud project. If your `pom.xml`
file already

<a href="/appengine/docs/standard/java-gen2/maven-reference#appenginedeploy">specifies your
project ID</a> , you don't need to include the `-Dapp.deploy.projectId` property
in the command you run.

You can now access the application at
<code>https://*PROJECT_ID*.<var><a href="#appengine-urls"
      style="border-bottom: 1px dotted #999" class="devsite-dialog-button"
      data-modal-dialog-id="regional_url" track-type="progressiveHelp"
      track-name="modalHelp"
      track-metadata-goal="regionalURL">REGION_ID</a></var>.r.appspot.com</code>.
You can use the form to submit messages, but there's no guarantee of which
instance of your application will receive the notification. You can send
multiple messages and refresh the page to see the received message.
