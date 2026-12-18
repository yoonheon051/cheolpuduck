# Microduck × MuJoCo workspace

[한국어](README.md) | **English**

A workspace for running Pollen Robotics' microduck in MuJoCo and making it dance to a beat.

- **Simulation and policy inference** run on CPU MuJoCo (no GPU needed).
- **Policy training** (mjlab / MuJoCo Warp) needs a CUDA GPU. This PC (RTX 5080 Laptop, 16 GB) can train.
- The real robot is expected around January 2027, so simulation comes first for now.

Progress and test results are in [NOTES.md](NOTES.md) (Korean).

## Layout

```
microduck_rl/   pollen-robotics/microduck_rl (MJCF model, scripts/infer_policy.py)   ← clone separately
policies/       ONNX policies from HF kyoungsim/microduck (alpha_walking/alpha_stand/alpha_sitstand/roulade) ← download separately
.venv/          mujoco 3.x, onnxruntime, BAM (pinned commit 62bd8ce), created with uv  ← not committed
run_viewer.sh   Browse the model only (keyframes INIT/STAND/SIT/FOLD)
run_policy.sh   Run policies with keyboard control
dance.py        Dance demo synced to a beat or a song
music.py        Beat and loudness analysis (librosa) and playback (ffplay)
choreo.py       Dance moves (beat phase + song energy -> head/body pose commands)
tests/          music/choreo tests, test song generator
run_dance.sh    Wrapper that runs dance.py
NOTES.md        Progress, test results, causes and fixes of problems
.github/workflows/dance.yml   CI: tests + headless fall check
```

### How the files relate

```mermaid
flowchart LR
    RD[run_dance.sh] --> D[dance.py]
    D --> M[music.py<br/>beat and energy analysis, ffplay playback]
    D --> C[choreo.py<br/>Dancer: beat + energy → pose]
    D --> IP[microduck_rl/scripts/infer_policy.py<br/>MuJoCo · BAM · ONNX policy]
    IP --> P[(policies/alpha_stand.onnx)]
    IP --> X[(microduck_rl MJCF model)]
    RP[run_policy.sh] --> IP
    T[tests/] --> M
    T --> C
```

`microduck_rl/`, `policies/` and `.venv/` are excluded by `.gitignore`.

## Setup

```bash
# 1. Pollen repo (used here: develop branch, commit b02fdea)
git clone -b develop https://github.com/pollen-robotics/microduck_rl.git

# 2. Virtual environment: versions match microduck_rl b02fdea's uv.lock, and CI runs this exact set
#    uv lives in ~/.local/bin/uv (if it is not on PATH: export PATH=$HOME/.local/bin:$PATH)
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python numpy==2.4.1 mujoco==3.10.0 onnxruntime==1.24.4 colorama huggingface_hub
# BAM's PyPI release has a different API, so install the pinned git commit without dependencies
uv pip install --python .venv/bin/python --no-deps "git+https://github.com/Rhoban/bam.git@62bd8ce12154340be97e06f7f41a0ca8f116d967"

# 3. ONNX policies: download from Hugging Face kyoungsim/microduck into policies/
.venv/bin/python -c "from huggingface_hub import hf_hub_download as d; [d('kyoungsim/microduck', 'policies/'+f, local_dir='.') for f in ['alpha_walking.onnx', 'alpha_stand.onnx', 'alpha_sitstand.onnx', 'roulade.onnx']]"

# 4. For the music dance and tests (optional)
uv pip install --python .venv/bin/python librosa soundfile pytest
sudo apt install ffmpeg        # ffplay for playback
```

The dance demo (`dance.py`) only uses `alpha_stand.onnx`. CI downloads and checks only that file.

## Usage

```bash
./run_viewer.sh                         # static viewer
./run_policy.sh walk                    # walking policy only
./run_policy.sh                         # hot-swap 4 policies (walk / stand / sit-stand / roulade)
./run_policy.sh walk --lin-vel-x 0.2    # start with a forward command
./run_policy.sh walk --no-bam           # XML PD instead of BAM actuators (differs from training)
./run_dance.sh --bpm 120                # dance demo
./run_dance.sh --bpm 120 --headless 20  # run 20 s without a viewer to check for falls
./run_dance.sh --music song.mp3         # play a song and dance to its beat and energy
./run_dance.sh --music song.mp3 --headless 999   # run the whole song with no sound or viewer, check for falls
```

