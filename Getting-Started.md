# Getting Started

## Requirements

From `fabric.mod.json`:

- Fabric Loader 0.16.14 or newer
- Minecraft `~1.21.1`
- Java 21 or newer
- Client environment only

The mod also targets Windows and a Direct3D 12 capable GPU (the backend and shader build are Windows-only). It does not declare Fabric API as a dependency.

## Install

Put the DX12MC jar in the `mods` folder.

## Check that it is active

Press F3. The renderer information names the Direct3D 12 adapter, its driver version and feature level. The same details are written to crash reports and the log.

## Video settings

VSync, Mipmap Levels and Glint Strength control the Direct3D 12 backend. Fabulous graphics is not offered; a saved Fabulous setting loads as Fancy.
