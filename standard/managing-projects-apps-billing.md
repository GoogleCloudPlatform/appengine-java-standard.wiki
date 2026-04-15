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

# Setting up your Google Cloud project for App Engine

A Google Cloud project contains your App Engine application as well as other
Google Cloud resources.

You can perform all of your administrative tasks from the gcloud CLI and the App
Engine Admin API, including the common tasks covered in this topic.

Before you can [deploy your apps](../testing-and-deploying-your-app.md) to the
App Engine standard environment, you typically need to create or set up the
following:

1. [A Google Cloud project](#create)
1. [An App Engine application](#create)
1. [A billing account](#billing)

## Creating a project and application

You can select or create a new Google Cloud project and App Engine application
to create and manage a collection of settings, credentials, and your app's
metadata. App Engine requires all projects to enable billing, but you will only
be charged if a project exceeds its [free quota](quotas.md).

Only the [Owner role](../access-control.md) has privileges to create an App
Engine application in a Google Cloud project and that application must exist
before any other account can perform tasks on that application. For example, the
App Engine application must be created before an account with the App Engine
Deployer role can deploy an app using a service account.

Important: Each Google Cloud project can contain only a single App Engine
application, and once created you cannot change the [location](../locations.md)
of your App Engine application.

* {gcloud}

    After installing
    [gcloud CLI](setting-up-environment.md),
    an account with the Google Cloud project Owner role can run the following
    `gcloud` commands to create a Google Cloud project and App Engine
    application:

    1. Run the following command to create a Google Cloud project:

```sh
<a
        href="/sdk/gcloud/reference/projects/create">gcloud projects create</a> *PROJECT_ID*
```

       Replace *PROJECT_ID* with the Google Cloud project ID.

    1. Run the following command to select a region and create an
       App Engine application:

```sh
<a
        href="/sdk/gcloud/reference/app/create">gcloud app create</a>
```

         <a href="#server-location" style="border-bottom: 1px dotted #999"
         class="devsite-dialog-button"
         data-modal-dialog-id="modal-dialog">
         More information about App Engine locations<i
         class="material-icons">help_outline</i></a>

    1. Enable billing in the Billing page of the Google Cloud console, see
      [Enabling billing](#billing) for details.

> **Note:** **Tips:**
>       <ul>
>       <li>If you deploy your apps with the <a
>         href="/sdk/gcloud/reference/app/deploy">`gcloud app deploy`
>         </a> command, the gcloud CLI will ensure that your
>         Google Cloud project includes an App Engine application and
>         prompt you to select a region when needed.</li>
>       <li>To check if an App Engine application exists in your
>         Google Cloud project, you can run the
>         <a href="/sdk/gcloud/reference/app/describe">
>         `gcloud app describe`</a> command.
>       </li>
>       </ul>

* {API}

    To programmatically create a Google Cloud project and App Engine
    application, you use both the {{crmapi_name}} and {{gaeapi_name}}:

    1. To create a Google Cloud project, see [Creating a New
    Project](https://cloud.google.com/resource-manager/docs/creating-project).

    1. To create an App Engine application, see [Creating App
    Engine Applications](https://cloud.google.com/appengine/docs/admin-api/creating-an-application).

    1. Enable billing in the Billing page of the Google Cloud console, see
      [Enabling billing](#billing) for details.

* {Console}

    Note: This is not applicable to Python.

    To create a Google Cloud project and App Engine
    application with billing enabled:

    1. Go to the App Engine page:

        [Go to App Engine](projectselector/appengine/create?st=true)

    1. Select or create a Google Cloud project.

    1. In the **Create App** page,
       select a region, service account, and enable billing:

        1. Select a region to specify where you want to your App Engine
           application located.</br>
           <a href="#server-location" style="border-bottom: 1px dotted #999"
           class="devsite-dialog-button"
           data-modal-dialog-id="modal-dialog">
           More information about App Engine locations<i
           class="material-icons">help_outline</i></a>
        1.  Select a [service account](configure-service-accounts.md)
            for your app from **Identity and API access**.
        1. Select or create a billing account to enable billing in your project.

    After the App Engine application is created in your project, the **Dashboard** page opens.

## Enabling billing

To deploy your apps, you must enable billing. Your account will not be charged
if you stay within your [free quota](quotas.md). If your application needs
resources that exceed the free quota, you will be charged for the additional
usage.

If you have a billing account when you create a Google Cloud project, then
billing is automatically enabled on that project.

To enable billing on a Google Cloud project:

1. In the Google Cloud console, go to the Billing page:

    [Go to Billing](projectselector/billing)

1. Select or create a Google Cloud project.

1. Depending on if a billing account exists or if the selected
Google Cloud project is associated with an account, the Billing page displays
one of the following:

    * If billing is already enabled for the selected Google Cloud project,
      then the details about the billing account are listed.

    * If no billing account exists, you are prompted to create a billing account
      and associate it with the selected Google Cloud project.

    * If a billing account exists, you are prompted to enable billing if the
      selected Google Cloud project is not already associated with a billing
      account. You can also click **Cancel** and then click
      **Create account** to create and associate a new billing account.

After you enable billing, there is no limit to the amount that you might be
charged. To gain more control over your application's costs, you can [create a
budget and set alerts](#creating_budgets_and_setting_alerts).

## Managing billing

Use the Billing page to manage your billing accounts:

1. Go to the Billing page in the Google Cloud console:

    [Go to Billing](billing)

1. Select the account that you want to manage and then navigate to the
corresponding page to perform the following management tasks:

    * See an overview of your billing account, make payments, and add billing
      account administrators from the **Overview** page.
    * [Create budgets and alerts](#creating_budgets_and_setting_alerts) on the
      **Budgets & alerts** page.
    * View your transaction history and download invoices from the
      **Transactions** page.
    * Export your billing data to a {{bigquery_name_short}} Dataset from the
      **Billing export** page.
    * Configure your payment account and contacts on the **Payment settings**
      page.
    * Set the method of payment on the **Payment method** page.

For more information about billing, see the
[Pricing](https://cloud.google.com/appengine/pricing#managing) page.

## Creating budgets and setting alerts

You can create a budget for a Google Cloud project to avoid surprises on your
bill and monitor all of your Google Cloud charges from one place. With a budget,
you can create alerts that send emails to your billing administrators when
charges exceed a certain amount.

To create a budget and set alerts in a Google Cloud project:

1. In the Google Cloud console, go to the Billing page:

    [Go to Billing](billing)

1. Click the billing account for which you want to create a budget.

1. Click **Budgets & alerts** and then **Create budget** to begin creating a
budget for your Google Cloud project.

1. Define your budget in the **Set budget** section and then specify the
percentages for which you want to receive email alerts in the following **Set
budget alerts** section.

1. Click **Save** to set the budget and enable alerts for your
Google Cloud project. If you have multiple Google Cloud projects, you must
individually set budgets and alerts in each project.

## Setting project ID for a project

You can specify the project ID in a few different ways:

* By using `gcloud init` when you install the gcloud CLI. To view the
default project ID of the gcloud CLI, run `gcloud config list`.
* By using the `gcloud config set project [YOUR_PROJECT_ID]` command to set
the default project ID of the gcloud CLI.
* By using the `--project` flag when you deploy your app, for example:
`gcloud app deploy --project [YOUR_PROJECT_ID]`

If you use the Java runtime, you can specify the project ID during deployment
using the [Google Cloud plugin for
IntelliJ](https://cloud.google.com/tools/intellij/docs/deploy-flex).

## Disabling an application

Disable an App Engine application to stop your app from running instances and
serving requests. No data loss will occur when you disable your app, nor will
any configuration settings change. Simply re-enable your App Engine application
to startup instances and continue serving the traffic to your app.

Your app's resources in both the standard and flexible environment are disabled
and therefore, won't incur charges. However, billing charges can still occur for
the other services in your Google Cloud project, for example you can still incur
storage charges for your stored data.

If your app is actively processing a request, it will continue to complete that
task and can take up to an hour before your app is completely disabled.

To disable an App Engine application:

1. Go to the Application settings page:

      [Go to Application settings](appengine/settings)

1. Click **Disable application** and then follow the prompts.

When you want your app to continue serving requests, enable the App Engine
application by returning to the same *Application settings* page and then
clicking **Enable application**.

Disabling your application stops all serving requests, but your data and state
are retained. You will still be billed for applicable charges already incurred
or charges for other services running in your project, such as Cloud SQL. To
release all the resources used within the project, shut down your project.

## Shutting down a project

You can disable billing and release all the Google Cloud resources that are
being used in your Google Cloud project by shutting down that project.

* {gcloud}

    After installing the [gcloud CLI](https://cloud.google.com/sdk/docs/install), you run the following
    `gcloud` command to shut down a Google Cloud project:

```sh
<a
    href="/sdk/gcloud/reference/projects/delete">gcloud projects delete</a> *PROJECT_ID*
```

    Replace *PROJECT_ID* with the Google Cloud project ID.

* {API}

    To programmatically shut down your Google Cloud project, see
    [Shutting Down a Project](https://cloud.google.com/resource-manager/docs/shutting-down-projects) in
    the {{crmapi_name}}.

* {Console}

    To shut down a Google Cloud project using the Google Cloud console:

    1. Go to the Projects page:

        [Go to Projects](iam-admin/projects)

    1. Select the Google Cloud project that you want to shut down, then
       click <i class="material-icons" aria-hidden="true">delete</i>.

    For more information about managing your Google Cloud projects, see
    [Cloud Resource Manager: creating, shutting down, and restoring
    projects](https://cloud.google.com/resource-manager/docs/creating-managing-projects).
