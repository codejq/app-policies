# Notice: Indra OCR model weights

The model files in this folder (`*.onnx`, `*.npz`, `meta.json`, `config.json`) are the
**Indra OCR** models by **Datalab** (https://www.datalab.to), published at
https://huggingface.co/datalab-to/indra-ocr. The code that runs them
(https://github.com/datalab-to/indra) is Apache 2.0.

The weights are **not** under this repository's own licence. They are under Datalab's
**AI Pubs Open RAIL-M License (Modified)**, a copy of which is in [`LICENSE`](LICENSE).
Anyone who uses, copies or redistributes these files, including inside a build of
Quantum Camera Scanner, must follow that licence, and in particular:

- **Use restrictions (Attachment A of the licence) pass on to every user.** You may not
  use the models, anything derived from them, or their output in breach of the law, to
  infringe anyone's intellectual property, or commercially if you (or your employer or
  affiliated entity) had more than USD 20 million in gross revenue in the prior year,
  raised more than USD 20 million in funding, or offer a product or service that
  competes with Datalab's. Personal use and research are allowed above those limits.
  Larger or competing users need a commercial licence from Datalab:
  https://www.datalab.to/pricing
- **Redistribution:** give recipients a copy of `LICENSE`, include the Attachment A
  restrictions in the terms you distribute under, keep Datalab's notices, and mark files
  you changed (paragraph 4).
- **Attribution:** credit Datalab and link to the original models (paragraph 7), without
  suggesting that Datalab endorses this app.

## Files changed by Quantum Billing

| File | Change |
| --- | --- |
| `rec_rtl.onnx` | Arabic and right-to-left recognizer fine-tuned by Quantum Billing on Arabic document text. Datalab's original is kept as `rec_rtl_original.onnx`. |

`tool/sync_ocr_models.py` also converts the language models (`lm*.npz`) to the app's
`.qlm` table format and writes vocabulary files; these converted copies are
Derivatives of the Model under the same licence.

`MANIFEST.sha256` lists the exact files the app is built from.
