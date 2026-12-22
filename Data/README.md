# Study dataset

The analysis reads the files in this folder.

Download the study dataset and place every file directly in `Data/`. Do not nest the files in another folder.

Place these files in `Data/`:

- `00_readme.txt` — dataset documentation and variable definitions
- `01_participants.csv` — participant codes and session information
- `02_recordings.csv` — recording information and belt settings
- `03_protocol-phases.csv` — hyperventilation and breath-hold intervals
- `04_file-list.csv` — complete list of dataset files
- `RR_Belt_Sxx_Rgb_YYYYMMDD.csv` — reference belt signal for each RGB session
- `RR_Belt_Sxx_Tof_YYYYMMDD.csv` — reference belt signal for each ToF session
- `RR_Rgb_<method>_Sxx_YYYYMMDD.csv` — respiratory signals from Farnebäck, Horn–Schunck, and Lucas–Kanade
- `RR_Tof_Sxx_YYYYMMDD.csv` — respiratory signal from ToF depth

`Sxx` is the participant code (`S01`–`S12`). `YYYYMMDD` is the recording date. See `00_readme.txt` after the files are in place for the full description of the dataset and variables.

After the files are in `Data/`, run the analysis from the repository root:

```powershell
python -m pytest tests -q
python -m analysis.run
```
