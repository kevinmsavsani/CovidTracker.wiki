### What is a service worker?

A service worker is a type of web worker. It's essentially a JavaScript file that runs separately from the main browser thread, intercepting network requests, caching or retrieving resources from the cache, and delivering push messages. Because workers run separately from the main thread, service workers are independent of the application they are associated with. A service worker is a programmable network proxy that lets you control how network requests from your page are handled.

### What can service workers do?

Service workers enable applications to control network requests, cache those requests to improve performance, and provide offline access to cached content. 
* Improve performance of your application/site - Eg. by caching
* Make your app "offline-first"
* Act as the base for advanced features - notification API, Push API, Background Sync API, etc.

### Service worker lifecycle

A service worker goes through three steps in its lifecycle:

1. Registration - Registration tells the browser where your service worker is located, and to start installing it in the background.
2. Installation - Installation occurs if the service worker is considered to be new by the browser, either because the site currently doesn't have a registered service worker, or because there is a byte difference between the new service worker and the previously installed one. A service worker installation triggers an install event in the installing service worker.
3. Activation -  If there are any open pages controlled by the previous service worker, the new service worker enters a waiting state. The new service worker only activates when there are no longer any pages loaded that are still using the old service worker. This ensures that only one version of the service worker is running at any given time. When the new service worker activates, an activate event is triggered in the activating service worker. 

Once activated, the service worker controls all pages that load within its scope, and starts listening for events from those pages. However, pages in your app that were loaded before the service worker activation will not be under service worker control. The new service worker will only take over when you close and reopen your app, or if the service worker calls clients.claim(). Until then, requests from this page will not be intercepted by the new service worker. 
