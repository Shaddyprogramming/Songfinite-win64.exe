# PixelML

Three operations on an `INPUT` and an `OUTPUT` folder. Python 3.14, Pillow is the only dependency.

```
pip install -r requirements.txt
python main.py
```

```
1. Make images grayscale
2. Make images into an Excel file (CSV)
3. Extract images from an Excel file (CSV)
0. Quit
```

## What each option does

**1. Grayscale** — every image under `INPUT/` (subfolders included) is saved to `OUTPUT/` as 8-bit grayscale with the **same name and subfolder**. Originals are never touched.

**2. Images to CSV** — images must sit in a folder named after their label: `INPUT/7/anything.png`. Writes `OUTPUT/images.csv` with the header `label,pixel1,…,pixelN` and one row per image. All images must have the same size (28x28 gives 784 columns). Colour images are converted to grayscale first.

**3. CSV to images** — reads the one `.csv` in `INPUT/` (or the one named with `--csv`). Each data row becomes a PNG in `OUTPUT/`, named by row position and zero-padded to the width of the row count: 99 rows give `01.png`…`99.png`, 491 rows give `001.png`…`491.png`. The label column is required but not used.

Option 1's `OUTPUT/` can be moved into `INPUT/` and fed straight to option 2.

## Command line (skips the menu)

```
python main.py --option 3 --input-dir INPUT --output-dir OUTPUT --csv images.csv
```

Exit status: `0` ok, `1` failed, `3` finished but some files were skipped, `2` bad arguments, `130` interrupted.

## Safety behaviour

- Everything is checked **before** anything is written, and all problems are listed together.
- Files are written to a temporary name and renamed into place; temporary files are always removed.
- INPUT and OUTPUT must be separate folders (neither inside the other).
- Running an operation twice gives the same result as running it once.

## Tests

```
python -m unittest discover -s tests -t .
```
