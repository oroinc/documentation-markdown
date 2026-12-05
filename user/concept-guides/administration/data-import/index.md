<a id="concept-guide-data-import"></a>

# Data Import Concept Guide

One of the most time-consuming aspects of setting up a new store is getting all your data into the system. Whether OroCommerce is the first e-commerce application for you as a new store owner or you are an existing store owner who is transitioning from a different application, working with a freshly installed clean application can seem daunting, and you may not know where to start. One of the first things you will need to do is move all your data into the Oro application. Manual import can be tedious when dealing with large amounts of data, that is why Oro applications are equipped with a powerful import engine that makes sure that all of your data is uploaded correctly and swiftly in a .csv format.

## Pre-Import Guidelines

Data import is available for a number of different entities, including, but not limited to, products, master catalog categories, customers, accounts, and many more. You may be tempted to migrate your data in random order, but there are a few rules of thumb to follow before you start any import operation.

Oro applications have built-in import templates available for every importable entity. You need to download them before you initiate **any** import operation and make sure your data fits the template format. The templates are ready for you to export from the import dialogs of every importable entity; this way, they are never lost and are always on hand and ready for you. Each of these templates is different, depending on what entity you need to import.

![Download Import Template](user/img/concept-guides/import/export-template.png)

That is why it is essential to:

* Ensure that your .csv file is saved in the Unicode (UTF-8) encoding. Otherwise, the content of the file can be rendered improperly
* Ensure that the syntax and punctuation of your .csv file is the same as in the Oro template
* Examine all the fields required for the import from left to right, and make sure that the .csv file you will be importing has all the required information for the entity you are importing
* Validate your file to make sure it is error-free. You are emailed validation results. If there are any entries with errors, fix them in your .csv file before initiating import
* Perform import in the correct logical sequence, otherwise you will experience content management issues. For example, if you try to import products before product attributes, or customer users before customers, your import will fail. Start import only after you have double-checked that the import sequence makes sense
* Ensure that all the necessary features are configured in the application, such as a suitable default currency or product unit

![Data import steps](user/img/concept-guides/import/import-steps.png)

## Logical Import Sequence

Out-of-the-box, the import is enabled for the following types of data:

* Products
* Product Attributes
* Product Images
* Price Attributes Data
* Price Lists
* Inventory Levels
* Customers
* Customer Users
* Master Catalog
* Tax Rules
* Tax Rates
* Leads
* Opportunities
* Accounts
* Contacts
* Business Customers

You should not experience any import issues if you follow the steps outlined in the section above and make sure that the content you are uploading follows the import guidelines.
We are going to provide several examples of logical data import sequence that you can follow when working with your Oro application.

### Product Data Import

Whether you are creating a product manually from scratch or uploading a large .csv file with hundreds or thousands of products, you need to make sure that the order in which you are adding product-related entities into the application makes sense.

There are seven mandatory steps in the product data upload sequence and some optional steps (marked below) that do not compromise the success of the import operation.

