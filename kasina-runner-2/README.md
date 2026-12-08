# Kasina Session Runner · v0.5

The laptop app that runs a recording session for **Seeing With Eyes Closed**. It connects to the Unicorn BCI Core-8, shows your script, times every part, and records the EEG. It stamps every transition and every key press on the same clock as the EEG, and it collects ratings. Each session is saved in its own folder, `data/<session id>/`.

**Every day: double-click `start.command`.** It opens the runner in Chrome **and** the headset window (live signal, labelled Fp1/ch1 … Oz/ch8) by itself. Keep the headset window open for the whole session (minimise it between checks if you like); it's what records the EEG. If the headset drops out or the window closes, press **Restart headset window** in the app. Control+C in the runner's Terminal closes both.

The two files:

| File | What it does |
|---|---|
| **headset.command** | Finds the headset over Bluetooth, shows the live signal so you can check contact, and **records the raw EEG to `data/eeg_raw/`** the same way as Peter's script (one file per run of the window, with a marker column). |
| **start.command** | Runs the session runner in Chrome at http://localhost:8765. It sends a marker code to the headset window at every task start and end and every click, checks live that the EEG file is growing and that the codes land in it, and afterwards cuts one EEG file per task into the session folder. |

Keep both Terminal windows open during sessions. LabRecorder isn't needed.

**How the EEG is recorded (since Oct 22):** the headset window writes `Time, Ch01–Ch08, Ch09 = marker code` to `data/eeg_raw/eeg_raw_<date>_<time>.csv`, exactly like Peter's `monitor_live_markers.py`, but the codes come from the runner instead of the keyboard. At the end of a session the runner matches the codes it sent to the codes in the file, which puts every EEG row on the same clock as `markers.csv` (typically within 4 ms), and writes the task files. It also keeps its own backup copy (`eeg.csv`). The review screen and the Saved screen say **EEG OK** or **EEG MISSING**, task by task. During the session the EEG card shows the file growing and a ✓ when each marker has landed in it; a red alert appears if the file stops or the markers don't arrive.

| Code | Event | Code | Event |
|---|---|---|---|
| 1 / 2 | session start / end | 41 | kasina gaze start |
| 3 | session resumed | 42 | eyes closed (click) |
| 11 / 12 | eyes-closed rest start / end | 43 | eyes open (click) |
| 21 / 22 | eyes-open rest start / end | 44 | gaze end (90 s bell) |
| 31 / 32 | body scan start / end | 70 / 71 | journal start / end |
| 40 | candle lit | 80 / 81 / 90 | pause / resume / problem flagged |

**Electrode labels:** `montage.txt` holds Peter's kasina montage in device channel order (`Fp1/ch1, PO7/ch2, O1/ch3, Fz/ch4, Pz/ch5, O2/ch6, PO8/ch7, Oz/ch8`). The headset window, the raw file and the task files all use it. If electrodes move, edit that one line.

## First-time setup (Mac)

1. Unzip the folder somewhere permanent, not Downloads.
2. If macOS blocks a `.command` file, use System Settings → Privacy & Security → **Open Anyway**. Or open Terminal, type `bash `, drag the file in, and press Enter.
3. **The headset needs Python 3.10 or newer.** If headset.command says so, install Python 3.12 from python.org and try again. The first run takes a few minutes while it installs g.tec's software (g.Pype).
4. **Bluetooth permission:** the first time headset.command runs, macOS asks if Terminal can use Bluetooth. Click **Allow**. If you missed it, go to System Settings → Privacy & Security → Bluetooth, turn Terminal on, then quit and reopen Terminal. Without this, the headset is never found and no error is shown.

## Connect the headset

1. Charge the Core-8 on its basestation. The USB cable only charges it.
2. Switch the headset on. You don't need to pair it in Bluetooth settings, because the software finds it by scanning.
3. Double-click **headset.command**. After a few seconds, a window shows 8 traces: Fz, C3, Cz, C4, Pz, PO7, POz, PO8.
4. **Check contact:**
   - Flat lines on every channel mean no contact. Adjust the electrodes and the fit.
   - Have the person close their eyes. Within a few seconds, slow regular waves (alpha, about 10 per second) should appear on the back channels (Pz, PO7, POz, PO8). If nothing changes between eyes open and eyes closed, contact at the back is poor.
