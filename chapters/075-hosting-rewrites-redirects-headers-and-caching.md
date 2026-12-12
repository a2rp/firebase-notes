# Chapter 075: Hosting Rewrites, Redirects, Headers, and Caching

Firebase Hosting can do more than serve files. It can redirect an old URL, rewrite a path to an app shell or backend, and attach response headers. These rules live in `firebase.json` and become part of the deployed Hosting configuration.

The order of rules matters. Within the `redirects` array and within the `rewrites` array, Hosting uses the first matching rule. Static content also has precedence over rewrites, so an existing file may be served before a catch-all rewrite is used.

## 1. Redirect versus rewrite

- A **redirect** tells the browser to make a new request to another URL. The address bar changes.
- A **rewrite** serves content from another path or backend while the browser keeps the original URL.

Use a redirect when a page has permanently moved or a canonical URL should be used. Use a rewrite when a single-page app should handle routes or Hosting should proxy a request to a backend.

Example redirect from an old page:

```json
{
  "hosting": {
    "redirects": [
      {
        "source": "/old-guide",
        "destination": "/guides/getting-started",
        "type": 301
      }
    ]
  }
}
```

`301` indicates a permanent redirect and can be cached by clients and search systems. Use a temporary redirect when the move is not permanent. Test the destination and avoid redirect loops.

## 2. Rewrite a single-page app route

When a client-side router handles URLs such as `/settings`, a direct browser load may need to serve the app entry document:

```json
{
  "hosting": {
    "public": "dist",
    "rewrites": [
      { "source": "**", "destination": "/index.html" }
    ]
  }
}
```

This catch-all lets the client router handle routes that do not match a static file. Test real assets like `/assets/app.js`; an asset typo should not silently return `index.html` with an HTML content type. Hosting serves existing static files before applying rewrites, but your build output and rule order still need verification.

## 3. Rewrite to a backend

Hosting can route selected paths to a supported Cloud Function or Cloud Run service. A simplified function rewrite looks like:

```json
{
  "hosting": {
    "public": "dist",
    "rewrites": [
      {
        "source": "/api/**",
        "function": {
          "functionId": "api",
          "region": "us-central1"
        }
      },
      { "source": "**", "destination": "/index.html" }
    ]
  }
}
```

The first rule sends `/api/**` requests to the function; the second handles app routes. Put specific rules before broad catch-all rules. The function still needs its own authentication, authorization, and validation. A rewrite is routing, not access control.

## 4. Add response headers

Headers influence how browsers and intermediaries handle content. Example:

```json
{
  "hosting": {
    "public": "dist",
    "headers": [
      {
        "source": "/assets/**",
        "headers": [
          { "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }
        ]
      },
      {
        "source": "/index.html",
        "headers": [
          { "key": "Cache-Control", "value": "no-cache" }
        ]
      }
    ]
  }
}
```

This long cache is appropriate only if assets use content hashes in their filenames (for example, `app-a81c.js`). When content changes, the build produces a new filename. If the filename stays the same, a long immutable cache may keep old code in browsers.

The `no-cache` directive allows a stored response but requires revalidation before reuse. For content that must never be stored by a cache, use `no-store` when that is the intended policy. Choose a policy based on the actual privacy and update needs.

## 5. Understand `Cache-Control`

- `public`: shared caches may store the response, if other caching rules allow it.
- `private`: response is intended for a single user's cache rather than shared caches.
- `max-age=N`: browser cache freshness in seconds.
- `s-maxage=N`: shared-cache freshness; when present, it can override `max-age` for the shared cache.
- `no-cache`: revalidate before reusing a stored response.
- `no-store`: do not store the response.
- `immutable`: a fresh response does not change during its freshness lifetime; use only for versioned assets.

Never mark user-specific or authenticated content as public just to improve cache hit rates. Avoid caching access tokens, private account pages, or sensitive API responses at a shared CDN.

## 6. Rule matching, clean URLs, and trailing slashes

Rules match URL paths and are applied in a defined order. When multiple redirects or rewrites could match, put the most specific path first. Header patterns are evaluated before rewrite rules, so configure them against the incoming URL path.

Hosting can also drop `.html` extensions with `cleanUrls` or add/remove trailing slashes for static URLs using `trailingSlash`. Pick a consistent convention and test existing links before changing it; a redirect can affect browser caches and search indexing.

## 7. Test configuration before release

Run a local Hosting emulator and test:

- Old URL redirects to the correct page.
- Redirect status is suitable and no loop occurs.
- SPA routes load directly.
- API paths reach the intended backend.
- Static assets load with the intended content type.
- Cache headers match the file type and privacy level.
- Private pages and API responses are not publicly cacheable.

After deployment, inspect response headers using browser developer tools or an HTTP client. A successful deploy only confirms the configuration was deployed; it does not prove the rules behave as intended.

## 8. Exercises with answers

### Exercise 1: Redirect or rewrite?

An old URL `/team` permanently moved to `/about/team`. Should the browser address bar show the new URL?

**Answer:** Yes, use a permanent redirect such as `301` so the browser navigates to the new address.

### Exercise 2: Single-page route

Your app router handles `/profile`, but no physical `profile` file exists. Which configuration behavior should serve the app shell?

**Answer:** A rewrite from unmatched paths to `/index.html`, placed after more specific backend rewrites.

### Exercise 3: Rule ordering

You have `/api/**` routed to a function and `**` rewritten to `index.html`. Which should appear first?

**Answer:** `/api/**` first. The specific route should match before the broad app-shell route.

### Exercise 4: Cache an unhashed asset

Should a file named `app.js` that gets overwritten on every deployment receive `max-age=31536000, immutable`?

**Answer:** No. Browsers could keep the previous file for a long time. Use a short/revalidating cache or change the filename through content hashing.

### Exercise 5: Is a rewrite secure?

Does routing `/api/**` to a Function automatically authenticate the caller?

**Answer:** No. The function must authenticate and authorize requests itself.

## 8. Coding challenge with solution

**Challenge:** Configure a Hosting site with build directory `dist`, route `/api/**` to a function in `us-central1`, send all other unmatched routes to `index.html`, and cache hashed static assets for one year.

**Solution:**

```json
{
  "hosting": {
    "public": "dist",
    "headers": [
      {
        "source": "/assets/**",
        "headers": [
          { "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }
        ]
      }
    ],
    "rewrites": [
      {
        "source": "/api/**",
        "function": { "functionId": "api", "region": "us-central1" }
      },
      { "source": "**", "destination": "/index.html" }
    ]
  }
}
```

Confirm that files under `/assets/` have content-hashed names and do not contain user-specific data. Test direct SPA navigation and API requests in the Hosting emulator before deploying.

## Chapter checklist

- I can choose between redirects and rewrites.
- I order specific routes before catch-all rules.
- I use long immutable caching only for versioned static assets.
- I avoid public caching for private or user-specific content.
- I verify deployed status codes, routing, and response headers.

## References

- [Firebase Hosting configuration](https://firebase.google.com/docs/hosting/full-config)
