title: SSL/TLS Certificate Monitoring
description: Monitor & get notified on SSL/TLS certificate expiry and change. 

Issues with SSL/TLS certificates don't only cause downtime of APIs and websites, but also hurt their reputation. Sematext Synthetics performs the following SSL certificate checks on all the certificates in the chain - the leaf, intermediate, and root certificates.

* **Certificate Validation** - Validates the SSL certificates of the API/websites in every run
* **Certificate Expiry** - Checks for the expiration of the certificates every day and alerts you 28, 14, 7 and 3 days before the expiry
* **Certificate Change** - Checks for certificate change every 10 minutes and alerts you on detecting any changes, with a detailed change report
* **Certificate Check** - Checks the leaf, intermediate, and root certificates and alerts you if they don't match with the expected value

Sematext Synthetics alerts you on the failure of these checks via the monitor's configured [alert notification hooks](/docs/alerts/alert-notifications). Apart from these checks, Synthetics also provides an [SSL certificate report](#ssl-certificate-report) for each monitor, with details of all the certificates in the chain, and an [SSL Certificates overview](#ssl-certificates-overview) of all the certificates your monitors encounter.

Both the HTTP and Browser monitors perform these checks, though the expiry and change alert toggles in the **SSL Monitoring** tab are available only for HTTP monitors. These toggles and the SSL Certificates overview require an App on the Standard plan or higher.

## Where to configure SSL monitoring

All SSL settings are part of the monitor's alert settings. When you create a monitor, or edit one with **Edit Configuration** in the monitor's menu, go to **Advanced Settings** and click **Show alerts**. The SSL settings are in two tabs:

* **Conditions** - the **SSL Certificate Expiry (days)** and **SSL Certificate** condition types, for both HTTP and Browser monitors
* **SSL Monitoring** - the **SSL Certificate validation** setting for both HTTP and Browser monitors and, for HTTP monitors, the expiry and change alert toggles

![SSL Monitoring tab](/docs/images/synthetics/ssl-check-type.webp)

## Certificate Validation

Synthetics performs a set of validity checks on SSL certificates sent by the server for every monitor run. Synthetics will mark the monitor run as failed if any of these checks fail, and will raise a run failure alert with the details of the failure.

The **SSL Certificate validation** setting in the **SSL Monitoring** tab controls this:

* **On** (default) - the full SSL certificate chain must be valid and returned by the server for monitor runs to pass
* **Off** - monitor runs pass even if the received SSL certificate is invalid. Use this for websites or APIs that use self-signed certificates, which otherwise fail validation

The HTTP monitor performs the following checks:

* If there is a valid chain, connecting the leaf certificate of the server to a trusted root
* Certificate has not expired
* Certificate is active (if the certificate is not used before its validity starts)
* Verify name constraints, if any
* Verify if there are too many intermediate certificates (more than 3 intermediates)
* Hostname validation, check if the hostname of the website/API is present in the list of allowed DNS names of the certificate

The Browser monitor loads the website in a real Google Chrome browser and performs all the checks done by the Google Chrome browser. We update the Chrome browser periodically, so that the list of checks stays up-to-date with recent implementations. Alongside all the checks above done by the HTTP monitor, the Browser monitor performs the following extra checks:

* Certificate is revoked
* Certificate uses a weak signature algorithm (e.g. SHA-1)
* Certificate authority is not trusted
* Certificate validity is too long
* Certificate uses a weak key (e.g. too small RSA key)
* Certificate has Certificate Transparency data

## Certificate Expiry

Sematext Synthetics checks the certificate expiry every day and alerts you via the monitor's configured [alert notification hooks](/docs/alerts/alert-notifications) multiple times before it expires.

For HTTP monitors, turn on **Alert me when the SSL certificate is expiring in 28, 14, 7, and 3 days** in the **SSL Monitoring** tab (see the screenshot above).

