# Ground Services LIVE

**See each other's GSX ground services in Microsoft Flight Simulator 2024.**

When your friend calls boarding, catering, fuel or pushback in GSX, you see it happen at their gate: the stairs pull up, the catering truck lifts, passengers walk out to the aircraft and the pushback tug hooks on. They see yours too.

## Download

Get **GroundServicesLIVE.exe** from the [latest release](../../releases/latest). There's no installer: put it in any folder and run it. The app tells you when a new version is available and updates itself with one click.

## Requirements

- Microsoft Flight Simulator 2024 (PC)
- GSX Pro by FSDreamTeam, installed on **every** player's PC
- All players visible to each other in multiplayer (the same MSFS multiplayer server, or another multiplayer service)

## How to use

**Hosting**
1. Start MSFS and load in at your gate.
2. Open Ground Services LIVE, choose **Host a session** and press **Start**.
3. Send your friends the **session code** (for example `K7QM-2XPA-9DTR`).

**Joining**
1. Open Ground Services LIVE and choose **Join a session**.
2. Paste the host's code and press **Start**.

Then use GSX as normal. Everyone sees everyone else's ground services.

## Tips

- **Firewall:** the first time you host, Windows asks to allow the app. Allow it on **both private and public** networks.
- **"Router didn't open the port":** switch UPnP on in your router, forward TCP port 47800 to your PC, or connect over Tailscale and join with the host's Tailscale address.
- **Shared cockpit (FS Copilot and similar):** keep *Hide other players' GSX near my aircraft* switched on, so you don't get two sets of stairs at the same door.
- **Frame rate:** on a slow PC or during busy boardings, set *Update rate* to **Low load** and *Other players' passengers* to **Hide**.
- **Version check:** the Players tab shows everyone's GSX version and ping, and warns you if versions don't match.

## Support

Open an [issue](../../issues) and attach your latest log from `%APPDATA%\GroundServicesLIVE\logs`.

---
*Ground Services LIVE is an independent add-on and is not affiliated with or endorsed by FSDreamTeam, Microsoft or Asobo Studio. GSX is a product of FSDreamTeam.*