1. [Import Product Attributes](../../../back-office/products/product-attributes/import-product-attributes.md#import-product-attributes)
2. Create and define [Product Families](../../../back-office/products/product-families/index.md#products-product-families) with product attributes
3. [Import Master Catalog Categories](../../../back-office/products/master-catalog/import-categories.md#user-import-master-catalog-categories)
4. [Import Tax Rules](../../../back-office/taxes/tax-rules/import-tax-rules.md#import-tax-rules) and [Tax Rates](../../../back-office/taxes/taxes/import-tax-rates.md#import-taxes) (*optional*)
5. [Import Products](../../../back-office/products/products/import-products.md#import-products)
6. [Import Related Products](../../../back-office/products/products/import-products.md#user-guide-import-related-products) (*optional*)
7. [Import Price Attribute Data](../../../back-office/products/products/import-products.md#user-guide-import-product-price-attributes) (*optional*)
8. [Import Price Lists](../../../back-office/sales/price-lists/import.md#import-price-lists)
9. [Import Product Images](../../../back-office/products/products/import-products.md#user-guide-import-product-images)
10. [Import Inventory](../../../back-office/inventory/import.md#import-inventory-levels)
11. [Import External Orders in JSON Format](../../../back-office/sales/orders/external-orders-import.md#user-guide-sales-orders-external-orders-import)

![Product Import Sequence](user/img/concept-guides/import/product-import-sequence.png)

The following screenshot illustrates a .csv file filled in according to the downloaded product import template:

![Product import .csv file illustration](user/img/concept-guides/import/ImportProducts.png)

#### HINT
Check out [Products](../../../back-office/products/products/index.md#doc-products-before-you-begin) user documentation on creating different types of products manually.

### Customer Data Import

Customer users are linked to their customers, which is why importing customers and their roles into the application should go before importing customer users:

1. [Import Customers](../../../back-office/customers/customers/import.md#import-customers)
2. Create and define [Customer User Roles](../../../back-office/customers/customer-user-roles/index.md#user-guide-customers-customer-user-roles)
3. [Import Customer Users](../../../back-office/customers/customer-users/import.md#import-customer-users)

![Customer Import Sequence](user/img/concept-guides/import/customers-import-sequences.png)

#### HINT
For more information on customers, see [Customer Permissions](../customer-permissions/index.md#concept-guide-customers-permissions) and [Customer Management](../../customers-sales/customers/index.md#concept-guide-customers) concept guides, and [Managing Customer Entities in the Back-Office](../../../back-office/customers/index.md#user-guide-customer-entities) user guide.

### Inventory Levels and Statuses Import

You can import inventory information once the application has all the products to link inventory levels and statuses to:

1. Create a warehouse
2. Import Products (see the [Product Data Import]() section above).

![Customer Import Sequence](user/img/concept-guides/import/inventory-import-sequence.png)

You can either upload inventory statuses only or detailed inventory levels based on the inventory templates that you can download from the import dialog.

![Exporting inventory statuses and levels](user/img/concept-guides/import/inventory.png)

#### HINT
Check out more information on inventory and warehouses in the [Inventory Management](../../catalog-promotions/inventory/index.md#concept-guide-inventory) concept guide and [Manage Inventory in the Back-Office](../../../back-office/inventory/index.md#user-guide-inventory) user guide.

As you can see, the data that needs to be prepared before every import is available in every import template. Once the data is ready and validated, you can launch import and select the import strategy (if strategy selection is available for your entity). Interactive status messages display the import progress, and once the import is complete, the changes are reflected in the list after a refresh. You will also get an email with the import status.

## Fallback Fields

Some entity fields in OroCommerce support fallbacks, which define where the field value should come from. A fallback can either:

* Use a system-defined value (system), or
* Be overridden by a custom value provided in the import file

The meaning of system depends on the field:

* For localized fields (e.g., `Name.English.fallback`, `URL Slug.Spanish.fallback`), system means the **fallback to the default value**.
* For default fields (e.g., `URL Slug.default.fallback`), system means the **fallback to the system URL** (such as `product/view/ID`).

When importing data, if you set a field’s `*.fallback` column to **system**, the system ignores any value provided in the corresponding `*.value` column.
To import your own value, leave the `*.fallback` column empty and fill in the `*.value` column.

For example:

Example:

| SKU   | Name.default.fallback   | Name.default.value   | URL Slug.default.fallback   | URL Slug.default.value      |
|-------|-------------------------|----------------------|-----------------------------|-----------------------------|
| 0RT28 | system                  |                      | system                      | lumen-rechargeable-headlamp |

In this example, the Name field uses the default value, and the Slug field uses the system URL. If we wanted to apply the imported slug, we would leave `URL Slug.default.fallback` empty and add *lumen-rechargeable-headlamp* to the `.value` column.

## Import Strategies

When importing some particular entities, such as business customers, price attributes, contacts, price lists, and languages, you have three import strategies to select from:

| * **Add and Replace**                                                                                                                                                                    |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Add and Replace strategy overrides the existing values with the ones mentioned in the file for the corresponding importable entity. Also, it adds new values to items with empty fields. |
| * **Reset and Add**                                                                                                                                                                      |
| Reset and Add strategy removes all the current values from the entity and adds only the ones listed in the .csv file.                                                                    |
| * **Add**                                                                                                                                                                                |
| Add strategy adds new values listed in the .csv file to the ones that already exist for a particular importable entity                                                                   |
![Import strategy for price attributes data import](user/img/concept-guides/import/strategies.png)

## Images or Files Import

Each importable entity has entity fields of different data types. When you need to upload any attachment to the entity record, be it image or file, you need to make sure that you have input all the required information for the import to process successfully. All attachment fields can be either of a *file, image, multiple files, or multiple images* data type.

![Different entity fields of different data types](user/img/concept-guides/import/entity_attachment_field.png)

#### NOTE
Check out the [Create Entity Fields](../../../back-office/system/entities/entity-fields/index.md#doc-entity-fields) topic for more info on how to create and manage entity fields and the [entity field properties](../../../back-office/system/entities/entity-fields/entity-fields-basic-properties.md#admin-guide-create-entity-fields-basic).

Such field types have two image- or file-related columns that need to be considered when exporting or importing the .csv file.

Let’s illustrate the example using the Contact entity.

Your contacts have various information that is required to be filled in before importing, e.g., name, gender, job, phone, address, Twitter, and picture. Pictures are usually used as avatars to represent a person. The picture entity field is of the *image*  type, therefore, the .csv template will have two related columns — **Picture URI** and **Picture UUID**. The names of the columns can differ per entity depending on the field name. The typical names can be the following — *YourFieldName.URI*, *YourFieldName.UUID*. For the fields of a *multiple files/multiple images* type, the names can be *YourMultipleFieldName4.URI* and *YourMultipleFieldName4.UUID*, where 4 is the index of the item in collection.

|   ID | Name prefix   | First name   | Middle name   | Last name   | Name suffix   | Gender   | Description   | Job Title   | Fax   | Skype   | Twitter   | Facebook   | Birthday   | Source Name   | Contact Method Name   | Emails 1 Email                                                    | Phones 1 Phone   | Accounts 1 Account name   | Accounts Default Contact 1 Account name   | Addresses 1 Label   | Addresses 1 Organization   | Addresses 1 Name prefix   | Addresses 1 First name   | Addresses 1 Middle name   | Addresses 1 Last name   | Addresses 1 Name suffix   | Addresses 1 Street   |   Addresses 1 Street 2 | Addresses 1 Zip/Postal Code   | Addresses 1 City   | Addresses 1 State   | Addresses 1 State Combined code   | Addresses 1 Country ISO2 code   | Organization Name   | **Picture URI**                                         | **Picture UUID**                     | Tags   |
|------|---------------|--------------|---------------|-------------|---------------|----------|---------------|-------------|-------|---------|-----------|------------|------------|---------------|-----------------------|-------------------------------------------------------------------|------------------|---------------------------|-------------------------------------------|---------------------|----------------------------|---------------------------|--------------------------|---------------------------|-------------------------|---------------------------|----------------------|------------------------|-------------------------------|--------------------|---------------------|-----------------------------------|---------------------------------|---------------------|---------------------------------------------------------|--------------------------------------|--------|
|  111 | Mr.           | Jerry        | Roy           | Greenwell   |               | male     |               |             |       |         |           |            | 03-07-1973 | website       |                       | [RoyLGreenwell@superrito.com](mailto:RoyLGreenwell@superrito.com) | 765-538-2134     | Big D Supermarkets        | Big D Supermarkets                        | Primary Address     |                            |                           | Jerry                    |                           | Greenwell               |                           | 2413 Capitol Avenue  |                  47981 | Romney                        |                    | US-IN               | US                                |                                 | ORO                 | /var/www/my-project/var/data/import_files/testimage.jpg | 38a198a5-e73b-4bfb-a9f4-f590af8b813e |        |

**Picture URI** — a path to the image or file location. It can be either:

- URL,
- an absolute path,
- a relative path. In this case, the files are searched in the Gaufrette filesystem configured to store files to import. By default it configured to use the `{PROJECT}/var/data/import_files` local directory as the storage.

The URL specified in the import file must be publicly accessible for the application to properly access it during import.

**Picture UUID** — a unique identifier that is generated by system automatically. When you import a new image or file, leave this field empty, as the system should generate the identifier by itself. This way, all images and files are assigned unique codes that are used to track the attachments within the system. You can reuse the UUID in other templates if you need to import the same attachment for another entity. For this, you need to export the file with images, find the required image from the list, copy its UUID, and paste it to your new template. In this case, the provided UUID serves as a reference to the image or file location. Once the image or file is imported, a new UUID is generated to avoid duplication.

If the [DAM functionality](../../../back-office/marketing/digital-assets/index.md#digital-assets) is enabled for the entity field, then, the files uploaded to this field will be also created as digital assets and can be further re-used in any other DAM supported entity field.

Keep in mind that if values are provided in both columns, the value of the **UUID** column is always prioritized first, regardless of what is mentioned in the **URI** column.

If the [Externally Stored Files](../../../../bundles/platform/AttachmentBundle/attachment-bundle-config.md#attachment-bundle-externally-stored-files) is enabled for the entity field, then, the file is not actually uploaded, but stored just as an external URL that points to a third party service. The URL still must be publicly available to be checked for accessibility and MIME type of the externally stored file.

#### NOTE
Pay attention that URLs to files or images exported from the ACL protected fields are not publicly accessible and cannot be used for import as is.

<a id="concept-guide-data-import-configuration-settings"></a>

## Import and Export of Configuration Settings

In addition to entity records, you can import and export configuration settings. This option enables you to transfer settings from one Oro application to another, for example, from a staging environment to a production environment.

Configuration import and export applies to the [global configuration settings](../../../back-office/system/configuration/index.md#mc-system-configuration) and the [organization configuration settings](../../../back-office/system/user-management/organizations/org-configuration/index.md#doc-organization-configuration). You export the selected configuration sections to a CSV file in the source application and import this file in the target application.

Configuration settings import differs from the import of entity records in the following ways:

* The import updates only the settings listed in the file. All other settings remain unchanged.
* Settings that refer to records, such as the default email owner, are transferred by the record name, not by its ID.
* Settings that contain sensitive data, such as passwords, are not exported or imported.

For more information, see [Import and Export of Global Configuration Settings](../../../back-office/system/configuration/index.md#user-guide-system-configuration-import-export) and [Import and Export of Organization Configuration Settings](../../../back-office/system/user-management/organizations/org-configuration/index.md#user-guide-organization-configuration-import-export).

**Related Topics**

* [Import Product Attributes](../../../back-office/products/product-attributes/import-product-attributes.md#import-product-attributes)
* [Import Master Catalog Categories](../../../back-office/products/master-catalog/import-categories.md#user-import-master-catalog-categories)
* [Import Tax Rules](../../../back-office/taxes/tax-rules/import-tax-rules.md#import-tax-rules)
* [Import Tax Rates](../../../back-office/taxes/taxes/import-tax-rates.md#import-taxes)
* [Import Products](../../../back-office/products/products/import-products.md#import-products)
* [Import Related Products](../../../back-office/products/products/import-products.md#user-guide-import-related-products)
* [Import Price Attribute Data](../../../back-office/products/products/import-products.md#user-guide-import-product-price-attributes)
* [Import Price Lists](../../../back-office/sales/price-lists/import.md#import-price-lists)
* [Import Product Images](../../../back-office/products/products/import-products.md#user-guide-import-product-images)
* [Import Inventory](../../../back-office/inventory/import.md#import-inventory-levels)
* [Import Customers](../../../back-office/customers/customers/import.md#import-customers)
* [Import Customer Users](../../../back-office/customers/customer-users/import.md#import-customer-users)
* [Import Business Customers](../../../back-office/customers/business-customers/import.md#import-business-customers)
* [Import Leads](../../../back-office/sales/leads/import.md#sales-import-leads)
* [Import Opportunities](../../../back-office/sales/opportunities/import.md#import-opportunities)
* [Import Accounts](../../../back-office/customers/accounts/import.md#mc-customers-accounts-import)
* [Import Contacts](../../../back-office/customers/contacts/import-contacts.md#import-contacts)
* [Import External Orders in JSON Format](../../../back-office/sales/orders/external-orders-import.md#user-guide-sales-orders-external-orders-import)
* [Import and Export Roles](../../../back-office/system/user-management/roles/import-export-roles.md#user-guide-user-management-permissions-roles-import-export)
* [Import and Export of Global Configuration Settings](../../../back-office/system/configuration/index.md#user-guide-system-configuration-import-export)
* [Import and Export of Organization Configuration Settings](../../../back-office/system/user-management/organizations/org-configuration/index.md#user-guide-organization-configuration-import-export)
