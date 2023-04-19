## Installation Guide

This page is about the files on the [release page](https://github.com/MehradN/CaveSurvey/releases), which ones to install, and where to install them.

### Table of contents
- [Single-player](#single-player)
- [Server](#server)
- [Resource pack](#resource-pack)
- [Client mod](#client-mod)
- [Visual comparison](#visual-comparison)

### Single-player

To install this mod for your single-player worlds, download and place the `cave-survey.jar` file (the file on CurseForge and Modrinth) in your mods folder.

The rest of the documentation is for installing the mod on a server.

### Server

To install this mod for your server, download and place the `cave-survey.jar` file (the file on CurseForge and Modrinth) in the mods folder.

This mod is powered by the [Polymer](https://github.com/Patbox/polymer) library, so you aren't required to install any resource pack or client mod to make it work. However, with the mod installed on the server alone, the cave maps will look identical to vanilla maps. Please consider installing the [resource pack](#resource-pack) or the [client mod](#client-mod). There is a [visual comparison](#visual-comparison) that helps you understand the differences.

### Resource pack

The resource pack adds the textures of the items, but the map rendered in the player's hand and the cartography table will continue to look identical to vanilla maps.

If this is the only mod installed on your server, you can use the resource pack provided on the [release page](https://github.com/MehradN/CaveSurvey/releases). Otherwise, generate a resource pack using the `/polymer generate-pack` command. **Don't use the resource pack provided on the release page if there are any other mods installed on your server.**

Install the resource pack on your server, or ask the players to install it on their client.

### Client mod

The client mod adds all of the textures. It also adds some improvements to the cartography table. You don't need the client mod if you have the mod installed for the single-player. You don't need the resource pack if you've installed the client mod.

To install the client mod, download the `cave-survey-client.jar` file from the [release page](https://github.com/MehradN/CaveSurvey/releases) and move it to your mods folder.

### Visual comparison

![Visual comparison between "server only", "resource pack" and "client mod"](https://raw.githubusercontent.com/MehradN/CaveSurvey/master/screenshots/Comparison.png)

