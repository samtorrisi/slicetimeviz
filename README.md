# Slice Timing Visualizer

See how a 2D fMRI or DWI volume is acquired, slice by slice, from the slice times stored with your data. The tool also reports the multiband level and the AFNI slice pattern those times correspond to, such as `alt+z`, `seq+z` or, e.g., `alt+z_13`.

[Try it in your browser →](https://samtorrisi.github.io/slicetimeviz/)

## Why this exists

Multiband acquisitions have slice timing that is more complicated than simple interleaving, and the NIfTI header cannot store it. dcm2niix writes the per-slice times to a BIDS `.json` sidecar (`SliceTiming`), and AFNI keeps them as per-slice offsets in the dataset header. Nothing in those files tells you at a glance whether the times match the acquisition you expect, or which named pattern they follow. This tool makes that visible.

## What it does

- Reads slice times that you paste in, or from a dcm2niix / BIDS `.json` file dropped onto the page.
- Animates the acquisition, optionally coloring each slice by the time since it was last acquired.
- Reports TR, number of slices, time slots, multiband level and slice pattern.
- Can export the animation as a GIF or the slice-time plot as a PNG.

It is one HTML file with no install and no server. Everything runs in your browser: the slice times and `.json` files you load are read on your computer and are never uploaded or saved anywhere, so you don't need to worry about what is in them. You can also download `index.html` and open it directly, and it works without an internet connection. (The hosted page's only network request is a GitHub lookup of the "Last update" date, which sends none of your data.)

## How the pattern is found

The pattern is detected with AFNI's own method: (a JavaScript translation of) `timing_to_slice_pattern()` and its helpers from AFNI's `afni_util.py`, the same code behind `1d_tool.py -show_slice_timing_pattern`. As in AFNI, two times count as the same slot only if they are exactly equal. Patterns refer to slice index order, not anatomical direction. When times cannot be put on a regular grid, AFNI reports `simult`; this tool shows `irregular` instead, and shows `simult` only when all times are equal.

To compare with AFNI outputs, assuming timings are in a dataset's header (e.g. perhaps added with `abids_tool.py`):

```
3dinfo -slice_timing -sb_delim ' ' <dataset> | 1d_tool.py -show_slice_timing_pattern -infile - -verb 0
```

## License

- **This tool:** MIT License, copyright (c) 2026 Salvatore Torrisi. See [LICENSE](LICENSE).
- **AFNI-derived code:** the pattern detection is translated from [AFNI](https://github.com/afni/afni) (NIMH, NIH), which is distributed under a public domain notice that asks users to attribute and cite the authors. Please cite AFNI: <https://afni.nimh.nih.gov/pub/dist/doc/htmldoc/published/citations.html>
- **GIF export:** [gifenc](https://github.com/mattdesl/gifenc) by Matt DesLauriers, MIT License, embedded in the page with its notice.

This project is not affiliated with or endorsed by NIH or the AFNI team, and it is provided as is, for research use.

## Author

Dr. Salvatore (Sam) Torrisi, with Claude Sonnet 5.5.
