[README.md](https://github.com/user-attachments/files/36860651/README.md)
# NanoDeck

**Use an Xbox Nano over Bluetooth on Steam Deck.** NanoDeck fixes a specific pairing problem, translates the button layout into a virtual Xbox 360 controller, and hides the duplicate physical gamepad in Steam Input.

[Download the latest release](../../releases/latest) · [Removal instructions](#remove-nanodeck) · [Troubleshooting](#troubleshooting)

> [!IMPORTANT]
> **After a Steam or SteamOS update, you will likely need to run Install or Repair NanoDeck again.** Recovery after a real update has not been tested. The repair workflow passed 16 simulated update scenarios.

**Community test build.** One Deck owner confirmed that the v0.9 translator and v1.1 Steam filter worked together in Gaming Mode after a reboot and in a game with a second controller. The combined v1.3 installer still needs a fresh installation test on another Deck.

## Is this for my controller?

This targets the Microsoft Xbox Nano with Bluetooth ID `045e:0b4f` and its original 15-button Linux layout. It can help when the Deck displays a battery level but the Xbox light keeps flashing, RB opens Menu, or Menu, Xbox and stick clicks do nothing. If your Nano works normally, skip installation.

- **One Bluetooth Nano at a time.** Other controller models can be used alongside it. A second Nano with the same ID is unsupported.
- Steam shows an Xbox 360 controller. The physical Nano stays visible in Bluetooth settings. Some games access controllers outside Steam Input.
- The translator handles face buttons, bumpers, triggers, both sticks and clicks, D-pad, View, Menu and Xbox. Rumble, headset audio, virtual battery level and the extra programmable Action Button are unsupported.
- Requires native Steam on SteamOS, Python 3, systemd user services, KDialog or Zenity and access to the gamepad and `/dev/uinput`. Only the optional Bluetooth fix uses administrator authentication through pkexec.

## One folder for setup and repairs

Download **NanoDeck-v1.3.0.zip** from Releases. Extract the entire folder into Home in Desktop Mode. Keep the **files** subfolder and all three launchers together. If a launcher opens as text, right-click it, choose Properties > Permissions and enable **Is executable**.

| Open | What it does |
| --- | --- |
| **Install or Repair NanoDeck** | Runs the same checks for new installs and repairs |
| **NanoDeck Tools** | Checks controllers, saves local reports and offers individual restore options |
| **Uninstall NanoDeck** | Removes startup and Steam changes and offers Bluetooth restoration |

### First setup

1. Close games. Use the Deck controls and unplug the Nano USB cable. Open **Install or Repair NanoDeck**. Approve setup. If Steam is running the tool offers to request a normal exit. If that fails, choose Steam > Exit and retry.
2. If the Nano already pairs reliably you can skip the optional Bluetooth fix. Applying it briefly disconnects **all Bluetooth devices** and requires a Deck password. If needed set one under System Settings > Users.
3. After a Bluetooth restart forget the old Nano pairing. Hold the pairing button until the logo flashes rapidly and pair again in Desktop Bluetooth settings. Leave the controller on and return to the installer.
4. Open Steam > Settings > Controller. Test the Xbox 360 entry including Menu, Xbox, L3 and R3. Reboot into Gaming Mode and test reconnection.

### After Steam or SteamOS updates

Connect your Nano and open **Install or Repair NanoDeck** again. It checks Bluetooth privacy, automatic startup, the virtual Xbox 360 pad and the Steam filter. It can restart a stalled translator or restore missing settings. Some repairs still need your password or a fresh pairing. A saved filter cannot prove Steam honors it. Use NanoDeck Tools for a status report if inputs are still wrong.

Already using v0.9 with v1.1? Leave them enabled. After verifying this setup and rebooting, delete old downloaded ZIPs, old extracted copies and personal reports. **Do not run older uninstallers.** Keep the installed files and backups listed below. If NanoDeck Direct v1.0 or v1.0.1 is still active, restore v0.9 from that version before deleting its folder.

## Remove NanoDeck

If SteamOS or a firmware update fixes the Nano, try native support again.

1. Close games and exit Steam in Desktop Mode. Open **Uninstall NanoDeck** (`Uninstall.desktop`) from either release ZIP. You can download it later without reinstalling NanoDeck.
2. Review the confirmation. The tool restores Steam visibility, checks for v0.7 bindings and removes the user service. If Steam changed your Nano bindings since the backup, you decide whether to keep those later edits.
3. Choose whether to restore the original Bluetooth settings. Choose Yes for a full rollback if you applied the pairing workaround. This restarts Bluetooth. If the configuration changed since setup, the tool preserves the newer settings and stops for review.
4. Reboot and test native pairing. After verifying removal, delete downloaded archives, extracted copies and local reports if desired. Deleting only the downloaded folder leaves the service installed.

Keep local backups until removal completes. If you decline Bluetooth restoration, the backup stays available under **Restore Bluetooth settings** in NanoDeck Tools. NanoDeck does not erase unrelated Steam settings, firmware, Bluetooth pairings or game data.

## Troubleshooting

- **No working gamepad in Steam** — Exit Steam and choose **NanoDeck Tools > Show physical Nano in Steam**. Check that one Nano is connected. Use **Install or Repair NanoDeck** to retry.
- **Two entries** — Check **Check controllers and status**. The Steam ignore list affects only Steam Input. Other tools may see both. Verify the Nano works before enabling the filter.
- **No input device access** — Do not run the entire installer as root or loosen device permissions. Check the SteamOS installation and user session.
- **Reporting a problem** — Include SteamOS version, firmware version if known, what you pressed, what happened and whether it reproduced after a reboot. Review `NanoDeck-status.txt` before sharing. Never post Steam's config.vdf, passwords, serial numbers, wireless addresses or backup files.

## Changes on disk

| Component | Location and purpose |
| --- | --- |
| User service | `~/.config/systemd/user/nanodeck-bridge.service` starts the translator at login |
| Translator | `~/.local/share/NanoDeck/bridge.py` waits for a Nano, grabs only the matching gamepad input and translates it through uinput |
| Steam filter | Adds `045e/0b4f` to controller_blacklist in Steam's config/config.vdf once the virtual pad is present |
| User backup | `~/.local/state/NanoDeck/visibility.json` saves the previous ignore list. Older installs may have `steam-v07.json` |
| Optional BlueZ fix | Sets `Privacy = device` under General in `/etc/bluetooth/main.conf`. Backup is `/etc/bluetooth/main.conf.xbox-nano-original` |

No firmware changes, kernel modules, background downloads or telemetry. Steam or SteamOS updates can change compatibility.

If an OS update replaces main.conf, repair preserves the first backup as main.conf.xbox-nano-first and uses the updated defaults for undo.

## Development

Run `python3 -B build.py` from the repository root. It runs simulations using temporary files, checks the launchers and builds both archives and checksums under `dist/`. The tests do not replace hardware testing.

Thanks to the contributors documenting the [SteamOS Nano pairing issue](https://github.com/ValveSoftware/SteamOS/issues/3058) and the [BlueZ privacy workaround](https://github.com/Raigor2/steamos-xboxnano-bt-fix). See also the [Linux uinput documentation](https://docs.kernel.org/input/uinput.html). Independent community project, unaffiliated with Microsoft or Valve.

## 🤖 AI-Assisted Development

NanoDeck was developed with the assistance of ChatGPT.

I used AI to help research the problem, write code, develop
solutions and troubleshoot issues. I personally tested the
software on my own Steam Deck and Xbox Nano Controller,
providing feedback throughout development.

I want to be completely transparent about how this project
was created. My goal is to help other Steam Deck owners
experiencing the same problems.

This is a community project, and feedback and contributions
are always welcome.
