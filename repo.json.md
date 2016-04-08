## General

GoodieBag is the first independent game Addon manager. The way how most of the software's magic works is defined in the game's JSON repo specification file, which tells the manager how to install Addons for your game. Users will simply point their manager to the repository and everything should be good to go.

Note that the client software will read the `repo.json` file only from the master branch although Addon specifications and releases can be on different branches depending on the selected channel. It is also required that the repository is a GIT repository.

While releases can possibly be on a different repository or even hosted separately, the Addon specifications have to reside in the same repository in a folder called "specs". This folder must have subfolders with the name of each available Addon. Inside these folders, there must be one specification file for each version of the Addon with the naming scheme `{version}.addon.json` along with an optional `changelog.json`, and any icons and screenshots referenced in these files. See [[addon.json]] about the Addon specification file format.

If you keep the Addon releases in the same repository, you are advised, but not required, to name the folder "releases" and have a subfolder for each Addon similar to the "specs" folder.

## Fields

### game

Required. Full English name of the game for which this repository is providing Addons.

### cdn

Required. Specifies the content delivery network URL which is used to retrieve Addon releases in the form of ZIP files. The URL should at least contain the two placeholders `{name}` and `{version}` which will be set to the Addon's name and version. It can optionally contain the placeholder `{channel}` which will be set to the selected repository channel.

Note that you can use [rawgit.com](https://rawgit.com) if you host your repository on GitHub.

Example: `"cdn": "https://cdn.rawgit.com/ToS-Addons/ToS-Addons/{channel}/releases/{name}/{version}.zip"`

### script

Required. Path to the JavaScript file relative to this file which exports the required functions that are called in order to install, uninstall, update or configure Addons. See [[Repository Script]].

### homepage

Website of this repository which possibly has news and announcements for users.

### icon

Name of an image file or URL of an image file to be used as the game's icon.

### categories

Dictionary of categories which classify Addons. The keys are category identifiers which should be used by the Addons. The values are either category names or object with these sub fields:

* `title`: Required. The full category name presented to the user.
* `icon`: Name of an image file or URL of an image file to be used as the category's icon.

### platforms

Array of operating system identifiers on which the game runs and/or this repository provides Addons for. If omitted, it is assumed that the game runs on any platform. Note that all Addons are treated as being platform independent, which should be the case anyway.

Valid identifiers: `"linux", "windows", "osx"`

### channels

Array of channels which the user can select for retrieving Addons. The first channel is selected initially and no channel list is presented if there is only one element. If the field is omitted, an implicit channel name `master` is used. Elements of the array are objects with the following fields:

* `name`: Required. An internal name that is used to identify the channel towards the repository and CDN. The channel name will be used as GIT branch name.
* `title`: The name of the channel as it is presented to the user. Will use `name` if not provided.
* `description`: A description of the channel which is presented to the user in the settings dialog.

Example:

```
"channels": [
  {
    "name": "master",
    "title": "Stable",
    "description": "Addons which are considered being ready for everyday use."
  },
  {
    "name": "develop",
    "title": "Testing",
    "description": "Addons which are in development and/or unfinished. They might offer new functionality but can also exhibit bugs."
  }
]
```

### webhooks

Dictionary of URLs which are invoked on certain user actions. You probably want to limit actions for IP addresses to prevent abuse.

All hooks except `info` offer these placeholders:

* `{name}`: Name of the Addon.
* `{version}`: Version of the Addon.

#### hook: info

Called to retrieve the number of likes and installs of all Addons. Expects a JSON array with elements of the form:

`{"name": "addon-name", "version": "addon-version", "likes": 456, "installs": 123}`

#### hook: like

Called when the user clicks the "Like" button of an Addon. Expects no reply.

#### hook: install

Called when the user installs an Addon for the first time. Expects no reply.
