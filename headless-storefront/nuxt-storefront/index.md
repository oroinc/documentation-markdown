<!-- meta: description = Configure, customize, test, deploy, and upgrade a storefront application based on the Nuxt reference storefront -->

<a id="dev-doc-headless-storefront-nuxt-storefront"></a>

# Nuxt Reference Storefront

The Nuxt reference storefront is a storefront implementation built with Nuxt. It is distributed as a Nuxt layer, the reference storefront layer (`@oroinc-enterprise/nuxt-storefront`). Your storefront application extends this layer. The layer includes the storefront pages and components, the server routes that call the Storefront API, and the sign-in and session handling.

This section describes how to configure, customize, test, deploy, and upgrade an application based on the reference storefront layer. To set up a local development environment first, see [Run the Reference Storefront](../get-started/run-reference-storefront.md#dev-doc-headless-storefront-get-started-run-reference-storefront).

* [Overview and Project Structure](project-structure.md#dev-doc-headless-storefront-nuxt-storefront-project-structure) — How your application extends the reference storefront layer, and how the files of the application and of the layer are organized.
* [Configuration](configuration.md#dev-doc-headless-storefront-nuxt-storefront-configuration) — Configure the storefront with environment variables, the application configuration, and Nuxt module options.
* [Routing and Page Types](routing-and-page-types.md#dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types) — The routes from page files, menu files, and server routes, and the API-based, embedded, and delegated pages.
* [Rendering, Data Fetching, and State Management](rendering-and-state.md#dev-doc-headless-storefront-nuxt-storefront-rendering-and-state) — Load data, send requests, keep shared state, and set page titles and metadata in your pages and components.
* [Customization](customization.md#dev-doc-headless-storefront-nuxt-storefront-customization) — Extend and override the pages, components, layouts, menus, and styles of the layer.
* [Testing](testing.md#dev-doc-headless-storefront-nuxt-storefront-testing) — Check the types and audit the pages with Lighthouse.
* [Build and Deployment](build-and-deployment/index.md#dev-doc-headless-storefront-nuxt-storefront-build-and-deployment) — Build the storefront and run it on a Node.js server, in Docker, on Vercel, or on Cloudflare Workers.
* [Upgrading the Reference Storefront](upgrading.md#dev-doc-headless-storefront-nuxt-storefront-upgrading) — Update your application to a new version of the packages and check your customizations.

For how the Nuxt reference storefront works, see [Architecture](../architecture/index.md#dev-doc-headless-storefront-architecture). For step-by-step instructions for common development tasks, see [How-To Guides](../how-to/index.md#dev-doc-headless-storefront-how-to).

A headless storefront does not require the reference storefront. You can also build a storefront with a framework of your choice and the Storefront JavaScript SDK (see [Build Your Own Storefront](../build-your-own/index.md#dev-doc-headless-storefront-build-your-own)).
