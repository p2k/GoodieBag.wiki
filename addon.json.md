## General

GoodieBag handles all things related to Addons using these JSON Addon specification files. They are modeled after npm's package.json with a few changes and additions.

Note that your game Addon repository may introduce additional fields used exclusively in the context of the target game. See your respective repository's documentation for details.

## Fields

### name

Required. An internal name, not presented to the user but used to identify your Addon in other Addon's dependencies.

Rules:
* The name can consist of lowercase letters, numbers, hyphens or underscores.
* The name can't start with an underscore.
* The name should be something short, but also reasonably descriptive.

### version

Required. The version number of this Addon. The version number handling is adapted from npm. Thus, `version` must be parseable by [node-semver](https://github.com/isaacs/node-semver).

More on version numbers and ranges at [semver](https://docs.npmjs.com/misc/semver).

### api

Required. Specifies the version or version range of the game's API which this Addon supports. The user may receive a warning, if his game API version is outside the range.

### title

The name of your Addon as it is presented to the user. Will use `name` if not provided.

### icon

Name of an image file or URL of an image file to be used as the Addon's icon. If not specified, the default category icon for the first category of this Addon is used, if defined by the game repository.

### screenshots

An array of filenames or URLs specifying screenshots of your Addon.

### description

A text describing what your Addon is about.

### keywords

An array of keywords which can be used to search for your Addon.

### categories

An array of categories that classify your Addon. These are defined in the game's repository.

### homepage

The URL to the project homepage.

### license

Works like the `license` field of npm's package.json. See [their documentation](https://docs.npmjs.com/files/package.json#license).

### author, contributors

Also see [npm](https://docs.npmjs.com/files/package.json#people-fields-author-contributors).

### config

An array of configuration options for your Addon. These can be edited from within the Addon manager and are meant to be forwarded to the Addon's initialization function in a way specific to the target game.

Possible elements of this array with their format:

#### config: Section
```
{"type": "section", "title": "Text"}
```
Marks the start of a section in your configuration. The following elements will be grouped in a tab with the given title.

#### config: Info
```
{"type": "info", "text": "Text"}
```
Displays the given text possibly giving hints or instructions to the user.

#### config: Switch
```
{"type": "switch", "name": "identifier", "label": "Text", "default": true}
```
Displays a checkbox to the user along with the given label and default value.

#### config: Text
```
{"type": "text", "name": "identifier", "label": "Text", "default": ""}
```
Displays a textbox to the user along with the given label and default text.

#### config: Number
```
{"type": "number", "name": "identifier", "label": "Text", "default": 0}
```
Displays a textbox to the user along with the given label and default value. The text that can be entered is limited to numeric values.

#### config: Select
```
{"type": "select", "name": "identifier", "label": "Text", "default": "", "options": [
  {"label": "Text", "value": "value"}
]}
```
Displays a combobox to the user along with the given label and default value. If no default item is given, the combobox will be set to an empty value.

### files

An array of files and folders that should be included in order to install your Addon.

You can provide a ".addonignore" file in the root of your Addon or in subdirectories, which will keep files from being included, even if they would be picked up by the files array. The `.npmignore` file works just like a `.gitignore`.

Like npm, these files are automatically included:

* `addon.json`
* `README*`
* `CHANGELOG*`
* `LICENSE* / LICENCE*`

And these files are automatically ignored:

* `.git`
* `CVS`
* `.svn`
* `.hg`
* `*.swp`
* `.DS_Store`
* `._*`

### main

The main entrypoint of your Addon. What it is and whether it is required or not depends on the game / repository specification.

### repository

The place where your Addon's code lives and people can possibly contribute to it.

Example:

```
"repository": {
  "type": "git",
  "url": "https://github.com/my/repo.git"
}
```

For GitHub, GitHub gist, Bitbucket, or GitLab repositories you can use this shortcut syntax:

```
"repository": "my/repo"

"repository": "gist:11081aaa281"

"repository": "bitbucket:example/repo"

"repository": "gitlab:another/repo"
```

### dependencies

Dependencies are specified as an object that maps an Addon name to a version range. The version range is a string which has one or more space-separated descriptors. Dependencies can also be identified with a zipfile or GIT URL.

See [semver](https://docs.npmjs.com/misc/semver) and [npm's documentation](https://docs.npmjs.com/files/package.json#dependencies) for more details about specifying version ranges or URL Dependencies.

### conflicts

Same format as `dependencies`, but lists Addons with versions that are incompatible to your Addon and would severely compromise the user's experience. Please avoid writing your Addons in a way that makes this necessary.

### provides

Same format as `dependencies`, except that only explicit versions are allowed. It lists names of other Addons that this Addon can possibly replace. The main use of this is for renamed Addons or library Addons that provide the same API as the original (with possibly enhanced functionality).