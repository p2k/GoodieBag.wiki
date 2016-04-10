## General

The repository script is responsible for all tasks around Addons. It is loaded as Node.js module and expected to have the functions exported as specified in this document. The path of this script is set in the repository's [[repo.json]] file.

## Game information object

An object with the following fields is used in almost any function call:

* `path`: Required. Path where the game is installed.
* `version`: Required. Reflects the script version so you can react to updates of your script.
* `api`: Required. API version of the game which is compared against all the Addon specifications and possibly generates warnings for the user.
* `executable`: Optional. Path to the executable of the game along with necessary arguments. If returned, the user can start the game from within the Addon manager.
* `watch`: Optional. Array of paths with files that should be watched for changes. If any of the watched files change, this triggers a call to `getGameInformation` and if this call returns a different game information object, a call to `processGameUpdate` is performed as well.
* `updated`: Optional. If this exists and is set to `true` this forces a call to `processGameUpdate` even if any other fields of this object have not changed since the last call to `getGameInformation`. Note that the field will be deleted before this object is saved.

There may be more fields which are specific to the game and can be used by the other functions of the repository script. The game information object is saved by the Addon manager in order to compare it later.

## Functions

### Game information

Signature: `getGameInformation(path, callback)`

Arguments:

* `path`: Path to the game. Note that the path returned to the callback may be different.
* `callback`: Results callback. Takes two arguments: `(gameinfo, err)` where `gameinfo` is either `null` or a game information object and `err` is the error object describing what went wrong.

This function is called both when the user searches for a game or an existing game is loaded by the Addon manager, either at start up or after an update has been detected. It should try its best to detect the game properly and should not accept just any path.

### Game update

Signature: `processGameUpdate(gameinfoPrevious, gameinfoCurrent, callback)`

Arguments:

* `gameinfoPrevious `: Previous game information object.
* `gameinfoCurrent `: Current game information object.
* `callback`: A function which needs to be called after the game update is processed. Takes two arguments: `(result, err)` where `result` is a string and `err` is the error object describing what went wrong. The result string can be `"ok"`, which means no actions have to be performed or `"reinstall"`, which will trigger the installation of all Addons (update flag set to `true`).

### Installation/Update

Signature: `installAddon(gameinfo, spec, zipfile, config, update, callback)`

Arguments:

* `gameinfo`: Game information object.
* `spec`: An object representing the [[addon.json]] of the Addon to be installed.
* `zipfile`: The path to the bundled release of the Addon.
* `config`: An object representing initial settings the user has made.
* `update`: A boolean indicating if this is the first installation or an update of the already installed Addon.
* `callback`: A function which needs to be called after installing the Addon. Takes two arguments: `(ok, err)` where `ok` is a boolean indicating the success or failure and `err` is the error object describing what went wrong.

### Uninstallation

Signature: `uninstallAddon(gameinfo, spec, callback)`

Arguments:

* `gameinfo`: Game information object.
* `spec`: An object representing the [[addon.json]] of the Addon to be uninstalled.
* `callback`: A function which needs to be called after uninstalling the Addon. Takes two arguments: `(ok, err)` where `ok` is a boolean indicating the success or failure and `err` is the error object describing what went wrong.

### Configuration

Signature: `configureAddon(gameinfo, spec, config, callback)`

Arguments:

* `gameinfo`: Game information object.
* `spec`: An object representing the [[addon.json]] of the Addon to be uninstalled.
* `config`: An object representing settings the user has made.
* `callback`: A function which needs to be called after configuring the Addon. Takes two arguments: `(ok, err)` where `ok` is a boolean indicating the success or failure and `err` is the error object describing what went wrong.