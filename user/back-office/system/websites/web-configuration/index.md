<a id="doc-website-configuration"></a>

<a id="user-guide-system-websites-configure-website"></a>

# Configure Website System Settings

#### HINT
This section is part of the [Multi-Website Configuration](../../../../concept-guides/business-models/websites/index.md#website-management-concept-guide) concept guide topic that provides a general understanding of multiple website configuration concept in Oro applications.

#### IMPORTANT
Multi-website management is only available in the Enterprise edition.

You can configure available system settings on four [configuration levels](../../index.md#configuration-guide-config-levels): system, organization, website, and user.

On the website level, there are a number of options that you can configure specifically for the particular OroCommerce website, but which will not affect system-wide or organization-wide configuration.

#### IMPORTANT
Website-level configuration settings can fall back to organization settings. For this, select the **Use Organization** checkbox next to the selected option. To go back to the default website-level settings, click **Reset** at the top right.

Two categories of settings are available for configuration at the website level:

* System Configuration (General Setup, Integrations)
* Commerce (Sales)

More information about the options available for each of the two categories is available below.

* **System Configuration**
  * Integrations
    * [Google Settings for the Website](general-sys-config/integrations/website-google-settings.md#website-google-settings)
    * [CAPTCHA Settings for the Website](general-sys-config/integrations/website-captcha.md#website-configuration-captcha-settings)
    * [AI Smart Agent Settings for the Website](general-sys-config/integrations/website-ai-agent.md#website-configuration-ai-agent-settings)
  * Website
    * [Routing](general-sys-config/websites/website-routing.md#sys-websites-sysconfig-websites-routing)
    * [Sitemap](general-sys-config/websites/website-sitemap.md#sys-websites-sysconfig-websites-sitemap)
  * General Setup
    * [Application Settings for the Website](general-sys-config/general/website-application-settings.md#admin-configuration-application-website)
    * [Website Localization](general-sys-config/general/website-localization.md#sys-websites-sysconfig-general-setup-localization)
    * [Email Configuration for the Website](general-sys-config/general/website-email-settings.md#admin-configuration-system-mailboxes-website)
    * [Display Settings for the Website](general-sys-config/general/website-display-settings.md#display-settings-website)
    * [Upload Settings for the Website](general-sys-config/general/website-upload-settings.md#upload-settings-website)
* **Commerce Configuration**
  * Customer
    * [Customer Users](commerce/customers/website-customer-users.md#system-website-configuration-commerce-customers-customer-users)
    * [Customer User Login](commerce/customers/website-customer-user-login.md#system-website-configuration-commerce-customers-customer-user-login)
    * [Interactions](commerce/customers/website-interactions.md#system-website-configuration-commerce-customers-interactions)
  * [Guests](../../../../concept-guides/administration/guests/index.md#sys-conf-commerce-guest)
    * [Website Access](commerce/guests/website-guest-access.md#sys-conf-commerce-guest-access-website)
    * [SEO](commerce/guests/website-seo.md#sys-conf-commerce-guest-seo-website)
  * Taxation
    * [Shipping Tax](commerce/taxation/shipping-tax.md#configuration-commerce-shipping-tax-website)
  * Design
    * [Theme](commerce/design/website-theme.md#configuration-commerce-design-theme-theme-settings-website)
  * [Product](../../../products/products/index.md#doc-products-before-you-begin)
    * [Product Images](commerce/product/website-image-preview.md#sys-websites-commerce-product-product-images)
    * [Product Search](commerce/product/website-product-search.md#sys-websites-commerce-products-search)
    * [Featured Products](commerce/product/website-featured-products.md#sys-websites-commerce-products-featured-products)
    * [Promotions](commerce/product/website-new-arrivals.md#sys-websites-commerce-products-new-arrivals)
    * [Configurable Products](commerce/product/website-configurable-products.md#config-guide-landing-commerce-products-configurable-products-website)
    * [Customer Settings](commerce/product/website-customer-settings.md#sys-websites-commerce-products-customer-settings)
  * [Inventory](../../../inventory/index.md#user-guide-inventory)
    * [Warehouse](commerce/inventory/website-warehouse.md#warehouses-website)
    * [Product Options](commerce/inventory/website-product-options.md#sys-conf-commerce-inventory-product-options-website)
    * [Limitations](commerce/inventory/website-limitations.md#inventory-limitations-website)
    * [Allowed Statuses](commerce/inventory/website-allowed-statuses.md#allowed-statuses-website)
  * Sales
    * [Request For Quote](commerce/sales/website-guest-rfq.md#user-guide-system-configuration-commerce-sales-rfq-website)
    * [Quick Order Form](commerce/sales/website-guest-quick-order.md#user-guide-system-configuration-commerce-sales-quick-order-form-website)
    * [Shopping Lists](commerce/sales/website-guest-shopping-list.md#user-guide-system-configuration-commerce-sales-shopping-list-per-website)
    * [Contacts](commerce/sales/website-sales-info.md#sys-conf-commerce-sales-contacts-website)
    * [Checkout](commerce/sales/website-guest-checkout.md#user-guide-system-configuration-commerce-sales-checkout-website)
    * [Recurring Orders](commerce/sales/website-recurring-orders.md#user-guide-website-configuration-commerce-sales-recurring-orders)
    * [Orders History](commerce/sales/website-open-orders.md#website-commerce-configuration-sales-order-history)
    * [Multi Shipping Options](commerce/sales/website-multi-shipping.md#user-guide-system-configuration-commerce-sales-multi-shipping-website)
    * [Quotes](commerce/sales/website-quotes.md#sys-websites-quotes)
    * [Invoices](commerce/sales/website-invoices.md#user-guide-system-configuration-commerce-sales-invoices-per-website)
  * Catalog
    * [Pricing](commerce/catalog/website-pricing.md#pricing-currency-website)
    * [Filters and Sorters](commerce/catalog/website-filters-sorters.md#configuration-guide-commerce-configuration-catalog-filters-sorters-website)
    * [Related Products](commerce/catalog/website-related-products.md#sys-websites-commerce-catalog-related-products)
    * [Special Pages (All Products Page)](commerce/catalog/website-all-products.md#sys-conf-commerce-catalog-special-pages-website)
  * Search
    * [Search Terms](commerce/search/website-search-terms.md#configuration-website-commerce-search-history)
    * [Saved Search](commerce/search/website-saved-search.md#configuration-website-commerce-search-saved-search)
    * [Fuzzy Search](commerce/search/website-fuzzy-search.md#configuration-website-commerce-search-fuzzy-search)
    * [Search Synonyms](commerce/search/website-search-synonyms.md#configuration-website-commerce-search-synonyms)
    * [Stop Words](commerce/search/website-stop-words.md#configuration-website-commerce-search-stop-words)
    * [Customer Recommendations](commerce/search/website-customer-recom.md#website-configuration-commerce-search-customer-recommendation)
  * Shipping
    * [Address Validation](commerce/shipping/address-validation-website.md#website-commerce-configuration-shipping-address-validation)
  * Contacts
    * [Seller Info](commerce/contacts/seller-info-website.md#system-website-configuration-commerce-contacts-seller-info)
  * Orders
    * [Order Creation](commerce/orders/website-order-creation.md#configuration-commerce-orders-order-creation-website)
    * [Purchase History](commerce/orders/website-previously-purchased.md#sys-commerce-orders-previously-purchased-website)
    * [Order Draft Edit Mode](commerce/orders/website-order-draft-edit.md#configuration-commerce-orders-draft-edit-mode-website)
