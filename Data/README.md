# Data directory

The analysis script uses the bundled dataset in the project root by default, so an internet connection is not required. If you have a different local copy, place it in this directory as `Meteorite_Landings.csv`; the script will detect it automatically. You can also pass a path explicitly:

```bash
python src/analyze.py --input data/Meteorite_Landings.csv
```

If no local CSV is available, the script attempts to download the dataset. Official source: https://data.nasa.gov/docs/legacy/meteorite_landings/Meteorite_Landings.csv

The project-root CSV is the copy included with this repository. Additional raw CSVs placed in this directory are ignored by Git. Record the dataset version and access date in the final report.
