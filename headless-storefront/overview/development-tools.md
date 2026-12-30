<!-- meta: description = The Storefront JavaScript SDK, the UI component library, the validation library, and the Nuxt reference storefront provided by OroCommerce for headless storefront development, their packages, release model, and compatibility -->

<a id="dev-doc-headless-storefront-overview-development-tools"></a>

# Development Tools and Compatibility

OroCommerce provides a Storefront JavaScript SDK, a UI component library, a validation library, and a Nuxt reference storefront to support headless storefront development. You can extend the reference storefront or build your own storefront with the development tools that fit your technology stack.

#### NOTE
The headless storefront development tools are currently in developer preview.

![Your storefront application extends the reference storefront layer. The layer uses the Storefront JavaScript SDK, the Nuxt module that integrates the UI component library, and the validation library. The SDK sends Storefront API requests to OroCommerce.](img/headless-storefront/storefront-packages.png)

The diagram shows the packages and their dependencies. Besides the Storefront API requests sent with the SDK, the reference storefront also shows embedded storefront pages and delegates checkout to OroCommerce (see [Architecture Overview](architecture-overview.md#dev-doc-headless-storefront-overview-architecture-overview)).

## Storefront JavaScript SDK

The [Storefront JavaScript SDK](../sdk/index.md#dev-doc-headless-storefront-sdk) is written in TypeScript. It provides a typed client for the Storefront API and utility functions for common storefront development tasks, such as grouping product prices and building category paths.

The API client is generated from the OpenAPI specification of the Storefront API. The SDK package has only the API classes of the resources used by the Nuxt reference storefront. For other or custom API resources, you can generate a project-specific SDK from the OpenAPI specification of your OroCommerce application. The project-specific SDK includes the generated API client and a copy of the SDK utilities. It replaces the packaged SDK in your application.

| Package                                      | Description                                                                                    |
|----------------------------------------------|------------------------------------------------------------------------------------------------|
| `@oroinc-enterprise/storefront-json-api-sdk` | TypeScript client for the Storefront API and utilities for common storefront development tasks |
| `@oroinc-enterprise/json-api-sdk-generator`  | Command-line tool that generates a TypeScript API client from an OpenAPI specification         |

## UI Component Library

The [UI component library](../ui-components/index.md#dev-doc-headless-storefront-ui-components) provides reusable design resources and UI components for storefront development. It consists of a framework-agnostic foundation and component implementations for Vue 3.

The framework-agnostic foundation includes TypeScript types, SCSS styles, and design tokens. Storefronts built with other frameworks can also use the foundation. The Vue 3 components include buttons, dialogs, galleries, carousels, pagination controls, grids, search components, and breadcrumbs.

| Package                               | Description                                                                             |
|---------------------------------------|-----------------------------------------------------------------------------------------|
| `@oroinc/commerce-ui`                 | Framework-agnostic design resources: types, helper functions, styles, and design tokens |
| `@oroinc/commerce-ui-vue`             | Vue 3 UI components, composables, and directives                                        |
| `@oroinc-enterprise/commerce-ui-nuxt` | Nuxt module that integrates the UI component library into a Nuxt application            |

<a id="dev-doc-headless-storefront-overview-development-tools-validation-library"></a>

## Validation Library

The validation library provides client-side validation constraints for storefront forms and the message templates of the validation errors. The constraints implement the server-side validation rules of OroCommerce that check a single value, such as `NotBlank`, `Length`, and `Email`.

Each constraint is a <a href="https://standardschema.dev/" target="_blank">Standard Schema</a>, and the `fields()` function combines the constraints of a form into one Standard Schema. The library does not depend on a framework or on the UI component library.

With client-side validation, a form shows the errors before it is submitted. OroCommerce still validates the submitted data on the server.

| Package              | Description                                                       |
|----------------------|-------------------------------------------------------------------|
| `@oroinc/validation` | Validation constraints and message templates for storefront forms |

## Nuxt Reference Storefront

The [Nuxt reference storefront](../nuxt-storefront/index.md#dev-doc-headless-storefront-nuxt-storefront) is a storefront implementation built with Nuxt and distributed as a reusable Nuxt layer. It uses the Storefront JavaScript SDK, the UI component library, and the validation library. It provides storefront pages, layouts, components, server-side API integration, session management, the integration of embedded storefront pages and delegated checkout, composables, and internationalization support.

Your project-specific storefront application extends the reference storefront layer and adds or overrides functionality as needed. New versions of the reference storefront are released as package updates. To adopt a new version, upgrade the Nuxt layer dependency of your application and adapt your project-specific customizations where necessary.

| Package                              | Description                                                               |
|--------------------------------------|---------------------------------------------------------------------------|
| `@oroinc-enterprise/nuxt-storefront` | Reusable Nuxt layer with the reference storefront implementation          |
| `@oroinc-enterprise/storefront-nuxt` | Sample storefront application that extends the reference storefront layer |

## Release Status and Versioning

The packages of the SDK, the UI component library, the validation library, and the reference storefront layer are released together under the same version number. They depend on each other with exact versions, so use the same version of all these packages in your application.

## Package Availability

The packages under the `@oroinc` and `@oroinc-enterprise` scopes are distributed through the Oro package registry, which requires authorized access. For the registry configuration, see [Prerequisites](../get-started/prerequisites.md#dev-doc-headless-storefront-get-started-prerequisites).

## OroCommerce Compatibility

The Nuxt reference storefront requires a [headless application](../../user/back-office/system/integrations/headless-applications.md#back-office-integrations-headless-applications).

For the supported combinations of OroCommerce versions and package versions, see [Version Compatibility](../reference/version-compatibility.md#dev-doc-headless-storefront-reference-version-compatibility).

<!-- Frontend -->
