# unraid-templates

Community Applications catalog for **RifleJock / ibigsnet** Unraid plugins and Docker templates.

## Plugins

| App | CA install (`PluginURL`) | Source |
|-----|--------------------------|--------|
| **Storage Guard** | `…/StorageGuard/**main**/storageguard.plg` | [StorageGuard](https://github.com/ibigsnet/StorageGuard) |
| **Thunderbolt Net** | `…/ThunderboltNet/**main**/thunderboltnet.plg` | [ThunderboltNet](https://github.com/ibigsnet/ThunderboltNet) |
| **Fabric Routing** | `…/FabricRouting/**main**/fabricrouting.plg` | [FabricRouting](https://github.com/ibigsnet/FabricRouting) |
| **NBD Export** | `…/NBDExport/**main**/nbd.plg` | [NBDExport](https://github.com/ibigsnet/NBDExport) |
| **VNC Bind** | `…/VncBind/**main**/vncbind.plg` | [VncBind](https://github.com/ibigsnet/VncBind) |
| **USB Map** | `…/UsbMap/**main**/usbmap.plg` | [UsbMap](https://github.com/ibigsnet/UsbMap) |
| **Guest Nest** | `…/GuestNest/**main**/guestnest.plg` | [GuestNest](https://github.com/ibigsnet/GuestNest) |

## Docker apps

### Project Reclaimer on Unraid

In **Apps**, search for **Project Reclaimer** and choose one template.

| Template | Use it for | Default UDP game ports |
|---|---|---|
| [Dedicated](templates/project-reclaimer-dedicated.xml) | One server. It runs the first server in the file by default. | 49176 |
| [Dedicated Multi](templates/project-reclaimer-dedicated-multi.xml) | Several servers sharing one container and one copy of the game files. | 49176–49179 |

1. Set **Game files** to the folder containing `halo3/` from your own installation of *Halo: The Master Chief Collection*. The container reads these files without changing them. The image includes no game files.
2. Start the container once, then stop it. Open `dedicated.toml` in **Server folder**. Set the server name, maps and playlists. Multi starts with two examples. Use one `[[server]]` block and a distinct UDP port for each server.
3. Start the container. For internet play, forward each active UDP game port to the same port on Unraid. With Bridge networking, match the host and container port numbers. The public lists show up to four servers per public IP address.

Both templates use `ghcr.io/projectreclaimer/project-reclaimer-dedicated:latest` and the same default ports and folders. Install just one with the defaults. Update the container in Unraid when the servers are empty.

See the [hosting guide](https://projectreclaimer.dev/docs/hosting/docker) for server configuration and networking. Please report template issues [in this repository](https://github.com/ibigsnet/unraid-templates/issues).

## Channels

- This catalog: branch **`main` only**.
- Plugin install URLs are each project’s **`main`** branch `.plg`.
- Lab/WIP: each project’s **`testing`** raw `.plg`. CA installs **`main`**.

## Support

- Forum / GitHub links on each CA card
- [Patreon](https://www.patreon.com/cw/IBIGSNet) · [PayPal](https://www.paypal.com/paypalme/RifleJock)

## License

GNU GPLv3 or later — **ibigs, LLC** (Author: RifleJock).
