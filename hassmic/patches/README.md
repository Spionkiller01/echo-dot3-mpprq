# Own changes to echo-dot-assist (crumpet and crown)

Each `*.patch` here (`hassmic/patches/`; the top-level `patches/` is Crux4000's own, for his tooling) is made against the
upstream release named in `BASE`. The build (on the home server) applies them there in name order, one commit each, and
carries the commits over to the release being built (`git cherry-pick`, three-way, so moved lines do not matter); a release
older than `BASE` is not built. `hassmic/devices/crumpet` is copied in last. Built with them: the Echo Dot 3 (crumpet) and
the Echo Show 8 (crown); upstream's unit tests and the integration tests of what the patches touch run too. A release built
with patches is called `crumpet-<upstream version>-p<n>`, `n` being the number of commits that changed this folder (so a
changed patch set is a newer release); its notes and `BUILD-INFO` list the patches.

A patch that no longer applies to a new upstream release fails the build: an issue is opened and the fix (the patch
redone against the new release) comes as a pull request.

Make one: change upstream's tree at the release's commit, commit, `git format-patch -1 --stdout > hassmic/patches/NNNN-name.patch`.
Redone against a newer release: all of them, and `BASE` with them.
Remove one when upstream has the same change (`git apply --check` fails or reverses cleanly).

| Patch | What | Upstream |
|---|---|---|
| `0001-wake-sound-after-pause.patch` | A wake sound of one's own for the pause after the wake word (Wake sound "Automatic"): Sounds card "Wake sound after a pause"; without one the wake sound plays as before | declined upstream in #313 (one wake sound there) |
| `0002-arb-offset-hassmic-mode.patch` | Arbitration: the setting `arbitration_offset` (dB) counts in hassmic mode too, not only in Kiosk Satellite mode. The living-room Dot 3 lost every round to the Dot 2 in the quieter bedroom next door (signal to noise, not loudness) and the Dot 2 then often heard nothing of the command. Set on crumpet: +6, since 2026-12-28 +3 (the Dot 2 is no longer next door) | not proposed yet |
| `0003-follow-up-quiet.patch` | A follow-up (a question by Home Assistant, answered without a wake word): no wake sound, and the first 300 ms of the microphone go out as silence. The Dot 3 heard the end of its own question and the wake sound, and took them for the answer | not proposed yet |
| `0004-wake-sound-room-level.patch` | Wake sound "Automatic": the room's level is measured from the second before the wake word, not taken from the gain's minimum follower, which stood 4-6 dB under the room and made its noise count as speech (no wake sound in most pauses) | not proposed yet |
| `0005-wake-sound-look-ahead.patch` | Wake sound "Automatic": before the sound in a pause, the audio the stream has not reached yet (0.5-1 s) is looked at too: no sound over a talker who has begun by now, and no silence for Home Assistant in place of the voice | not proposed yet |
| `0006-arb-handover.patch` | Arbitration: the handover. An Echo that waits for nobody answers at once; when a clearly better claim (2 dB) comes within a second after, it drops its run and tells the better Echo to take the request, which starts from its ring at the wake word's end. Never two runs for one request; only between Echos with this patch. Its beacon flag is 128 since 2027-01: it was 8, which upstream then took for "muted" (#457), so an unpatched Echo no longer waited for ours | not proposed yet |
| `0007-wake-sound-talk-over.patch` | Wake sound "Automatic": who begins to speak while the sound plays is heard. What follows the sound's echo decides: a talker, and the audio goes to Home Assistant (the sound taken out as far as possible); nobody, silence as before. Needs "Wake sound removal" on | not proposed |
