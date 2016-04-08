## Client Software

The GoodieBag client software is an [Electron](https://github.com/electron/electron) application meant to be run on all major computer operating systems where games are developed for. Think of it like a package manager for game Addons; it allows you to search for Addons of your games, download, install and update them along with any dependencies (libraries) they might have.

## Repositories

Behind the scenes, GoodieBag uses GIT repositories to keep the library of Addons up to date along with some JavaScript code that actually does the installation, uninstallation and updating of Addons specific to the game and platform. Addon releases are provided in the form of ZIP files which are served separately or through the use of CDNs such as [rawgit.com](https://rawgit.com). Lastly, certain Web Hooks can be triggered in order to track the number of Addon installations or for sharing likes and comments about addons.

## Publishing

Addon developers can publish their Addons using the GoodieBag command line tool installed via NPM. It either targets the repository directly or involves forking the repository and proposing a pull request.

## Games

GoodieBag should support any game, even games which do not have proper Addon support. Whether this is allowed or not depends on the respective game publisher. In any case you, the end user, is responsible for any actions performed with this software. Use it at your own risk.