5. In the runner's **Setup check**, "EEG stream visible" turns green.

**Rehearse without the headset:** run `bash headset.command --test` in Terminal. It streams a fake 10 Hz signal under the same name.

If more than one Core-8 is switched on nearby, the software takes the first one it finds. To choose a specific one: `bash headset.command --serial=<serial on the device>`.

## Run a session (protocol v3, Oct 21 2026)

One recording session per participant. You read every instruction aloud from the screen (there is no computer voice); a soft bell ends each timed part.

1. **Participants**: add the person (codes are `sub01`, `sub02`, …) and tap + after each of their 3 practice sessions.
2. **Session**: pick them → check-in → fit the headset → **Start session**. EEG recording starts automatically.
3. The session runs in this order:

| Part | Length | What happens |
|---|---|---|
| Check-in | — | Includes **sleepiness** on the 9-point Karolinska scale |
| Eyes-closed rest | 5 min | They silently narrate their Edge experience, eyes closed → **sleepiness** |
| Eyes-open rest | 5 min | Same, eyes open on the unlit candle → **sleepiness** |
| Body scan | 5 min | You read each line at its time (the recording replaces this) → **attention** (“Where was your attention?” 1 = completely elsewhere / lost in thought, 10 = fully absorbed in the body scan; from Oct 26) → **sleepiness** |
| Light the candle | — | Their eyes stay closed. You give the **full instructions for every round** here |
| Kasina rounds | open-ended | Each round: exactly 1:30 candle gaze → bell, you say the one-line close cue → they **click as they close their eyes** → nimitta → they **click when it fades and they open their eyes** → three questions, 1–10, you tap the number: **attention**, **vividness**, **stability** |
| After the last round | — | **Sleepiness** |
| Journal | — | They write freely on the laptop (or you paste a transcript) |

**Sleepiness (Karolinska):** you read the 9 descriptions aloud, they answer verbally, you tap. 1 = extremely alert … 9 = extremely sleepy, fighting sleep.

**After each round, in this order (from Oct 23, protocol 5):**
1. **Attention:** “Where was your attention?” 1 = completely elsewhere / lost in thought, 10 = fully absorbed in the nimitta.
2. **Vividness:** “How clear and bright was the nimitta?” 1 = faint or barely visible, 10 = clear and bright, as much as the flame.
3. **Stability:** “When you were attending to it, how steady was the nimitta?” 1 = constantly flickering, shifting, or fading, 10 = completely stable in shape, position, and presence.

**Order of the two rests is counterbalanced (from Oct 24).** sub09–sub12 had eyes-closed rest first. Each new real participant gets whichever order is behind, and when the two are level, the opposite of the previous participant. So sub13–sub16 start with eyes-open rest, then the order alternates. Test sessions don't count. The Ready screen shows the order and the tally so far, with a **Swap** button for exceptions (logged). The order is saved in `checkin.csv` (`rest_order`), `notes.txt`, `session.json` and as a `rest_order=…` marker, and your spoken lines adjust to it ("picking up where you left off" always goes on the second rest).

For each part the screen shows **SAY** with your script. Read it, then press the button (or **Space**) to start the timer.

**Kasina**: the right-hand panel shows the **nimitta collected** against the 5:00 target. Rounds repeat until you press **End kasina after this round** (or the **E** key); the round finishes, ratings are taken, and the journal follows.

**Clicks**: any mouse button (or F/J). One click = eyes closed, the next = eyes open. A second click within 1 s is ignored. If they forget, press **M** to click on their behalf (logged as "researcher"). During gaze and nimitta the screen is locked so clicks can't hit a button; **Esc** unlocks it for 15 s.

4. **Review**: add notes, press **Save and finish**. This also writes one EEG file per task.

