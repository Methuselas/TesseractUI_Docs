# TesseractUI on your phone

[Home](../README.md) · [Permissions and approvals](../architecture/Security.md) · [Teams](../architecture/Teams.md)

Your computer does the work. Your phone shows it and lets you take part, from the sofa or from the other side of the world.

There is no app to install from a store. You open TesseractUI in the phone's browser, through your own private [Tailscale](https://tailscale.com) network.

```mermaid
flowchart LR
    P[Phone browser] <-->|private Tailscale network| T[TesseractUI<br/>on your computer]
    T --> M[Models, files, history]
```

## Connecting

1. Tailscale runs on both devices, signed in to your network.
2. **Settings → Remote Access** shows a QR code.
3. Scan it and sign in as the owner. The phone is now a registered device.

The QR code contains only the address and no password. You can revoke a device at any time. The connection is private to your own network, and nothing is opened to the public internet.

## What you can do

- Follow and continue the same live conversations.
- Start a new chat, choose its Agent and select a folder on the computer.
- **Approve or refuse** an action that an Agent is asking about.
- Stop a running turn.
- Change any setting, as on the computer.
- Send files, and download files that an Agent delivers.
- Open a [Team](../architecture/Teams.md), read along, write to members or the Group Chat, and manage its members.

Settings are the same as on the computer, so a paired phone can change anything the computer can. If you lose it, revoke it under **Settings → Remote Access** on the computer. File pickers are replaced by typing a path.

<img src="../assets/screens/phone-chat.webp" alt="A TesseractUI chat at phone width" width="300">

*The development build at the width of a phone.*

## When the connection drops

Nothing is lost, because the work is on the computer. The phone reconnects and catches up.

**Status:** working in development builds and used daily by the project. Approvals were checked on a physical Android phone. Broader qualification is still in progress.
