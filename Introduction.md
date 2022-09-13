# Why does this editor even exist?

You probably know that there is another editor existing for a while but there are few problems with it
* Old editor is written on pascal, it's hard to support and develop it for people from community as vcmi is C++ based engine
* Old editor doesn't fully compatible with new feature, because it's not reusing existing libraries
* Old editor is not cross-platform. It works for windows only
* Old editor requires third party environment to be installed for development
* Old editor is not included into game package so users need to download and install it separately
* There is nobody currently working and actively developing old map editor

All those points I'm going to address with new C++ implementation. It uses QT which is already used in vcmi launcher so there are no new dependencies. Also, it's linked with the vcmi library so core functionality, including mods works "from the box", meanwhile graphical part is fully reimplemented to utilize QT rendering engine instead of SDL

# Compatibility questions

## Platform compatibility

vcmieditor is a cross-platform application, so in general can support all platforms, supported by VCMI.

However, currently it supports 64 bit systems only.

## Engine compatibility

vcmieditor is independent application so potentially it can be installed just in the folder with existing stable vcmi. However, on the initial stages of development compatibility was not preserved because major changes were needed to introduce into vcmi library. So it's recommended to download full package to use editor.

## Map compatibility

vcmieditor haven't introduced any change into map format yet, so all maps made by vcmieditor can be easily played with any version of vcmi. At the same time, those maps can be open and read in the old map editor and vice verse - maps from old editor can be imported in the new editor. So, full compatibility is ensured here.

## Mod compatibilty

vcmieditor loads set of mods using exactly same mechanism as game uses and mod manipulations can be done using vcmilaucnher application, just enable or disable mods you want and open editor to use content from those mods. In regards on compatibility, of course you need to play maps with same set of mods as you used in the editor. Good part is that is maps don't use content from the mods (even mods were enabled), it can be played on vcmi without mods as well

# Contributing

Everybody is welcomed to contribute. If you'd like to, I can give you access to the repository.
Also, don't hesitate to submit new issues or feature requests you want to see in the future.
I use GitHub issue trackerL https://github.com/Nordsoft91/vcmi/issues

## Merging to main VCMI repository

I'm going to merge this code to the main branch as soon as editor will be stable enough. In general, the plan is following:
* Introduce all main features, support all objects and their properties
* Code refactoring, cleaning up
* Merge to VCMI repo