# LimegemRaptor — Model Artifacts

Release assets for the LimegemRaptor autonomous game development platform.
The app itself lives in [LimegemRaptor](https://github.com/osnailcyargta-ctrl/LimegemRaptor);
this repo only hosts the downloadable model packages (GitHub Releases, up to 2 GB per asset).

The model is a 20,827,520-parameter decoder-only Transformer trained from scratch on a
custom LimeScript corpus, exported to two int8 ONNX graphs (prefill + decode) that run
fully in the browser via onnxruntime-web WASM. Nothing is sent to any server —
inference happens on the user's machine.

## Which zip do I need?

| Asset | Size | Use for |
| --- | --- | --- |
| `LimegemRaptor-Model-browser-v0.3.0.zip` | ~37 MB | **Upload into the app** ("Upload model (.zip)" button). Contains exactly what the inference worker loads. |
| `LimegemRaptor-Model-v0.2.0.zip` | ~110 MB | Training bundle: fp16 safetensors + single-graph ONNX + training logs + docs. Not needed for the app. |

Download: open the [Releases page](https://github.com/osnailcyargta-ctrl/LimegemRaptor-Model/releases)
and grab the asset you want (direct links are on each release).

## Browser zip contents

```
tokenizer.json            86 KB   vocab (2864 entries) + BPE merges, 6 special tokens
config.json               780 B   architecture + vocab_size (validated on upload)
model_prefill_int8.onnx   21.3 MB prefill graph (prompt → KV cache)
model_decode_int8.onnx    21.3 MB decode graph (single-token steps, KV cache reuse)
export_meta.json          107 B   export provenance
SHA256SUMS.txt            —       hashes of the payload files
README-MODEL.md           —       format notes
```

The upload feature validates all of this before loading: zip structure, tokenizer
special tokens (`<pad> <bos> <eos> <prompt> <code> <error>`), ONNX headers, and
`config.vocab_size == len(vocab)`. A valid zip is stored in IndexedDB and survives
reloads; "Reset to bundled" removes it.

## Integrity

- Both released zips are pinned by the sha256 hashes at the bottom of this file.
- The four payload files are byte-identical (sha256-verified) to the model bundled with
  the app at `web/model/` — uploading this zip gives exactly the same weights as the
  bundled path.

Full hashes of the released zips:

```
04f8bd58dc8c2e8c17cb304546a301271ccd0c01094dc450fa5bcd6f762dbf43  LimegemRaptor-Model-v0.2.0.zip
b80ba9cb2c998f05c601b478f31572286e47308f5dcba2f9df13809332176bfe  LimegemRaptor-Model-browser-v0.3.0.zip
```

## If an upload fails

"zip is corrupted or truncated" almost always means the download did not finish —
re-download the asset (the browser zip is ~37 MB; a partial file fails validation
immediately with a clear message since app commit 937259f).
