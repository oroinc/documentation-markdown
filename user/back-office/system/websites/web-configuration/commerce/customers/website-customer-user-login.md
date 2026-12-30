<!-- meta: description = Learn how to show single sign-on (SSO) buttons on the storefront OAuth2 login page of a website in the OroCommerce back-office. -->

<a id="system-website-configuration-commerce-customers-customer-user-login"></a>

# Configure Customer User Login Settings per Website

#### NOTE
The **Show SSO Sign-In on OAuth Login Page** option is available in the Enterprise edition as of OroCommerce version 7.0.6.

You can configure whether the storefront OAuth2 login page shows single sign-on (SSO) buttons [globally](../../../../configuration/commerce/customer/customer-user-login.md#sys-config-configuration-commerce-customers-customer-user-login), [per organization](../../../../user-management/organizations/org-configuration/commerce/customers/organization-customer-user-login.md#system-user-mngm-organization-configuration-commerce-customers-customer-user-login), and per website. The website-level setting overrides the settings configured at the higher levels.

To change the default customer user login settings for a website:

1. Navigate to **System > Websites** in the main menu.
2. For the necessary website, hover over the <i class="fa fa-ellipsis-h fa-lg" aria-hidden="true"></i> **More Options** menu to the right of the necessary website and click <i class="fas fa-cog" aria-hidden="true"></i> to start editing the configuration.
3. Select **Commerce > Customer > Customer User Login** in the menu to the left.

   #### NOTE
   For faster navigation between the configuration menu sections, use [Quick Search](../../../../configuration/quick-search.md#user-guide-system-configuration-quick-search).
4. In the **Customer User Login Form** section, clear the **Use Organization** checkbox and configure the following option:
   * **Show SSO Sign-In on OAuth Login Page** — When this option is enabled, the storefront OAuth2 login page shows the same SSO buttons as the regular storefront login page. The option is disabled by default.

     #### NOTE
     Starting with OroCommerce version 7.1, the storefront OAuth2 login page will always show the SSO buttons, and the **Show SSO Sign-In on OAuth Login Page** option will be removed.
5. Click **Save Settings**.

**Related Articles**

* [Configure Global Customer User Login Settings](../../../../configuration/commerce/customer/customer-user-login.md#sys-config-configuration-commerce-customers-customer-user-login)
* [Configure Customer User Login Settings per Organization](../../../../user-management/organizations/org-configuration/commerce/customers/organization-customer-user-login.md#system-user-mngm-organization-configuration-commerce-customers-customer-user-login)

<!-- fa-bars = fa-navicon -->
<!-- Ic Tiles is used as Set As Default in saved views, and as tiles in display layout options -->
<!-- IcPencil refers to Rename in Commerce and Inline Editing in CRM -->
<!-- Check mark in the square. -->
<!-- SortDesc is also used as drop-down arrow -->