## Rehearse quickly

Settings → **Quick mode**: timed parts last 10 s and the nimitta target is 30 s. Settings → **Test mode** lets you start without a headset. Both mark the session `_TEST`, and test sessions don't count as a participant's recording.

## What gets saved (for Peter)

`data/<code>_<date>_<time>/`, for example `data/sub03_2026oct20_1630/`

| File | What's in it |
|---|---|
| `eeg_data_<date>_<time>_<code>_<task>_<n>.csv` | EEG for one task window. Tasks: `rest_closed_1`, `rest_open_1`, `bodyscan_1`, `kasina_candle_<round>`, `kasina_nimitta_<round>`. Columns: `lsl_time`, 8 channels (µV, 250 Hz, raw, unfiltered), `marker` |
| `eeg_session.csv` | The whole session from the headset file: `lsl_time, file_time, channels…, marker` |
| `eeg_alignment.json`, `eeg_codes.csv` | Which headset file was used, how well the codes matched, and every code sent |
| `eeg.csv` | The runner's backup copy via LSL (clock-corrected) |
| `markers.csv` | Every event with its LSL time, same clock as the EEG |
| `segments.csv` | Index of the task files: start and end time and length of each |
| `kasina_rounds.csv` | Per round: gaze length, nimitta length, closed early?, `attention_1_10`, `vividness_1_10`, `stability_1_10`, who clicked. (Earlier sessions: `absorption_1_10` + `difficulty_1_10` (Oct 21–23, e.g. sub06, sub09), or `vividness_0_10` + `stability_0_10` on a 0–10 scale (rehearsals before Oct 21).) |
| `task_ratings.csv` | The body-scan attention rating (1–10) with its LSL time (from Oct 26; also marker `rating_bodyscan_attention=<1–10|none>`) |
| `sleepiness.csv` | Karolinska score (1–9) at check-in, after each rest, after the body scan and after the last round, with LSL time |
| `clicks.csv` | Every click, with who made it (mouse / key / researcher) |
| `checkin.csv`, `journal.txt`, `notes.txt`, `session.json` | Check-in answers, the participant's journal, your flags and notes, everything in one file |

Task windows: rests and body scan run from the timer start to the timer end (your spoken instruction is excluded). `kasina_candle_n` runs from gaze start to the eyes-closed click; `kasina_nimitta_n` from the eyes-closed click to the eyes-open click.

**Markers**: `session_start`, `session_end`, `<task>_cue/_start/_end` for `rest_closed`, `rest_open`, `bodyscan`; `bodyscan_prompt_<k>`; `candle_cue`, `candle_lit`; per round `kasina_gaze_cue_<n>`, `kasina_gaze_start_<n>`, `kasina_gaze_end_<n>` (absent if they closed their eyes early), `kasina_eyes_closed_<n>`, `kasina_eyes_open_<n>`, `rating_<n>_attention=<1–10|none>`, `rating_<n>_vividness=…`, `rating_<n>_stability=…` (earlier sessions: `rating_<n>_absorption`, `rating_<n>_difficulty`); `kss_after_<rest_closed|rest_open|bodyscan|kasina>=<1–9|none>`; `kasina_end_requested`, `kasina_end_total_s=<seconds>`; `journal_start`, `journal_end`; `pause`, `resume`, `problem: <note>`, `eeg_signal_lost`, `eeg_signal_back`, `click_ignored_<part>`.

## If something goes wrong

- **Headset not found:** check it's switched on and charged, and that Terminal has Bluetooth permission (see above). Then close the headset window and double-click headset.command again.
- **Red bar "helper isn't responding":** the start.command window was closed. Double-click it again and reload the page.
- **Laptop crashed or the page reloaded mid-session:** open the Session tab and choose **Continue it**. The interrupted block restarts from the beginning. EEG appends to the same `eeg.csv`, and a `session_resume_at_…` marker is logged.
- **Keep the laptop awake:** the app asks Chrome to keep the screen on during a session. Plug the laptop in.
