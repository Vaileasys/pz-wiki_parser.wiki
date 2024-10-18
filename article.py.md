# `article.py`

## Overview
The `article` module is designed to use the output of other modules to create ready to use wiki articles.

## Requirements
Article generation requires output from the following modules:
* `Infobox`
* `Fixing`
* `Consumables`
* `Codesnip`
* `Distribution`

It also requires `item_id_dictionary.csv` for generating only new items.

## Usage
1. Choose the module from the menu.
2. Choose the language you want to output
3. Choose from:
   * All items: Output all parsed items.
   * New items: Output only items that aren't in `item_id_dictionary.csv`.

## Expected output
Output can be found in `output/{language_code}/articles/{item_id}.txt`

The contents of each file will contain an entire article formatted for PZwiki, for that item id.
