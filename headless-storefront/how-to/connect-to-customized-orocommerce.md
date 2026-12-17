<!-- meta: description = Generate a project-specific Storefront JavaScript SDK for the custom API resources and fields of your OroCommerce application, and use them in an application based on the Nuxt reference storefront -->

<a id="dev-doc-headless-storefront-how-to-connect-to-customized-orocommerce"></a>

# Connect to a Customized OroCommerce Application

This page shows how to use the custom API resources and fields of your OroCommerce application in an application based on the Nuxt reference storefront. The Storefront JavaScript SDK package has the API classes and models of the standard Storefront API. For the custom resources and fields, you generate a project-specific SDK from the OpenAPI specification of your application, so that the TypeScript compiler checks their names and types in your code. For the details of the generation, see [Generating a Project-Specific SDK](../sdk/extending.md#dev-doc-headless-storefront-sdk-extending).

## Before You Begin

The steps on this page use the `oroapi.config.mjs` file and the `generate-sdk` script of the sample storefront application (see [Run the Reference Storefront](../get-started/run-reference-storefront.md#dev-doc-headless-storefront-get-started-run-reference-storefront)). If your application does not have them, copy them from the sample storefront application.

The generation runs OpenAPI Generator, which needs Java 11 or later on the computer where you generate the SDK. To generate the SDK without a local Java installation, use Docker (see [Generate the SDK in Docker]()). For the Node.js and pnpm versions, see [Browser and Runtime Support](../reference/browser-and-runtime-support.md#dev-doc-headless-storefront-reference-browser-and-runtime-support).

## Make the Resources Available in the Storefront API

Add the custom resources and fields to the Storefront API of your OroCommerce application, as described in [Storefront REST API](../../backend/api/storefront.md#web-api-storefront). By default, the Storefront API excludes the custom fields that are not configured explicitly in `Resources/config/oro/api_frontend.yml`.

Before you generate the SDK, open the API sandbox at `https://<hostname>/api/doc`, and check that the resources and fields are there and that the requests return the expected data.

## Get the OpenAPI Specification

In the OroCommerce application directory, run the [oro:api:doc:open-api:dump](../../backend/api/commands.md#oroapidocopenapidump-command) command:

```bash
php bin/console oro:api:doc:open-api:dump --view=frontend_rest_json_api --format=yaml > specification.yml
```

You can also create the specification in the YAML format and download it in the back-office, in **System > Integrations > OpenAPI Specifications** (see [OpenAPI Specifications Management](../../user/back-office/system/integrations/openapi-specifications/index.md#admin-openapi-specifications)).

Save the specification as the `specification.yml` file in the root directory of your storefront application.

The command includes all resources of the API unless you limit them with the `--entity` option. Keep all resources in the specification. The server routes of the reference storefront layer and the utilities of the SDK use the API classes and models of standard resources, so a limited specification must still include them (see [OpenAPI Specification Requirements](../sdk/extending.md#dev-doc-headless-storefront-sdk-extending-specification) in Generating a Project-Specific SDK).

## Generate the SDK

The sample storefront application has the configuration and the script for the generation:

* the `oroapi.config.mjs` file sets `specification.yml` as the input and `.orosdk` as the output directory;
* the `generate-sdk` script of `package.json` runs the `oro-storefront-generate-external-api` command of the SDK package and then `nuxt prepare`.

Keep `.orosdk` as the output directory in `oroapi.config.mjs`, because the reference storefront layer looks for the project-specific SDK there (see [Use a Project-Specific SDK in Nuxt](../sdk/extending.md#dev-doc-headless-storefront-sdk-extending-nuxt)).

In the root directory of the application, run the script:

```bash
pnpm generate-sdk
```

The command generates the project-specific SDK in the `.orosdk` directory. When Nuxt prepares or builds the application, the `@orosdk`, `@orosdk/middleware`, and `@orosdk/utils` aliases point to this directory instead of the SDK package. The reference storefront layer imports the SDK only through these aliases, so its server routes use the project-specific SDK too.

To check the types of the application with the project-specific SDK, run the `typecheck` script. It runs `nuxt prepare` and `nuxt typecheck`:

```bash
pnpm typecheck
```

### Generate the SDK in Docker

The `compose.yaml` file of the sample storefront application has the `generate-sdk` service, which generates the SDK in a container with Java:

1. Build the image of the service, with the `.npmrc` file described in [Build the Docker Image](../nuxt-storefront/build-and-deployment/build.md#dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-build-docker):
   ```bash
   ORO_NPMRC=~/.npmrc.oro docker compose --profile tools build generate-sdk
   ```

   The image contains the SDK package of the version set in `package.json`. Build the image again after you update the SDK package.
2. Create the `.orosdk` directory, so that your user owns it. Otherwise, Docker creates it with the root user as the owner:
   ```bash
   mkdir -p .orosdk
   ```
3. Run the service:
   ```bash
   docker compose run --rm generate-sdk
   ```

   The service reads the `specification.yml` file of the application directory and copies the generated SDK into the `.orosdk` directory.
4. Run `pnpm exec nuxt prepare`, so that the aliases point to the generated SDK.

### Generate the SDK in a Build

The `.gitignore` file of the sample storefront application lists `.orosdk` and `specification.yml`, so Git does not track the generated SDK and the specification. In this case, each development environment and each build generates the SDK before the type check and the build. Make the specification file available in these environments. For example, a CI build runs the following commands:

```bash
pnpm install
pnpm generate-sdk
pnpm typecheck
pnpm build
```

Without the generated SDK, the aliases point to the SDK package, and the TypeScript compiler reports errors for the code that uses the custom resources and fields.

The Docker build of the sample storefront application copies the application directory into the image, with the `.orosdk` directory. So generate the SDK before you build the image.

## Use the Custom Fields and Resources

A field added to an existing resource appears in the `attributes` or `relationships` of the generated models, so the TypeScript compiler checks its name and type. A response still contains only the requested fields: a request with sparse fieldsets (the `fields[...]` parameters) returns only the listed fields, and a related resource is included only for a relationship listed in the `include` parameter (see [TypeScript Types and Models](../sdk/typescript-types.md#dev-doc-headless-storefront-sdk-typescript-types)).

Of the server routes of the reference storefront layer, only the `/api/productsearch` route uses sparse fieldsets: it requests only the product fields shown in a product listing. The other routes return all attributes of the resource, including the custom ones.

For example, a page reads a custom `acmeWarrantyPeriod` attribute of a product loaded from the `/api/products/<id>` route. Replace it with a field of your application:

```html
<script setup lang="ts">
const route = useRoute();
const { data: product } = await useOroFetch(`/api/products/${route.params.id}`);
</script>

<template>
    <p>{{ product?.attributes?.acmeWarrantyPeriod }}</p>
</template>
```

`useOroFetch()` takes the type of `product` from the return type of the server route, `ProductsModelNormalized` of the project-specific SDK, so the TypeScript compiler knows the custom attribute.

The `GET` routes of the reference storefront layer pass their query parameters to the SDK (see [Data Fetching](../architecture/data-fetching.md#dev-doc-headless-storefront-architecture-data-fetching)). So a page can request a custom relationship with the `include` query parameter. The value replaces the default `include` value of the route, so repeat the default relationships, for example, `images,inventoryStatus` for `/api/products/<id>`. The following request adds a custom `acmeWarranty` relationship:

```typescript
const { data: product } = await useOroFetch(`/api/products/${route.params.id}`, {
    query: { include: 'images,inventoryStatus,acmeWarranty' },
});
```

To show a custom product field on the product cards of a listing, add a server route with the same path and method to your application, `server/api/productsearch/index.get.ts`. Nitro uses the route of the application instead of the route of the layer. Copy the code of the layer route, and add your field to the `fieldsProducts` list. The copied route does not receive the changes of the layer route in new layer versions (see [Upgrading the Reference Storefront](../nuxt-storefront/upgrading.md#dev-doc-headless-storefront-nuxt-storefront-upgrading)).

For a custom resource, add a server route that requests it, as described in [Retrieve a Custom API Resource](retrieve-custom-api-resource.md#dev-doc-headless-storefront-how-to-retrieve-custom-api-resource). For the changes of the components that show the data, see [Customize a Component](customize-component.md#dev-doc-headless-storefront-how-to-customize-component).

## Regenerate the SDK

Generate the SDK again in the following cases:

* the Storefront API of your OroCommerce application changes, for example, after you add a resource or a field, or after an upgrade of OroCommerce (get the new specification first);
* you update the SDK package (the generation can use the existing specification).

Then run `pnpm generate-sdk` and `pnpm typecheck`. For the details, see [Regenerate the SDK](../sdk/extending.md#dev-doc-headless-storefront-sdk-extending-regenerate) in Generating a Project-Specific SDK.

## Use the SDK Package Again

To stop using the project-specific SDK, delete the `.orosdk` directory and run `nuxt prepare`:

```bash
rm -rf .orosdk
pnpm exec nuxt prepare
```

The aliases then point to the SDK package. The TypeScript compiler reports errors for the code that uses the custom API classes and fields, so remove this code, and check the result with `pnpm typecheck`.

<!-- Frontend -->
