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

To authenticate users in Google Cloud applications, Google offers the following
methods:

|Authentication Service   |Purpose   |
|---|---|
|[Firebase Authentication](#firebase-authentication)  | Provides multiple user authentication options including with Google, Facebook, and Twitter.  It also supports the largest number of users while maintaining the smallest amount of code.|
|[Google Sign-In](#google-sign-in)   |Google Sign-In provides Gmail and {{g_suite_name}} account sign-in along with support for one-time passwords (OTP).  It's the easiest method of supporting Google-only accounts, or supporting Google accounts in an existing sign-in system.   |
|[OAuth 2.0 and OpenID Connect](#oauth-open-id-connect)  |OpenID Connect lets you handle and use authentication tokens from the ground up with the most customization.    |
|[Google Cloud Identity Platform](#identity-platform) |Identity Platform is a customer identity and access management (CIAM) platform that helps organizations add identity and access management functionality to their applications. This option is ideal for users who want to be their own identity provider.
|[Users API](#users-api)  | The Users API is one of the App Engine that is used for authenticating Google and {{g_suite_name_short}} accounts.
:                         : This built-in API is only available in App Engine.
:
|[Identity-Aware Proxy (IAP)](#iap)  |  IAP lets you control access to your App Engine services, before requests reach your application resources. IAP lets you establish a central authorization layer for applications, and works with [signed headers](/iap/docs/signed-headers-howto) or the App Engine [Users API](/appengine/docs/legacy/standard/java/users) to secure your app.
:                         : Unlike the other authentication services in this
table, IAP performs authentication before your app can be reached. The other
options on this page, implement authentication in your app.

## Firebase Authentication

[Firebase Authentication](https://firebase.google.com/docs/auth/) gives you a
robust, secure authentication system-in-a-box that helps you do sign in with any
account your users want to use. Firebase Authentication supports password
authentication in addition to federated sign-in with Google, Facebook, Twitter,
and more, allowing you to easily scale your authentication system as you grow on
desktop and mobile.

Firebase Authentication is the easiest way to set up user authentication for a
Google App Engine app.  To learn more about Firebase Authentication, try the
following:

+ [Firebase Web Tutorial](https://codelabs.developers.google.com/codelabs/firebase-web/)
highlights how to use Firebase on a website, including user sign-in with Google
as the Identity Provider.

+ [Firebase Quickstart Apps](https://firebase.google.com/docs/samples/) show
how to integrate Firebase across platforms, using both federated sign-in and
username/password sign-in examples. Samples demonstrate Firebase Authentication
using the [JavaScript
SDK](https://github.com/firebase/quickstart-js/tree/master/auth) as well as on
[iOS](https://github.com/firebase/quickstart-ios/tree/master/authentication) and
[Android](https://github.com/firebase/quickstart-android/tree/master/auth).

## Google Sign-In

If you want to provide a Google login button for your website or app, or you're
using {{g_suite_admin_name}} for your domain and you want to authenticate users
based on that login, you can use [Google
Sign-in](https://developers.google.com/identity/), which is our sign-in client
library built on the OAuth 2.0 and OpenID Connect protocols.

Google Sign-In is available for [Web
Apps](https://developers.google.com/identity/gsi/web/guides/overview),
[iOS](https://developers.google.com/identity/sign-in/ios/), and
[Android](https://developers.google.com/identity/sign-in/android/).

## OAuth 2.0 and OpenID Connect

Google Sign-in is based on Google's OAuth 2.0 implementation, which conforms to
the [OpenID Connect specification](http://openid.net/connect/), and is [OpenID
Certified](http://openid.net/certification/).

OpenID Connect is an identity layer on top of the OAuth 2.0 protocol, and your
app can use it to [retrieve user profile
information](https://developers.google.com/identity/protocols/OpenIDConnect#obtaininguserprofileinformation).

## {{cicp_name}}

[{{cicp_name}}](https://cloud.google.com/identity-platform) provides a drop-in,
customizable identity and authentication service for user sign-up and sign-in.
Identity Platform supports multiple authentication methods (SAML, OIDC,
email/password, social, phone, and custom auth) to provide flexible integration
options for any identity solution. {{cicp_name_short}} is built on Google
Cloud's global scale, performance, network, and security, and comes with an
enterprise-grade support and SLA to meet the demands of virtually any app or
service.

Identity Platform offers its own user identity system. If you're already using
{{g_suite_name}} for your domain and want to authenticate users based on that
login, you should use [Google Sign-In](#google_sign-in).

To learn about integrating {{cicp_name_short}} with App Engine, try the how-to
guide for [signing in users on App
Engine](https://cloud.google.com/identity-platform/docs/web/app-engine).

## Users API

The Users API allows an application to perform the following tasks:

* Detect whether the current user is signed in. * Redirect the user to the
appropriate sign-in page to sign in. * Request the user create a new Google
account if they don't have one already.

While a user is signed in to the application, the app can access the user's
email address. The app can also detect whether the current user is an
administrator, making it easy to implement admin-only areas of the app.

More information is available on the [Users API overview](../users).

## Identity-Aware Proxy (IAP)

IAP protects and secures your application by adding an authentication and
authorization layer in front of your resources, for inbound external requests.
IAP doesn't protect against activity within a project, such as another App
Engine service inside the same project. Users who are not authorized access to
your app can't have access to reach your App Engine app.

IAP-protected services or applications, can only be accessed by
[principals](/iam/docs/overview#concepts_related_identity) which have the
correct [Identity and Access Management (IAM)
role](/iam/docs/understanding-roles). When a user tries to access an IAP-secured
resource, IAP performs authentication and authorization checks for you. Learn
how IAP secures your application resources on the [IAP
overview](/iap/docs/concepts-overview).

You can enable IAP for your whole app, or for specific services or versions of
your app. See the [IAP quickstart](/iap/docs/authenticate-users-google-accounts)
to learn how to configure IAP for your App Engine resources.

