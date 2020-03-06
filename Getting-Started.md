Prior to installing Translations for Craft, it's strongly recommended that you backup your site.

## Translation Settings
After installing the plugin, please review the Settings page to ensure your site meets all the basic requirements
![Settings](https://raw.githubusercontent.com/AcclaroInc/craft-translations/master/resources/img/settings_page.png)

___

## Sites
![Sites](https://raw.githubusercontent.com/AcclaroInc/craft-translations/master/resources/img/sites.png)

Before creating translations, you'll want to make sure you have your Sites setup. Sites can be added by going to Settings > Sites > New Site. For more information on Sites, view Craft's documentation [here](https://docs.craftcms.com/v3/sites.html).

___

## Sections
![Sections](https://raw.githubusercontent.com/AcclaroInc/craft-translations/master/resources/img/sections.png)
Now that you have your Sites setup, ensure that they are enabled for the Sections you want to target.

***Note: You must have the "Propagate entries across all enabled sites" enabled in order for Entry drafts to be created in target sites***

___

## Fields
![Translation Method Option](https://raw.githubusercontent.com/AcclaroInc/craft-translations/master/resources/img/translation_method.png)

Finally, for each field that you want to be translated, make sure you have that fields' *Translation Method* enabled.

___

## Nested Fields & Blocks

As of [v1.5.1](https://github.com/AcclaroInc/craft-translations/releases/tag/1.5.1) **all propagation methods** for nested fields are supported.

For v1.5.0 and below, you will need to select the option *Only save blocks to the site they were created in*.

![Matrix field option](https://raw.githubusercontent.com/AcclaroInc/craft-translations/master/resources/img/matrix_field_option.png)

***Note:** Don't forget to enable the translation method for sub-fields!*