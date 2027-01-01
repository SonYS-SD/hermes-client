# Hermes Client

An unofficial Minecraft: Java Edition client, written from scratch in Go.

The Node.js libraries I used before ate a lot of memory and broke over small things, so I started writing a proper client that talks to the server the way the real game does.

It's still early. There's no game window yet, just a web page for signing in and managing accounts, and it hasn't been on a live server so far. I want to add a window before I release it to anyone. Until then I'm the only user and the source stays private.

Versions I'm working on: 1.20.1, 1.21.11 and 26.4.1.

## Signing in

- Sign-in uses Microsoft's device code page. The client shows a code, I type it in on Microsoft's site, and the client never sees my password.
- From there it's the usual route: Xbox Live, XSTS, Minecraft services.
- When an account is added, the client checks that it owns Java Edition. If it doesn't, it can't be used. There is no offline or cracked mode.
- It asks for two scopes, `XboxLive.signin` and `offline_access`.
- Tokens are encrypted, kept on my own machine and reused, so reconnecting doesn't mean logging in again.
- If the API says slow down, it slows down.

## What it won't do

- Rejoin after a ban or a whitelist rejection.
- Solve captchas or get around anti-cheat.

## Contact

Open an issue here.

---

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
