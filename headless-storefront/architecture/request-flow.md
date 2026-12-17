<!-- meta: description = The requests between the browser, the storefront server, and OroCommerce for an API-based page, an embedded storefront page, and checkout delegated to OroCommerce, with the Nuxt reference storefront as the example -->

<a id="dev-doc-headless-storefront-architecture-request-flow"></a>

# Request Flows

This page describes the requests between the browser, the storefront server, and OroCommerce for the three integration approaches: API-based pages, embedded pages, and delegated pages.

The steps show the requests of the Nuxt reference storefront. A storefront built with another framework can use the same OroCommerce interfaces with its own routes, components, and server code. For the components and the integration approaches, see [Architecture Overview](../overview/architecture-overview.md#dev-doc-headless-storefront-overview-architecture-overview).

## Requests to OroCommerce

In the Nuxt reference storefront, the storefront server sends most requests to OroCommerce. The browser sends requests to OroCommerce directly for the sign-in and sign-out, for the delegated pages, and for the images of embedded pages.

The following table shows the component that sends each request to OroCommerce. Some requests start in the browser and reach OroCommerce through the storefront server, such as the AJAX requests of embedded pages.

| Request                                                                    | Sent to OroCommerce by   | Details                                                                                                                                                              |
|----------------------------------------------------------------------------|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Storefront API requests                                                    | Storefront server        | [Data Fetching](data-fetching.md#dev-doc-headless-storefront-architecture-data-fetching)                                                                             |
| Token requests to `/oauth2-token`                                          | Storefront server        | [Authentication and Sessions](authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions)                                   |
| The sign-in page (`/oauth2-token/authorize`)                               | Browser                  | [Customer User Sign-In](authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-sign-in)                                 |
| The sign-out endpoint (`/oauth2-token/logout`)                             | Browser                  | [Customer User Sign-In](authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-sign-in)                                 |
| Session Transfer token requests                                            | Storefront server        | [Session Transfer](authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-session-transfer)                             |
| The Session Transfer consume URL for embedded pages                        | Storefront server        | [Session Transfer for Embedded Pages](authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-session-transfer-embedded) |
| Fragment requests                                                          | Storefront server        | [Embedded Page]()                                                                                                                                                    |
| AJAX requests and form submissions of embedded pages                       | Storefront server        | [Embedded Page]()                                                                                                                                                    |
| Theme files under `/build` missing from the build output of the storefront | Storefront server        | [Theme Files in the Build Output](rendering-and-caching.md#dev-doc-headless-storefront-architecture-rendering-and-caching-theme-files)                               |
| Images on embedded pages                                                   | Browser                  | [Embedded Requests](../../bundles/commerce/StorefrontEmbeddedBundle/index.md#bundle-docs-commerce-storefront-embedded-bundle-embedded-requests)                      |
| The Session Transfer consume URL for delegated pages                       | Browser                  | [Delegated Checkout]()                                                                                                                                               |
| Delegated pages, such as checkout                                          | Browser                  | [Delegated Checkout]()                                                                                                                                               |

<a id="dev-doc-headless-storefront-architecture-request-flow-api-based"></a>

## API-Based Page

The following steps show how the Nuxt reference storefront renders a product page, such as `/product/view/42`. The example uses two URLs with the same path: `/api/products/42` on the storefront server is a server route of the storefront application, and `/api/products/42` on OroCommerce is the Storefront API resource.

![The browser requests /product/view/42 from the storefront server. During page rendering, the storefront server calls its /api/products/42 server route directly with the browser cookies. The server route sends GET /api/products/42 to the Storefront API of OroCommerce with the access token of the session, if any, and receives a JSON:API response. It returns the normalized product data to the page rendering, which returns the HTML with the product data to the browser. The browser hydrates the page. Later, when the user opens another API-based page, the browser requests /api/productsearch from the server routes, which send a Storefront API request to OroCommerce and return the normalized data. The browser does not send requests to the Storefront API.](img/headless-storefront/request-flow-api-based.png)
1. The browser requests the page from the storefront server.
2. The storefront server renders the page. The page component requests the product data from the `/api/products/42` server route of the storefront application. During server-side rendering, Nuxt calls the server route directly, without an HTTP request, and passes the cookies of the browser request to it.
3. The server route reads the storefront application session of the browser. If the browser has a session, the server route sends the Storefront API request to OroCommerce with the access token of the session, which belongs to a customer user or to a customer visitor. Otherwise, it sends the request without an access token.
4. OroCommerce returns a JSON:API response. The server route normalizes it with the Storefront JavaScript SDK and returns the product data to the page component.
5. The storefront server returns the HTML of the page with the product data. In the browser, Nuxt hydrates the page and starts its interactive components.
6. When the user opens another API-based page in the browser, the page component requests the data from the server routes, such as `/api/productsearch`. The browser does not send requests to the Storefront API.

For the session and the access token, see [Authentication and Sessions](authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions).

<a id="dev-doc-headless-storefront-architecture-request-flow-embedded"></a>

## Embedded Page

The Nuxt reference storefront uses the same paths for embedded pages as OroCommerce. For example, both applications use `/customer/order` for the order history. The steps below show how the storefront renders this page. For the components of embedded pages, see [Embedded Storefront Pages](embedded-pages.md#dev-doc-headless-storefront-architecture-embedded-pages).

![The browser requests /customer/order from the storefront server. The page rendering sends a fragment request to the /oro-embedded-fragment/embedded_orders server route. If there is no OroCommerce session yet, the server route opens one with Session Transfer and receives 303 See Other with a session cookie. The server route sends GET /embedded/fragment/embedded_orders to OroCommerce with the session cookie and the X-Oro-Embedded header, receives the fragment response as JSON, and returns the fragment to the page rendering. The storefront server returns the HTML with the fragment markup. The browser loads the stylesheets and embedded_app.js and calls OroEmbeddedFragmentRuntime.init(). When the user works with the datagrid or a form, the browser sends an AJAX request to /__oro/<OroCommerce path>. The /__oro proxy forwards it to OroCommerce with the session cookie and the X-Oro-Embedded header, and returns the response with only the CSRF cookie and with redirects changed to /__oro.](img/headless-storefront/request-flow-embedded.png)

### Fragment Request

1. The browser requests `/customer/order` from the storefront server.
2. The storefront server renders the page. The page uses the `OroEmbeddedFragment` component to show the `embedded_orders` fragment. The component requests the fragment from the `/oro-embedded-fragment/embedded_orders` server route.
3. The server route finds the OroCommerce storefront session for the access token of the storefront application session. If the storefront server does not have this session yet, it opens the session with [Session Transfer](authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-session-transfer-embedded).
4. The server route sends the [fragment request](../../bundles/commerce/StorefrontEmbeddedBundle/index.md#bundle-docs-commerce-storefront-embedded-bundle-fragment-request) `GET /embedded/fragment/embedded_orders` to OroCommerce. The request includes the following data:
   * the OroCommerce session cookie;
   * the `X-Oro-Embedded` header;
   * the query string of the storefront page, such as the filters and the page number of a datagrid;
   * the `User-Agent`, `X-Localization-ID`, and `X-Currency` headers of the browser request, if the browser request has them.
5. OroCommerce runs the controller of the order history page with the usual access checks and returns the [fragment response](../../bundles/commerce/StorefrontEmbeddedBundle/index.md#bundle-docs-commerce-storefront-embedded-bundle-fragment-response).

### Rendering and Runtime

1. The storefront server inserts the markup of the fragment into the HTML of the page during server-side rendering, and returns the HTML to the browser.
2. The page loads the theme stylesheets of the fragment from the `/oro-embedded-fragment/styles` server route. This route changes the CSS selectors so that the styles apply only to the fragment.
3. The browser loads the JavaScript runtime (`/build/<theme>/embedded_app.js`) from the storefront server. The component calls `window.OroEmbeddedFragmentRuntime.init()` with `/__oro` as the `proxyPrefix`. The runtime starts the page components of the fragment, such as the datagrid, the forms, and the actions.

The browser loads the other theme files under `/build` from the storefront server too. The storefront server forwards these requests to OroCommerce, unless the production build of the storefront already contains these files. For details, see [Theme Files in the Build Output](rendering-and-caching.md#dev-doc-headless-storefront-architecture-rendering-and-caching-theme-files).

### AJAX Requests

1. The page components send their AJAX requests and form submissions to the storefront server. The URLs of these requests are OroCommerce paths with the `/__oro` prefix, for example, `/__oro/<OroCommerce path>`.
2. The proxy of the storefront server removes the prefix and forwards each request to OroCommerce with the OroCommerce session cookie and the `X-Oro-Embedded` header.
3. The proxy returns the OroCommerce response to the browser with the following changes:
   * It removes the `Set-Cookie` headers, except for the CSRF cookie of OroCommerce. The client-side code of the embedded pages reads this cookie. The proxy names it after the protocol of the storefront page, `_csrf` for HTTP or `https-_csrf` for HTTPS, and sets its `Secure` attribute to match.
   * It changes a redirect to an OroCommerce URL into a redirect to the same path with the `/__oro` prefix. It removes the `Location` header of a redirect to any other host.

### Links Inside the Fragment

When the user clicks a link to another OroCommerce page inside the fragment, such as `/customer/order/view/7`, and the storefront router has a page at this path, the runtime passes the link to the storefront router. The storefront opens its own page at this path without a full page load. For the other links, see [Navigation](embedded-pages.md#dev-doc-headless-storefront-architecture-embedded-pages-navigation) on Embedded Storefront Pages.

<a id="dev-doc-headless-storefront-architecture-request-flow-delegated"></a>

## Delegated Checkout

![The browser sends POST /api/shoppinglists/<shopping list ID>/checkout to the storefront server, which creates a checkout through the checkout subresource of the shopping list in the Checkout API of OroCommerce and returns the checkout with its ID. The route middleware of /customer/checkout/<checkout ID> sends POST /api/auth/session-transfer with oro_checkout_frontend_checkout and the checkout ID. The storefront server requests a Session Transfer token from OroCommerce with the access token of the session, and returns the consume URL with Cache-Control: no-store. From here, the storefront server is not involved. The browser opens the consume URL on OroCommerce, which responds with 303 See Other to the checkout page and the OroCommerce session cookie. The browser sends the checkout page requests to OroCommerce directly. The back link and the order confirmation page link to the storefront.](img/headless-storefront/request-flow-delegated-checkout.png)

The following steps show how the Nuxt reference storefront opens the OroCommerce checkout for a shopping list:

1. The user clicks the checkout button in the shopping list widget. The browser sends `POST /api/shoppinglists/<shopping list ID>/checkout` to the storefront server.
2. The server route creates a checkout through the `checkout` subresource of the shopping list in the [Checkout API](../../api/checkout-api.md#bundle-docs-commerce-checkout-bundle-checkout-api), and returns the normalized checkout, which includes its ID.
3. The browser opens the `/customer/checkout/<checkout ID>` page of the storefront. The route middleware of this page sends `POST /api/auth/session-transfer` with `oro_checkout_frontend_checkout` as the target route and the checkout ID as the `id` route parameter.
4. The storefront server exchanges the access token of the storefront application session for a Session Transfer token, and returns the consume URL to the browser. This response has the `Cache-Control: no-store` and `Referrer-Policy: no-referrer` headers.
5. The browser opens the consume URL on OroCommerce. OroCommerce opens an OroCommerce storefront session for the browser and redirects the browser to the checkout page with the `303 See Other` status code.
6. The browser sends all further checkout requests to OroCommerce directly. The checkout page links back to the storefront with the back link, and the order confirmation page links to the order view page of the storefront. Both use the URLs of the headless application (see [Checkout in Session Transfer Mode](../../bundles/commerce/HeadlessStorefrontBundle/index.md#bundle-docs-commerce-headless-storefront-bundle-checkout)).

A guest can open the checkout too. The `/api/auth/session-transfer` route has the `guest: true` route rule, so the storefront server opens a guest session with an access token of a customer visitor before it requests the Session Transfer token (see [Session Transfer for Delegated Pages](authentication-and-sessions.md#dev-doc-headless-storefront-architecture-authentication-and-sessions-session-transfer-delegated)).

Session Transfer works differently for embedded pages and for delegated pages:

|                                      | Embedded pages    | Delegated pages   |
|--------------------------------------|-------------------|-------------------|
| Opens the consume URL                | Storefront server | Browser           |
| Keeps the OroCommerce session cookie | Storefront server | Browser           |

### Delegated Invoice Payment

The invoice payment page (`/customer/invoice/pay/<invoice ID>`) does not need a step that creates a checkout. Its route middleware sends `POST /api/auth/session-transfer` with `oro_invoice_payment_frontend_invoice_payment` as the target route and the invoice ID as the `id` route parameter. Then steps 4 and 5 of the checkout apply. This page is available only to a signed-in customer user.

## Comparison of the Request Flows

|                                        | API-based page                             | Embedded page                                                                          | Delegated page                     |
|----------------------------------------|--------------------------------------------|----------------------------------------------------------------------------------------|------------------------------------|
| Renders the page                       | Storefront server                          | OroCommerce renders the fragment, and the storefront server renders the page around it | OroCommerce                        |
| Gets the data                          | Storefront server, from the Storefront API | OroCommerce, in its controllers                                                        | OroCommerce, in its controllers    |
| Browser sends its requests to          | Storefront server                          | Storefront server, except for the images                                               | OroCommerce, after the consume URL |
| Uses an OroCommerce storefront session | No                                         | Yes, kept by the storefront server                                                     | Yes, kept by the browser           |
| Customized in                          | Storefront application                     | OroCommerce, and the storefront page around the fragment                               | OroCommerce                        |
<!-- Frontend -->
