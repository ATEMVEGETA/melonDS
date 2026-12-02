# Wii-DS LAN Test

This Wii-only source retains the existing 1.1 core; it is not upgraded to nightly.
LAN transport is adapted from jetzeto's public Connectivity/Dolphin changes:
https://github.com/ATEMVEGETA/melonDS-Connectivity/pull/1
https://github.com/ATEMVEGETA/Dolphin/pull/1

Stop the game and use Config > Wifi settings > Connect to Dolphin. Enter the
Dolphin PC's IPv4 in Dolphin IPv4 address, then click OK. It is saved per DS
instance; no external launcher is required. Only an absent saved address falls
back to the old WII_DS_PEER_IPV4 environment variable; a saved empty address
explicitly selects the existing same-PC loopback mode.

In the paired Dolphin, enable Connect to melonDS under Configuration > Wii
and enter the DS PCs' IPv4 addresses, separated by commas, in melonDS PCs (IPv4).
Same-PC clients remain available alongside the remote PCs. Separate PCs may
use the same UDP port without aliasing their player/session identities.
LAN-mode DS radio addresses are derived from the routed local IPv4 and listener
slot to avoid duplicate firmware MACs; configured MAC settings are not edited.
The native 15-client association limit and each game's player limit still apply.

The DS listener uses UDP 7065-7080. Use a trusted private LAN and allow these
programs through the firewall. There is no authentication, encryption or relay.
Malformed addresses fail closed. Apply settings before starting the game.
No packet format, emulated wireless timing or game state is changed.

See the coordinated beta.5 release for packages and checksums. Two-PC Wii-DS LAN
was confirmed by a tester; multi-DS-PC gameplay at once remains experimental.
