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

| App | Image | Guide |
|-----|-------|-------|
| **Project Reclaimer dedicated server** (one server) | `ghcr.io/projectreclaimer/project-reclaimer-dedicated` | [Quick start: Docker](https://projectreclaimer.dev/docs/hosting/docker) |
| **Project Reclaimer dedicated servers** (several servers behind one address) | the same image | the same guide |

- One server: [`templates/project-reclaimer-dedicated.xml`](templates/project-reclaimer-dedicated.xml). Several servers in one container, sharing the game files and one master: [`templates/project-reclaimer-dedicated-multi.xml`](templates/project-reclaimer-dedicated-multi.xml).
- The image contains no game files: you mount your own.
- Template questions: this repository's issues. The servers themselves: the project's hosting guide.

## Channels

- This catalog: branch **`main` only**.
- Plugin install URLs are each project’s **`main`** branch `.plg`.
- Lab/WIP: each project’s **`testing`** raw `.plg`. CA installs **`main`**.

## Support

- Forum / GitHub links on each CA card
- [Patreon](https://www.patreon.com/cw/IBIGSNet) · [PayPal](https://www.paypal.com/paypalme/RifleJock)

## License

GNU GPLv3 or later — **ibigs, LLC** (Author: RifleJock).
