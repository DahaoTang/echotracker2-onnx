# EchoTracker2, converted to ONNX

[EchoTracker2](https://github.com/riponazad/ptecho) follows points on the heart muscle through an
echocardiogram. It was made by Md Abulkalam Azad and colleagues. This is a copy of their trained model
in ONNX format, so that it can run in a web browser or anywhere else
[ONNX Runtime](https://onnxruntime.ai) does.

This is not an official release, and the authors have not reviewed or endorsed it. For the original
model, its code and how to use it, go to [riponazad/ptecho](https://github.com/riponazad/ptecho).

## Files

The files are in the [`v1` release](../../releases/tag/v1).

| File | Input | Output |
| --- | --- | --- |
| `encode-….onnx` | Frames, 256 × 256 | Three grids of features for each frame |
| `support-….onnx` | The features, and the dots on the frame they were placed on | The features around each dot |
| `correlate-….onnx` | Both of those, and where the dots are now | How the features there compare with each dot's own |
| `refine-….onnx` | That comparison, and where the dots are now | Better positions for the dots |

Run `encode` and `support` once, then `correlate` and `refine` four times in turn. A frame's features
also depend on the three frames before it and the three after it.

`model.json` lists the files with their SHA-256 checksums, the model's settings, and the tracks expected
for a small computer-generated test video.

## What was changed

- The model was converted from PyTorch to ONNX and split into the four steps above.
- The convolutions in `correlate` are written as matrix products, because ONNX Runtime 1.31 gave wrong
  results for them on WebGPU. Their weights are rearranged to match.
- Dots must all be placed on one whole frame. The original can also start between frames.
- Weights that the model does not use were left out. It was not retrained.

On the test video, the converted model's tracks are within 0.001 pixels of the original's.

It was converted from ptecho commit
[`e6e6965`](https://github.com/riponazad/ptecho/tree/e6e6965a5cd52445597b51352d2addb748fb50c4) and the
weights with SHA-256 `0ca84cee4e04f808547e103e2608ceae2655272aa7bdc0481ce68f7d07aebb57`.

## Licence

Copyright (c) 2026 Md Abulkalam Azad. The original code and weights are licensed under
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), and so is this converted copy. You may
share and adapt it for **non-commercial purposes only**, if you credit the authors, link to the licence
and say what you changed. It comes with no warranty. See [LICENSE](LICENSE).

For commercial use, see the
[original project's licence](https://github.com/riponazad/ptecho/blob/main/LICENSE).

## Citation

If you use this model, cite the authors' paper:

```bibtex
@article{azad2026echotracker2,
  title={EchoTracker2: Enhancing Myocardial Point Tracking by Modeling Local Motion},
  author={Azad, Md Abulkalam and Holmstr{\o}m, Vegard and Nyberg, John and Lovstakken, Lasse and Dalen, H{\aa}vard and Grenne, Bj{\o}rnar and {\O}stvik, Andreas},
  journal={arXiv preprint arXiv:2605.12140},
  year={2026}
}
```
