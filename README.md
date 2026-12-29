# Get More Ram
A simple [SideSign](https://github.com/SideStore/SideSign) wrapper app that allows you to enable "Increased Memory Limit" for your sideloaded apps without using Xcode.

# How to use
1. Sideload this app
2. Go to settings, sign in your account that you used to sign the app you want to enable "Increased Memory Limit"
3. Go to "App IDs" page
4. Tap Refresh
5. Tap the app you want to enable "Increased Memory Limit"
6. Tap "Add Increased Memory Limit"
7. Reinstall the app from SideStore/AltStore
8. Check if you have "Increased Memory Limit"

# Sign-In Fixes
This fork vendors a patched copy of `SideSign` and ports Apple sign-in fixes from [livecontainer-sidestore-fix](https://github.com/itzzArshad/livecontainer-sidestore-fix) and [BariStore](https://github.com/barismd/BariStore) (MIT, see `LICENSE-BariStore`):

- **-20970:** sends `X-Apple-I-Client-Bundle-Id` and `X-Apple-Client-App-Name` headers on password exchange requests, and matches `User-Agent` to the active Anisette identity.
- **503:** normalizes `<macOS;...>` client strings to `<Mac OS X;...>` and uses a Mac OS X client string by default.
- **-29004:** sets up new identities with a placeholder serial number (dropped after two refusals) and retries across up to 20 identities on each of two servers.
- **Servers & safety:** fetches active servers from SideStore's server list, skips unreachable or Android ADI servers, stops immediately on wrong credentials/rate limits/cancellation, and only replaces a saved identity once Apple accepts the new one.

# Credits
SideStore - For SideSign.

Stossy11 - For the original StosSign integration.

itzzArshad - For [livecontainer-sidestore-fix](https://github.com/itzzArshad/livecontainer-sidestore-fix).

BariStore contributors - For the sign-in retry rules (MIT, see `LICENSE-BariStore`).
