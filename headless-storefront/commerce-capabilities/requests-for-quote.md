<!-- meta: description = Requests for quote and quotes in a headless storefront: the embedded pages of the Nuxt reference storefront, their customization, and the missing Storefront API resources -->

<a id="dev-doc-headless-storefront-commerce-capabilities-requests-for-quote"></a>

# Requests for Quote and Quotes

The Nuxt reference storefront shows the requests for quote and the quotes of a customer user as embedded pages, so it uses the forms, the business rules, and the quote acceptance of OroCommerce. The Storefront API does not have resources for these features, so API-based pages need API resources added in OroCommerce.

## OroCommerce Concepts

In OroCommerce, a customer user sends a request for quote (RFQ) to ask for a price or other terms for products. A quote is an offer prepared by a sales representative in the back-office, for an RFQ or without one. The customer user accepts the quote in the storefront, selects the quantities, and continues to a checkout. For the storefront pages, see [Manage Requests for Quote in the Storefront](../../user/storefront/account/rfq/index.md#frontstore-guide-rfq) and [Manage Quotes in the Storefront](../../user/storefront/quotes/index.md#frontstore-guide-quotes). For the back-office, see [Manage Request for Quotes (RFQ) in the Back-Office](../../user/back-office/sales/rfq/index.md#user-guide-sales-requests-for-quote) and [Manage Quotes in the Back-Office](../../user/back-office/sales/quotes/index.md#user-guide-sales-quotes).

## API Resources and Permissions

The Storefront API does not have resources for requests for quote or for quotes. So a headless storefront shows these features as embedded pages, or uses its own API resources (see [Customization]()).

On embedded pages, OroCommerce checks the permissions of the customer user roles for each request, as in the built-in storefront (see [Manage Customer User Roles in the Back-Office](../../user/back-office/customers/customer-user-roles/index.md#user-guide-customers-customer-user-roles)).

<a id="dev-doc-headless-storefront-commerce-capabilities-requests-for-quote-reference"></a>

## Reference Storefront Implementation

The Nuxt reference storefront has the following embedded pages for requests for quote and quotes:

| Storefront page                                              | Fragment                       | OroCommerce route                  |
|--------------------------------------------------------------|--------------------------------|------------------------------------|
| RFQ list, `/customer/rfp`                                    | `embedded_rfp_requests`        | `oro_rfp_frontend_request_index`   |
| New RFQ, `/customer/rfp/create`                              | `embedded_rfp_request_create`  | `oro_rfp_frontend_request_create`  |
| RFQ confirmation, `/customer/rfp/success`                    | `embedded_rfp_request_success` | `oro_rfp_frontend_request_success` |
| RFQ details, `/customer/rfp/view/<RFQ ID>`                   | `embedded_rfp_request_view`    | `oro_rfp_frontend_request_view`    |
| RFQ edit, `/customer/rfp/update/<RFQ ID>`                    | `embedded_rfp_request_update`  | `oro_rfp_frontend_request_update`  |
| Quote list, `/customer/quote`                                | `embedded_quotes`              | `oro_sale_quote_frontend_index`    |
| Quote details, `/customer/quote/view/<quote ID>`             | `embedded_quote_view`          | `oro_sale_quote_frontend_view`     |
| Quote acceptance, `/customer/quote/choice/<quote demand ID>` | `embedded_quote_choice`        | `oro_sale_quote_frontend_choice`   |

These pages use the `customer` layout and the `auth` route middleware. The middleware redirects a guest to the home page, and only controls the navigation. OroCommerce checks the access when it renders the fragments and processes the actions of the pages (see [Access Checks](../architecture/responsibilities.md#dev-doc-headless-storefront-architecture-responsibilities-access-checks)).

The reference storefront does not have its own control that starts an RFQ. The following actions of the embedded pages open the RFQ creation page:

* **New Quote** on the RFQ list;
* **Request Quote** on the shopping list view and edit pages, which opens `/customer/rfp/create?storage=1` with the items of the shopping list in the RFQ form.

On the quote details page, the **Accept and Submit to Order** action opens the quote acceptance page. The ID in the path of this page is the ID of a quote demand: a record created by OroCommerce for the acceptance, with the quantities selected by the customer user. In the built-in storefront, the **Checkout** button of this page creates the checkout from the quote demand. In the reference storefront, this button does not start a checkout (see [Limitations]()).

The storefront pages have the same paths as the OroCommerce pages. So the links inside the fragments, for example, from the RFQ list to the RFQ details page, open the storefront pages. For the navigation rules, see [Navigation](../architecture/embedded-pages.md#dev-doc-headless-storefront-architecture-embedded-pages-navigation) on Embedded Storefront Pages. For the errors of the embedded pages, see [Embedded Fragment Errors](../architecture/error-handling.md#dev-doc-headless-storefront-architecture-error-handling-embedded) in Error Handling.

<a id="dev-doc-headless-storefront-commerce-capabilities-requests-for-quote-customization"></a>

## Customization

The following table shows where to customize each part of the RFQ and quote pages:

| Part                                                      | Where to customize                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|-----------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| The forms, datagrids, and actions of the embedded pages   | In OroCommerce, with layout updates, form extensions, and datagrid configuration. A layout update with the `context["is_embedded_fragment"]` condition changes only the embedded page (see [Customize Embedded Fragments](../../bundles/commerce/StorefrontEmbeddedBundle/extend.md#bundle-docs-commerce-storefront-embedded-bundle-extend)).                                                                                                                                                                                                                                                          |
| Another OroCommerce RFQ or quote page as an embedded page | In OroCommerce, define an embedded fragment for the page. In the storefront application, add a page at the same path (see [Add an Embedded Storefront Page](../architecture/embedded-pages.md#dev-doc-headless-storefront-architecture-embedded-pages-add)).                                                                                                                                                                                                                                                                                                                                           |
| API resources for requests for quote or quotes            | In OroCommerce, configure the resources for the storefront in the `Resources/config/oro/api_frontend.yml` file of your bundle (see [Storefront REST API](../../backend/api/storefront.md#web-api-storefront)). An RFQ and a quote have statuses and actions, such as the submission of an RFQ and the acceptance of a quote, so the API needs these operations and their access checks, not only the entity fields. To use the resources with typed methods, generate a project-specific SDK (see [Generating a Project-Specific SDK](../sdk/extending.md#dev-doc-headless-storefront-sdk-extending)). |
| The page around a fragment and the routes of the pages    | In the storefront application (see [Embedded Storefront Pages](../architecture/embedded-pages.md#dev-doc-headless-storefront-architecture-embedded-pages)).                                                                                                                                                                                                                                                                                                                                                                                                                                            |

## Limitations

* The Storefront API does not have resources for requests for quote or for quotes, and it cannot create a checkout from a quote, because only shopping lists and orders have the `checkout` subresource.
* The RFQ and quote pages of the Nuxt reference storefront use the `auth` route middleware, so they are not available to guests. OroCommerce can accept RFQs from guests with its **Guest RFQ** option, but the reference storefront does not have pages for it.
* In the current version, the **Checkout** button on the quote acceptance page of the Nuxt reference storefront does not start a checkout. The form of this page has the `data-nohash` attribute, so the JavaScript runtime of the embedded pages does not send it to OroCommerce. The browser posts the form to the storefront page instead, and the storefront does not pass a posted form to OroCommerce, because its fragment route accepts only `GET` requests. To check out a quote, use the built-in storefront. The other forms of the embedded pages, such as the RFQ form, work.

<!-- Frontend -->
