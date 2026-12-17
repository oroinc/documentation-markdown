<!-- meta: description = Technical details of a headless storefront with a storefront server: request flows, responsibilities, authentication and sessions, data fetching, rendering and caching, error handling, and deployment -->

<a id="dev-doc-headless-storefront-architecture"></a>

# Architecture

This section explains how a headless storefront with a storefront server works together with OroCommerce.

The pages explain concepts that also apply to storefronts built with other frameworks, and use the Nuxt reference storefront as the example. For an introduction to the components of the architecture and the integration approaches, see [Architecture Overview](../overview/architecture-overview.md#dev-doc-headless-storefront-overview-architecture-overview).

The section has the following pages:

* [Application Responsibilities](responsibilities.md#dev-doc-headless-storefront-architecture-responsibilities) — Find out the parts of the storefront provided by OroCommerce and by the storefront application, and where to make a project-specific change.
* [Request Flows](request-flow.md#dev-doc-headless-storefront-architecture-request-flow) — Follow the requests between the browser, the storefront server, and OroCommerce for an API-based page, an embedded page, and delegated checkout.
* [Authentication and Sessions](authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions) — Understand guest access, customer user sign-in and sign-out, token refresh, the storefront application session, the OroCommerce storefront session, and Session Transfer.
* [Data Fetching](data-fetching.md#dev-doc-headless-storefront-architecture-data-fetching) — Understand how the storefront server requests data from the Storefront API and passes it to the pages and components of the storefront.
* [Embedded Storefront Pages](embedded-pages.md#dev-doc-headless-storefront-architecture-embedded-pages) — Understand how the storefront shows storefront pages rendered by OroCommerce, how links inside them work, and how to add or customize an embedded page.
* [Rendering and Caching](rendering-and-caching.md#dev-doc-headless-storefront-architecture-rendering-and-caching) — Understand how API-based and embedded pages are rendered, and which responses are cached.
* [Error Handling](error-handling.md#dev-doc-headless-storefront-architecture-error-handling) — Understand how the storefront handles errors of Storefront API requests, embedded page requests, authentication, and Session Transfer.
* [Deployment Architecture](deployment.md#dev-doc-headless-storefront-architecture-deployment) — Understand the hosting of the storefront server, its network connections, and the URLs configured in a deployment.

<!-- Frontend -->
