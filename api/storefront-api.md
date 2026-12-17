<!-- meta: description = Use the OroCommerce Storefront API in a headless storefront, a mobile application, or another storefront client -->

<a id="web-services-api-storefront-api"></a>

# Storefront API

The Storefront API is part of the OroCommerce REST API. It provides access to commerce data and functionality for applications such as headless storefronts and mobile applications. Requests are processed in the context of an OroCommerce website on behalf of a customer user or a guest visitor.

The Storefront API and the back-office API use different base URLs:

* Storefront API: `https://<hostname>/api`
* Back-office API: `https://<hostname>/admin/api`

#### NOTE
For guidance on building, customizing, and deploying a headless storefront with the Storefront API, see the [Headless Storefront Developer Guide](../headless-storefront/index.md#dev-doc-headless-storefront).

## Enable the Storefront API

The Storefront API is disabled by default. To enable it, select the **Enable Storefront API** option in the system configuration, as described in [Enabling an API Feature](enabling-api-feature.md#web-services-api-enabling-api-feature). This option is available at the global, organization, and website configuration levels.

The **Enable Guest Storefront API** option allows visitors who are not signed in to access the API resources available to guests without an access token.

## Authenticate Requests

The Storefront API uses OAuth 2.0 to authenticate requests. For the supported grant types and the instructions to obtain access tokens, see [Authentication](authentication/index.md#web-services-api-authentication).

The following rules apply to Storefront API access tokens:

* Storefront API and back-office API access tokens are not interchangeable.
* For a storefront that runs in a browser or on a mobile device, use the [authorization code grant type](authentication/oauth-authorization-code.md#web-services-api-authentication-oauth-authorization-code) with the PKCE extension.
* When you use the [password grant type](authentication/oauth-password.md#web-services-api-authentication-oauth-password) to authenticate a customer user, specify the email address of the customer user as the username.
* When you use the password grant type to obtain an access token for a guest visitor, specify `guest` as both the username and the password.

## Explore the API

The Storefront API sandbox is available at `https://<hostname>/api/doc`. It lists the available API resources, documents their methods, and allows you to send test requests. For details, see [API Sandbox](sandbox.md#web-services-api-sandbox).

## Request Context

Use the `X-Localization-ID` and `X-Currency` request headers to specify the localization and the currency for a Storefront API request. For details, see [HTTP Header Specifics](http-header-specifics.md#web-services-api-http-header-specifics).

## Cross-Origin Requests (CORS)

If a storefront application sends API requests from a browser and is served from a different origin than the Storefront API, configure Cross-Origin Resource Sharing (CORS) in OroCommerce. For the Storefront API, CORS is configured in the `oro_frontend / frontend_api / cors` section. For details, see [CORS Configuration](../backend/api/cors.md#api-cors-config).

Requests sent from a storefront server to the API do not need a CORS configuration.

## Checkout

For the checkout process and placing orders through the Storefront API, see the [Checkout API](checkout-api.md#bundle-docs-commerce-checkout-bundle-checkout-api).

## Extend the Storefront API

To add Storefront API resources or change the existing ones, see [Storefront REST API](../backend/api/storefront.md#web-api-storefront) in the Backend Developer Guide.
