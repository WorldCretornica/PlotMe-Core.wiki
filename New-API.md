# Ideas for new API

## Goals

* Make it simpler for other plugins to hook to PlotMe
* Allow the content to be extensible by letting other plugins add plot properties for example (like metadata)
* Support multiple platforms by seperating logic from hooks
 * Use Interface objects inside the PlotMe classes to bridge between environment specific code and plotme code (i.e. remove every bukkit imports from the logic classes, sort of like what WorldEdit does)
* Make it easier to maintain and expand

## Folder Structure

* Bukkit
 * Bukkit\Listeners
 * Bukkit\Commands
* Sponge
 * Sponge\Listeners
 * Sponge\Commands
* [...]
* Core
 * Core\API
 * Core\Managers

## Class hierarchy

* ServerType - Interface object that will be filled with the server type specific object to bridge
 * BukkitServer
 * SpongeServer
* PlotMe
 * Plots
