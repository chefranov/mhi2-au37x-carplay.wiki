# Verifying and troubleshooting

Back to the [README](https://github.com/chefranov/mhi2-au37x-carplay#readme).

## Verify

Both the native hook and the HMI patch log to the same file on the unit. Plug in an
iPhone, play something with artwork, then:

```sh
cat /tmp/carplay_hook.log
```

A healthy cover-art run looks like this:

```
[INF] new artwork id=130 size=53964
[INF] artwork decoded 600x600 (3 ch) -> 170x170
[INF] published coverart: crc=b5012bdf size=53964
[CarplayBus] hook connected from /127.0.0.1
[CoverArt] New cover art: crc=b5012bdf
[CoverArtProvider] requestPicture entryID=0 sourceType=0 known=true
```

That last line is the cluster asking for the picture — if it never appears, check the
module 17 adaptation. The installer's own log is at `/tmp/carplay_install.log`.

## Troubleshooting

**`./install.sh: No such file or directory` — but the file is right there and
executable.** Also `: unknown optionset: -` and `install.sh[21]: set:`. The scripts have
Windows line endings. `#!/bin/sh` became `#!/bin/sh\r`, so the shell looks for an
interpreter that does not exist, and `set -u\r` is not a valid command either.

Git on Windows converts to CRLF on checkout by default. This repository now pins LF for
`*.sh` in `.gitattributes`, so **re-download it** (clone again, or Code → Download ZIP)
and the copies will be correct. If you would rather fix the working copy you already
have: `git config --global core.autocrlf input`, then delete the clone and clone again.

If a broken copy is already on the unit, the only tool there that can repair it is `vi` —
there is no `sed`, no `awk`, no `tr` and no `printf`. See
[the vi recipe](Installation#before-you-copy-anything-windows-line-endings).

**The M.I.B. custom script does nothing.** Same cause in most cases — a CRLF `custom.sh`
dies before it prints anything. Otherwise check the layout on the card: the file M.I.B.
runs is exactly `/mod/custom.sh`, and the payload must be at `/mod/carplay/` next to it,
not inside it.

**`mkdir: <name>: Function not implemented`.** You are somewhere under `/tmp`, which is
`/dev/shmem` and holds no directories. Use a path on `/mnt/app` instead.

**`Read-only filesystem`.** `mount -uw /mnt/app` and `mount -uw /mnt/system` — the
installer does this itself, but a manual `cp` beforehand needs it too.

**The installer said `LD_PRELOAD already present` on a unit you never patched.** That was
a bug, fixed on 2026-08-31. Stock already carries an unrelated
`LD_PRELOAD=/eso/lib/libsystemtime_hack.so` on a different child, and the installer's
idempotency check looked for `LD_PRELOAD` anywhere in the file — so it always decided the
work was done and never added ours. The jars still installed (the D-pad patch was
unaffected), but the hook was never preloaded and cover art could not work. Re-run the
current `install.sh`; it now looks for `libcarplay_hook.so` specifically. To check by
hand:

```sh
grep libcarplay_hook.so /mnt/system/etc/eso/production/smartphone_integrator.json
```

One match means you are set.

**Cover art comes up torn — solid green or magenta bands across it — when skipping
tracks quickly.** The picture travels to the cluster over BAP, which is slow; a burst of
skips used to start one transfer per skip, so a new one began before the previous had
finished and the cluster painted a buffer written by two different pictures. This is not
a compression artifact: the file is a PNG and PNG is lossless, so it either decodes
correctly or not at all.

Two changes address it, both in the 2026-09-01 build:

* The artwork is now scaled to **170×170** instead of 256×256 — 0.44× the bytes on the
  bus, so the transfer window is less than half as wide. The picture server rescales to
  the cluster's own resolution anyway, so nothing looks smaller.
* While skips are still arriving, only the track text is sent; the picture is held back
  and pushed once the track has stayed put for about a second and a half.

If you still see bands after updating, first confirm you are actually on the new build —
`ls -l /mnt/app/eso/hmi/lib/libcarplay_hook.so` should read **124703** — and then send
the tail of `/tmp/carplay_hook.log` covering the skips.

**You plug the phone in while music is already playing and there is no cover until you
skip a track.** Fixed in the 2026-09-03 build. The cluster push is dropped while
CarPlay is not the active audio source, and that can last as long as the driver takes to
select it. The retry ran once a second and gave up after ten attempts, so a cover that
only needed waiting for was abandoned, and only the next track change brought it back.
The push is now held — silently, without hammering the bus — until audio focus arrives,
and sent the moment it does. In the log:

```
[TMEventListener] cover held until audio focus arrives (cover push not delivered)
[DIAG] audio focus -> true
[TMEventListener] audio focus gained - sending the cover that was held back
```

**The first cover of a CarPlay session is missing, and appears once you change track.**
Fixed in the 2026-09-03 build. The Java half dedupes artwork by checksum so the same
picture is not pushed to the cluster twice, and it lives inside the HMI, which is not
restarted between sessions — so it had no idea a new session had started. Plug the phone
back in on the same track, the identical artwork arrives, and it was discarded as a
repeat. The hook now announces a new session and the Java half clears what it remembered.

In the log:

```
[INF] CarPlay session started - HELLO sent
```

and on the Java side `State reset (prevCrc=...)`.

## Route guidance

Two logs, both always on and needing no marker:

```sh
cat /dev/shmem/rgd_hook.log      # the native hook: what the phone published
cat /dev/shmem/rgd_render.log    # the renderer: what it drew
```

They live in RAM, so they are lost when the ignition goes off. That is deliberate: the
renderer writes a line or two per second, and `/mnt/app` is the unit's flash. Read them
with the car still on, or move them to flash for a drive you want to study afterwards:

```sh
touch /mnt/app/carplay_log_persist   # then reboot: /mnt/app/rgd_hook.log, rgd_render.log
rm /mnt/app/carplay_log_persist      # back to RAM
```

On flash the hook's log is capped at 512 KB and written in place, so it cannot grow
without bound; the renderer's is truncated each time its supervisor starts.

A healthy renderer start looks like this — four shaders, loaded from their compiled
blobs, then the engine waiting for something to draw:

```
render: main.vert from blob /mnt/app/eso/hmi/lib/shaders/main.vert.bin (1060 bytes, status 0)
render: main.frag from blob /mnt/app/eso/hmi/lib/shaders/main.frag.bin (11132 bytes, status 0)
render: fxaa.vert from blob /mnt/app/eso/hmi/lib/shaders/fxaa.vert.bin (472 bytes, status 0)
render: fxaa.frag from blob /mnt/app/eso/hmi/lib/shaders/fxaa.frag.bin (2112 bytes, status 0)
maneuver_render: ready, waiting for commands on :19800
```

`status 0` there is normal and not an error: this driver leaves a binary shader's compile
status at zero even when it has accepted it.

**No maneuver appears at all.** In order of likelihood:

1. **The app.** Waze sends no route guidance over CarPlay; Apple Maps and Google Maps
   both do. Try Apple Maps before suspecting the patch.
2. **The shim did not take.** `ls -l /mnt/app/armle/usr/sbin/mm-ipod` — it should be a
   few hundred bytes (a shell script), not several megabytes. If it is still the binary,
   the install did not finish.
3. **The phone was plugged in before the reboot.** The native half is loaded when
   `mm-ipod` starts, which is when the phone is attached. Unplug and plug back in.
4. **The off switch is on.** `ls /mnt/app/rgd_disable` — if that file exists, delete it
   and reboot.

**The street and the distance appear, but the tile stays empty.** That is the two halves
disagreeing: the Java half is working and the renderer is not. Look at
`/dev/shmem/rgd_render.log`:

- `GL_SHADER_COMPILER=0` followed by a shader error means the compiled shaders were not
  found and the renderer tried to compile the sources instead, which cannot work on this
  firmware. Check `ls /mnt/app/eso/hmi/lib/shaders/` — four `.bin` files should be there.
- `blob ... rejected (gl=0x...)` means a shader file is there but the driver would not
  take it. Mixing a renderer and shaders from different releases does this; reinstall
  both from one download.
- An empty or missing log means the supervisor never ran. It is started by the shim, so
  check point 2 above, then `ls -l /mnt/app/eso/hmi/lib/rgd_render_sup.sh`.

**The maneuver tile shows a maneuver that is out of date.** Standing still, Google Maps
stops publishing altogether, and the patch deliberately holds the last maneuver rather
than blanking the tile. It updates as soon as the phone says anything.

**The built-in navigation cannot plan a route after a CarPlay route.** That was a real
defect, fixed on 2026-09-06: the patch kept telling the cluster route guidance was
active after its own route had ended. If you see it on an older build, a reboot clears
it and an upgrade prevents it.

**The maneuver tile is empty for a few seconds mid-route.** Driving through a waypoint of
a multi-stop route ends one route and starts the next; the phone publishes nothing in
between. The tile holds the last maneuver for about four seconds to cover that.

## Recovery

If the HMI does not come up after a reboot, **telnet on port 23 still works** and does not
depend on the HMI or on sshd. Get in and delete the jars:

```sh
rm /mnt/app/eso/hmi/lsd/jars/coverart_hook.jar
rm /mnt/app/eso/hmi/lsd/jars/dpad_hook.jar
rm /mnt/app/eso/hmi/lsd/jars/rgd_hook.jar
```

then reboot. That alone returns the HMI to stock; the native hooks and the config entry
are harmless without the jars, and `uninstall.sh` cleans them up afterwards.

**If CarPlay itself will not start** — the screen stays black or the phone never
connects — suspect the `mm-ipod` shim and put the original back:

```sh
mount -uw /mnt/app
cat /mnt/app/armle/usr/sbin/mm-ipod.orig > /mnt/app/armle/usr/sbin/mm-ipod
chmod 755 /mnt/app/armle/usr/sbin/mm-ipod
```

Unplug and replug the phone. Creating `/mnt/app/rgd_disable` has the same effect without
restoring anything, and is the quicker thing to try first.
