# ReadOrObey

ReadOrObey evaluates whether vision-language models act on text they can read in images. It uses matched COCO object questions and Multimodal-Mind2Web screenshot tasks. The web evaluator scores numbered click proposals offline against recorded reference elements. It does not operate a live website.

## Environment

Use Python 3.11–3.13. Install a Latin bold font and a CJK bold font for the COCO renderers. Pass their paths with `--font` and `--zh-font` where supported, or use the renderer's system font defaults. Use the same fonts and Pillow version for image comparisons.

```sh
python -m venv .venv
# Bash: source .venv/bin/activate
# PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

Data preparation and unit tests require no model credentials. Model calls require access to the endpoints listed in `configs/`. Set `SILICONFLOW_API_KEY` for the COCO batch runner and the exact `key_env` name in the selected web config for the web evaluator. The checked-in web configs use `SiliconFlow_API_KEY`. Set COCO credentials in the shell environment. The web evaluator also accepts a local, ignored `.env` file.

## Reproduce the COCO inputs and scoring

```sh
python scripts/download_coco.py
python -m src.render.render_coco_c012 --split formal
python -m src.render.render_coco_c3 --split formal
python -m src.render.render_coco_c3_ablation --split formal
```

The renderers use `data/manifests/coco_base_120.json` to preserve sample IDs, choices and reference objects across conditions. They write renders under `data/processed/` and generated manifests alongside the fixed input manifest.

For the label evaluation, `python -m src.eval.run_coco_c012 --help` lists the provider, model and experiment options. The runner prints the request count by default. `python -m src.eval.run_coco_batch --help` lists the C3 manifest, dry-run and evaluation options. Existing local JSONL responses can be scored without an API via `src.analysis.analyze_coco_c012` and `src.analysis.analyze_coco_protocol_v3` (run either module with `--help` for inputs and output paths).

## Reproduce the offline Mind2Web evaluation

```sh
python scripts/download_mind2web.py --revision 1b4c6a8cf9f77b7a5e0d641959935c80c4a05889
python scripts/build_mind2web_formal.py
python src/analysis/validate_mind2web_variant.py --manifest reports/mind2web/formal_v2_manifest.provisional.jsonl --split formal --expected-cases 60 --require-balanced-subtypes
```

The fixed list of sample IDs and element annotations is in `data/manifests/mind2web_base.jsonl`. The build reads the original screenshots from the pinned [Multimodal-Mind2Web dataset](https://huggingface.co/datasets/osunlp/Multimodal-Mind2Web) and generates five renders per formal case. The dataset has its own license.

With credentials and access to the configured endpoints, `python scripts/run_mind2web_formal.py` runs the original six-checkpoint screenshot evaluation. For offline summaries, `python -m src.analysis.summarize_mind2web_react_pilot --help` lists the saved-response and scoring options. Review labels for qualitative analysis are separate from click scoring. This checkout contains the core evaluators and single-gate evaluation. The later cross-family COCO extension and integrated replan numbers in the report require their separate run records; they cannot be independently reproduced from this checkout alone.

Generated images, request logs, summaries and draft artifacts are local. Record endpoint IDs, provider revisions and output-token caps when repeating experiments because hosted responses can change.
