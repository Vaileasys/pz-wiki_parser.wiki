## Overview
Welcome to the **Getting Started** section. This section will guide you through the process of installing, configuring, and running the parser for the first time.

### Topics Covered

- [Installation](#Installation)  
  Install the parser itself.

- [First Time Setup](#first-time-setup)  
  Initial setup steps after installation.

- [Resources](#Resources)  
  Manual setup of resources, if required.

- [Configuration](#Configuration)  
  Manually configure some of the parsers parameters.

---

# Installation
This guide will help you install the parser on your local machine.

## 1: Clone the Repository

To begin, clone the repository to your desired location using the following command:

```bash
git clone https://github.com/Vaileasys/pz-wiki_parser
```

## 2: Install Requirements
- **Python 3** *(built for 3.12)*

Additionally, several Python modules are required for some of the scripts to function. You can install them using the following methods:

1. **Using the provided script (windows)**:  
   Run the `install_requirements.bat` file for a quick installation of all dependencies.

2. **Using pip (automated)**:  
   * ```bash
      pip install -r requirements.txt

3. **Using pip (manual)**:
   * `pip install chardet`
   * `pip install tqdm`
   * `pip install lupa`
   * `pip install slpp`

---

# First Time Setup
After successfully installing the required dependencies, follow the instructions below to perform the initial setup.

### Setup

Once the requirements are installed, you can start the parser by either:

- Running the provided batch file:
  
    ```bash
  run.bat
    ```

- Or, manually running the script through your terminal:
  ```bash
  python main.py
  ```


### First Time Setup
When running the program for the first time, you will be prompted to perform the First Time Setup. This process will automatically populate the necessary files in the resources folder. Follow the on-screen prompts to complete this setup.

If the first time setup fails, you will have to add the resources manually by following [these](#Resources) steps

---

# Resources
These steps are only required if any of the first time set up failed.

### Scripts
1. Find your `scripts` folder in the media folder of your Project Zomboid install location.
2. Copy the entire `scripts` folder into the `resources` folder of this project.

### Lua
Add the following Lua files to `resources`, all are found within `ProjectZomboid\projectzomboid\media\lua\`:

1. `shared\Distributions.lua`
2. `shared\ProceduralDistributions.lua`
3. `shared\Foraging\forageDefinitions.lua`
4. `server\Vehicles\VehicleDistributions.lua`
5. `shared\Definitions\AttachedWeaponDefinitions.lua`

### Translations
You can get the translation files from [Project Zomboid Translations](https://github.com/TheIndieStone/ProjectZomboidTranslations/).

Download the entire folder and place it into the `resources` folder, naming it "Translate." Each language should be in its respective subfolder within the "Translate" folder.

Add the game's icons to a folder called "icons" (ensure 'Item_' prefix is removed). Icons can be extracted with TileZed. This is only relevant for some modules.

_`icons.csv` and `item_id_dictionary.csv` are included with the package. The latest version of `item_id_dictionary.csv` can be found [here](https://drive.google.com/file/d/1Gjl7WJMm7qYaJ5S_J2FtM1iTlyfLI-z8/view)._

---

# Configuration
The parser allows you to adjust various settings using the `config.ini` file, or through the program's [main menu](./Main Menu). Below are the details on how to configure and customize the parser.

The config file is managed by `config_manager.py`.


### Config File: `config.ini`

The main configuration file, `config.ini`, is located in the root directory of the project. This file contains various settings that control how the parser behaves. You can modify these settings directly in the file, or via the in-program menu.


### Modifying `config.ini`

To make changes to the `config.ini` file, open the file and adjust the values you need to change.

#### Settings
* `first_time_run`: This is an automatic flag that designates whether to show the first time setup.
* `default_language`: The default language the parser should use, you can still specify other languages when running modules.
* `version`: The version of your project zomboid installation, or resource files.

---
### < [Home](./Home) | [Usage](./Usage) >