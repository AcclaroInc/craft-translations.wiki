> **🔔 Reminder:** Before installing the plugin, it’s recommended you back up your site. We also recommend testing multisite settings and configuration changes on a staging site prior to implementing in a production environment.

### 1. Confirm site meets the following requirements:
After installing the plugin, proceed with the Settings check to ensure your site meets all the basic requirements and uses the supported Section propagation methods.

- Craft CMS 3.7.9 or later.
- PHP 7.2+
- PHP [DOM](https://docs.craftcms.com/v3/requirements.html#optional-php-extensions) Extension
- Craft [Multi-site](https://craftcms.com/docs/3.x/sites.html) configuration
- All Sections needing translations require the Propagation method to be set to "**Propagate entries across all enabled sites**"
- Fields to be translated require an active [Translation Method](https://craftcms.com/docs/3.x/sites.html#step-3-define-your-translatable-fields) (Recommended: **Translate for each language**)
- We recommend that "Nested" Field and Block layouts (Matrix, Neo, Super Table, etc.) use the Translation Method "**Only save blocks to the site they were created in**". While this setting is not required, nested blocks stored "globally" ("Save blocks to all sites the owner element is saved in") occasionally experience issues with content getting overwritten when publishing in multiple languages.

  > **Note:** Don't forget to enable the translation method for sub-fields within nested blocks!*

![CleanShot 2021-09-29 at 21 19 37@2x](https://user-images.githubusercontent.com/11489608/135382832-3d2b4640-6ab7-4ca4-a336-d031f2f74cc9.png)

### 2. Creating a Translator
Before creating a translation order, you'll need to determine how you'll be translating your content. The following options are available.

1. **Local Export/Import** allows you to create orders and download your content as XML, JSON, or CSV files that can be modified by the translator of your choice and manually uploaded to the order.

2. **Acclaro** is a global expert in translation and localization services. All translations are done in-country by [Acclaro’s human translators](https://www.acclaro.com/services/?utm_campaign=Craft%20Plugin%20Store&utm_source=Craft%20Plugin%20Store%20Listing%20-%20Human%20Translation%20Services&utm_medium=Listing). To enable this option a MyAcclaro API token is required. To request a token, please [Contact Us](https://www.acclaro.com/contact/).

A default Export/Import translator is created upon installation. To create a new translator, click "Translators" from the sidebar and then "New translator". For Acclaro translators, select "Acclaro" as your translations service, add your Acclaro API token (don't have a token? [Register here](https://info.acclaro.com/my-acclaro-registration)), and click "Create translator" to authenticate with MyAcclaro.

<img width="1364" alt="image" src="https://user-images.githubusercontent.com/11489608/135382943-c6309d6b-1304-489a-a59a-f588089b80ec.png">

### 3. Creating an Order
Once your settings are in place and a translator has been added, you can create your first order. The easiest way to create an order is to click "Orders" from the sidebar and then "New order".

1. Add a name for the order
2. Select the content you want to translate
3. Choose a source site
4. Pick the target sites (languages) you want to translate into
5. Select a translator

![135378417-eb3a9710-39e1-4313-ab19-f4246a848a96](https://user-images.githubusercontent.com/11489608/135383039-2ab7e0a9-2d36-4a89-a894-119ebc3cf15c.png)