## Usage/Installation Requirements
- [**BepInEx**](https://github.com/BepInEx/BepInEx) (Tested on v5.4.22.0)
- [**Lethal Company**](https://store.steampowered.com/app/1966720) (Tested on v49)
- [**DnsClient.dll**](https://www.nuget.org/packages/DnsClient) (a DNS client library from [MichaCo/DnsClient.NET](https://github.com/MichaCo/DnsClient.NET))<br>
	This library will be bundled in LCDirectLAN releases and is used for the Auto DNS Configuration feature.

- [**System.Buffers.dll**](https://www.nuget.org/packages/System.Buffers)<br>
	Dependency of DnsClient.dll, will also be bundled in release.

## Automatic installation with mod manager

Please follow the mod manager's documentation on how to install mods using the mod manager, for example, if you are using [r2modman](https://thunderstore.io/package/ebkr/r2modman/), you can use the mod manager's built-in browser to  search and directly install LCDirectLAN from Thunderstore.<br>

[![Install with r2modman](https://img.shields.io/badge/Install%20with-r2modman-blue.svg)](https://thunderstore.io/package/TIRTAGT/LCDirectLAN/)
[![Install with Thunderstore](https://img.shields.io/badge/Install%20with-Thunderstore-blue.svg)](https://thunderstore.io/package/TIRTAGT/LCDirectLAN/)

## Manual installation

1. Make sure you have a working BepInEx installation in your Lethal Company game directory.<br>
<img src="../raw/main/assets/repository/wiki/Installation/WorkingBepInEx.png"/>
<br>
<br>

2. Download the latest release of LCDirectLAN<br>
You can download the latest release of LCDirectLAN from this repository [Releases page](../releases)
or from the [Thunderstore page](https://thunderstore.io/package/TIRTAGT/LCDirectLAN/).<br><br>

3. Extract the contents of the downloaded archive file.<br>
<img src="../raw/main/assets/repository/wiki/Installation/ExtractArchive.png"/>
<br>
<br>

4. Copy the extracted `LCDirectLAN` folder into `BepInEx/plugins` folder in your Lethal Company game directory.<br>
<img src="../raw/main/assets/repository/wiki/Installation/CopyLCDirectLAN.png"/>
<br>
<br>

5. Launch the game and enjoy!<br>
LCDirectLAN  will generate a default text configuration file at `BepInEx/config/TIRTAGT.LCDirectLAN.cfg`, in which you can customize if needed.<br>
<img src="../raw/main/assets/repository/wiki/Installation/LaunchGame.png"/>