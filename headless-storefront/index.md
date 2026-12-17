<!-- meta: description = Build a storefront as a separate application that connects to OroCommerce through the API, with the Storefront JavaScript SDK, the UI component library, or the Nuxt reference storefront -->

<a id="dev-doc-headless-storefront"></a>

# Headless Storefront Developer Guide

This guide explains how to build, customize, and deploy a headless storefront that connects to OroCommerce through the [Storefront API](../api/storefront-api.md#web-services-api-storefront-api).

OroCommerce provides a Storefront JavaScript SDK, a UI component library, a [validation library](overview/development-tools.md#dev-doc-headless-storefront-overview-development-tools-validation-library), and a reference storefront built with Nuxt and the Vue 3 components of the UI component library. The Nuxt reference storefront implements some pages with the Storefront API, shows other pages rendered by OroCommerce as embedded pages, and delegates checkout to OroCommerce. You can customize the Nuxt reference storefront, or build your own storefront with a framework of your choice, the SDK, and the applicable resources of the UI component library.

This guide is intended for:

* Frontend developers who build and customize the storefront pages, components, and user interactions
* Backend and integration developers who configure OroCommerce, extend its API, and integrate the storefront with backend services

This guide assumes familiarity with JavaScript or TypeScript development and with basic OroCommerce concepts, such as products, prices, customers, shopping lists, checkout, and orders.

#### NOTE
To compare the built-in storefront with a headless storefront, see [Choosing a Storefront Approach](../frontend/choosing-a-storefront-approach.md#dev-doc-choosing-storefront-approach). For the available API resources and authentication methods, see the [Storefront API](../api/storefront-api.md#web-services-api-storefront-api) page of the Web Services API Guide.

The guide has the following sections:

* [Overview](overview/index.md#dev-doc-headless-storefront-overview) — Understand the headless storefront concept, its architecture, and the supported commerce capabilities.
* [Get Started](get-started/index.md#dev-doc-headless-storefront-get-started) — Configure API access in OroCommerce and run the Nuxt reference storefront locally.
* [Architecture](architecture/index.md#dev-doc-headless-storefront-architecture) — Understand request flows, authentication, session management, rendering, caching, and deployment.
* [Storefront JavaScript SDK](sdk/index.md#dev-doc-headless-storefront-sdk) — Use the SDK to call the OroCommerce Storefront API.
* [UI Component Library](ui-components/index.md#dev-doc-headless-storefront-ui-components) — Use the framework-agnostic design resources and the Vue 3 UI components to build the storefront interface.
* [Commerce Capabilities](commerce-capabilities/index.md#dev-doc-headless-storefront-commerce-capabilities) — Implement the product catalog, shopping lists, checkout, orders, and other commerce features.
* [Nuxt Reference Storefront](nuxt-storefront/index.md#dev-doc-headless-storefront-nuxt-storefront) — Configure, customize, extend, and deploy the Nuxt reference storefront.
* [Build Your Own Storefront](build-your-own/index.md#dev-doc-headless-storefront-build-your-own) — Build a storefront with a framework of your choice, the SDK, and the applicable resources of the UI component library.
* [How-To Guides](how-to/index.md#dev-doc-headless-storefront-how-to) — Follow step-by-step instructions for common development tasks.
* [Reference](reference/index.md#dev-doc-headless-storefront-reference) — Find configuration options, package information, version compatibility, and troubleshooting information.

To learn about headless storefront concepts and architecture, start with the [Overview](overview/index.md#dev-doc-headless-storefront-overview). To configure OroCommerce and run the Nuxt reference storefront, see [Get Started](get-started/index.md#dev-doc-headless-storefront-get-started).
