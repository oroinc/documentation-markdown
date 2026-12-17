<!-- meta: description = The Node.js, pnpm, and Java versions required by the headless storefront packages, the server runtime of the Nuxt reference storefront, and the browser requirements of the packages -->

<a id="dev-doc-headless-storefront-reference-browser-and-runtime-support"></a>

# Browser and Runtime Support

This page lists the versions of the tools required by the headless storefront packages, the server runtimes of the Nuxt reference storefront, and the supported browsers.

## Development Tools

| Tool                                                         | Version          | Required for                                                                                                                                                                       |
|--------------------------------------------------------------|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://nodejs.org/en/" target="_blank">Node.js</a> | 24 LTS or later  | The Nuxt reference storefront layer, the sample storefront application, and the generation of a project-specific SDK with the `@oroinc-enterprise/json-api-sdk-generator` package. |
| <a href="https://pnpm.io/" target="_blank">PNPM</a>          | 10.16.1 or later | The sample storefront application.                                                                                                                                                 |
| Java                                                         | 11 or later      | The generation of a project-specific SDK. The generator runs OpenAPI Generator, and stops with an error if the `java` command is not available.                                    |

For the installation of these tools, see [Prerequisites](../get-started/prerequisites.md#dev-doc-headless-storefront-get-started-prerequisites).

<a id="dev-doc-headless-storefront-reference-browser-and-runtime-support-server-runtime"></a>

## Server Runtime

The Nuxt reference storefront layer builds a Node.js server with the `node-server` preset of Nitro (see [Deployment Architecture](../architecture/deployment.md#dev-doc-headless-storefront-architecture-deployment)). The `vercel.json` file of the sample storefront application builds the application with the `vercel` preset instead. For the deployment platforms, see [Build and Deployment](../nuxt-storefront/build-and-deployment/index.md#dev-doc-headless-storefront-nuxt-storefront-build-and-deployment).

The server code of the reference storefront imports the `node:crypto` module of Node.js for the CSRF tokens and for the storage keys of embedded sessions. So a server runtime other than Node.js must provide at least this module.

<a id="dev-doc-headless-storefront-reference-browser-and-runtime-support-browsers"></a>

## Browsers

The headless storefront supports the latest versions of the following browsers:

* Mozilla Firefox;
* Google Chrome;
* Microsoft Edge;
* Safari.

The Nuxt build of the reference storefront uses the default browser targets of Nuxt and Vite.

### Request Header Dependencies

The security checks of the Nuxt reference storefront depend on the `Sec-Fetch-Site` request header set by the browser:

* the CSRF check: the storefront server checks the CSRF token of a `POST`, `PUT`, `PATCH`, or `DELETE` request only when this header is `same-site` or `cross-site`, and does not check a request without this header (see [CSRF Protection](../architecture/authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-csrf));
* the proxy of embedded pages: the storefront server refuses requests with `cross-site` in this header, and accepts requests without this header (see [Security](../architecture/embedded-pages.md#dev-doc-headless-storefront-architecture-embedded-pages-security) in Embedded Storefront Pages).

## Storefront JavaScript SDK Runtime

The SDK sends the requests with the Fetch API, on the server and in the browser. By default, it uses the global `fetch` function. To use another implementation, pass it in the `fetchApi` option of the `Configuration` class (see [Installation and Configuration](../sdk/installation-and-configuration.md#dev-doc-headless-storefront-sdk-installation-and-configuration)).

The SDK supports Node.js 24 LTS or later on the server, and the browsers listed in [Browsers](#dev-doc-headless-storefront-reference-browser-and-runtime-support-browsers).

<!-- Frontend -->
