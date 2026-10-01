# Rolling Scan

Rolling scan sweeps the Flipper's entire Sub-GHz range (**300–928 MHz**) automatically in
1 MHz steps, classifies every frequency by signal strength, and feeds the results to the
**Roll Scan tab** in the Android app — so you can find active frequencies without knowing
what to look for in advance.

## How to start a rolling scan

1. On the Flipper, open **RF Logger** (Apps → Sub-GHz → RF Logger).
2. Press **→** (right button) while on the last digit of the manual frequency screen.
3. The **Frequency DB list** opens. Scroll to the top entry: **▶ START ROLL SCAN**.
4. Press **OK** — the scan begins immediately.

To stop: press **Back** at any time. The Flipper returns to the manual frequency screen.

## What the Flipper does

| Step | Detail |
|------|--------|
| Frequency range | 300 MHz → 928 MHz, +1 MHz per step (629 steps total) |
| Dwell time | 2 s per step; extended to **3 s** when a MED signal is detected |
| RSSI sampling | 10 CC1101 samples averaged per step |
| Signal classes | **STRONG** > −80 dBm · **MED** −100 to −80 dBm · **SKIP** < −100 dBm |
| Stream output | `# RF_LOGGER_ROLL` header + one `ROLL,…` line per step over USB + BLE |

A full sweep at 2 s/step takes ~21 minutes. Frequencies with MED signals add 1 s each.
The scan streams results in real time — you don't need to wait for the sweep to finish.

## Roll Scan tab (Android app)

The third tab in the app receives the roll stream and builds a live frequency map.

**Table columns:**

| Column | Description |
|--------|-------------|
| Freq (MHz) | Swept frequency |
| Avg RSSI | Average dBm over the dwell period |
| Min RSSI | Best (lowest noise) single sample seen |
| Samples | Number of CC1101 RSSI samples |
| Signal | `STRONG` / `MED` / `SKIP` badge |
| Action | **Tune** button |

**Filter buttons** at the top of the tab:
- **MED+** (default) — shows STRONG + MED, hides SKIP noise
- **All** — shows everything including SKIP entries
- **STRONG only** — only the strongest signals

Results are sorted strongest-first (by Avg RSSI). Up to 500 frequencies are shown.

## One-tap triangulation

Tap **Tune** on any row:
1. The app switches to the **Triangulator** tab.
2. The selected frequency is loaded — the Flipper starts streaming RSSI on that frequency.
3. Walk around and capture GPS + RSSI positions as usual.

This is the intended rolling scan workflow: **sweep → find active frequency → tune → triangulate**.

## Roll stream protocol

If you are parsing the stream yourself:

```
# RF_LOGGER_ROLL start=300000000 step=1000000 max=928000000
ROLL,ts_ms,freq_hz,rssi_avg,rssi_min,samples,flag
ROLL,12345,433920000,-87,-84,10,MED
ROLL,14345,868000000,-76,-72,10,STRONG
ROLL,16345,434920000,-105,-102,10,SKIP
```

The header line is emitted once when the scan starts. Each `ROLL,…` line is one dwell period.
`rssi_min` is the *smallest* (strongest signal) dBm value seen; `rssi_avg` is the mean.

## Limitations

- **Not a spectrum analyser** — one frequency is sampled at a time; simultaneous signals
  at different frequencies within the same step are not resolved.
- **1 MHz step resolution** — signals on frequencies between steps may be sampled off-centre
  with reduced apparent RSSI. For a signal found near a step boundary, try ±500 kHz manually.
- **Dwell is fixed per step** — brief transmissions shorter than ~500 ms may be missed.
- **Indoor multipath** still affects RSSI classification; a STRONG reading indoors may be a
  reflection rather than a direct signal.
