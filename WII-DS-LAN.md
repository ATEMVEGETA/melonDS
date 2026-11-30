# Wii-DS LAN Test

This Wii-only source retains the existing 1.1 core; it is not upgraded to nightly.
LAN transport is adapted from jetzeto's public Connectivity/Dolphin changes:
https://github.com/ATEMVEGETA/melonDS-Connectivity/pull/1
https://github.com/ATEMVEGETA/Dolphin/pull/1

Before starting melonDS, set WII_DS_PEER_IPV4 to the numeric IPv4 address of
the Dolphin machine. Enable the existing Connect to Dolphin setting. In the
matching Dolphin build, enable Connect to melonDS and enter this DS machine's
IPv4 address under Settings > Wii. Empty values retain same-PC loopback mode.

The DS listener uses UDP 7065-7080. Use a trusted private LAN and allow these
programs through the firewall. There is no authentication, encryption or relay.
Malformed addresses fail closed. Restart after changing the peer address.
No packet format, emulated wireless timing or game state is changed.

This is staged locally for testing only. No GitHub upload is approved yet.
