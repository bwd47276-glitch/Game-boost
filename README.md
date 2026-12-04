# Private Game VPN

A script that sets up your own WireGuard server for routing a game from your Android phone. It may or may not lower ping, depending on your route.

## Setup
1. Create an Ubuntu cloud server near your game's server.
2. Allow UDP port 51820 in the cloud firewall.
3. Run `sudo bash setup-vpn.sh`.
4. In the WireGuard Android app, scan the QR code.
5. Optional: under Applications, choose "Include only" and select your game.

## Security
Never commit `phone.conf`, `wg0.conf`, private keys or the QR code. Open source code is fine; your keys must stay private.

## Status
Not yet tested on a live server.

## License
MIT

## Android app (untested)
Pushing to the `main` branch builds a debug APK with GitHub Actions and posts it under Releases.
In the app: Import config (`phone.conf`), Choose game, then BOOST.
Each build has a new debug signature, so uninstall the old version before updating. 
