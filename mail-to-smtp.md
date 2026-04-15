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

<meta name="keywords" value="docType:Guide" />
<meta name="gae_var" data-key="docType" data-value="how-to">

# Migrate from the App Engine Mail API to an SMTP-based service

To improve email security and ensure reliable, high-volume email delivery,
migrate from the [legacy Mail API](standard/services/mail/index.md) to a
standard third-party email provider service that uses the Simple Mail Transfer
Protocol (SMTP), such as [SendGrid](https://sendgrid.com/),
[Mailgun](https://www.mailgun.com/), or [Mailjet](https://www.mailjet.com/).

This guide describes the process for migrating outbound email services from the
Mail API to an SMTP-based email service. You can apply these instructions to
migrate to any SMTP-based third-party email provider, or use another [supported
runtime](standard/lifecycle/support-schedule.md). This guide doesn't provide
steps for migrating inbound messaging that uses a third-party alternative.

The SMTP standard offers the following benefits over the legacy App Engine Mail
API:

*   SMTP-based services provide improved email delivery by reducing the
    likelihood of emails being marked as spam.

*   With SMTP-based services, you can access detailed analytics reports on email
    opens, clicks, and bounces. These reports provide useful information about
    how users interact with your emails.

*   You have complete control over your sender reputation and email
    authentication.

*   Increased daily send limits compared to the legacy Mail API with access to
    advanced features like A/B testing, segmentation, and templating.

## Overview of the migration process

The migration process includes the following steps:

1.  [Set up the SMTP-based email service](#set-up-email-service) to get your
    SMTP credentials.
1.  [Verify your sender identity](#verify-identity) to authenticate with your
    domain or email address.
1.  [Configure your source files](#configure) with your SMTP credentials and
    sending method, and then deploy your application.
1.  [Test your application](#test) to check your email functionality.

## Set up the SMTP-based email service

Set up an account with a standard third-party email provider that uses SMTP,
such as SendGrid, Mailgun, or Mailjet and retrieve the following information
from your chosen provider:

*   **SMTP Host**: The SMTP server address used for sending mail. For example,
    `smtp.sendgrid.net` or `example.mailjet.com`.

*   **Port**: The port number for the connection. For example `587` for TLS
    encryption.

*   **Username**: Your account's SMTP login username.

*   **Password or API Key**: Your account's password or an API key, which acts
    as the password for the SMTP connection. For some providers like SendGrid,
    the username is a fixed value like `apikey`, and the API key is used as
    the password.

## Verify your sender identity

To prevent spam, all email services require you to verify that you are the owner
of the email address or domain you are sending emails from. This step often
involves adding specific DNS details, such as `CNAME` records to your domain
host's DNS management page.

Follow your provider's instructions to verify your sender identity before
proceeding with the application configuration.

To add DNS records to your domain host, follow these steps:

1. Sign in to your DNS provider service.
1. Navigate to the DNS management page for your domain.
1. Add the CNAME records exactly as provided by your email service provider. For each record,
do the following:

* In the **Name** or **Host** field, enter the host details. * In the **Points**
or **Value** field, enter the value.

DNS changes might take a few hours to become active. If your verification fails,
wait for some time, and try again.

## Configure your source files

To include the SMTP functionality, follow these steps:

1. Run the following command to install Maven:

    ```none
    sudo apt install maven
    ```

1. Add the following code in your `pom.xml` file to switch to the SMTP service:

1. Add the version for the `appengine-api-1.0-sdk` dependency:

     ```xml
      <dependency>
        <groupId>com.google.appengine</groupId>
        <artifactId>appengine-api-1.0-sdk</artifactId>
        <version>5.0.0</version>
      </dependency>
     ```
1. Update your project ID:

      ```xml
        <configuration>
          <deploy.projectId>*PROJECT-ID*</deploy.projectId>
          <deploy.version>1</deploy.version>
        </configuration>
      ```
Replace *PROJECT-ID* with your Google Cloud project ID.

1. Add the following environment variables in your `appengine-web.xml` file to
include your SMTP sender configurations:

    ```xml
    ...
    <runtime>*RUNTIME*</runtime>
    <service>default</service>
    <threadsafe>true</threadsafe>
    <app-engine-apis>true</app-engine-apis>
    <env-variables>
    <!-- This is the master switch to enable the SMTP service.-->
    <env-var name="APPENGINE_USE_SMTP_MAIL_SERVICE" value="true" />
    <!-- SMTP Server Configuration -->
    <!-- The server address from your mail provider.-->
    <env-var name="APPENGINE_SMTP_HOST" value="*SMTP_HOST*" />
    <!-- The recommended port for TLS connections. -->
    <env-var name="APPENGINE_SMTP_PORT" value="587" />
    <!-- The username for your SMTP login. -->
    <env-var name="APPENGINE_SMTP_USER" value="*SMTP_USER*" />
    <!-- The API key or password -->
    <env-var name="APPENGINE_SMTP_PASSWORD" value="*SMTP_PASSWORD*" />
    <!--  Use TLS for a secure connection. -->
    <env-var name="APPENGINE_SMTP_USE_TLS" value="true" />
    </env-variables>
    ...
    </appengine-web-app>
```

Replace the following:

* *RUNTIME*: a [supported](standard/lifecycle/support-schedule.md#java)
Java runtime version. * *SMTP_HOST*: the SMTP host address. For
example, `smtp.sendgrid.net` or `example.mailjet.com`. * *SMTP_USER*:
your account's SMTP login username. For example, `apiKey`. *
*SMTP_PASSWORD*: the password or API key you obtained from your
third-party email provider. For improved security, we recommend that you use the
[{{secret_manager_name}}](https://cloud.google.com/secret-manager/docs/overview) to store your API key
instead of placing it in the `appengine-web.xml` file.

1. Run the following command to deploy your application:

    ```none
    mvn package appengine:deploy
    ```

## Test your application

Migration is successful if you are able to [deploy your
app](testing-and-deploying-your-app.md#deploying_your_application) without
errors. To verify that your mail service is working, follow these steps:

1.  Trigger the part of your application that sends an email.
1.  [Check the {{logs_explorer}}](https://cloud.google.com/appengine/docs/standard/writing-application-logs?tab=java#view_logs) to make sure there are no errors related to the API calls or the SMTP connection attempt.
1.  Sign in to your third-party email provider's account (e.g., Mailgun, Mailjet, SendGrid) and check their Activity Feed, Logs, or Delivery Dashboard. Your test email should appear in the feed with a delivery status marked as `Processed`, `Delivered`, or similar.

## What's next

* [Create and access a secret using {{secret_manager_name}}](https://cloud.google.com/secret-manager/docs/create-secret-quickstart).
* [Migrate off of legacy bundled services](https://cloud.google.com/appengine/docs/standard/java-gen2/migrating-services).
