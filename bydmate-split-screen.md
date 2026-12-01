# Case study: split screen on BYD DiLink 3 (Android 10) in BYDMate

**My role:** develop, QA and fix. The change passed the tests and my error-guessing checks on the car before release.

**Result:** my fix made split screen work on Android 10 BYD head units where it did nothing before. The maintainer shipped its core in [BYDMate 4.5.1](https://github.com/AndyShaman/BYDMate/releases/tag/v4.5.1) ("method from PR #444, thanks Dmitrijsmok").

- Project: [AndyShaman/BYDMate](https://github.com/AndyShaman/BYDMate), an open-source companion app for BYD cars (557 stars)
- Bug report: [issue #385](https://github.com/AndyShaman/BYDMate/issues/385)
- My pull request: [#444](https://github.com/AndyShaman/BYDMate/pull/444)
- Test car: BYD Atto 3, DiLink 3.0 (Android 10)

## The problem

On DiLink 3 and 4 the voice command "split the screen" answered "Done", but the screen stayed whole. The automation action failed the same way, and the split settings changed nothing.

The bug was a false success: the app reported a result it never checked.

## Black-box testing on the car

The head unit runs closed BYD firmware, so there is no source code or documentation for how it handles windows. I treated it as a black box: change one input, watch what the screen actually does, and compare that with what the app reports.

| What I tried or observed | What it showed |
| --- | --- |
| App's freeform split, the way it works on newer firmware | App says "Done", screen stays whole |
| Firmware's own split mode: `am start --windowingMode 3` | Works: the app opens in the left half, the current app moves to the right |
| Same command when the app is already running (after Home left a split) | Screen rotates and stays whole, but the launch still reports OK: an existing task keeps its old mode |
| App's own freeform flag switched on together with the firmware split | Firmware split stops working, so only one mechanism may run at a time |
| BYD camera (reverse, 360°) on screen during a split | The app lands beside the camera instead of the intended pair |
| "Open at start" with a 10-minute guard | Missed real car starts: the head unit mostly sleeps instead of rebooting, and sends `BOOT_COMPLETED` again on waking (3 car starts in 8 minutes, 18 hours of uptime, `BOOT_COUNT` unchanged) |

## Reverse engineering: what the firmware actually does

- Android 10 has a built-in split mode (windowing mode 3, split-screen primary). BYD's firmware supports it even where the app's freeform windows do not.
- `am start` with that mode only applies to a new task. A task that is already running must be moved by its task id (`setTaskWindowingMode`), and Android 10 then docks it as the primary half.
- The camera app (`com.byd.avc`) takes the screen during reverse and 360° view, so a split started then is wrong.
- A "car start" is not a reboot on this head unit. The reliable signal is each `BOOT_COMPLETED` / `QUICKBOOT_POWERON` broadcast.

## The fix

- A third split mechanism, "Half and half 1:1", for Android 10 only. Other firmware is untouched.
- The helper daemon moves an already running app into the left half by task id. It uses `am start` only for an app that is not running yet.
- **The result is checked, not assumed:** after the launch the app waits until the second app is on top, reads the first app's windowing mode back, retries once, and only then answers "Done". Otherwise it says "The screen did not split".
- The split waits until the BYD camera closes (up to 2 minutes).
- "Open at start" fires once per real car start, counted from the boot broadcasts.
- Extras: named app pairs started by voice ("split <name>"), and voice app lookup for Latin-named apps such as TikTok and Waze.

## Verification

- Unit tests for the new split rules, including which mechanism wins when several are configured.
- Repeated checks on the car (DiLink 3.0, Atto 3): split from voice, widget and car start, with apps already running and with the camera open. Each step was logged in an `appset-launch` trace with the mode read back and the retry count.

## Review and outcome

The maintainer did not merge the PR as it was. It replaced the existing split on every Android 10 car, and on some DiLink 3 and 4 cars that split already worked. I had tested on one car only.

He asked for a smaller change: use the system split only as a fallback when BYD's own command fails. That fallback shipped in 4.5.1. The voice pairs and app lookup can follow as separate pull requests.

**What I took from it:** a fix confirmed on one device must not change behaviour on devices where things already work. A fallback that triggers only on a detected failure is the safer design.
