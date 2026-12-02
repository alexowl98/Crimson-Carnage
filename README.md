# Crimson Carnage 1.6.3

Sources for Main and Light 2K editions, with and without the in-game menu.

## Build

Install Visual Studio 2022 with Desktop development with C++ and Windows SDK.
Open an x64 Native Tools Command Prompt, change to this folder and run
build-all.cmd. Both ASI variants are written to build/.

## Release packages

Extract the companion Assets archive beside this source archive so that its
Crimson_Carnage/assets folder merges into this project. With Python 3 installed,
run python package.py to produce four DMM archives in dist/.
Assets are not required to compile the ASIs. packages.json maps original
resource paths to shared assets and edition overrides; preset values are retained.

src/ contains runtime, UI and dependency code. Keep existing user settings
when updating an installation. Game bindings are version-specific; successful
compilation does not establish compatibility with another game executable.

See LICENSE.txt for community continuation permission. Third-party notices
and licenses are retained. The no-menu runtime does not link the UI libraries.
