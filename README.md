# Plan2001-wasm32

**Plan2001-wasm32 is 9front in a web browser: WASM32 as a native 9front architecture, built on a locked Plan2001 core.** Its 9front user-space programs are compiled to and run as WebAssembly (`3c`, `3l`); it is not a Linux userland, a syscall compatibility layer or a container. The machine runs Rio on a canvas, with Web Workers as processors, an OPFS disk, an installer, an offline PWA and mobile touch input.

This README is this repository's specification. It is a separate, rarely updated project: the Plan2001 core (`plan2001-kernel/plan2001`, AMD64 and ARM64) does not build, test or depend on it. The obsolete `plan9-wasm32` repository is not this one; do not fetch, build from or rely on it.

## Foundation: the locked core

- **Lock:** `upstream/plan2001.lock` names one commit of `plan2001-kernel/plan2001` (`COMMIT`) and that commit's 9front lock (`NINEFRONT`, checked). `tools/core` fetches it into `$PLAN2001_CACHE/plan2001.git` (default `~/.cache/plan2001`) and checks it out in `build/core/COMMIT`. Builds never follow a moving branch.
- **Assembly:** `tools/tree` runs the core's own `tools/tree` (9front at the core's lock, the core's patches and files, its source reduction to AMD64 and ARM64), then applies this repository's layer with the core's own `tools/upstream assemble`: `patches/series` (each patch applied only to the exact core-tree file it was made from, no fuzz) and this repository's new files under `sys/`, `rc/` and `wasm32/`. A file at a core-tree path, a mismatched patch or a failed fetch stops the assembly. `patches/README` says what each patch does; `targets-wasm32.diff` puts wasm32 back into the target lists the core reduced.
- **Dependency direction:** this repository depends on the core, never the other way round. A core change cannot break WASM32 until this repository moves its own lock; it is repaired then, on its own schedule. Lock drift is expected.
- **Shared with the core:** BootInfo v1 (`sys/include/bootinfo.h`, `port/bootinfo.c`) is the core's, append-only, and used here unchanged. The core's tools are used from its checkout, not copied: `tools/distfiles`, `tools/dist.deny`, `tools/release`, `tools/test/authsrv`.
- **Tree branch:** `tools/treebranch` snapshots the assembled source (without the core's `tools/dist.deny` files) as branch `tree`, the distribution's `/dist/9front`.

## The machine

- **Boot:** the page is the firmware and the loader, a small web bootstrap, **not a UEFI firmware emulator**. `platform.js` assembles the same BootInfo v1 blob a UEFI loader makes; the C kernel consumes it with the core's shared validation (`docs/boot.md`). No GPT or ESP. Keep the browser-specific boundary thin and explicit.
- **Boot source is chosen explicitly.** Opening a URL starts that URL's system; a local server or an installed offline PWA starts that environment. Never redirect to another origin, choose another system or fall back silently to an unrelated boot source.
- **Storage:** the OPFS-based installed system. OPFS is per origin. The offline PWA caches what an installed system needs to start without network (the page and `platform.js` with the manifest's icons, complete per version); the installed system's firmware, kernel and root come from its OPFS disk. The network live image and its ISO are not cached; offline, such a boot fails visibly.
- **Distribution:** the live image, the ISO (`tools/dist`, `?iso=file`) and `inst/start` as on 9front (`docs/install.md`).
- **Preserve** the mobile Rio touch semantics, text selection, Android keyboard handling, fullscreen behaviour, display and browser UI (`docs/touch.md`).

## Network

The machine's Ethernet card (`#l0`, `etherwasm32.c`) is a WebSocket to its page's origin, `/ether` (`docs/network.md`).

- **Local by default:** `tools/serve` gives the page a network, and `tools/gateway` (loopback only, Origin checked, no authentication; passt or TAP) is its switch. It runs like a real VM or hardware for demonstrating servers in the browser. Exposing it on a public network is the user's own responsibility, not a service this project provides.
- **Elsewhere no Ethernet:** a page served from anywhere but loopback, the public live image included, gives `boot()` no gateway (`front.ws`), and without one `platform.js` makes no card (`front.ea`): the machine has no `ether0`. Room's page gives its own origin's gateway explicitly.

## Browser applications on a server's files (application mode)

Room's current production version uses this mode until Room moves to a PWA that speaks a 9P-type interface to the core's server directly. A web application is a Plan2001 user program on a WASM32 machine in the browser, with an HTML/JavaScript user interface; the server's native file server is the data, with no data API or second protocol.

- **Application mode.** The page boots the kernel with a minimal boot file system (`sys/src/9/wasm32/app.proto`, `app.fs` in the live image) and `init=/bin/rc /boot/app`: no Rio, console window or disk. `/boot/app` brings the network up (DHCP on `#l0`) and runs `aux/jsio`.
- **JS–native file interface.** `#j/js` (`devjs.c`) is a message channel between the page and one native server, `aux/jsio` (`sys/src/cmd/jsio`), which performs the page's requests as ordinary system calls in the machine's namespace: stat, open, create, read, write, dirread, close, remove, wstat (rename, group, mode), bind, mount and unmount, with bounded (64 KiB) data per message, concurrent requests and binary data. `jsfs.js` is the asynchronous JavaScript client (readdir, readFile, writeFile with atomic publication by one `fwstat`). The page never implements a file system or 9P.
- **Network and identity.** The machine's `/ether` WebSocket ends in the core's `aux/etherws -E` and this repository's `aux/ethernetd` (`sys/src/cmd/ethergw/ethernetd.c`, `patches/ethergw-ethernetd.diff`). The first message is the page's `auth/accountd` session (`session TOKEN`); ethernetd checks it with accountd, gives the machine an address on 100.64.0.0/24 and checks the session again every minute: logout, expiry, revocation or a disabled account end the link and its file service. A session is network permission only.
- **File service.** TCP from a machine to its gateway's port 564 reaches the server's stack; ethernetd serves the call with `exportfs` as the machine's account, started by `auth/asuser` with that session (a genuine dp9ik exchange in the user's own namespace; never the host owner's). A required export pattern (`-x`) limits what is exported (Room: `/usr`, `/adm/users`, `/adm/room/rooms`); the file server's permissions decide the rest. One long-lived mount per page, at most four exports a machine and one new call a second (four at once), hung up with its link. A group change applies at the next open.
- **No routing beyond the server.** Without `-e` a browser machine reaches only this file service: not the Internet, the WireGuard administration network or other services. `-e` restores the historical restricted egress (TCP 80, 443, 9418, DNS to fixed resolvers) and is not used for Room.
- **Change hints.** An optional private native 9P service is mounted by `aux/ethernetd -E /srv/SERVICE` after `auth/asuser` changes identity, at `/n/events`, and exported through the restricted mount. Only the host owner opens the raw service pipe. JSFS `wait(fid, offset, count)` performs an ordinary blocking read in a bounded separate JSIO process; cancel through the service before closing the fid. Room documents its event files in its own README.
- **Assets.** `9wasm32.wasm`, `app.fs`, `platform.js` and `jsfs.js` (and their `.gz`) are served versioned (`?v=`) and cached; the page is cross-origin isolated (COOP/COEP) for the machine's shared memory.
- **Deployment for Room:** Room's `deploy/plan2001.com/start` names the commit of this repository it runs. Build `build/live` there and install `aux/ethernetd` (amd64) and the web files as Room's README describes; no deployment happens without the owner's explicit approval.

## Building and testing

- `PLAN9=… tools/build` writes `build/live` (`index.html`, `platform.js`, `9wasm32.wasm`, `9wasm32.fs`, `app.fs`, `jsfs.js` and their `.gz`): the tree (`tools/tree`), built with 9front's mkfiles by host-built `3c`/`3l` (`tools/hostcc/build`, `tools/native`), the boot file systems (`tools/bootfs`). It needs plan9port (`mk`, `rc`, `yacc`).
- `tools/serve` serves a live image on localhost, cross-origin isolated.
- `tools/test/run NAME…` runs the machine in headless Chromium against `sys/src/9/wasm32/test/NAME.out`; `tools/test/wasmapp` is its driver. Network tests use `tools/gateway -n` and the core's `tools/test/authsrv`.
- `tools/dist` makes the distribution's ISO and its live image.

## Repository and agent policy

This README is the only specification; amend it when goals change. Do not commit work documentation, progress notes, test output, logs or screenshots: the code and its commit diff show what was done. Change a core-tree file only by a patch in `patches/series`; never copy a core or 9front file here. Change the core itself in `plan2001-kernel/plan2001`, never here. Use the Plan2001 tools for their intended tasks, fix defects at their root, and verify a fix by repeating the failed operation. No production deployment, upstream submission or change to the core is authorised by work in this repository without the owner's approval.
