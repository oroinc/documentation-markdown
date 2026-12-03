<!-- meta: description = Learn how back-office administrators can configure the application and export configuration settings from one Oro application to another. -->

<a id="mc-system-configuration"></a>

# Global Configuration Settings

## Fallback of Configuration Settings

Settings under the **System > Configuration** menu enable you set up your Oro application specifically to your business needs. Settings located here are [system-wide (or global)](../index.md#doc-system-configuration). Configuring these settings globally means that they are by default applied throughout all organizations, websites and users in your system. This is the base configuration level and you can customize some of its options [per organization](../user-management/organizations/org-configuration/index.md#doc-organization-configuration), [website](../websites/web-configuration/index.md#doc-website-configuration), or [user](../user-management/users/configuration/index.md#doc-my-user-configuration) later on. Selected settings are also available on [customer group](../../customers/customer-groups/customer-group-configuration/commerce/product/customer-group-product-customer-settings.md#user-guide-customer-groups-customer-settings) and [customer](../../customers/customers/customer-configuration/commerce/product/customer-product-settings.md#user-guide-customers-customer-settings) levels.

Based on the level where configuration has taken place, settings can fall back to other levels following the pattern below:

* [User settings](../user-management/users/configuration/index.md#doc-my-user-configuration) fall back to the [organization settings](../user-management/organizations/org-configuration/index.md#doc-organization-configuration).
* [Website settings](../websites/web-configuration/index.md#doc-website-configuration) fall back to the [organization settings](../user-management/organizations/org-configuration/index.md#doc-organization-configuration).
* [Organization settings](../user-management/organizations/org-configuration/index.md#doc-organization-configuration) fall back to the [system settings](system/index.md#configuration-guide-system-configuration).
* [Customer Group settings](../../customers/customer-groups/customer-group-configuration/commerce/product/customer-group-product-customer-settings.md#user-guide-customer-groups-customer-settings) fall back to the [website settings](../websites/web-configuration/index.md#doc-website-configuration).
* [Customer](../../customers/customers/customer-configuration/commerce/product/customer-product-settings.md#user-guide-customers-customer-settings) settings fall back to the [customer group settings](../../customers/customer-groups/customer-group-configuration/commerce/product/customer-group-product-customer-settings.md#user-guide-customer-groups-customer-settings).

![A fallback pattern of the configuration levels](user/img/system/configuration/ConfigLevels.png)

Be aware that:

* When **Use System** checkbox is enabled on the configuration page of the required option, system settings override website or organization. Clearing this checkbox next to the required option and changing its value means that you are configuring this particular option specifically for the selected organization.
  ![Organization configuration settings](user/img/system/configuration/system_checkbox.png)
* When **Use Organization** checkbox is enabled on the configuration page of the required option, organization settings override system. Clearing this checkbox next to the required option and changing the default value means that your are introducing changes for a specific user.
  ![User configuration settings](user/img/system/configuration/org_checkbox.png)
* When **Use Website** checkbox is enabled on the configuration page of the required option, website settings prevail. Clearing this checkbox next to the required option and changing the default value means that you are introducing changes for a specific customer group.
  ![Customer group configuration settings](user/img/system/configuration/website-check-box.png)
* When **Use Customer Group** checkbox is enabled on the configuration page of the required option, customer group settings prevail. Clearing this checkbox box next to the required option and changing the default value means you are introducing changes at customer level.
  ![Customer configuration settings](user/img/system/configuration/customer-group-checkbox.png)

#### HINT
To help you find the specific configuration option faster, use [Quick Search](quick-search.md#user-guide-system-configuration-quick-search) located in the configuration panel on the left (on all configuration levels).

![Quick search under System Configuration](user/img/system/configuration/quick_search.png)

<a id="user-guide-system-configuration-import-export"></a>

## Import and Export of Configuration Settings

Configuration import and export enables you to transfer configuration settings from one Oro application to another. For example, you can configure and test the settings in a staging environment and then apply the same settings in the production environment (and vice versa). This way, you do not have to repeat the changes on every configuration page.

Configuration import and export applies to the following configuration levels:

* [Global configuration settings](#mc-system-configuration) — Navigate to **System > Configuration** in the main menu and click **Import/Export** at the top right.
  ![The Import/Export button on the global configuration page](user/img/system/configuration/import-export/import_export_button.png)
* [Organization configuration settings](../user-management/organizations/org-configuration/index.md#doc-organization-configuration) (available in the Enterprise edition only) — Navigate to **System > User Management > Organizations** in the main menu. Hover over the <i class="fa fa-ellipsis-h fa-lg" aria-hidden="true"></i> **More Options** menu to the right of the necessary organization and click <i class="fas fa-cog" aria-hidden="true"></i>. Then click **Import/Export** at the top right.
  ![The Import/Export button on the organization configuration page](user/img/system/configuration/import-export/org_import_export_button.png)

<a id="user-guide-system-configuration-import-export-transfer"></a>

### Transfer Settings to Another Application

The following steps show how to transfer global configuration settings from a staging environment to a production environment. To transfer organization configuration settings, see [Import and Export of Organization Configuration Settings](../user-management/organizations/org-configuration/index.md#user-guide-organization-configuration-import-export).

**In the staging environment:**

1. Navigate to **System > Configuration** in the main menu.
2. Click **Import/Export** at the top right.
3. In the panel to the left, select the configuration sections you want to transfer. To select all sections, click **Select All**.

   The panel to the right shows which settings of the selected sections are exported and which are not.
4. Click **Export** at the top right.
   ![The Import/Export page with a selected configuration section and the Export button](user/img/system/configuration/import-export/import_export_page.png)
5. When the export is complete, you receive an email. Click **Download** in the email to save the CSV file.

**In the production environment:**

1. Navigate to **System > Configuration** in the main menu.
2. Click **Import/Export** at the top right.
3. Click **Import file**.
4. In the **Import** dialog, click **Choose File** and select the downloaded file.
   ![The Import dialog with the selected configuration file](user/img/system/configuration/import-export/import_dialog.png)
5. Click **Validate** to check the file without applying it. You receive an email with the validation results.
6. If the validation is successful, click **Import file**. You receive an email when the import is complete.
7. On the configuration page, set the values of the settings that are not transferred. For the list of these settings, see [What Is Not Transferred](#user-guide-system-configuration-import-export-not-transferred).

<a id="user-guide-system-configuration-import-export-not-transferred"></a>

### What Is Not Transferred

The following settings are not exported or imported:

* Passwords, keys, and other sensitive data
* Settings specific to an environment, such as the application URL and SMTP connection settings
* Settings of disabled features

The **Import/Export** page lists the sensitive and environment-specific settings of the selected sections, so you know what to configure manually.

### How the Import Works

* The import updates only the settings in the file. All other settings remain unchanged.
* Settings that refer to records, such as the default email owner or a price list, are matched by the record name. These records must exist in the target application.
* If a setting cannot be applied, for example, because the record it refers to is missing, the import skips this setting and applies the rest. The email includes a link to the error log that explains each skipped setting.

### Required Permissions

To import or export configuration settings, you need the following permissions:

* For global settings — The **Access system configuration** capability.
* For organization settings — The permission to edit organizations.
* For export — The **Export Entity Records** [capability](../user-management/roles/admin-capabilities.md#admin-capabilities).
* For import — The **Import Entity Records** [capability](../user-management/roles/admin-capabilities.md#admin-capabilities).

**Related Topics**

* [Configure Organization System Settings](../user-management/organizations/org-configuration/index.md#doc-organization-configuration)
* [Data Import Concept Guide](../../../concept-guides/administration/data-import/index.md#concept-guide-data-import)

<!-- fa-bars = fa-navicon -->
<!-- Ic Tiles is used as Set As Default in saved views, and as tiles in display layout options -->
<!-- IcPencil refers to Rename in Commerce and Inline Editing in CRM -->
<!-- Check mark in the square. -->
<!-- SortDesc is also used as drop-down arrow -->
