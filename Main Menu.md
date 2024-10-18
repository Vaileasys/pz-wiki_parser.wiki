## Overview
The **PZwiki Parser** features a modular main menu with various options for configuring the script, generating data, and working with items and tags. Below is a detailed breakdown of each menu option and its sub-options.

---

## Settings

The **Settings** menu allows you to modify script settings to control how the parser operates. The available options are:

- **Reset config file**  
  Resets the `config.ini` file to default values.  
  Module: [`config_manager`](./config_manager.py)

- **Change version**  
  Change the game version number used by the modules.
  Module: [`version`](./version.py)

- **Change language**  
  Change the default language used for outputs.  
  Module: [`translate`](./translate.py)

- **Run First Time Setup**  
  Re-run the initial setup process to populate the resources folder.  
  Module: [`setup`](./setup.py)

---

## Properties

The **Properties** menu allows you to work with item properties. Below are the available sub-options:

- **Property list**  
  Return all values of a specific property.  
  Module: [`property_list`](./property_list.py)

- **Property value**  
  Returns the value of a property for a specific item.  
  Module: [`get_property_value`](./get_property_value.py)

- **Sort by property**  
  Sort all parsed data and organize it for a user-defined property.  
  Module: [`sort_by_property`](./sort_by_property.py)

---

## Data Generation

The **Data Generation** menu allows you to generate various types of working data. Below are the available sub-options:

- **Infobox**  
  Generates infoboxes for items.  
  Module: [`infobox`](./infobox.py)

- **Fixing**  
  Generates fixing recipes.  
  Module: [`fixing`](./fixing.py)

- **Consumables**  
  Generate consumables tables.  
  Module: [`consumables`](./consumables.py)

- **Codesnips**  
  Generate codesnip files for modding or wiki use.  
  Module: [`codesnip`](./codesnip.py)

- **Distributions**  
  Generate distribution files.  
  Module: [`distribution`](./distribution.py)

- **Item dictionary**  
  Generate a list of items with their item IDs and compare them with another version.  
  Module: [`item_dict`](./item_dict.py)

- **Evolved recipes**  
  Parse evolved recipes from the game files.  
  Module: [`evolvedrecipe`](./evolvedrecipe.py)

---

## Page Generation

The **Page Generation** menu allows you to generate different types of wiki pages or lists. Below are the available sub-options:

- **Article**  
  Generate wiki articles from parsed data.  
  Module: [`article`](./article.py)

- **Item list**  
  Returns all items in a list organized by `DisplayCategory`.  
  Module: [`item_list`](./item_list.py)

- **Weapon list**  
  Return all weapons in a list with stats organized by their skill.  
  Module: [`weapon_list`](./weapon_list.py)

- **Clothing list**  
  Return all clothing in a list with stats organized by body location.  
  Module: [`clothing_list`](./clothing_list.py)

- **Nutrition**  
  Generate nutrition-related pages.  
  Module: [`nutrition`](./nutrition.py)

- **Radio transcripts**  
  Generate radio transcripts.  
  Module: [`radio_parser`](./radio_parser.py)

---

## Tags

The **Tags** menu allows you to manage and generate tags for items and articles. Below are the available sub-options:

- **Item tags**  
  Outputs all tags and items associated with those tags.  
  Module: [`item_tags`](./item_tags.py)

- **Article tags**  
  Generate modding articles for tags.  
  Module: [`article_tag`](./article_tag.py)

- **Article tag images**  
  Generate template articles for tag cycling images.  
  Module: [`article_tag_image`](./article_tag_image.py)

---

## Dev

The **Dev** menu is for module testing and contains the following option:

- **Placeholder**  
  Placeholder module for development and testing purposes.  
  Module: `placeholder`

---

This page organizes all the main menu options for the **PZwiki Parser** into one location, giving you a comprehensive overview of the available functionality. Each module is linked to its respective documentation page for further details.

---
### < [Usage](./Usage) | [Modules](./Modules) >