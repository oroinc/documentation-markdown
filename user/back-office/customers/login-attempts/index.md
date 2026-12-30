<a id="user-guide-customers-customer-login-attempts"></a>

# Customer User Login Attempts

To simplify the investigation of any security-related incidents, the administrator can check the successful and unsuccessful
login attempts of customer users.

The login info data is stored in the database and the logs in the **security** log channel. The logs have the ID parameter used in the database to enable you to find a particular log item quickly.

The list of all customer user login attempts is available under **Customers > Customer User Login Attempts** in the main back-office menu.

![Customer User Login Attempts](user/img/customers/login_attempts/login_attempts.png)

The administrator can also open this list directly from the customer user view page by clicking on the link with the date of the  last login:

![Link to Customer User Login Attempts on View Page](user/img/customers/login_attempts/customer_user_view_page.png)

In this case, the data in the datagrid will be filtered by this customer user:

![Filtered Customer User Login Attempts](user/img/customers/login_attempts/filtered_login_attempts.png)

## View Login Attempts Made Through Impersonation

#### NOTE
Information about the back-office user who impersonates a customer user is available in the Enterprise edition as of OroCommerce version 6.1.12.

When a back-office user [logs in to the storefront as a customer user](../customer-users/index.md#user-guide-customers-customer-user-impersonate), the list shows **Impersonated by** and the name of the back-office user below the name of the customer user. As a result, you can distinguish these logins from the logins of the customer user.

To view the logins of a specific back-office user, use the **Impersonated by** filter.

<!-- fa-bars = fa-navicon -->
<!-- Ic Tiles is used as Set As Default in saved views, and as tiles in display layout options -->
<!-- IcPencil refers to Rename in Commerce and Inline Editing in CRM -->
<!-- Check mark in the square. -->
<!-- SortDesc is also used as drop-down arrow -->
<!-- A -->
<!-- B -->
<!-- C -->
<!-- D -->
<!-- E -->
<!-- F -->
<!-- G -->
<!-- H -->
<!-- I -->
<!-- L -->
<!-- M -->
<!-- P -->
<!-- R -->
<!-- S -->
<!-- T -->
<!-- U -->
<!-- Z -->
