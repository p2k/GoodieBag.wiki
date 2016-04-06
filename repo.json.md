## General

GoodieBag is the first independent game Addon manager. The way how most of the software's magic works is defined in the game's JSON repo specification file, which tells the manager how to install Addons for your game. Users will simply point their manager to the repository and everything should be good to go.

## Fields

### game

Required. Full english name of the game for which this repository is providing Addons.

### icon

Name of an image file or URL of an image file to be used as the game's icon.

### categories

Dictionary of categories which classify Addons. The keys are category identifiers which should be used by the Addons. The values are either category names or object with these sub fields:

#### title

Required. The full category name presented to the user.

#### icon

Name of an image file or URL of an image file to be used as the category's icon.

### platforms

Array of operating system identifiers on which the game runs and/or this repository provides Addons for.

Valid identifiers: `"linux", "windows", "osx"`

(to be continued)