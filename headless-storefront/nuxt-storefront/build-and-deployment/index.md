<!-- meta: description = Build the Nuxt reference storefront for production and deploy it to your own server, Docker, Vercel, or Cloudflare Workers -->

<a id="dev-doc-headless-storefront-nuxt-storefront-build-and-deployment"></a>

# Build and Deployment

This section describes how to build the Nuxt reference storefront and run it on a Node.js server, in a Docker container, on Vercel, or on Cloudflare Workers. For the parts of a deployment that do not depend on the platform, such as HTTPS, load balancers, session storage, and the URLs of the headless application, see [Deployment Architecture](../../architecture/deployment.md#dev-doc-headless-storefront-architecture-deployment).

Some settings are read when the build runs, and changing them requires a new build. Check them before you choose a deployment workflow (see [Configuration](../configuration.md#dev-doc-headless-storefront-nuxt-storefront-configuration)).

* [Build and Run the Storefront](build.md#dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-build) — Create the production build, run it with Node.js or PM2, and build the Docker image.
* [Deploy to Vercel](vercel.md#dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-vercel) — Build the storefront with the Vercel preset and deploy it with the Vercel CLI or from a Git repository.
* [Deploy to Cloudflare Workers](cloudflare.md#dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-cloudflare) — Build the storefront for Cloudflare Workers and deploy it with Wrangler.
* [Connect to OroCommerce in OroCloud](orocloud.md#dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-orocloud) — Allow the requests of a storefront hosted elsewhere in the web application firewall of an OroCommerce application in OroCloud.
