## Installation Guide

### Table of contents
- [Single-player](#single-player)
- [Server](#server)
- [Resource pack](#resource-pack)
- [Client mod](#client-mod)
- [Visual comparison](#visual-comparison)

### Single-player

To install this mod for your single-player worlds, download and place the `cave-survey.jar` file in your mods folder.

The rest of the documentation is for installing the mod on a server.

### Server

To install this mod for your server, download and place the `cave-survey.jar` file in the mods folder.

This mod is powered by the [Polymer](https://github.com/Patbox/polymer) library, so you aren't required to install any resource pack or client mod to make it work. However, with the mod installed on the server alone, the cave maps will look identical to vanilla maps. Please consider installing the [resource pack](#resource-pack) or the [client mod](#client-mod). There is a [visual comparison](#visual-comparison) that helps you understand the differences.

### Resource pack

The resource pack adds the textures of the items, but the map rendered in the player's hand and the cartography table will continue to look identical to vanilla maps.

Generate the resource pack using the `/polymer generate-pack` command on your server, then install it on your server, or ask the players to install it on their client.

### Client mod

The client mod adds all of the textures. It also adds some improvements to the cartography table and it adds support for advanced tool-tips. You don't need the client mod if you have the mod installed for the single-player. You don't need the resource pack if you've installed the client mod.

To install the client mod, download and place the `cave-survey-client.jar` file in your mods folder.

### Visual comparison

![Visual comparison between "server only", "resource pack" and "client mod"](https://raw.githubusercontent.com/MehradN/CaveSurvey/master/screenshots/Comparison.png)