For both HTTP and Browser monitors, you can instead add an **SSL Certificate Expiry (days)** condition in the **Conditions** tab. Its only operator is `>`: the condition passes while the certificate expires in more than the number of days you set, and alerts you once fewer days remain. The [Certificate Check](#certificate-check) screenshot below shows an example that alerts when fewer than 14 days remain.

The monitor performs the expiry check for all the certificates in the chain - leaf, intermediate, or root certificates. The **Monitor Overview** page shows when the certificate that expires soonest will expire.

![Certificate expiry](/docs/images/synthetics/cert-expiry.webp)

## Certificate Check

Sematext Synthetics checks the common name of the leaf, intermediate, or root certificate and alerts you via the monitor's configured [alert notification hooks](/docs/alerts/alert-notifications) if the conditions are not met.

The **SSL Certificate** condition type is supported for both HTTP and Browser monitors and is set in the **Conditions** tab. Pick the certificate to check (**Leaf**, **Intermediate CA**, or **Root CA**) in the **Field** column, an operator, and the expected value. In the screenshot below, the last condition checks that the common name of the leaf certificate contains `sematext.com`; the one above it is an **SSL Certificate Expiry (days)** condition.

![SSL Certificate Expiry and SSL Certificate conditions](/docs/images/synthetics/cert-authority.webp)

Using a Browser monitor with a User Journey script that visits multiple pages will perform SSL certificate checks for the first page only.

Visiting a http:// instead of a https:// website, or a https:// website that doesn't provide the full certificate chain will cause the condition to fail and display an error that the full certificate chain wasn't provided.

## Certificate Change

In modern, dynamic application environments, the SSL certificates are managed by a certificate manager, which can update the certificates automatically. This could sometimes cause issues like missing `hostname` in certificates or if the client time is not correct, certificate validation will fail. 

For HTTP monitors, turn on **Alert me when an SSL certificate change is detected** in the **SSL Monitoring** tab. Sematext Synthetics then checks for certificate change every 10 minutes and notifies you via the monitor's configured [alert notification hooks](/docs/alerts/alert-notifications) about the change. The monitor detects the change based on the fingerprint of the certificate. A certificate change only alerts you; it doesn't mark the monitor as failed.

The alert identifies which certificate in the chain changed - leaf, intermediate, or root - which of its fields changed, and the values before and after. This is most useful on a routine renewal, where the common name and the issuer stay the same and only the fingerprint and the validity dates move, so the certificate can look unchanged at a glance. When a chain contains more than one intermediate certificate, each one is numbered so you can tell them apart.

Only the levels present in both the previous and the current chain are compared. A server can legitimately present a different, equally valid certificate path from one run to the next, so a difference in chain length on its own is not reported as a change.

**Certificate Change Alert**
![Certificate change alert](/docs/images/synthetics/cert-change-alert.png)

The change report, linked from **Last Changed At** on the monitor's [SSL Certificates](#ssl-certificate-report) page, shows when the change was detected and the **New Certificate** and the **Old Certificate** in separate tabs. Certificates in the chain that changed are marked **Changed** and show their fingerprint.

**Certificate Change Report**
![Certificate change report](/docs/images/synthetics/cert-change-report.webp)

## SSL Certificate Report

Each monitor of an https:// URL, except script-based Browser monitors, has an **SSL Certificates** page in the monitor's menu. It shows the certificate the monitor received, in two sections. When the monitor's locations received different certificates, each one gets its own tab (**Certificate 1**, **Certificate 2**, and so on).

**Certificate Details**:

* **Issued To** and **Issued By**, the common names of the subject and the issuer
* **Valid From**, **Valid Until** (with the days remaining), and **Lifetime**
* **Certificate lifetime less than 398 days**. Web browsers treat certificates issued after 2020-09-01 with a lifetime greater than 398 days as invalid
* **Last Changed At**, which opens the details of the last change, or **No changes detected**
* **Valid for Domains**, the list of domain names for which the certificate can be used
* **Host** where the certificate was retrieved

**Certificate Chain**: the root, intermediate, and leaf certificates, each with its common name, issuer, and expiry time.

![Certificate report](/docs/images/synthetics/cert-report.webp)

## SSL Certificates Overview

The **SSL Certificates** page in the Synthetics menu lists every certificate encountered by the monitors in all your Synthetics Apps:

* Counts of **Total**, **Valid**, **Expiring** (in 30 days or fewer), **Expired**, and **Invalid** certificates
* A **Days Remaining** chart, grouping certificates by the time left until they expire
* A **Leaf Certificate Issuers** chart
* A table of all certificates with **Days Remaining**, **Level**, **Issued To**, **Issued By**, **Valid From**, **Valid To**, **Lifetime**, and **Valid Certificate**

Click a count, a bar, or an issuer to filter the table, and click a row to open that certificate's details.

![SSL Certificates overview](/docs/images/synthetics/ssl-certificates-overview.webp)
