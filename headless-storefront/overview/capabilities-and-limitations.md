<!-- meta: description = Commerce features of the Nuxt reference storefront and the integration approach of each feature, and the capabilities and limitations of the Storefront API, the Storefront JavaScript SDK, the UI component library, and the validation library -->

<a id="dev-doc-headless-storefront-overview-capabilities-and-limitations"></a>

# Supported Capabilities and Current Limitations

A headless storefront can provide a commerce feature in the following ways: implement it with the Storefront API, show the OroCommerce pages of the feature as embedded storefront pages, or delegate the feature to OroCommerce (see [Architecture Overview](architecture-overview.md#dev-doc-headless-storefront-overview-architecture-overview)). OroCommerce also provides development tools that simplify the implementation of storefront features.

This page describes the commerce features of the Nuxt reference storefront and the integration approach of each feature. It also describes the capabilities and limitations of the Storefront API and the development tools.

## Understanding Feature Availability

The features of a headless storefront are not limited to the functionality of the Storefront API. A headless storefront can also show OroCommerce pages as embedded pages or delegate a feature to OroCommerce.

| Feature availability                                                                       | Development required                                                                                                                                                                                                                                   |
|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Provided by the Nuxt reference storefront                                                  | Use or customize the existing implementation.                                                                                                                                                                                                          |
| Not provided by the Nuxt reference storefront, available through the Storefront API        | Implement the feature in the storefront with the Storefront API.                                                                                                                                                                                       |
| Not provided by the Nuxt reference storefront, available as an OroCommerce storefront page | Make the page available as an embedded page (see [Create an Embedded Fragment](../../bundles/commerce/StorefrontEmbeddedBundle/embedded-fragment.md#bundle-docs-commerce-storefront-embedded-bundle-embedded-fragment)) and show it in the storefront. |
| Not available in OroCommerce                                                               | Implement the feature in OroCommerce, make it available through the Storefront API or as an embedded page, and add it to the storefront.                                                                                                               |

## Nuxt Reference Storefront Coverage

The following table shows the commerce features of the Nuxt reference storefront and the integration approach of each feature. For the details of each feature, see [Commerce Capabilities](../commerce-capabilities/index.md#dev-doc-headless-storefront-commerce-capabilities).

The **Integration approach** column has the following values:

* **API-based** — The reference storefront implements the pages of the feature with the Storefront API.
* **Embedded pages** — OroCommerce renders the pages, and the reference storefront shows them as [embedded storefront pages](architecture-overview.md#dev-doc-headless-storefront-overview-architecture-overview-embedded).
* **Delegated pages** — The reference storefront redirects the browser to the OroCommerce pages (see [Checkout in OroCommerce](architecture-overview.md#dev-doc-headless-storefront-overview-architecture-overview-checkout)).

The integration approach applies to the main pages of a feature. Some operations of a feature can use another approach. For example, the reference storefront creates a checkout with the Storefront API before it redirects the browser to the checkout page in OroCommerce.

| Commerce feature                                                                                                                                                 | Integration approach            | Included functionality                                                           |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------|----------------------------------------------------------------------------------|
| [Product listings and search](../commerce-capabilities/catalog-search-navigation.md#dev-doc-headless-storefront-commerce-capabilities-catalog-search-navigation) | API-based                       | Product listing, product search                                                  |
| [Product details](../commerce-capabilities/catalog-search-navigation.md#dev-doc-headless-storefront-commerce-capabilities-catalog-search-navigation)             | API-based                       | Product page                                                                     |
| [Content management](../commerce-capabilities/content-and-web-catalogs.md#dev-doc-headless-storefront-commerce-capabilities-content-and-web-catalogs)            | API-based                       | Landing pages                                                                    |
| [Shopping lists](../commerce-capabilities/shopping-lists.md#dev-doc-headless-storefront-commerce-capabilities-shopping-lists)                                    | Embedded pages                  | List of shopping lists, shopping list view and edit                              |
| [Checkout](../commerce-capabilities/checkout.md#dev-doc-headless-storefront-commerce-capabilities-checkout)                                                      | Delegated pages                 | Checkout                                                                         |
| [Orders](../commerce-capabilities/orders.md#dev-doc-headless-storefront-commerce-capabilities-orders)                                                            | Embedded pages                  | Order history, order view, previously purchased products                         |
| [Requests for quote and quotes](../commerce-capabilities/requests-for-quote.md#dev-doc-headless-storefront-commerce-capabilities-requests-for-quote)             | Embedded pages                  | Request for quote list, creation, edit, and view; quote list, view, and choice   |
| Recurring orders                                                                                                                                                 | Embedded pages                  | Recurring order list and view, creation from an order or a recurring order       |
| Invoices                                                                                                                                                         | Embedded pages, delegated pages | Invoice list and invoice view (embedded pages), invoice payment (delegated page) |
| [Customer accounts](../commerce-capabilities/customer-accounts.md#dev-doc-headless-storefront-commerce-capabilities-customer-accounts)                           | Embedded pages                  | Dashboard, profile, addresses, customer users, roles                             |

A feature in the table is not necessarily implemented with every option available in the built-in storefront.

## Storefront API

The [Storefront API](../../api/storefront-api.md#web-services-api-storefront-api) exposes the commerce data and operations of OroCommerce to storefront applications. To explore the API resources and operations available in your OroCommerce application, open the [API sandbox](../../api/sandbox.md#web-services-api-sandbox) at `https://<hostname>/api/doc`.

An available API resource does not necessarily mean that the Storefront API supports the complete workflow of the corresponding feature.

## Storefront JavaScript SDK

The SDK provides two types of functionality:

* The generated API client provides typed access to the Storefront API resources and operations described in the OpenAPI specification used to generate it.
* The storefront utilities provide helper functions for specific development tasks.

The availability of a Storefront API operation does not necessarily mean that a higher-level SDK utility exists for the corresponding commerce feature.

## UI Component Library

The UI component library provides reusable UI components and design resources for storefront development. The component implementations are available for Vue 3. Storefronts built with other frameworks can use the framework-agnostic foundation, including TypeScript types, SCSS styles, and design tokens, but need their own component implementations.

The library does not retrieve data or implement the business logic of storefront features, such as product listings, shopping lists, and checkout.

## Validation Library

The validation library provides client-side constraints for the server-side validation rules of OroCommerce that check a single value. It does not include the rules that check several values, such as `Repeated` and `NotBlankGroup`, and the date rules. For project-specific validation rules, create your own constraints with the functions of the library.