- Extra arguments to `run_policy.sh` are passed straight to `infer_policy.py` (`--debug`, `--save-csv`, `--record`, ...).
- `run_dance.sh` options: `--bpm` (default 120), `--amp` move size 0–1 (default 0.6), `--headless N`,
  `--music FILE`, `--latency SECONDS` (default 0.1), `--mute`. See "Dance demo" below.
- Type keys with **the terminal you launched from focused** (not the MuJoCo window). Keys do not work when stdin is not a TTY, for example when run in the background.
- Quit with `Q` or by closing the viewer window.

## Key map (from `handle_key` in `infer_policy.py`)

Speed keys jump straight to the maximum/minimum value (they do not ramp up).

| Key | Action |
|---|---|
| `↑` / `↓` | forward / backward (±0.3 m/s) |
| `←` / `→` | step left / right (±0.2 m/s) |
| `A` / `E` | turn left / right (1.5 rad/s) |
| `Space` | zero velocity command (stop) |
| `Y` | sit / stand (hot-swap mode, sitstand) |
| `R` | roulade (hot-swap mode) |
| `P` | random push |
| `T` | policy inference on/off |
| `H` | head mode toggle: `↑↓` head_pitch, `←→` head_yaw, `A/E` head_roll, `Z/S` neck_pitch, `Space` reset |
| `B` | body pose mode toggle: `↑↓` z, `←→` pitch, `A/E` roll, `Z/S` yaw, `Space` reset |
| `Q` | quit |

`G` (ground pick) and `K`/`L` (kick) need policy options that the current scripts do not pass, so they do nothing.

## Dance demo (`dance.py`)

Moves the head and body pose commands of the standing policy (`alpha_stand.onnx`) in time with the beat phase. No new training, and the Pollen repo is not modified (`infer_policy.py` is imported).

### Flow

```mermaid
flowchart TD
    A([run_dance.sh arguments]) --> B{--music given?}
    B -- no --> C1[metronome cue<br/>beat = t × BPM / 60<br/>energy 1, 1 s fade-in at start]
    B -- yes --> C2[music.analyze<br/>librosa beat tracking + RMS]
    C2 --> C3{tempo above 140 BPM?}
    C3 -- yes --> C4[half-time: every other beat]
    C3 -- no --> C5
    C4 --> C5[energy curve 0–1<br/>dB over the whole song, 2 s average]
    C5 --> C6[music cue<br/>1 s fade-in before the first beat<br/>fade-out over the last 2 s]
    C1 & C6 --> D[load MuJoCo + BAM actuators<br/>alpha_stand policy, stand in the default pose]
    D --> E{--headless N?}
    E -- yes --> H[no viewer, N seconds or the song length]
    E -- no --> V[open the viewer<br/>start ffplay if --music]
    H & V --> L[[control loop 50 Hz]]
    L --> L1[cue t → beat, energy, gain]
    L1 --> L2[Dancer.pose<br/>head 4D, body 6D, clipped to the training range]
    L2 --> L3[policy inference → joint targets]
    L3 --> L4[BAM update + mj_step × 4]
    L4 --> L
    H --> R{max tilt below 45° and<br/>lowest trunk height above 60 mm?}
    R -- yes --> OK([OK])
    R -- no --> FELL([FELL])
```

In viewer mode, time `t` is the ffplay playback time minus `--latency` when a song is playing, otherwise the time since start.

- Nod every beat, knee bend (z) every 2 beats, side-to-side weight shift (roll), forward/back tilt (pitch), head tilt (yaw).
- `--bpm`: fixed-tempo metronome. Every move at full size.
- `--music FILE`: analyzes mp3/wav/ogg/flac with librosa to get beat times and the song's energy, then dances while ffplay plays it.

