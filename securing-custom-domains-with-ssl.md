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

App Engine SSL support offers globally distributed SSL endpoints and built-in
load balancing to serve your app securely, reliably, and quickly to a worldwide
audience.

By default, HTTPS connections on your custom domain are enabled automatically
using managed SSL certificates. After [mapping a custom domain to your
application and updating your DNS
records](/appengine/docs/standard/mapping-custom-domains), App Engine provisions
a managed SSL certificate, renews the certificate, and revokes it when you
remove the custom domain from your application.

## Before you begin

* Make sure you have already [set up your custom
domain](/appengine/docs/legacy/standard/java/mapping-custom-domains) in your App
Engine project.

* {{gclb_ssl}}

Note: These instructions describe using the Google Cloud console to secure
custom domains. If you prefer, you can use [gcloud
commands](/sdk/gcloud/reference/app/domain-mappings) or the [Admin
API](/appengine/docs/admin-api/reference/rest/v1/apps.domainMappings).

## Verify a managed certificate

After you [set up your custom domain and update the DNS
records](/appengine/docs/legacy/standard/java/mapping-custom-domains), a managed
SSL certificate is automatically provided within a few minutes. Selection of the
certificate authority is automatic; the managed certificate is signed either by
Google Trust Services (GTS) or [Let's Encrypt](https://letsencrypt.org/).

To verify that the certificate was provisioned:

<ol>
<li>

      In the Google Cloud console, go to
      **App Engine** > **Settings** > **Custom Domains**:

      <a href="https://console.cloud.google.com/appengine/settings/domains"
         target="console" class="button button-primary" track-type="tasks"
         track-name="consoleLink" track-metadata-position="body"
         track-metadata-end-goal="addCustomDomain">Go to Custom Domains</a>

</li> <li>

      The **SSL security** displays as **Google-managed**.

</li>
</ol>

## Troubleshoot managed SSL certificates

* You might need to [update the DNS records for your custom domain](/appengine/docs/legacy/standard/java/mapping-custom-domains/#dns_update)
to verify your domain name. App Engine cannot provision certificates for
unverified domains.

* You can check the status of your certificate with the Admin API by using an
[AuthorizedCertificate.GET
request](/appengine/docs/admin-api/reference/rest/v1beta/apps.authorizedCertificates/get).

* If a managed certificate has not been provisioned because the DNS records
are not available, the
[`ManagedCertificate.ManagementStatus`](/appengine/docs/admin-api/reference/rest/v1beta/apps.authorizedCertificates#managementstatus)
field might be `FAILED_RETRYING_NOT_VISIBLE`. Verify that your DNS records are
up to date, wait a few minutes, then try again. It can take up to 24 hours for
DNS records to become available.

* If the status is `FAILED_PERMANENT`, then all renewal attempts have failed.
Check your DNS settings then update your custom domain mapping by following the
steps to [update to managed SSL
certificates](#upgrading_to_managed_ssl_certificates).

## Upgrade to managed SSL certificates

Before you upgrade to Google-managed SSL certificates, note that managed
certificates **do not support** wildcard mappings.

If you are using subdomains and the certificate is issued by Let's Encrypt,
there is a limit of [50 managed
certificates](https://letsencrypt.org/docs/rate-limits/) per week for each base
domain. If you encounter the limit, App Engine keeps trying to issue managed
certificates until all requests have been fulfilled.

To move from your own SSL certificates to Google-managed SSL certificates, or to
add managed SSL certificates to an existing app with a custom domain, update
your domain mapping:

<ol>
<li>

      In the Google Cloud console, go to
      **App Engine** > **Settings** > **Custom Domains**:

      <a href="https://console.cloud.google.com/appengine/settings/domains"
      target="console" class="button button-primary" track-type="tasks"
      track-name="consoleLink" track-metadata-position="body"
      track-metadata-end-goal="addCustomDomain">Go to Custom Domains</a>

</li> <li>

      Select the domain you want to secure, and click <b>Enable managed
      security</b>.

</li>
</ol>

## Disable managed SSL certificates

To disable managed SSL certificates:

<ol>
<li>

      In the Google Cloud console, go to
      **App Engine** > **Settings** > **Custom Domains**:

      <a href="https://console.cloud.google.com/appengine/settings/domains"
      target="console" class="button button-primary" track-type="tasks"
      track-name="consoleLink" track-metadata-position="body"
      track-metadata-end-goal="addCustomDomain">Go to Custom Domains</a>

</li> <li>

      Select the domain and click **Disable managed security**.

</li>
</ol>

## Use your own SSL certificates

Instead of using managed SSL certificates, you can use your own certificate. If
your certificate does not have a [transparency
proof](https://www.certificate-transparency.org/getting-started), your app may
show SSL warnings in Chrome due to certificate transparency proof enforcement.
For more information on certificate transparency proofs and how to comply, read
[Enforcing Certificate
Transparency](https://groups.google.com/a/chromium.org/forum/#!msg/ct-policy/sz_3W_xKBNY/6jq2ghJXBAAJ).

To use and manage your own SSL certificates instead of Google-managed
certificates:

1. Make sure you have already [set up your custom
domain](#mapping_a_custom_domain_to_your_app) in your App Engine project.

1. [Disable the default Google-managed certificates](#disabling_managed_ssl_certificates).

1. Get a certificate for your domain from the certificate authority (CA) of your
choice. The exact procedure can vary depending on the authority but see
[Obtaining a certificate](#obtaining_a_certificate) for the typical steps.

1. Convert your private key and SSL certificate files into formats that are
supported by App Engine. Before you can upload your files, your private key must
be converted to an RSA private key and your SSL certificates must be
concatenated into a single file. For more information, see <a
href="#convert_private_keys_and_concatenate_ssl_certificates"> Convert your
private keys and concatenate your SSL certificates</a>.

1. Ensure you have the right permissions in the
[Google Cloud
console](https://console.cloud.google.com/appengine/settings/domains) and
[verified
ownership](/appengine/docs/legacy/standard/java/mapping-custom-domains#mapping_a_custom_domain_to_your_app)
(step 3) of all related domains or their parent domains. For example:

    * If the certificate is for `www.example.com` you can verify ownership of
      either `www.example.com` or `example.com`.
    * If the certificate is for `www.example.com` and `sub.example.com` you can
      either verify ownership of both `www.example.com` and `sub.example.com`,
      or of `example.com`.
    * If the certificate is for `*.example.com` you must verify ownership of
      `example.com`.

1. Upload your private key and SSL certificate, and then map your domain
to your app:
        <ol>
          <li>

              In the Google Cloud console, go to
              **App Engine** > **Settings** > **SSL certificates**:

              <a href="https://console.cloud.google.com/appengine/settings/certificates"
              target="console" class="button button-primary" track-type="tasks"
              track-name="consoleLink" track-metadata-position="body"
              track-metadata-end-goal="uploadSSLCertificate">Go to SSL
              Certificates</a>

          </li>
          <li>

              Click **Upload a new certificate**.

          </li>
          <li>
            Upload your concatenated SSL certificate under
            `PEM encoded X.509 public key certificate`, for example
            `concat.crt`, and then upload your RSA private key under
            **Unencrypted PEM encoded RSA private key**, for example
            `myserver.key.pem`.
          </li>
          <li>
            Click **Upload**. Each SSL certificate that you upload is
            visible and available for use by all of your other
            Google Cloud projects so you don't have to upload the same
            certificate repeatedly.
            <aside>
              **Note**: If you upload an SSL certificate but
              never assign it to a domain, that certificate is automatically
              deleted after 30 days.
            </aside>
          </li>
          <li>
            Select the certificate that you want to assign to a domain and
            then click **Save** to use SSL for that domain.
          </li>
        </ol>

1. Test your changes by visiting your domain in your browser, using
`https`, for example, `https://www.example.com`.

    Note: Once the private key is uploaded, it is stored securely at Google and
    cannot be viewed.

### Transfer mappings from a serving certificate to a new certificate

Important: The instructions that follow apply to certificates serving in
[SNI](https://wikipedia.org/wiki/Server_Name_Indication) serving mode only.

When a certificate nears its expiration date, you'll need to upload a new
certificate and transfer the old certificate's existing mappings to that new
certificate. The following procedure assumes that the existing certificate has
not yet expired and is currently serving your custom domain.

To transfer mappings from an actively serving certificate:

1. Get a new certificate for your domain from the certificate authority (CA) of
your choice. See [Obtaining a certificate](#obtaining_a_certificate) for the
typical steps.

1. Convert your private key and SSL certificate files into formats that are
supported by App Engine. For details, see <a
href="#convert_private_keys_and_concatenate_ssl_certificates"> Convert your
private keys and concatenate your SSL certificates</a>.

1. Upload your RSA private key and concatenated SSL certificate:

    <ol>
      <li>
        Upload the SSL certificate in the **SSL certificates** page.
        <a href="https://console.cloud.google.com/appengine/settings/certificates"
         target="console" class="button button-primary" track-type="tasks"
         track-name="consoleLink" track-metadata-position="body"
         track-metadata-end-goal="uploadSSLCertificate">Go to SSL
         Certificates</a>
        <ol>
          <li>
            Click **Upload a new certificate**.
          </li>
          <li>
            Upload your concatenated SSL certificate under
            **PEM encoded X.509 public key certificate**, for example
            `concat.crt`, and then upload your RSA private key
            under **Unencrypted PEM encoded RSA private key**, for
            example `myserver.key.pem`.
          </li>
          <li>
            Click **Upload**.
          </li>
        </ol>
      </li>
      <li>
        Select the new certificate you just added from the certificate list,
        then select the domain being served by the old certificate.
      </li>
      <li>
        Click **Save** to transfer the mappings from the old certificate
        to the new one.
      </li>
    </ol>

### Obtain a certificate

The process for getting an SSL certificate will vary depending on the
certificate authority that you use. The instructions provided here might need to
be adjusted slightly. Typically, each certificate authority provides
instructions to assist you through the process.

To obtain a certificate for use with your App Engine app:

1. Generate your private key and a certificate signing request (CSR) by using
the [openssl](https://www.openssl.org/source/) tool:

    1. Run the following command from a directory where you want to create the
       `server.csr` file:

            openssl req -nodes -newkey rsa:2048 -keyout [MY_PRIVATE_KEY].key -out [MY_CSR].csr

        where:

          * `[MY_PRIVATE_KEY].key` is the generated file where your private key
            is stored. Example: `myserver.key`
          * `[MY_CSR].csr` is the generated file for your certificate signing
            request. Example: `server.csr`

    1. When prompted, enter the following information:

        * Your 2-digit country code, for example, `US` for United States.
        * Your city name.
        * Your company name. You can use your own name if you don't have a
          company.
        * Your organizational unit or `NA` if you don't have this.
        * A common name that represents your domain, for example:
          `www.example.com`
        * Your email address.

        You don't need to provide any of the other values, they are all optional.

1. Determine which certificate authority works for you and then purchase a
certificate. For example, you can use: [SSLMate](https://www.sslmate.com),
[Thawte](https://www.thawte.com), [Comodo](https://www.comodo.com), or any other
certificate authority.

     For details about the types of supported certificates, see [App Engine
     support for SSL certificates](#app_engine_support_for_ssl_certificates).

1. When your CA requests the contents of your CSR file, follow their
instructions for copying and pasting contents from your `.csr` file that you
generated earlier, for example `server.csr`.

1. Follow the prompts when your CA requests domain owner approval.

    Tip: You might find it easiest to use the email approval method. You will
    need to configure an email address in your domain account, for example
    `admin@example.com`, so that you can receive and respond to the CA's
    approval request.

    Note: After you submit the request for your certificate, it can take a few
    days before you receive the actual certificate from your CA.

1. After you provide domain owner approval, the CA sends the certificate to you,
which is typically a zip file. Unzip that file to a working directory so that
you can [concatenate those
certificates](#convert_private_keys_and_concatenate_ssl_certificates) for upload
to App Engine.

### Convert private keys and concatenate SSL certificates

You must convert your private key into an RSA private key and concatenate all of
your SSL certificates, before uploading your private key and SSL certificates to
App Engine.

1. Convert the private key file that you generated earlier, into an unencrypted
RSA private key. For example, you can run the following `openssl rsa` command:

        openssl rsa -in [MY_PRIVATE_KEY].key -out [MY_RSA_KEY].key.pem

     where:

      * `[MY_PRIVATE_KEY].key` is the generated file that contains your
        private key is stored. Example: `myserver.key`
      * `[MY_RSA_KEY].key` is the generated file that contains unencrypted
        RSA private key. Example: `myserver.key.pem`

      Example:

            openssl rsa -in myserver.key -out myserver.key.pem

1. Concatenate all of the `.crt` files from your CA into one file, using the
following command:

        cat [MY_DOMAIN_CERT].crt [MY_SecureServerCA].crt [MY_TrustCA].crt [MY_TrustExternalCARoot].crt > [MY_CONCAT_CERT].crt

     where

       * `[MY_DOMAIN_CERT].crt` is the certificate for your domain.
         Example: `www_example_com.crt`
       * `[MY_SecureServerCA].crt`, `[MY_TrustCA].crt`, and
         `[MY_TrustExternalCARoot].crt` are the other certificate files that are
         provided by your CA.
       * `[MY_CONCAT_CERT].crt` is the concatenated file that contains all of
         your `.crt` certificate files from your CA. Example: `concat.crt`

     Example:

            cat www_example_com.crt AddTrustExternalCARoot.crt RSADomainValidationSecureServerCA.crt RSAAddTrustCA.crt > concat.crt

1. Verify your SSL certificate and private key:

    1. To verify that the private key and certificate
    [match](http://httpd.apache.org/docs/2.0/ssl/ssl_faq.html#verify),
    you can use the `openssl x509` and `openssl rsa` commands. Examples:

            openssl x509 -noout -modulus -in concat.crt | openssl md5
            openssl rsa -noout -modulus -in myserver.key.pem | openssl md5

        Both the
        [openssl x509](https://www.openssl.org/docs/manmaster/man1/x509.html)
        and
        [openssl rsa](https://www.openssl.org/docs/manmaster/man1/rsa.html)
        commands should return the same output.

    1. To verify that a certificate and its CA chain are valid, you can use the
       [openssl verify](https://www.openssl.org/docs/manmaster/man1/verify.html)
       command. For example:

            openssl verify -verbose -CAfile concat.crt concat.crt

1. When you are ready, you can [upload your RSA private key and concatenated
certificates to App Engine](#adding_ssl_to_your_custom_domain).

### App Engine support for SSL certificates

App Engine supports the following certificate types:

- Single Domain/Hostname
- Self-signed
- Wildcard
- Subject Alternative Name (SAN) / Multi Domain

It requires some things of your certificates and keys:

- Private Key and Certificate should be uploaded in PEM format.
- Private Keys must not be encrypted.
- A certificate file can contain at most five certificates; this number includes
chained and intermediate certificates.
- All subject names on the host certificate should match or be subdomains of the
user's verified domains.
- Private keys must use RSA encryption.
- Maximum allowed key modulus: 2048 bits

If the host certificate requires an intermediate or chained certificate, as many
Certificate Authorities (CAs) issue, you must append the intermediate or chained
certificates to the end of the public certificate file.

Some App Engine features use [special
subdomains](/appengine/docs/legacy/standard/java/how-requests-are-routed). For
example, an application can use subdomains to address application services, or
to address different versions of your application. To use these with SSL, it
makes sense to set up a SAN or wildcard certificate. Wildcard certificates only
support one level of subdomain.

### Remove custom SSL certificates

To stop using a custom SSL certificate, perform the following steps:

1.  In the Google Cloud console, go to the App Engine **SSL
    certificates settings** page.

    [Go to SSL certificate settings](https://console.cloud.google.com/appengine/settings/certificates)

2. Click on the certificate that you want to remove from your domain.

3. Unselect the domain name that you no longer want to use the SSL certificate
for, then click **Save**.

## Use Strict-Transport-Security headers

For security reasons, all applications should encourage clients to use `https`
connections. To instruct the browser to prefer `https` over `http`, [use the
`Strict-Transport-Security`
header](/appengine/docs/legacy/standard/java/how-requests-are-handled#http_strict_transport_security).

## View enabled TLS versions and ciphers

1.  Install `nmap` Network Mapper on your computer if it isn't already available.
    See [https://nmap.org/](https://nmap.org/) for installation instructions.

1. To see which TLS versions and ciphers are enabled for your app, enter the
following command:

    <code>nmap -sV --script ssl-enum-ciphers -p 443 *HOSTNAME*</code>

    Replace <code>*HOSTNAME*</code> with the hostname for your app. You
    can use either your custom domain or the `appspot.com` hostname that
    App Engine created for your app. For example:

    `nmap -sV --script ssl-enum-ciphers -p 443 example.uc.r.appspot.com`

## Disable TLS versions and ciphers

If you use [Cloud Load Balancing and serverless
NEGS](/load-balancing/docs/negs/serverless-neg-concepts) to route traffic to
your App Engine app, you can disable a TLS version or cipher by defining a [SSL
security policy](/load-balancing/docs/ssl-policies-concepts) that specifies
which TLS versions and ciphers can be used for HTTPS or SSL connections.
