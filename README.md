# kuro-ms-js-scripts
A production-grade JavaScript automation suite for KuroMS (v83) — built for stability, performance, and seamless in-game integration. Engineered for server staff review and community adoption.
<div align="center">

![Kuro Browser Bypass](assets/banner.png)

# Kuro Browser Bypass

**Play KURO in your browser. Stop the launcher hijack. Stop WebRTC leaking your real IP.**

A userscript that keeps `play.playkuro.com` where you opened it — and gives you
real tooling for the leak nobody checks.

[![Version](https://img.shields.io/badge/version-0.83-2f6f4f?style=flat-square)](./CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-2f6f4f?style=flat-square)](./LICENSE)
[![Lint](https://img.shields.io/github/actions/workflow/status/sammynguyenn/kuro-browser-bypass/lint.yml?style=flat-square&label=lint)](./.github/workflows/lint.yml)
[![Stars](https://img.shields.io/github/stars/sammynguyenn/kuro-browser-bypass?style=flat-square)](https://github.com/sammynguyenn/kuro-browser-bypass/stargazers)
[![Issues](https://img.shields.io/github/issues/sammynguyenn/kuro-browser-bypass?style=flat-square)](https://github.com/sammynguyenn/kuro-browser-bypass/issues)

[Install](#install) · [What it does](#what-it-does) · [VPN mode](#vpn-mode) · [Verify](#verify-it-works) · [Limitations](#known-limitations)

</div>

---

> **Educational and learning purposes only.** Not affiliated with, endorsed by,
> or supported by KURO or its developers. Client-side only. Every patch is
> reversible with one call.

## The problem

Open a KURO game link on the web and the site decides you should be using the
desktop launcher. It fires a `kuro://` URL, waits for an app that never answers,
and tears the page down behind you. Behind a VPN there is a second problem: even
with the tunnel up, WebRTC hands the page your **real** public address through a
STUN server, so the VPN hides nothing from a site that asks.

Kuro Browser Bypass fixes the first outright and gives you the controls to prove
the second.

## What it does

| | |
| --- | --- |
| **Handoff interception** | `kuro://` links, launcher-host redirects and `/download`-style paths are rewritten to `/play` — auth query params preserved, not dropped |
| **Popup stubbing** | launcher code gets a live fake window handle instead of hanging forever on a popup that will never load |
| **Focus guard** | fakes a blur/refocus cycle plus a `beforeunload` shield, so the page believes an external app took over and stays put |
| **WebRTC leak control** | four ICE policies, plus candidate and SDP scrubbing at both the offer and the event layer |
| **Leak verification** | measures your exit IP, then unprotected against protected ICE, and prints a verdict — `clean`, `leak` or `no-udp` |
| **Identity pinning** | storage and cookie overrides, shape-preserving rotation, JSON export/import between machines |
| **Gate sweep** | clicks "continue in browser" where it exists, hides the gate and unlocks scroll where it does not |
| **Self-test** | seventeen assertions against the live patches, so "is it working" has an answer instead of a guess |
| **Panic restore** | unwinds every patch in one call and reloads |

## Install

1. Install a userscript manager — [Violentmonkey](https://violentmonkey.github.io/), [Tampermonkey](https://www.tampermonkey.net/) or [Userscripts](https://apps.apple.com/app/userscripts/id1463298887) on Safari.
2. **[Install the script](https://raw.githubusercontent.com/sammynguyenn/kuro-browser-bypass/main/kuro-browser-bypass.user.js)** and confirm.
3. In your manager, enable **inject into page context** for `playkuro.com`. Without it the script can lose the race against the page and silently do nothing.
4. Open `https://play.playkuro.com/`.
5. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd> for the panel.

Manual install: copy `kuro-browser-bypass.user.js` into a new userscript.

## VPN mode

Flip **VPN MODE** on and three things change at once: the HTTP relay layer turns
off (so the proxy can never route around your tunnel), the ICE policy drops to
`disable`, and rotation-on-ban arms itself. Turn it off when you are not behind a
VPN.

Which policy to pick:

| Policy | Local IP | Public IP | Use when |
| --- | --- | --- | --- |
| `off` | leaks | leaks | comparing against raw |
| `filter` | hidden | **leaks** | you want WebRTC to work and do not care about `srflx` |
| `relay` | hidden | hidden | you have TURN servers |
| `disable` | — | — | **behind a VPN.** No ICE at all |

`filter` is the default. `disable` is the correct choice the moment a VPN is up,
because it removes the mechanism instead of filtering its output.

## Verify it works

Open the console on the page:

```js
__kuroBypass.selfTest()
```

Healthy install returns `PASS 17/17`. Anything else means a patch did not land —
the panel log names which one, and `__kuroBypass.report()` dumps the full state.

Then check the leak itself:

```js
__kuroBypass.verifyMasking()
```

With a VPN connected and `disable` set, the verdict must read `clean`. A `leak`
verdict prints the real address that escaped.

## Console API

| Call | Does |
| --- | --- |
| `selfTest()` | assert every patch is live |
| `verifyMasking()` | leak test with verdict |
| `report()` | full state dump |
| `rotateIdentity()` | new device id and cookies |
| `exportIdentity()` / `importIdentity(json)` | move an identity between machines |
| `hardReset()` | wipe storage, cookies, IDB and cache |
| `vpnMode(true \| false)` | toggle VPN mode |
| `panic()` | remove every patch and reload |

`window.__kuroUnlock` stays as an alias for snippets written before the rename.

## Known limitations

Stated up front, because a repo that hides these is not worth trusting.

- The 300 ms navigation lock collapses duplicate `assign` + click + `href`
  navigations. A second genuinely distinct navigation inside that window is
  swallowed.
- The HTTP relay template must be CORS-permissive and return the upstream body
  unmodified. Public relays are rate limited.
- `hardReset()` cannot clear IndexedDB on Firefox, where `indexedDB.databases()`
  is unimplemented.
- Only the top frame gets the panel; sub-frames still receive every patch.
- `userAgentData` spoofing is cosmetic. High-entropy values are faked, but a page
  that fingerprints deeply will still notice.
- Site internals change without notice. A patch that works today can break
  tomorrow — that is the nature of the target.

## How it works

Patches install at `document-start`, before any page script, and every one is
pushed to a restore list as it goes. The config loads from `localStorage` before
the first patch, so a reload keeps your posture. Flags are read at call time, not
install time, which is what makes panel toggles take effect without a reload.
`panic()` walks the restore lists and puts the originals back.

Nothing is sent anywhere. The only network calls are the IP probes you trigger by
hand and whatever relay template you configure.

## Development

```bash
npm install
node --check kuro-browser-bypass.user.js
npm run lint
```

No build step — edit `kuro-browser-bypass.user.js` directly. Rules are in
[CONTRIBUTING.md](./CONTRIBUTING.md); the short version is that every patch needs
a restore function and a self-test check.

```
kuro-browser-bypass.user.js   the script
eslint.config.js              lint rules
.github/workflows/lint.yml    CI
```

## License

[MIT](./LICENSE) © sammy-dev. Provided as-is, without warranty.

<div align="center">
<sub>Not affiliated with KURO. If it saves you a launcher install, star the repo.</sub>
</div>
