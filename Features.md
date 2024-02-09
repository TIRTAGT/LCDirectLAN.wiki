## Project Key Features
- **Simple Installation**<br>
	LCDirectLAN is built around BepInEx, a widely-used and popular patcher for Unity games.
	Additional required dependencies is kept to a minimum, and if possible, are bundled together in release.

- **Easy to Use**<br>
	LCDirectLAN is designed to be easy to use and with default configuration that should be suitable for most players.

- **Extreme User Customizability**<br>
	LCDirectLAN is built around a configuration file that allows users to customize nearly all options.

- **Prioritize Compatibility**<br>
	LCDirectLAN prioritizes compatibility with other mods, and even unmodded LAN players.<br>
	A list of known compatible and incompatible mods are available in the [Compatibility](./Compatibility) section.

- **Open Source**<br>
	LCDirectLAN is open source and are released under the MIT License, see the [LICENSE](../blob/main/LICENSE) file for more information.

	Source code is available on [GitHub](..), bug report, interesting feature request, and pull requests are welcome.

- **Extensive Documentation**<br>
	LCDirectLAN is documented extensively, this includes the organized [Wiki](.)

----

## Features (Fixes and Enhancements to LAN Lobbies)

- Modify Lobby Hosting Port, allowing multiple lobbies to be hosted in the same IP Address.<br>
<img src="../raw/main/assets/repository/Customizeable Hosting Port.png"/>

- Manual IP and Port input for joining lobby.<br>
<img src="../raw/main/assets/repository/Manual Server Input.png"/>

- Supports automatic server configuration via DNS, supports the following DNS records:
    - SRV (IP + Port)
    - TXT (IP + Port)
    - A (IP)

	Documentation regarding this feature is available on the [Wiki/Auto DNS Configuration](https://github.com/TIRTAGT/LCDirectLAN/wiki/Auto-DNS-Configuration), and a video demonstration is available on YouTube:
	
	[![See this video in action at YouTube](https://img.youtube.com/vi/a907QwpPf2c/hqdefault.jpg)](https://youtu.be/a907QwpPf2c)

- Custom Username support, not related to the Steam Username.<br>
<img src="../raw/main/assets/repository/Custom Username.png"/>

- In-Game Latency display, with supports for 2 types of client side measurements:
    - Round-Trip Time (RTT) latency to the host (*Default*)
    - One-Way latency to the host
	<br>
	<img src="../raw/main/assets/repository/Latency HUD.png"/>

- Slow Server Detection<br>
When In-Game Latency is enabled, LCDirectLAN will detect if the server is slow on processing requests and can display a notification to the player.
<br>
<img src="../raw/main/assets/repository/Slow Server Detection.png"/>

- Modify the game default join connect timeout value to a custom value.
<br>
<img src="../raw/main/assets/repository/Modify Connection Timeout value.png"/>