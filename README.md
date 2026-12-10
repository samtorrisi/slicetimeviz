# Slice Timing Visualizer

See how a 2D fMRI or DWI volume is acquired, slice by slice. The visualization tool also reports the multiband (aka simultaneous multislice) factor, as well as the [AFNI](https://github.com/afni/afni) slice pattern which the slice times correspond to, such as `alt+z`, `seq+z` or, e.g., `alt+z_13`. See [3dTshift help](https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dTshift.html) for explanations.

[Try it in your browser →](https://samtorrisi.github.io/slicetimeviz/)

## Why even make this

Multiband acquisitions have slice timings that are more complicated than simple interleaving, and the NIfTI header cannot store it. [dcm2niix](https://github.com/rordenlab/dcm2niix) writes the per-slice times to a [BIDS](https://bids.neuroimaging.io/index.html) `.json` sidecar, and AFNI keeps them as per-slice offsets in the dataset header. Nothing in those files tells you at a glance whether the times match the acquisition you expect, or which named pattern they follow. This tool makes that clear. Understanding a fMRI or dMRI slice timing sequence may have multiple uses, including artifact (e.g. banding) detection and slice timing-dependent approaches to physiological noise correction (e.g. RETROICOR).

## What it does

- Reads slice times that you paste, or from a dcm2niix / BIDS `.json` file dropped into that field.
- Animates the acquisition, optionally coloring each slice by the time since last acquired (spin history).
- Reports TR, number of slices, time slots, multiband level and slice pattern.
- Can export the animation as a GIF or the slice-time plot as a PNG.

It is a single HTML file with no install or server. Everything runs in your browser: the slice times and `.json` files you load are read on your computer and are **never** uploaded or saved anywhere, so you don't need to worry about extra info in the .json. You can also simply download `index.html` and it works without an internet connection. (The hosted page makes two small requests that carry none of your data: a GitHub lookup of the "Last update" date, and a [GoatCounter](https://www.goatcounter.com) page-view count, a privacy-friendly visit counter that sets no cookies and does not store IP addresses. A downloaded copy opened from your computer is not counted.)

## How the pattern is found

The pattern is detected with AFNI's own method: (a JavaScript translation of) `timing_to_slice_pattern()` and its helpers from AFNI's `afni_util.py`, the same code behind `1d_tool.py -show_slice_timing_pattern`. As in AFNI, two slice times count as the same slot only if they are exactly equal. Patterns refer to slice index order, not anatomical direction. When times cannot be put on a regular grid, AFNI reports `simult`; this tool shows `irregular` instead, and shows `simult` only when all times are equal.

To compare with AFNI outputs, assuming slice timings are in a dataset's header (e.g. perhaps added with `abids_tool.py`):

```
3dinfo -slice_timing -sb_delim ' ' <dataset> | 1d_tool.py -show_slice_timing_pattern -infile - -verb 0
```

## License

- **This tool:** MIT License, copyright (c) 2026 Salvatore Torrisi. See [LICENSE](LICENSE).
- **AFNI-derived code:** the pattern detection is translated from [AFNI](https://github.com/afni/afni) (NIMH, NIH), which is distributed under a public domain notice that asks users to attribute and cite the authors. Please cite AFNI: <https://afni.nimh.nih.gov/pub/dist/doc/htmldoc/published/citations.html>
- **GIF export:** [gifenc](https://github.com/mattdesl/gifenc) by Matt DesLauriers, MIT License, embedded in the page with its notice.


## Author

Dr. Salvatore (Sam) Torrisi, with Claude Sonnet 5.5. 
Special thanks to An (Joseph) Vu, Paul Taylor and Rick Reynolds for helpful feedback.
