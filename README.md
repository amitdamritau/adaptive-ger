# Adaptive GER

This repository is the official implementation of 'Confident and Adaptive Generative Speech Recognition via Risk Control' (ICLR 2026 paper) — adaptive hypothesis selection for LLM-based ASR error correction with finite-sample statistical guarantees.  It provides a 4-stage pipeline that selects how many ASR hypotheses to pass to an LLM using **Learn Then Test (LTT)**, **Conformal Risk Control (CRC)**, and **Pareto testing** with statistical guarantees.

- **Paper**: [arXiv link TBD]

## Pipeline order

Run the following scripts **in this order** (each stage consumes the output of the previous one):

| Step | Script | Output / purpose |
|------|--------|------------------|
| 1 | `scripts/generate_hypotheses.py` | `hypotheses.csv` (Contract 1) |
| 2 | `scripts/prepare_llm_dataset.py` | `llm_dataset/{train,val,test}.csv` (Contract 2) |
| 3 | `scripts/run_llm_inference.py` | `risk_control_input.csv` (Contract 3) |
| 4 | `scripts/run_risk_control.py` | Printed results + optional Pareto plot |

## Quick Start

### Path A – Full reproduction

1. **Prepare audio and manifest**  
   Preprocess your audio (WAV, 16 kHz mono). The pipeline expects a **manifest CSV** (not a raw directory): one row per sample with columns `sample_id`, `ground_truth`, and `audio_path`. This matches the implementation (one-to-one mapping of audio → reference transcript) and is required for Stages 1–2.

2. **Generate hypotheses (Stage 1)**  
   Run Whisper beam search and save top-5 unique hypotheses:
   ```bash
   python scripts/generate_hypotheses.py --config configs/tedlium.yaml --output_dir ./out --manifest /path/to/manifest.csv
   ```

3. **Prepare LLM dataset (Stage 2)**  
   Split 70:10:20 and build prompts for train/val/test:
   ```bash
   python scripts/prepare_llm_dataset.py --config configs/tedlium.yaml --output_dir ./out
   ```

4. **LLM inference (Stage 3)**  
   Run inference for set sizes 1–5 on val/test (requires a trained LoRA checkpoint):
   ```bash
   python scripts/run_llm_inference.py --config configs/tedlium.yaml --output_dir ./out --checkpoint /path/to/lora_checkpoint [--resume]
   ```

5. **Risk control (Stage 4)**  
   Run LTT, CRC, and Pareto and print results:
   ```bash
   python scripts/run_risk_control.py --config configs/tedlium.yaml --output_dir ./out [--method ltt|crc|pareto|all]
   ```

### Path B – Skip to risk control

If you have pre-computed Contract 3 data:

1. Download `risk_control_input.csv` from [HuggingFace TBD] or produce it from Steps 1–3 above.
2. Run:
   ```bash
   python scripts/run_risk_control.py --config configs/your_config.yaml --input_csv /path/to/risk_control_input.csv
   ```

## Data contracts

### Contract 1 – hypotheses.csv (Stage 1 output)

| Column       | Type   | Description                    |
|-------------|--------|--------------------------------|
| sample_id   | string | Unique ID                      |
| ground_truth | string | Reference transcript           |
| hyp_1 … hyp_5 | string | Hypothesis text (top-5, unique) |
| score_1 … score_5 | float | Log-likelihood (descending)  |

### Contract 2 – llm_dataset/train.csv, val.csv, test.csv (Stage 2 output)

| Column           | Description                                |
|------------------|--------------------------------------------|
| sample_id        | Same as Contract 1                         |
| ground_truth     | Same as Contract 1                         |
| split            | train / val / test                         |
| prompt_setsize_1 … prompt_setsize_5 | Prompt with first 1…5 hypotheses |
| hyp_1 … hyp_5, score_1 … score_5 | Carried from Contract 1          |

### Contract 3 – risk_control_input.csv (Stage 3 output)

| Column               | Description                                  |
|----------------------|----------------------------------------------|
| sample_id, ground_truth, split | As before                    |
| hyp_1…hyp_5, score_1…score_5  | As before                    |
| llm_pred_setsize_1 … llm_pred_setsize_5 | LLM output for each set size |
| wer_setsize_1 … wer_setsize_5 | Instance WER vs ground_truth        |
| wer_oracle           | min(wer_setsize_1, …, wer_setsize_5)         |

## External resources

- **HyPoradise**: [link TBD]
- **RobustGER**: [link TBD]
- **Datasets**: TED-LIUM, CHiME-4, Common Voice – prepare audio and a **manifest CSV** as required for Step 1 (see Pipeline order).

## Requirements

- Python 3.9+
- Install: `pip install -r requirements.txt`  
  (Steps 1 and 3 require Whisper / transformers+peft in the environment where you run them.)
- Requirements are pinned in `requirements.txt` for reproducibility.

## License

See LICENSE file.

---

## Publication checklist

- **Pipeline**: 4 scripts, run in order (see Pipeline order table). Data contracts documented.
- **Manifest CSV**: Required input; one row per sample (`sample_id`, `ground_truth`, `audio_path`). Same impact as directory-based input and aligned with the implementation.
- **Before publishing**: Add arXiv and HuggingFace links in the header, link HyPoradise/RobustGER/datasets in External resources, and ensure a `LICENSE` file exists in the repo root.
