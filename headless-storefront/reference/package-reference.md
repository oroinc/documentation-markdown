<!-- meta: description = The npm packages of the headless storefront and the OroCommerce Composer packages for headless storefronts, their registries, entry points, commands, and Nuxt modules -->

<a id="dev-doc-headless-storefront-reference-package-reference"></a>

# Package Reference

The storefront application uses npm packages, and OroCommerce uses Composer packages for the integration with headless storefronts.

## npm Packages

The packages under the `@oroinc` and `@oroinc-enterprise` scopes are in the Oro package registry (see [Access to the Oro Package Registry](../get-started/prerequisites.md#dev-doc-headless-storefront-get-started-prerequisites-registry)).

### Storefront JavaScript SDK

| Package                                      | Purpose                                                                                                                                                                                                                                                                                                                                                |
|----------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `@oroinc-enterprise/storefront-json-api-sdk` | Install it to send Storefront API requests from JavaScript or TypeScript code: the [Storefront JavaScript SDK](../sdk/index.md#dev-doc-headless-storefront-sdk), with the `@oroinc-enterprise/storefront-json-api-sdk`, `/middleware`, and `/utils` entry points. Its `oro-storefront-generate-external-api` command generates a project-specific SDK. |
| `@oroinc-enterprise/json-api-sdk-generator`  | Install it only to generate a standalone API client, for example, for the back-office API, with the `oro-generate-api` command. For a project-specific SDK, use the command of the SDK package, which depends on this package.                                                                                                                         |

### UI Component Library and Validation Library

| Package                               | Purpose                                                                                                                                                                                                                                                                                             |
|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `@oroinc/commerce-ui`                 | Install it to use the framework-agnostic foundation of the [UI component library](../ui-components/index.md#dev-doc-headless-storefront-ui-components) in an application without Vue (see [Installation](../ui-components/installation.md#dev-doc-headless-storefront-ui-components-installation)). |
| `@oroinc/commerce-ui-vue`             | Install it to use the Vue 3 components of the library in a Vue or Nuxt application (see [Component Catalog](../ui-components/component-catalog.md#dev-doc-headless-storefront-ui-components-component-catalog)).                                                                                    |
| `@oroinc-enterprise/commerce-ui-nuxt` | Add it to use the UI component library in a Nuxt application (see [Framework Integration](../ui-components/framework-integration.md#dev-doc-headless-storefront-ui-components-framework-integration)).                                                                                              |
| `@oroinc/validation`                  | Install it to validate storefront forms with the constraints and the message templates of the server-side validation rules of OroCommerce (see [Form Validation](../ui-components/component-catalog.md#dev-doc-headless-storefront-ui-components-component-catalog-validation)).                    |

### Nuxt Reference Storefront

The reference storefront layer, `@oroinc-enterprise/nuxt-storefront`, is the Nuxt layer extended by your application. The sample storefront application, `@oroinc-enterprise/storefront-nuxt`, is an application that extends this layer.

| Package                                       | Purpose                                                                                                                                                                                                                                                                                     |
|-----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `@oroinc-enterprise/nuxt-storefront`          | The reference storefront layer to extend: a Nuxt layer with the storefront pages, layouts, components, server routes, and the `oro-embedded-fragment` module for embedded pages (see [Nuxt Reference Storefront](../nuxt-storefront/index.md#dev-doc-headless-storefront-nuxt-storefront)). |
| `@oroinc-enterprise/nuxt-csrf`                | The Nuxt module that applies the CSRF checks of the reference storefront to state-changing requests (see [CSRF Protection](../architecture/authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-csrf) for the exact rules).                  |
| `@oroinc-enterprise/nuxt-oroapi-sdk-resolver` | The Nuxt module that defines the `@orosdk` aliases for the SDK package or a project-specific SDK (see [Generating a Project-Specific SDK](../sdk/extending.md#dev-doc-headless-storefront-sdk-extending)).                                                                                  |
| `@oroinc-enterprise/nuxt-lighthouse`          | Add it as a development dependency to audit the storefront pages with Lighthouse. Its `nuxt-lighthouse` command fails when a score is below its threshold. The layer does not register this module.                                                                                         |
| `@oroinc-enterprise/storefront-nuxt`          | The sample application that extends the reference storefront layer, as a starting point for your application (see [Run the Reference Storefront](../get-started/run-reference-storefront.md#dev-doc-headless-storefront-get-started-run-reference-storefront)).                             |

The reference storefront layer installs the SDK, the UI component library, and the validation library, and registers the `@oroinc-enterprise/commerce-ui-nuxt`, `@oroinc-enterprise/nuxt-csrf`, and `@oroinc-enterprise/nuxt-oroapi-sdk-resolver` modules. So an application that extends the layer does not add these packages itself. The sample storefront application adds only `@oroinc-enterprise/nuxt-lighthouse`, as a development dependency.

For the versions of these packages, see [Version Compatibility](version-compatibility.md#dev-doc-headless-storefront-reference-version-compatibility).

### Commands

| Command                                | Description                                                                                                                                                                                                                                |
|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `oro-storefront-generate-external-api` | Generates a project-specific Storefront JavaScript SDK (see [Generating a Project-Specific SDK](../sdk/extending.md#dev-doc-headless-storefront-sdk-extending)). Package: `@oroinc-enterprise/storefront-json-api-sdk`.                    |
| `oro-generate-api`                     | Generates a standalone API client without the SDK utilities and middleware (see [Generating a Project-Specific SDK](../sdk/extending.md#dev-doc-headless-storefront-sdk-extending)). Package: `@oroinc-enterprise/json-api-sdk-generator`. |
| `nuxt-lighthouse`                      | Audits the storefront pages with Lighthouse (see [Testing](../nuxt-storefront/testing.md#dev-doc-headless-storefront-nuxt-storefront-testing)). Package: `@oroinc-enterprise/nuxt-lighthouse`.                                             |

## Composer Packages

To add the support for headless storefronts to OroCommerce, require `oro/headless-storefront`. It requires `oro/headless`, which requires `oro/oauth2-server`, so Composer installs all three packages:

| Package                   | Purpose                                                                                                                                                                                                                                                                                                                                                                                                                              |
|---------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `oro/headless`            | [OroHeadlessApplicationBundle](../../bundles/platform/HeadlessApplicationBundle/index.md#bundle-docs-platform-headless-application-bundle), which adds the **Headless Applications** page to the back-office. The package requires `oro/oauth2-server`.                                                                                                                                                                              |
| `oro/headless-storefront` | [OroHeadlessStorefrontBundle](../../bundles/commerce/HeadlessStorefrontBundle/index.md#bundle-docs-commerce-headless-storefront-bundle), which adds the **General Storefront** application type, and [OroStorefrontEmbeddedBundle](../../bundles/commerce/StorefrontEmbeddedBundle/index.md#bundle-docs-commerce-storefront-embedded-bundle), which adds support for embedded storefront pages. The package requires `oro/headless`. |
| `oro/oauth2-server`       | [OroOAuth2ServerBundle](../../bundles/platform/OAuth2ServerBundle/index.md#bundle-docs-platform-oauth2-server-bundle), the OAuth 2.0 server of OroCommerce, including [Session Transfer](../../bundles/platform/OAuth2ServerBundle/session-transfer.md#bundle-docs-platform-oauth2-server-bundle-session-transfer).                                                                                                                  |

For the installation, see [Prerequisites](../get-started/prerequisites.md#dev-doc-headless-storefront-get-started-prerequisites).

<!-- Frontend -->
