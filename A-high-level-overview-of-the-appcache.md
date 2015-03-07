# The appcache

The appcache lets you install pages into the browser, so they can be served without going to the network. Yes, the appcache lets users access your pages while they are offline, but this is almost a side-effect of how the appcache works (see point #1 below).

The appcache is driven by manifests. Manifests are textual files that, line-by-line, describe a bundle of resources that can be packaged together and installed into the user's browser as a (more or less) stand-alone application. Resources in this case are individual routes accessable from your server: HTML, CSS, JavaScript, images, and generally any kind of *thing* your browser can request.

Manifest files look like this:

```text
CACHE MANIFEST

CACHE:
/
/about.html

# Site-wide scripts:
/application.js
/application.css
# Some of my images:
/logo.png

NETWORK:
# Fall back to the network for our RESTful API
/api/v1/*
```

- They are served with a content type of `text/appcache`
- They (used to?) require a `.appcache` extension
- The first line is `CACHE MANIFEST`
- They contain a series of headings:
  - `CACHE:` which directs each subsequent line to be cached
  - `FALLBACK:` which allows you to serve alternate content for given routes when offline
  - `NETWORK:` which allows matched routes to access the network
- They may contain comments starting with `#`
- They are included in an HTML page via a `manifest` attribute on the `<html>` tag:

  ```html
  <html manifest="/my_manifest.appcache">
  ```
  
Unfortunately, there are a few gotcha's that can be *extremely* confusing if you haven't worked with the appcache before. Her


1. **Once installed in the appcache, a page will *always* be served from the appcache, regardless of whether the user is online or offline.**

   Suppose your site, `http://example.com`, serves up `/index.html` with a valid appcache manifest link to `/my_manifest.appcache`. A user navigating to `/index.html` will receive a response that might look something like this:

  ```html
  <html manifest="/my_manifest.appcache">

  <body>
  <h1> Welcome! </h1>
  </body>
  </html>
  ```
  
  And `/my_manifest.appcaceh` will serve the following manifest:
  
  ```text
  CACHE MANIFEST
  
  CACHE:
  /
  ```
  
  Having request and received `/index.html`, the browser will render this page for the user. Aschronously, without the user being aware, the browser will make a second request in the background for `/my_manifest.appcache`. Assuming your manifest is as above, the browser will make a request for each cached resource (a second request for `/index.html` in this case). Assuming every cached resource downloads successfully, the resulting manifest and all its resources will be bundled together into the appcache.
  
  What this means for your user is: The next time they go to your site, their browser will serve `/index.html` from the appcache, **even if the user is online**. The browser will not go to the network, your web-server won't see any request for `/index.html`, and the file will be instantly served to the user from the appcache.
  

2. **Once installed in the appcache, every resource a page attempts to access must *also* be covered by the manifest**

  Once the browser has decided to serve a request from the appcache, every subsequent request during that page load is **also** handled by the appcache. If a request doesn't match a route in the appcache, **that request will 404**.
  
  Let's assume you publish a new `index.html` with some CSS and an image: up this HTML

  ```html
  <html manifest="/my_manifest.appcache">
  <head>
  <link rel="stylesheet" type="text/css" href="/my_styles.css">
  </head>
  
  <body>
  <img src="/logo.png">
  </body>
  </html>
  ```
  
  This page makes two additional requests for resources: `my_styles.css` and `logo.png`.
  
  Again, a user visiting the site for the first time will make a request for `/index.html` and begin processing this document. On this initial page load, the browser isn't yet serving content from the appcache, so it will make three aditional requests for `/my_manifest.appcache`, `/my_styles.css` and `/logo.png`. when the images and CSS are loaded, the user will be looking at your styled page with images. When the manifest is downloded, assuming it is identical to the one listed in #1 above, the browser will again download `index.html` and store it in the appcache. `logo.png` and `my_styles.css` will *not* be cached.
  

  On second visit, the browser will again serve `/index.html` from the appcache, without going to the network. However, attempts to show `logo.png` or `my_styles.css` **stop at the appcache**. They will 404, and the user will see no styles and no image.
  
  **All resources that your page consumes** must be handled by the appcache, either by explicitly caching them, by providing a fallback with `FALLBACK:`, or by "whitelisting" them under a `NETWORK:` section which directs the browser to request those files from the network:
  
  - Explicit caching - all three files will be available, even while offline:
  ```text
  CACHE MANIFEST
  
  CACHE:
  /
  /logo.png
  /my_styles.css
  ```
  
  - Network whitelist - `index.html` will be available offline, but unstyled without the logo
  ```text
  CACHE MANIFEST
  
  CACHE:
  /
  
  NETWORK:
  # Wild cards are allowed
  *
  # OR, explicitly:
  /logo.png
  /my_styles.css
  ```
  
3. **You must expire your manifest to introduce changes to cached files**.

  Assuming a user has previously visited your page, they will continue to get `/index.html` from the appcache, as it existed at the point in time when they first requested it. Even if your change or delete `index.html` on your servers, users will continue to see their cached copy.

  When a user lands on `www.example.com` and your page is in the appcache, the only network request the browser will make is for `/my_manifest.appcache`, and responding to this request is the only way you can change or invalidate your cached pages:
  - If the manifest served is not bit-for-bit identical to the version stored in the browser, the browser will download and process the new manifest in the background
  - If your server returns 404 in response to a manifest request, the browser will completely purge the manifest from the appcache and subsequent requests will go to the network
  
  Assuming the former (you've changed your appcache), the browser will download the new appcache and all the resources cached by it (`index.html` in this case), then throw out the old cached bundle and install the new one. At this point, the user will still be looking at the old `index.html`, even though the newer one was available when they landed on your site. The *next* time they refresh the page, they will see your new page, served from the appcache. This is an important thing to remember: **once cached, you need to reload the browser twice to see changes**.
  
  If there is any error (besides a 404) while processing your manifest, the old manifest remains in the appcache, and the user will continue to see the old version of your page.

Ok.