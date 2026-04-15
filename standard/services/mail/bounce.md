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

# Receiving bounce notification

In order to receive email bounce notifications, you need to configure your app
to enable email notification and you need to create a handler to handle those
incoming notifications.

## Configuring your application for email bounce notification

By default, applications do not receive bounce notifications for email that
could not be delivered. To enable the incoming bounce notification service, you
must modify your application `appengine-web.xml` and `web.xml` configuration
files.

Modify `appengine-web.xml`by adding an `inbound-services` section to enable the
incoming bounce service:

[View `appengine-web.xml` on GitHub (region:
handle_incoming_mail)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/mail/src/main/webapp/WEB-INF/appengine-web.xml)

Modify `web.xml` by mapping the bounce URL `/_ah/bounce` to your bounce handling
servlet, as follows:

[View `web.xml` on GitHub (region:
bounced_mail_servlet)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/mail/src/main/webapp/WEB-INF/web.xml)

There are two parts to the configuration. First, you need to enable
notification. Second, you need to set the mapping between `/_ah/bounce` and your
bounce handler, so App Engine knows where to POST the notification data. To
configure your app to receive bounced email notifications:

* Add the following to your `app.yaml` file to enable notification:

``` inbound_services:
      - mail_bounce
```

* Also in `app.yaml`, declare a mapping between `/_ah/bounce` and the bounce
notification handler in your code, for example:

``` - url: /_ah/bounce
    script: _go_app
    login: admin
```

``` - url: /_ah/bounce
    script: handle_bounced_email.php
    login: admin
```

## Handling bounce notifications

The JavaMail API includes the [`BounceNotificationParser
class`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/mail/BounceNotificationParser.html),
which you use to parse incoming bounce notifications, as shown here:

[View `BounceHandlerServlet.java` on GitHub (region:
bounce_handler_servlet)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/mail/src/main/java/com/example/appengine/mail/BounceHandlerServlet.java)

In your app, you'll need to supply bounce handler code to receive and process
the notifications.

The bounce notification will be sent to your app as a POST request to
`/_ah/bounce`. Information about the bounce will be form-encoded in the body of
the request.

A [bounce notification](http://en.wikipedia.org/wiki/Bounce_message) is an
automated message from an email system that there's been a problem with message
delivery.  In your app, you'll need to create bounce handler code to receive and
process these notifications.

To see examples of how to handle bounce notifications with PHP, download the
[code samples](storage/browser/php7x-wormhole-api-samples).

Learn more about the migration considerations for the Mail API in the [Accessing
legacy bundled services for
PHP](https://cloud.google.com/appengine/docs/standard/php-gen2/services/access#mail)
guide.

A [bounce notification](http://en.wikipedia.org/wiki/Bounce_message) is an
automated message from an email system that there's been a problem with message
delivery.  In your app, you'll need to create bounce handler code to receive and
process these notifications.

One way to write a bounce handler is to use the
[`BounceNotificationHandler`](https://cloud.google.com/appengine/docs/standard/python3/services/mail#receiving_bounce_notifications)
convenience class. If you go this route, you'll need to override its `receive()`
method, which is called with an argument of the
[`BounceNotification`](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/mail/BounceNotification)
class. Whether you use the `BounceNotificationHandler` convenience class or not,
you do need to use `BounceNotification` to parse the bounce notifications.

Here is a sample bounce handler that uses the `BounceNotificationHandler`
convenience class:

Learn more about the migration considerations for Mail API in the [Mail
handlers](https://cloud.google.com/appengine/docs/standard/python3/services/mail)
guide.
