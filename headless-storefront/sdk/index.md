<!-- meta: description = The Storefront JavaScript SDK, a TypeScript client for the OroCommerce Storefront API with OAuth 2.0 middleware and storefront utilities, for any JavaScript framework -->

<a id="dev-doc-headless-storefront-sdk"></a>

# Storefront JavaScript SDK

The Storefront JavaScript SDK is a library for the OroCommerce [Storefront API](../../api/storefront-api.md#web-services-api-storefront-api), written in TypeScript. It provides a typed API client, an OAuth 2.0 middleware, and utilities for storefront data. It does not depend on any application framework, and it sends the requests with the Fetch API, so you can use it in JavaScript and TypeScript code on the server and in the browser. To try it, see [Make Your First API Request](../get-started/first-api-request.md#dev-doc-headless-storefront-get-started-first-api-request).

The SDK package `@oroinc-enterprise/storefront-json-api-sdk` has the following entry points:

| Entry point                                             | Contents                                                                                                                                                                                                                   |
|---------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `@oroinc-enterprise/storefront-json-api-sdk`            | The API client generated from the OpenAPI specification of the Storefront API: API classes, models, request and response types, and the `Configuration` class.                                                             |
| `@oroinc-enterprise/storefront-json-api-sdk/middleware` | `OAuthMiddleware`, which adds the OAuth 2.0 access token to API requests and refreshes it when needed, the `TokenStore` interface with the `InMemoryTokenStore` class, and `PendingRefreshCoalescer` for shared refreshes. |
| `@oroinc-enterprise/storefront-json-api-sdk/utils`      | Utilities for products, prices, shopping lists, product images, localizations, and search queries, URLs for OAuth 2.0 and Session Transfer, and schema.org structured data in JSON-LD format.                              |

Only the API client is generated. The API client of the package has only the API classes of the resources used by the Nuxt reference storefront. The middleware and the utilities are the same in a project-specific SDK, generated from the OpenAPI specification of your OroCommerce application (see [Generating a Project-Specific SDK](extending.md#dev-doc-headless-storefront-sdk-extending)).

#### NOTE
The Nuxt reference storefront imports the SDK through the `@orosdk`, `@orosdk/middleware`, and `@orosdk/utils` aliases of its own configuration. These aliases point to the SDK package or to a project-specific SDK, so the imports do not change when a project switches to a project-specific SDK. The SDK package does not have these entry points, so the examples in this section use the package names. For the API classes of the resources outside the SDK package, import them from your project-specific SDK instead.

This section has the following pages:

* [Installation and Configuration](installation-and-configuration.md#dev-doc-headless-storefront-sdk-installation-and-configuration) — Install the SDK package and configure the API client.
* [API Client](api-client.md#dev-doc-headless-storefront-sdk-api-client) — Read and change Storefront API resources with the generated methods, set request parameters, use normalized responses, and add middleware.
* [Storefront Utilities](utilities.md#dev-doc-headless-storefront-sdk-utilities) — Work with product, price, shopping list, localization, and search data, and create schema.org JSON-LD data.
* [Authentication](authentication.md#dev-doc-headless-storefront-sdk-authentication) — Request and refresh OAuth 2.0 tokens, configure the middleware and the token storage, and create Session Transfer URLs.
* [TypeScript Types and Models](typescript-types.md#dev-doc-headless-storefront-sdk-typescript-types) — Use the generated models, the request and response types, and the normalized types.
* [Errors and Pagination](errors-pagination-caching.md#dev-doc-headless-storefront-sdk-errors-pagination-caching) — Handle API errors, request pages of a collection, and get the total number of records. The page also describes the limits of the SDK: it does not repeat failed requests, except after a `401` response, and does not cache responses.
* [Generating a Project-Specific SDK](extending.md#dev-doc-headless-storefront-sdk-extending) — Generate an SDK from the OpenAPI specification of your OroCommerce application, with the API resources used by your storefront.
* [API Reference](api-reference.md#dev-doc-headless-storefront-sdk-api-reference) — The reference of the API classes, models, middleware, and utilities.
