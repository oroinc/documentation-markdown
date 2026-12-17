<!-- meta: description = A checklist of the requirements for the headless application, the OAuth 2.0 flow, the sessions, the CSRF protection, the deployment, the caching, and the SDK before a headless storefront goes live -->

<a id="dev-doc-headless-storefront-build-your-own-production-readiness"></a>

# Production Readiness Checklist

Check the following requirements before a storefront of your own goes live. Each item of the requirement sections links to the page that describes the requirement. The functional checks at the end are general checks for any storefront. An item for an optional feature, such as embedded pages or guest checkout, applies only when the storefront uses this feature.

## Headless Application

Check that:

* each environment, such as staging and production, has its own headless application, with its own client credentials and URLs (see [URLs of the Headless Application](../architecture/deployment.md#dev-doc-headless-storefront-architecture-deployment-headless-app-urls));
* the **Redirect URLs** contain the redirect URI of the storefront (see [Customer User Sign-In](../architecture/authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-sign-in));
* **Enable Logout** is selected and the **Post-Logout URLs** contain the post-logout URL of the storefront, because OroCommerce rejects the sign-out with `400 Bad Request` otherwise (see [Sign-Out](implement-authentication.md#dev-doc-headless-storefront-build-your-own-implement-authentication-sign-out));
* **Session Transfer Allowed** is selected, if the storefront uses embedded or delegated pages (see [Session Transfer](../architecture/authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-session-transfer));
* the **Website** field selects the website of the storefront, and the guest access options match the guest features of the storefront (see [Application Responsibilities](../architecture/responsibilities.md#dev-doc-headless-storefront-architecture-responsibilities));
* the **Application URL**, and the optional **Checkout Return URL** and **Order View URL**, point to the storefront, if the storefront uses delegated checkout (see [Checkout in Session Transfer Mode](../../bundles/commerce/HeadlessStorefrontBundle/index.md#bundle-docs-commerce-headless-storefront-bundle-checkout)).

## OAuth 2.0 and Sessions

Check that:

* the client secret is used only on the storefront server and is not in the code that runs in the browser (see [Authentication](../sdk/authentication.md#dev-doc-headless-storefront-sdk-authentication));
* a storefront that obtains the tokens in the browser uses a public client with PKCE (see [Authentication](../sdk/authentication.md#dev-doc-headless-storefront-sdk-authentication));
* the sign-in creates a random `state` value for each authorization request, and the callback rejects a missing, different, or reused value (see [Authorization and Logout URLs](../sdk/authentication.md#dev-doc-headless-storefront-sdk-authentication-urls));
* the callback stores the tokens in a session with a new session ID (see [Customer User Sign-In](../architecture/authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-sign-in));
* the OAuth 2.0 tokens stay on the storefront server, and the browser receives only a signed, `HttpOnly` session cookie (see [Session Storage and Cookies](../architecture/authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-storage));
* each storefront application session has its own token store, not shared with the sessions of other visitors (see [Authentication](../sdk/authentication.md#dev-doc-headless-storefront-sdk-authentication));
* the session storage is shared by all server processes and instances, the access to it is restricted, and the connection to it is protected (see [Several Server Processes](../architecture/deployment.md#dev-doc-headless-storefront-architecture-deployment-processes) and [Session Storage and Cookies](../architecture/authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-storage));
* all server processes and instances use the same secrets for the session cookie signature and the CSRF tokens, and the same OAuth 2.0 client and OroCommerce URL settings (see [Several Server Processes](../architecture/deployment.md#dev-doc-headless-storefront-architecture-deployment-processes));
* the `onTokensCleared` callback of `OAuthMiddleware` updates the authentication state of the storefront after a failed refresh (see [Refresh Access Tokens](../sdk/authentication.md#dev-doc-headless-storefront-sdk-authentication-refresh));
* the `onError` methods of the middleware do not throw an error for a `401 Unauthorized` response, if the storefront uses the token refresh after this response (see [Refresh and Error-Handling Middleware](../sdk/authentication.md#dev-doc-headless-storefront-sdk-authentication-refresh-middleware));
* concurrent refreshes of one session share one refresh request in each server process, and the `onBeforePerformRefreshTokens` callback reuses the tokens saved by another process (see [Concurrent Refresh Requests](../sdk/authentication.md#dev-doc-headless-storefront-sdk-authentication-coalescing));
* the Session Transfer consume URLs are not logged, cached, or shared, and the response that returns a consume URL has the `Cache-Control: no-store` header (see [Session Transfer for Delegated Pages](../architecture/authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-session-transfer-delegated));
* the Session Transfer endpoint accepts only the delegated pages of the storefront and validates their route parameters (see [Session Transfer](implement-authentication.md#dev-doc-headless-storefront-build-your-own-implement-authentication-session-transfer));
* the logs of the proxies do not contain the `visitor_access_token` parameter of the sign-in URLs (see [Implement Authentication](implement-authentication.md#dev-doc-headless-storefront-build-your-own-implement-authentication)).

## Requests and Access Checks

Check that:

* the endpoints of the storefront server that change data or the session check a CSRF token (see [CSRF Protection](../architecture/authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-csrf));
* a Nuxt storefront with the `@oroinc-enterprise/nuxt-csrf` module is built with the `NUXT_CSRF_SECRET` variable, because a production build without it does not have the CSRF checks (see [Configuration](../nuxt-storefront/configuration.md#dev-doc-headless-storefront-nuxt-storefront-configuration-csrf));
* the endpoints validate the parameters sent by the browser, and limit the page size, the included relationships, the fields, and the filters of the Storefront API requests (see [Server Endpoints for the Pages](integrate-sdk-and-components.md#dev-doc-headless-storefront-build-your-own-integrate-sdk-and-components-endpoints));
* the endpoints for customer users check the session on the server and return `401 Unauthorized` without a session of a customer user (see [Route Rules](../architecture/authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-route-rules));
* the server takes the customer user or the guest of a request from the storefront application session, and does not use a cookie readable by the client-side code, such as `oro_authenticated`, for access checks (see [Route Rules](../architecture/authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-route-rules));
* the proxy of embedded pages forwards requests only to the configured OroCommerce URL, refuses cross-site requests, and passes only the CSRF cookie of the OroCommerce responses to the browser (see [Security](../architecture/embedded-pages.md#dev-doc-headless-storefront-architecture-embedded-pages-security)).

## Deployment

Check that:

* the storefront and OroCommerce use HTTPS (see [Deployment Architecture](../architecture/deployment.md#dev-doc-headless-storefront-architecture-deployment));
* a load balancer or a web server that terminates HTTPS sets the `X-Forwarded-Proto` header of each request and replaces a value sent by the browser (see [Deployment Architecture](../architecture/deployment.md#dev-doc-headless-storefront-architecture-deployment));
* a load balancer, a CDN, or a web server in front of the storefront server forwards the cookies of the requests and the `Set-Cookie` and `Location` headers of the responses unchanged (see [Deployment Architecture](../architecture/deployment.md#dev-doc-headless-storefront-architecture-deployment));
* OroCommerce is accessible both from the storefront server and from the browsers, for the sign-in page, the consume URLs of delegated pages, the checkout, and the images of embedded pages (see [Deployment Architecture](../architecture/deployment.md#dev-doc-headless-storefront-architecture-deployment));
* OroCommerce has a CORS configuration for the origin of the storefront, if the storefront sends Storefront API requests from the browser (see [Deployment Architecture](../architecture/deployment.md#dev-doc-headless-storefront-architecture-deployment)).

## Caching

Check that:

* a cache in front of the storefront server does not store the pages, the endpoint responses, and the fragments of one visitor for another visitor (see [Customer-Specific Responses](../architecture/rendering-and-caching.md#dev-doc-headless-storefront-architecture-rendering-and-caching-customer-specific));
* a cache between the storefront server and OroCommerce follows the `Vary` header of the OroCommerce responses (see [Rendering and Caching](../architecture/rendering-and-caching.md#dev-doc-headless-storefront-architecture-rendering-and-caching)).

## Embedded Pages

Check that:

* the storefront theme is built in OroCommerce, and built again after each change of the theme (see [Embedded Storefront Pages](../architecture/embedded-pages.md#dev-doc-headless-storefront-architecture-embedded-pages));
* a storefront build that contains the theme files of OroCommerce is built again after an OroCommerce upgrade or a change of the theme (see [Theme Files in the Build Output](../architecture/rendering-and-caching.md#dev-doc-headless-storefront-architecture-rendering-and-caching-theme-files));
* the storefront has a page, or a `navigate` handler, for each OroCommerce path opened by the links inside the fragments (see [Navigation](../architecture/embedded-pages.md#dev-doc-headless-storefront-architecture-embedded-pages-navigation)).

## SDK and Packages

Check that:

* the storefront server runs on Node.js 24 LTS or later (see [Installation and Configuration](../sdk/installation-and-configuration.md#dev-doc-headless-storefront-sdk-installation-and-configuration));
* the storefront supports the latest versions of Firefox, Chrome, Edge, and Safari (see [Browsers](../reference/browser-and-runtime-support.md#dev-doc-headless-storefront-reference-browser-and-runtime-support-browsers));
* all headless storefront npm packages have the same version, and this version is compatible with the version of your OroCommerce application (see [Version Compatibility](../reference/version-compatibility.md#dev-doc-headless-storefront-reference-version-compatibility));
* the `basePath` of the SDK configuration is the OroCommerce URL of the environment, without `/api` and without a trailing slash (see [Base URL](../sdk/installation-and-configuration.md#dev-doc-headless-storefront-sdk-installation-and-configuration-base-url));
* the SDK configuration sets the `Accept: application/vnd.api+json` header (see [Installation and Configuration](../sdk/installation-and-configuration.md#dev-doc-headless-storefront-sdk-installation-and-configuration));
* a project-specific SDK is generated again after a change of the Storefront API of your OroCommerce application (see [Generating a Project-Specific SDK](../sdk/extending.md#dev-doc-headless-storefront-sdk-extending)).

<a id="dev-doc-headless-storefront-build-your-own-production-readiness-functional-checks"></a>

## Functional Checks

Check that:

* the purchase flow works from the product search to the order page for a signed-in customer user, for a guest, and for a guest who signs in during the purchase (see [Implement Core Commerce Flows](implement-commerce-flows.md#dev-doc-headless-storefront-build-your-own-implement-commerce-flows));
* the pages work in the supported browsers and on mobile devices;
* the pages pass an accessibility check with automated tools and with a keyboard (see [Accessibility and RTL](../ui-components/accessibility-and-rtl.md#dev-doc-headless-storefront-ui-components-accessibility-and-rtl));
* the page titles, meta tags, canonical links, and the `robots.txt` file of the storefront are correct (see [SEO](../commerce-capabilities/seo.md#dev-doc-headless-storefront-commerce-capabilities-seo));
* the storefront server and OroCommerce handle the expected load, and the response times of the main pages are measured;
* the errors of the storefront server are logged, and the errors and the availability of the storefront are monitored;
* a failed deployment can be rolled back to the previous version of the storefront.

<!-- Frontend -->
