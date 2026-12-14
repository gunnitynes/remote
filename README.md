# Remote

The hosted loader for the phone controllers of Gunnar Tynes' plugins.

A plugin's QR code opens `https://gunnitynes.github.io/remote/#peer=<plugin>-<mac>-<instance>`.
This page finds that plugin through a PeerJS signalling server, opens a direct WebRTC data
channel to it, asks the plugin for its own controller page and shows it. Nothing about any
plugin lives here, so the page never needs updating when a plugin changes.

- Secure page: the phone's motion sensors and microphone work, no certificate warnings.
- Only connection details pass through the signalling server; controls and values go directly
  between the phone and the plugin.
- The phone remembers the plugins it has opened (in its own browser storage only).
