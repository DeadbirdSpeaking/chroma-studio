# CHROMA Studio v0.2

CHROMA Studio is a browser-based Sony Picture Profile research tool. Compare DAT files, inspect recognized headers, and export a text report of byte differences. Files are read locally in your browser.

[Open the live app](https://deadbirdspeaking.github.io/chroma-studio/) · [Read the v0.2 release notes](https://github.com/DeadbirdSpeaking/chroma-studio/releases/tag/v0.2)

## Quick start with synthetic DAT files

1. In a new, empty folder outside the repository, run this Python 3 snippet to create two small samples. It needs only the standard library.

   ```python
   from pathlib import Path

   reference = bytearray(100)
   reference[:14] = b"SONY1ILCE-7RM6"
   experiment = reference + b"\x00"
   experiment[99] = 1

   Path("reference.dat").write_bytes(reference)
   Path("experiment.dat").write_bytes(experiment)
   ```

2. Open the live app. In **File inspector**, choose both files. In **Byte comparator**, set **Reference** to `reference.dat` and **Experiment** to `experiment.dat`. Click **Compare** to see the individual byte differences.
3. Open **07 Report**. The report updates automatically when the selected pair changes. For these samples, expect **2 differing byte positions**. Offset 99 lies in both checksum fields, and offset 100 exists only in the experiment.
4. Click **Export report TXT** to download `chroma-research-report.txt` with the same results shown on screen.

The sample files are for browser analysis only. Keep original camera DAT files out of commits, release assets, and issue attachments.
