# Chapter 074: Custom Domains, SSL, and Domain Verification

Firebase Hosting provides a default web address for each site. A custom domain such as `example.com` or `app.example.com` gives the site a branded address. Hosting can provision an SSL/TLS certificate so visitors use HTTPS.

Domain setup is a DNS task. DNS records tell the internet where to send traffic and help prove that you control a domain. Always use the exact record values shown in the Firebase Hosting setup wizard; do not copy values from an old tutorial or another project's screenshot.

## 1. Understand the domain parts

- **Apex/root domain:** `example.com`
- **Subdomain:** `www.example.com`, `app.example.com`, or `docs.example.com`
- **DNS provider:** the service where the domain's DNS records are managed. This might be your registrar or a separate DNS host.
- **A record:** maps a hostname to an IPv4 address.
- **AAAA record:** maps a hostname to an IPv6 address.
- **CNAME record:** points one hostname to another hostname; providers restrict its use at the apex.
- **TXT record:** stores text used for verification and other domain configuration.
- **CAA record:** states which certificate authorities may issue certificates for the domain.

The registrar where you bought a domain and the provider that currently hosts its DNS can be different services. Add records at the active DNS provider, not necessarily the registrar.

## 2. Add the domain in Firebase Hosting

In the Firebase console, open the specific Hosting site and start its custom-domain setup. Enter the apex domain or subdomain you want to use. If the project has several Hosting sites, confirm you selected the intended site.

The setup wizard provides the DNS records required for verification and routing. It may ask you to add a TXT ownership record before directing traffic. Keep the ownership TXT record in DNS after verification; Hosting uses it to confirm the site's authority over the domain and to support certificate assignment and renewal.

## 3. Verify ownership with DNS

At your DNS provider, create the exact TXT record supplied by the wizard:

| DNS field | What to enter |
| --- | --- |
| Type | `TXT` |
| Host/name | The host value shown in the wizard; apex records are often represented by `@` or the root domain |
| Value/content | The unique verification string from the wizard |

Provider interfaces label fields differently. Some automatically append the domain name, so entering a full domain when the provider expects only a host label can create the wrong record. Use the provider's format and verify the final DNS name.

DNS changes can take time to propagate. The wizard may show verification as pending while resolvers update. Do not repeatedly change the record or remove it after a first successful check. Verify that the TXT record is visible using your DNS provider's tools or a DNS lookup utility.

## 4. Point traffic to Hosting and wait for SSL

After ownership verification, the wizard supplies the routing records needed for quick setup or advanced setup. Enter those values exactly. Remove conflicting old records that still direct the same hostname to another host, following the wizard's instructions. For example, conflicting A, AAAA, or CNAME records can prevent certificate provisioning.

The wizard may support a quick migration when the domain is not actively serving traffic, or an advanced preparation workflow when you need to keep the current provider serving traffic while a certificate is prepared. Choose based on your existing live site and follow the displayed steps in order.

Hosting provisions certificates asynchronously. DNS propagation and certificate setup may take a few hours and can take up to 24 hours. During this period, status can remain pending. Avoid deleting the TXT ownership record or making additional DNS changes unless the wizard asks you to.

If the domain has restrictive CAA records, the wizard may ask you to permit a certificate authority. Add only the CAA records it specifies, while preserving any other certificate requirements your organization has.

## 5. Apex domain and `www`

You may want both `example.com` and `www.example.com` to reach the same site. Add each hostname using the Hosting wizard and choose one canonical domain. The setup can configure a redirect from one to the other.

Use one primary address consistently in marketing, OAuth redirect configuration, cookies, and analytics. A redirect avoids duplicate site variants and helps users who type either hostname. Test both HTTP and HTTPS versions and check that they end at the intended secure canonical URL.

## 6. Troubleshoot domain status

- **TXT verification fails:** check the record name, exact value, active DNS provider, and whether the provider automatically appends the zone.
- **Status remains pending:** allow propagation time, check records from outside your local resolver, and read the wizard's current state.
- **SSL is not provisioned:** look for conflicting A/AAAA/CNAME records, missing routing records, or restrictive CAA records.
- **One subdomain works, another fails:** each hostname must be configured and verified as required; check the record for that exact hostname.
- **The site serves old content:** DNS may already point correctly; verify that you deployed the intended Hosting site and that the browser cache is not stale.
- **HTTPS warning after migration:** wait for certificate provisioning and confirm that DNS points to Hosting. Do not tell visitors to bypass certificate warnings.
- **Domain points to the wrong site:** check custom-domain assignment and Hosting site target; one custom domain can only be connected to one Hosting site.

## 7. Domain security and maintenance

Keep registrar and DNS-provider accounts protected with strong authentication and limited administrator access. A person who can change DNS may be able to redirect a site or affect domain verification. Preserve verification records as part of your domain inventory.

For production domains, document:

- Which Firebase project and Hosting site owns each hostname.
- The canonical domain and redirect behavior.
- Who manages the DNS zone.
- The verification TXT record and certificate status.
- Any CAA, email, or third-party records that must remain unchanged.
- A rollback path if DNS migration causes an outage.

## 8. Exercises with answers

### Exercise 1: Registrar versus DNS host

You bought `example.com` from one company, but its nameservers point to another provider. Where should you add the Hosting TXT record?

**Answer:** At the active DNS provider that hosts the zone, which is the provider selected by the current nameservers.

### Exercise 2: Remove the TXT record?

After verification succeeds, can you safely delete the ownership TXT record?

**Answer:** No. Firebase Hosting requires the ownership TXT record to remain so it can verify the domain and authorize certificate assignment/renewal.

### Exercise 3: Exact DNS values

An old blog post shows a fixed Hosting IP address that differs from your wizard. Which value should you use?

**Answer:** Use the exact values shown in the current Hosting wizard for your site and domain.

### Exercise 4: Certificate still pending

DNS records look correct after ten minutes, but SSL is not ready. Should you remove the TXT record and start over immediately?

**Answer:** No. DNS propagation and certificate provisioning are asynchronous. Check for conflicts and follow the wizard's status, allowing time for propagation.

### Exercise 5: Apex and `www`

You configured `example.com` but not `www.example.com`. Is `www` guaranteed to work automatically?

**Answer:** No. Configure the desired hostname separately with the wizard, then set up a canonical redirect if appropriate.

## 9. Coding challenge with solution

**Challenge:** Create a domain cutover checklist for moving an existing live domain to Firebase Hosting with minimal downtime.

**Solution:**

1. Identify the active DNS provider and export current records.
2. Add the domain to the correct Firebase Hosting site.
3. Use the wizard's advanced preparation workflow if available for a live migration.
4. Add and retain the ownership TXT record.
5. Complete the certificate challenge and wait for the certificate to become ready.
6. Confirm the exact A/AAAA/CNAME records supplied by the wizard.
7. Change traffic records only after the preparation step is complete.
8. Verify apex and subdomain behavior, HTTPS, redirects, assets, and application sign-in.
9. Keep a rollback record of the previous DNS values and monitor after cutover.

## Chapter checklist

- I know which provider currently controls the DNS zone.
- I add the exact TXT and routing records requested by the Hosting wizard.
- I retain the ownership TXT record for continued domain verification.
- I allow for DNS propagation and asynchronous SSL provisioning.
- I test every hostname and its canonical redirect after cutover.

## References

- [Connect a custom domain](https://firebase.google.com/docs/hosting/custom-domain)
