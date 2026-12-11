# Sokosti Tools

PC-side Python tools for the Sokosti wearable EMG/IMU system (16-channel
ADS1299 EMG + BHI360 IMU on an nRF5340): live acquisition over USB/BLE,
data conversion, quick-look plotting, and the analysis pipelines used for
the benchtop and application tests of the thesis.

Test subjects are referred to as **Subject 1** and **Subject 2**
(`Subject1` / `Subject2` in trial file names).

## Layout

| Folder | Contents |
|---|---|
| `sokosti/` | Shared package: wire protocol, frame parser, USB/BLE byte sources, CSV sink, live plotter, ADS1299 code-to-volt conversion (`ads1299.py`). |
| `acquisition/` | Live streaming from the device. `emg_live_plot.py` (USB CDC), `emg_live_ble.py` (BLE NUS), `nus_test.py` (minimal NUS receiver). |
| `data_conversion/` | `emg_bin_to_csv.py` (SD-card binary → CSV), `emg_clean_csv.py`, `emg_crop_csv.py`, `csv_to_mat.py` (openhdemg `.mat`). |
| `visualization/` | Offline quick-look plots of a capture CSV: `emg_plot_csv.py`, `plot_imu_csv.py`, `emg_processing.py` (band-pass/notch), `emg_rms_imu.py` (RMS envelope + IMU). |
| `benchtop_tests/` | Bench characterization: `standalone_baseline/`, `crosstalk/` (breakout baseline + crosstalk), `combined_baseline/`, `known_signals/`, `sustained_transport/`, `power_consumption/`. |
| `application_tests/` | On-body trials: `isometric/` (Iso_Dor contractions, SNR/MDF), `sit_stand/`, `gait/` (walking), `gap_statistics/` (sample-loss statistics over all trials). Each has a `pipeline.md` and/or `README.md`. |
| `scripts/backup/` | Repository backup scripts. |
| `tests/` | Unit tests for the frame parser. |

## Setup

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Run scripts from the repository root, e.g.

```bash
.venv/bin/python acquisition/emg_live_plot.py --port /dev/ttyACM0 --gain 1 --mode both
.venv/bin/python acquisition/emg_live_ble.py --name Sokosti_BLE
.venv/bin/python visualization/emg_plot_csv.py captures/<capture>.csv
```

Live captures are written to `captures/` in the current directory.

## Data

Recordings are not part of this repository. The analysis scripts and batch
runners (`application_tests/*/rerun_*.sh`, `benchtop_tests/*/analyze.py`)
contain the absolute data paths used during the thesis; adjust them to your
own data location.
