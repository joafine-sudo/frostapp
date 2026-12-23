# Frost Client

Frost Client is a free, open-source Minecraft client and launcher focused on PvP, performance, and a straightforward experience. It brings Vanilla, Forge, Fabric, and custom Minecraft versions together in one launcher.

The project is publicly credited to **JoafineCraft123**. The creator's real-world identity has not been officially presented by the project.

## Platforms

- **Windows 10/11** — official release
- **Linux** — available through the same release page as Windows
- **macOS** — separate build and installation guide
- **Android (8.0+)** — mobile build for use with PojavLauncher

Downloads:
- Windows 10/11 and Linux: https://github.com/joafine-sudo/frostapp/releases/tag/minecraft
- macOS: https://eu.frostclient.org/mac/
- Android (8.0+): https://eu.frostclient.org/pojav/

## Features

- Free and open-source project
- Launcher support for Vanilla, Forge, Fabric, and custom Minecraft versions
- Minecraft 1.8.9-focused modding support
- Built-in Mod Library for finding and installing individual mods from Modrinth
- Support for offline player names and Microsoft account sign-in
- Installed Minecraft version discovery
- Vanilla version installation through CmlLib
- Forge and Fabric installer integration
- RAM configuration and saved launcher preferences
- Portable `.jar` mod discovery and copy-to-game-folder functionality
- Community support and development updates through Discord

## Requirements

For building the Windows desktop launcher from source:

- Windows 10 or later
- .NET 8 SDK
- Java installed and available on `PATH` for running Minecraft and external Forge/Fabric installers
- A Microsoft account for Microsoft authentication; offline mode is also available

Java must be installed separately. A self-contained .NET publish does not include Java or Minecraft.

## Run from source

Open a terminal in the folder containing `FrostClient.csproj`, then run:

```powershell
dotnet restore
dotnet build -c Release
dotnet run
```

## Publish

To create a self-contained Windows x64 publish folder:

```powershell
dotnet publish -c Release -r win-x64 --self-contained true
```

The output is placed under `bin/Release/net8.0-windows/win-x64/publish/`. Distribute the entire publish folder, including the `mods` directory.

## Modding tools

The website's Mod Software section lists tools used for Minecraft modding and client development, including:

- **Minecraft Forge 1.8.9** — mod loader
- **Bytecode Viewer 2.13.2** — Java decompiler and bytecode editor
- **Cloud Client Mod Base** — source base for creating a customized client; select its `1.8.9` folder when following the website's instructions

Only install mods and tools from sources you trust. Check that each mod is compatible with your Minecraft version and mod loader.

## Notes and limitations

- The client itself targets Minecraft 1.8.9. Some texture packs listed by the website may also support newer Minecraft versions, but that does not mean the client's mod functionality targets those versions.
- Forge installer versions are explicitly configured for a limited set of Minecraft releases. Unsupported versions may show an error instead of attempting an invalid download.
- Forge and Fabric installation depends on the external installers and network availability.
- The built-in Mod Library supports individual mods; modpacks, resource packs, shaders, and maps are not supported for direct installation through that library.
- The FPS figures shown on the website are estimates based on community reports and comparable hardware, not guaranteed results or a live benchmark of your computer.
- The project is free. Donations are optional and help support hosting, development tools, and future features.
- Build and test the Windows desktop application on Windows with the .NET 8 SDK. A successful compile should be verified in your own development environment.

## Community and source code

- **GitHub:** https://github.com/joafine-sudo/frostapp
- **Discord:** https://discord.gg/We6xFMA8uY
- **Donations:** https://www.paypal.com/donate/?hosted_button_id=PRUM8MUJVJ284

The source code is public on GitHub. You can inspect it, learn from it, report issues, and contribute through the repository.
