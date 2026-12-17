<!-- meta: description = The contents of the Storefront JavaScript SDK reference: the generated API classes and models, the middleware, and the storefront utilities -->

<a id="dev-doc-headless-storefront-sdk-api-reference"></a>

# API Reference

This page lists the exports of the three entry points of the Storefront JavaScript SDK package, with links to the pages that describe them. The TypeScript declarations of the package contain the signatures of the classes, methods, and functions.

## Generated API Client

The `@oroinc-enterprise/storefront-json-api-sdk` entry point exports the generated API client:

* the API classes with a method for each operation, and the `Raw` methods (see [API Client](api-client.md#dev-doc-headless-storefront-sdk-api-client));
* the request types, the models, the `Resolved` and `Normalized` response types, the model functions, and the enumerations (see [TypeScript Types and Models](typescript-types.md#dev-doc-headless-storefront-sdk-typescript-types));
* the `Configuration` class (see [Installation and Configuration](installation-and-configuration.md#dev-doc-headless-storefront-sdk-installation-and-configuration));
* the `Middleware` interface, the `RequestContext`, `ResponseContext`, and `ErrorContext` types (see [Middleware](api-client.md#dev-doc-headless-storefront-sdk-api-client-middleware));
* the `ResponseError`, `FetchError`, and `RequiredError` classes (see [Errors](errors-pagination-caching.md#dev-doc-headless-storefront-sdk-errors-pagination-caching-errors)).

The API classes, methods, and models depend on the OpenAPI specification used to generate the SDK (see [Generating a Project-Specific SDK](extending.md#dev-doc-headless-storefront-sdk-extending)). The TypeScript declarations of the API methods contain the summaries and descriptions of the operations from the specification. For the resources, operations, and parameters of your OroCommerce application, see its API sandbox at `https://<hostname>/api/doc` (see [API Sandbox](../../api/sandbox.md#web-services-api-sandbox)).

## Middleware

The `@oroinc-enterprise/storefront-json-api-sdk/middleware` entry point exports the following classes and types. For their options and use, see [Authentication](authentication.md#dev-doc-headless-storefront-sdk-authentication).

| Export                                             | Purpose                                                                                             |
|----------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| `OAuthMiddleware`                                  | Adds the access token to API requests and refreshes the access token.                               |
| `OAuthMiddlewareConfig`                            | The options and the callbacks of `OAuthMiddleware`.                                                 |
| `TokenData`                                        | The tokens in a token store.                                                                        |
| `TokenStore`                                       | The interface of a token store.                                                                     |
| `InMemoryTokenStore`                               | The token store that keeps the tokens in memory.                                                    |
| `RefreshCoalescer`                                 | The interface of an object that shares one refresh request between several middleware objects.      |
| `PendingRefreshCoalescer`                          | The `RefreshCoalescer` implementation for the middleware objects of one process.                    |
| `FetchParams`, `RequestContext`, `ResponseContext` | The types of the parameters and return values of the `pre` and `post` methods of `OAuthMiddleware`. |

## Storefront Utilities

The `@oroinc-enterprise/storefront-json-api-sdk/utils` entry point exports the following functions, classes, constants, and types:

| Area                                                                                                    | Exports                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Products](utilities.md#dev-doc-headless-storefront-sdk-utilities-products)                             | `productIsSimple()`, `productIsConfigurable()`, `productIsKit()`, `getProductCategoryPath()`, `getProductUnits()`, `getProductAvailability()`, `getSearchedProducts()`; the types `ProductType`, `ProductUnit`, `ProductCategoryAttributes`, `ProductAvailability`, `ProductAvailabilitySource`, `ProductInventoryStatusLike`, `SearchRowWithProduct`                                                                                                |
| [Product images](utilities.md#dev-doc-headless-storefront-sdk-utilities-images)                         | `filterProductSources()`                                                                                                                                                                                                                                                                                                                                                                                                                             |
| [Prices](utilities.md#dev-doc-headless-storefront-sdk-utilities-prices)                                 | `toPriceTiers()`, `tiersForUnit()`, `pricedUnitCodes()`, `findTierPrice()`, `lowestTierPrice()`, `groupPricesByQuantity()`, `groupPricesByUnit()`; the types `PriceTier`, `PriceTyped`, `PricesByQuantity`                                                                                                                                                                                                                                           |
| [Shopping lists](utilities.md#dev-doc-headless-storefront-sdk-utilities-shopping-lists)                 | `findItemInList()`, `groupItemsByProductId()`, `getShoppingListsWithoutProduct()`, `getShoppingListName()`, `getUnitLabelsByCode()`, `hasShoppingListItemPrice()`, `sumShoppingListItemPrices()`                                                                                                                                                                                                                                                     |
| [Localization](utilities.md#dev-doc-headless-storefront-sdk-utilities-localization)                     | `findDefaultLocale()`                                                                                                                                                                                                                                                                                                                                                                                                                                |
| [Search](utilities.md#dev-doc-headless-storefront-sdk-utilities-search)                                 | `escapeSearchQuery()`                                                                                                                                                                                                                                                                                                                                                                                                                                |
| [Structured data (JSON-LD)](utilities.md#dev-doc-headless-storefront-sdk-utilities-jsonld)              | `buildProductJsonLd()`, `buildOfferJsonLd()`, `selectBaseOfferPrice()`, `buildBreadcrumbListJsonLd()`, `buildItemListJsonLd()`, `buildJsonLdGraph()`, `serializeJsonLd()`, `ItemAvailability`; the types `ProductJsonLdOptions`, `OfferJsonLdOptions`, `BreadcrumbItem`, `JsonLdNode`, `OptionalJsonLdNode`, `JsonLdInput`, and the `schema-dts` types `BreadcrumbList`, `Graph`, `ItemList`, `ListItem`, `Offer`, `Product`, `Thing`, `WithContext` |
| [OAuth 2.0 and Session Transfer](authentication.md#dev-doc-headless-storefront-sdk-authentication-urls) | `getAuthLoginLink()`, `getAuthVisitorLink()`, `getAuthLogoutLink()`, `extractAuthorizationCode()`, `SessionTransferApi`; the types `AuthLoginLinkParams`, `AuthVisitorLinkParams`, `AuthLogoutLinkParams`, `SessionTransferRequest`, `SessionTransferRouteParameters`                                                                                                                                                                                |
<!-- Frontend -->
