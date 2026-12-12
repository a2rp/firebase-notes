# Chapter 102: Deep Linking and Dynamic Links Migration

## What you will learn

This chapter explains deep links, Android App Links, Apple Universal Links, web fallbacks, and the migration away from Firebase Dynamic Links.

## 1. What is a deep link?

A deep link opens a specific place in an app or website, such as a product, article, invite, or password-action screen.

```text
https://example.com/products/blue-shoes
https://example.com/invite/abc123
```

When the app is installed and its domain is verified, the operating system can open the app. Otherwise, the browser can show a web page or store destination.

## 2. Firebase Dynamic Links status

Firebase Dynamic Links shut down on August 25, 2025. As of the current course date, Firebase-hosted Dynamic Links and page.link links no longer work, and new links cannot be created. Do not use the retired service for new projects.

Inventory old links, QR codes, emails, app code, and authentication flows. Firebase migration guidance uses Android App Links, Apple Universal Links, Firebase Hosting, or another link provider depending on the use case.

## 3. Android App Links

Android App Links associate a verified HTTPS domain with an Android app. The app declares supported URL patterns, and the domain hosts a Digital Asset Links file identifying the app and signing certificate.

Checklist:

1. Choose a domain and URL structure.
2. Add HTTPS intent filters for intended paths.
3. Publish the required well-known assetlinks.json file.
4. Verify package name and signing certificate fingerprints.
5. Handle incoming intents and validate route parameters.
6. Test with the app installed and uninstalled.

A link to an order is not authorization. The backend must still check that the signed-in user may read that order.

## 4. Apple Universal Links

Universal Links associate an HTTPS domain with an Apple app through the Associated Domains entitlement and an Apple App Site Association file. Configure only the domains and paths the app needs, publish the file correctly, and handle incoming URLs.

Test installed and signed-in, installed but signed-out, not installed, links opened from other apps, malformed identifiers, and app/domain association changes. Keep a useful website fallback for users without the app.

## 5. Web fallback and Firebase Hosting

A Firebase Hosting page can parse an allowlisted route, show web content, and offer an app-opening link or store buttons. Configure Hosting rewrites or static pages as needed. If an app is installed and domain association is valid, the OS can open it directly.

Do not place secrets in URL parameters. URLs can be copied, logged, or included in referrer data. Use short-lived, single-purpose invite codes where needed and validate them on the server.

## 6. Deferred deep linking after installation

Deferred deep linking preserves a destination across app installation and opens it on first launch. Standard App Links and Universal Links handle installed-app routing and web fallback; they do not automatically reproduce every legacy Dynamic Links post-install behavior.

If deferred behavior is essential, evaluate a maintained provider or a carefully reviewed flow using a server-side short code and platform-supported install attribution. Do not fingerprint users or rely on fragile clipboard/IP matching. Protect invite codes against reuse and guessing.

## 7. Migrate old link inventory

Create a mapping from old URLs to intended routes and new HTTPS destinations. If Firebase Dynamic Links is already shut down, use any metadata exports or backups previously obtained.

1. Identify high-traffic links and critical authentication flows.
2. Create new HTTPS routes on a domain you control.
3. Configure App Links and Universal Links.
4. Add safe web and store fallbacks.
5. Update QR codes, emails, websites, and app-generated links.
6. Upgrade Firebase Authentication SDKs for email-action flows affected by the shutdown.
7. Monitor 404s and route errors; keep fallbacks for old inbound URLs where possible.

The Firebase Dynamic Links domain cannot simply be transferred after shutdown. Use a domain you control and plan redirects only where the old domain remains under your control.

## 8. Parse and validate incoming routes

Centralize URL handling in one router. Allowlist hosts and paths, decode segments safely, validate identifiers, and handle missing data without crashing.

```js
function parseAppRoute(url) {
  const parsed = new URL(url);
  if (parsed.origin !== "https://example.com") return { screen: "home" };

  const match = parsed.pathname.match(/^\/products\/([A-Za-z0-9_-]+)$/);
  if (!match) return { screen: "home" };

  return { screen: "product", productId: match[1] };
}
```

The parser chooses a screen; it does not authorize data access. The backend still checks permissions.

## 9. Common mistakes

- Continuing to rely on Dynamic Links after shutdown.
- Assuming App Links or Universal Links automatically support post-install deferred routing.
- Trusting link parameters as proof of identity or permission.
- Putting passwords or long-lived credentials in URLs.
- Forgetting web fallback behavior.
- Configuring association with the wrong signing certificate or app ID.
- Updating routes but forgetting QR codes, email templates, and app link generators.
- Allowing unvalidated URLs to open arbitrary routes.

## 10. Exercises with answers

### Exercise 1

Can a new app create Firebase Dynamic Links today?

**Answer:** No. The service shut down on August 25, 2025. Use current platform deep-link standards or a maintained provider.

### Exercise 2

Does an Android App Link prove that a user can access the linked order?

**Answer:** No. It helps the OS route the URL. The backend must authenticate and authorize access.

### Exercise 3

Will Universal Links alone preserve a destination through app installation?

**Answer:** No. They handle installed-app routing and web fallback; post-install behavior needs a separate supported design/provider.

### Exercise 4

Why should invitation codes be short-lived and validated server-side?

**Answer:** URLs can be copied or logged. Expiry, single-use behavior, and server validation reduce guessing, replay, and unauthorized acceptance.

### Exercise 5

What should you test when the app is not installed?

**Answer:** The web fallback, explanation, store destination, and whether intended content remains available after installation if deferred routing is required.

## 11. Solved coding challenge: migrate a product link

**Challenge:** Replace an old product Dynamic Link with standards-based app and web routing.

```text
Old short link: retired
New URL: https://example.com/products/P
Android: verified App Link domain and route handler
Apple: Associated Domains and AASA route
Web: product page fallback
Backend: authenticate and authorize before returning private data
Analytics: measure route success without logging personal URL data
```

Test installed/uninstalled, signed-in/out, unknown product IDs, expired links, and links opened from email/messaging apps. Update every source that generates the old URL.

## Chapter checklist

- [ ] I know Firebase Dynamic Links shut down on August 25, 2025.
- [ ] I can distinguish App Links/Universal Links from deferred post-install linking.
- [ ] I use HTTPS domains, verified association files, and a web fallback.
- [ ] I validate routes and keep authorization on the server.
- [ ] I have inventoried old URLs and migrated authentication/link-generation paths.

## References

- [Firebase Dynamic Links migration guide](https://firebase.google.com/support/dynamic-links-faq)
