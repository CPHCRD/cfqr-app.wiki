# Architecture

This document describes the principles behind the application available on this repository.

You can find sections about the following topics:

- [State of art](#state-of-art)
- [Build](#build)
- [Components](#components)
- [Deployment](#deployment)

# State of art

We chose to develop the following application around these principles:

- The application should be a Single Page Application (SPA).
- The application should be deployable on a CDN (server-less).
- The application should be compatible between different devices.

We chose to develop the application with the following architecture:

- The language of choice is *Javascript*.
- The Javascript framework of choice is *ReactJS* paired with *Redux*.
- The build tool of choice is *Webpack* paired with *Electron* to build desktop versions and *Cordova* to build mobile versions.

We chose to deploy the application on the following service:

- The source code, desktop builds, landing page and the documentation are hosted on [Github](https://github.com/CFQR).
- The web version of the application is hosted on [Netlify](https://www.netlify.com).
- The database of the application is hosted on [Firebase](https://firebase.google.com).
- The mobile versions are provided on the [iOS App Store](https://itunes.apple.com/us/app/cfq-r-questionnaire/id1247641129) and [Google Play](https://play.google.com/store/apps/details?id=cfqr.questionnaire.app).

# Build

The concept of front-end build is different from the traditional concept of "building source code". Building your code in Javascript means doing certain operations that transform your source code into a different, optimized and more compatible version.

The operations run by the front-end build process are:

* Collect application dependencies (node_modules, application modules, etc) and package them into one or multiple files.
* Transpile code unsupported by the target browsers (ES2015+) and provide polyfills.
* Optimize source code by removing dead code, uglify and minify the built material.
* Optimize assets.

We chose [Webpack](https://webpack.js.org/) as build utility. It permits to run all the listed operations and it also provide further code optimizations out of the box (For example [Code splitting](https://webpack.js.org/guides/code-splitting/)).

# Components

Along with Node.JS modules specified in the [package.json file](https://github.com/CFQR/cfqr-data/blob/master/package.json), the application retrieves the questionnaires data from a separated repository called [cfqr-data](https://github.com/CFQR/cfqr-data).

Questionnaires questions, translations and points are stored inside multiple `.json` files. The documentation inside the repository will explain how to perform operations on those files.

After adding changes to the `cfqr-data` repository, a new version should be released, [bumped](https://github.com/CFQR/cfqr-data/blob/master/package.json#L3), [tagged](https://github.com/CFQR/cfqr-data/releases) and then [updated in the cfqr-app package.json file](https://github.com/CFQR/cfqr-app/blob/master/package.json#L166). A new release of the cfqr-app must follow.

# Deployment

The deployment pipeline is a semi-automatic procedure:

1. [M] A new version of the source code is published on a new git branch on [Github](https://github.com/CFQR/cfqr-app/branches).
2. [M] After validation (pull request w/ [Travis CI](https://travis-ci.org/CFQR/cfqr-app)), the code is merged on the [master branch](https://github.com/CFQR/cfqr-app/tree/master).
3. [M] A semver version bump is required at every code commit on master. A [git tag](https://github.com/CFQR/cfqr-app/tags) is associated to it.
4. [A] [Netlify](https://www.netlify.com) detects the new application version, pull the source code and build a new web version.
5. [M] The maintainers build the desktop binaries and publish them on [Github](https://github.com/CFQR/cfqr-app/releases).
6. [M] The maintainers update the application version and the binaries links on [Github pages](cfqr.github.io).
7. [M] The maintainers builds the mobile versions and publish them on [CFQR-mobile-app repository](https://github.com/CFQR/cfqr-mobile-app).
8. [A] Phonegap builds the mobile versions.
9. [M] The maintainers download the mobile binaries and publish them on the stores.
