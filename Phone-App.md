# Using torq on your phone

torq is a progressive web app: there is no app store download. Add it to the home screen and it opens in its own window and starts instantly.

| Device | Steps |
|---|---|
| iPhone / iPad | In **Safari**: **Share → Add to Home Screen** |
| Android | In **Chrome**: **⋮ → Install app** |
| Desktop | In **Chrome** or **Edge**: the install icon in the address bar |

- The full experience (install prompt, instant start, the "can't reach your server" screen) needs **HTTPS**. Over plain HTTP torq works as before, as a home-screen shortcut.
- On iPhone and iPad the home-screen app has its own storage: sign in once more after adding it.
- Only torq's own files are kept on the device, **none of your data**. After a server upgrade, open apps switch to the new version on the next page change.
- If you run a reverse proxy, don't let it cache `/sw.js` or `/manifest.webmanifest` longer than torq says.

Details: [`docs/install-on-phone.md`](https://github.com/app-torq/torq/blob/main/docs/install-on-phone.md).

> [!NOTE]
> The native iOS app is on hold ([why](https://github.com/app-torq/torq-ios#why-on-ice)); the web app is the way to use torq on a phone.
