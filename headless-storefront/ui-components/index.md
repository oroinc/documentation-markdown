<!-- meta: description = The UI component library for headless storefronts, with a framework-agnostic foundation of TypeScript types, SCSS styles, and design tokens, and Vue 3 components -->

<a id="dev-doc-headless-storefront-ui-components"></a>

# UI Component Library

The UI component library (`@oroinc/commerce-ui`) provides design resources and UI components for the storefront interface. It is one library with a framework-agnostic foundation and Vue 3 components:

* Framework-agnostic foundation — TypeScript types, helper functions, SCSS styles, and design tokens. The foundation does not import Vue, so storefronts built with other frameworks can also use it.
* Vue 3 components — The components, composables, and directives, built on the foundation.

The Nuxt reference storefront uses the library, but the library does not depend on the reference storefront or on Nuxt. The Vue 3 components work in any Vue 3 application. In a Nuxt application, the `@oroinc-enterprise/commerce-ui-nuxt` Nuxt module registers the components, composables, and directives of the library.

The library does not retrieve data. To retrieve data from OroCommerce, use the [Storefront JavaScript SDK](../sdk/index.md#dev-doc-headless-storefront-sdk).

The section has the following pages:

* [Installation](installation.md#dev-doc-headless-storefront-ui-components-installation) — Install the library and the Nuxt module, and find the entry points of the library package.
* [Design Tokens and Styling](design-tokens-and-styling.md#dev-doc-headless-storefront-ui-components-design-tokens-and-styling) — Use the design tokens, the stylesheets, and the cascade layers of the library, and change the theme values.
* [Component Catalog](component-catalog.md#dev-doc-headless-storefront-ui-components-component-catalog) — Find the Vue 3 components, composables, and directives of the library.
* [Framework Integration](framework-integration.md#dev-doc-headless-storefront-ui-components-framework-integration) — Use the library in a Nuxt application, in another Vue 3 application, or in a storefront built with another framework.
* [Accessibility and Right-to-Left Support](accessibility-and-rtl.md#dev-doc-headless-storefront-ui-components-accessibility-and-rtl) — Learn about the accessibility and right-to-left support of the components.
* [Extending Components](extending-components.md#dev-doc-headless-storefront-ui-components-extending-components) — Change the classes, the styles, and the markup of the components.