In music mode, moves stack up with the song's energy (energy is smoothed over about a bar).

| Energy | Moves |
|---|---|
| quiet | small nod only |
| medium | + side-to-side weight shift, head tilt |
| loud | + knee bounce, forward/back tilt (= the same size as the metronome dance) |

- At any energy, moves are never larger than the metronome dance with the same `--amp`.
- Songs faster than 140 BPM are danced in half-time (every other beat), because 140 BPM is the fastest tempo tested.
- 1 s fade-in before the song starts, fade-out from 2 s before the end, then a resting pose.
- If the moves are ahead of the sound, raise `--latency`; if they lag, lower it (it compensates for ffplay start-up delay).
- Metronome mode also fades in over the first second. Without the fade-in, `--bpm 140 --amp 1.0` fell at 0.98 s (it now passes the CI headless check).
- A headless check prints one line at the end with the lowest trunk height and the largest tilt: `OK` if tilt is below 45° and trunk height above 60 mm, otherwise `FELL`.
- Tests: `.venv/bin/python -m pytest tests/` (needs librosa, soundfile, pytest).
- Test song (kick + hi-hat, quiet at the start and loud after): `.venv/bin/python tests/make_test_song.py song.wav --bpm 128 --seconds 60 --quiet 20`.
  `--quiet` is how many seconds at the start are quiet. Use it to see moves stack up with energy.

### CI (`.github/workflows/dance.yml`)

Two jobs run on every push and PR.

```mermaid
flowchart LR
    P([push / PR]) --> T[test<br/>pytest tests/]
    P --> S[sim]
    S --> S1[clone microduck_rl b02fdea<br/>download alpha_stand.onnx from HF]
    S1 --> S2[generate test songs<br/>128 / 140 / 174 BPM]
    S2 --> S3[headless dance<br/>metronome 120 · 140 BPM, 140 BPM amp 1.0<br/>songs 128 · 174 BPM × amp 0.6 · 1.0, song 140 BPM amp 0.6]
    S3 --> S4{all OK?}
    S4 -- yes --> G([pass])
    S4 -- no --> F([fail])
```

The `--music song140.wav --amp 1.0` result is kept for reference only and does not decide pass/fail. Each run's tilt and height show up as notices on the Actions run page.

## Related projects

- [yoonheon051/mr_crab](https://github.com/yoonheon051/mr_crab): `music_dance`, which ports this repo's music analysis (`music.py`) and choreography (`choreo.py` Dancer) approach to the OpenManipulator-X robot arm (ROS 2).

## Robot and policy conventions (summary of microduck_rl/AGENTS.md)

- Observation 61D = base 48 + command 13D `[twist(3), head_pose(4), body_pose(6)]`. All policies share it, so `--new-cmd-obs` is required (the scripts pass it).
- 14 joints: 0–4 left leg, 5–8 neck/head (neck_pitch, head_pitch, head_yaw, head_roll), 9–13 right leg.
- Training range: head_pitch/neck ±1.1, head_yaw ±1.4, head_roll ±0.31, body z ±30 mm, body angles ±30°.
- body_cmd order: `[x, y, z, roll, pitch, yaw]`.
- 50 Hz control, simulation timestep 0.005 s, decimation 4.
- Actuators are BAM (XL330 voltage-control model). Policies were trained without filters.
- Always run a 64 env × 5 iter smoke test before training.
- For other policies, put them in `policies/` and change the paths in `run_policy.sh`.

## Sources / licenses (not legal advice)

| Item | License | Included in this repo |
|---|---|---|
| microduck_rl code, MJCF, configs | Apache 2.0 (Pollen Robotics) | No (clone instructions only) |
| microduck_rl STL 3D models | CC BY-NC-SA 4.0 — non-commercial, attribution, share-alike | No |
| `policies/*.onnx` (HF kyoungsim/microduck) | MIT per model card metadata (checked 2026-11-16, card text not checked) | No (download instructions only) |
| README, NOTES, `run_*.sh`, `dance.py`, `music.py`, `choreo.py`, `tests/`, CI config | Written by the author | Yes |
