# Romanian ASR on Common Voice

Notebook-first fine-tuning pipeline for Romanian automatic speech recognition on Mozilla Common Voice 24. The project adapts NVIDIA's pretrained `nvidia/stt_en_fastconformer_ctc_large` model to Romanian and keeps the full training/evaluation flow in a single reproducible notebook.

## Current Best Result

| Item | Value |
| --- | --- |
| Original experiment run | `run9` |
| Published release | [run9](https://github.com/AlexMihai1804/romanian-asr-commonvoice/releases/tag/run9) |
| Checkpoint asset | `run9.nemo` |
| Base model | `nvidia/stt_en_fastconformer_ctc_large` |
| Dataset | `Common Voice 24 Romanian` |
| Greedy dev WER | `0.0784` |
| Greedy test all WER | `0.0515` |
| Greedy test validated WER | `0.0433` |
| 6-gram KenLM dev WER | `0.0262` |
| 6-gram KenLM test all WER | `0.0162` |
| 6-gram KenLM test validated WER | `0.0112` |

## Overview

This repository packages a staged Romanian ASR training workflow around a single notebook, [train_ro_asr.ipynb](train_ro_asr.ipynb). The notebook handles:

1. dataset download and extraction for Common Voice 24 Romanian
2. Romanian text normalization
3. speaker-disjoint manifest preparation
4. SentencePiece tokenizer training
5. staged FastConformer fine-tuning
6. greedy evaluation on dev and test
7. optional beam-search evaluation with a 6-gram KenLM model

The target problem is practical Romanian speech-to-text with a transparent training recipe rather than a model card without implementation details.

## Why It Is Technically Interesting

- It starts from an English pretrained FastConformer CTC model and retargets it to Romanian with a custom tokenizer and staged fine-tuning.
- The notebook builds the full data path end to end: normalization, wav16 caching, speaker-disjoint splits, tokenizer training, training, greedy evaluation, and optional LM rescoring.
- The training recipe combines Lhotse bucketing, speed perturbation, SpecAugment, MUSAN noise mixing, and RIR augmentation in one place.
- The repo publishes the surviving checkpoints as GitHub releases, while keeping the repository itself small and readable.

## Setup

The notebook is designed for WSL/Linux and expects `git` and `ffmpeg` to be available on the system.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu126
git clone --depth 1 https://github.com/NVIDIA-NeMo/NeMo.git workspace/NeMo
pip install -e "./workspace/NeMo[asr]"
export NEMO_NOTEBOOK_ROOT="$(pwd)"
```

If your Common Voice access path requires authentication, export `MDC_API_KEY` before running the download cells.

```bash
export MDC_API_KEY=...
```

The CUDA wheel index above matches the install command used inside the notebook. If your environment uses a different CUDA stack, adjust the PyTorch install accordingly.

## Notebook Workflow

[train_ro_asr.ipynb](train_ro_asr.ipynb) is the main entrypoint. Run it top to bottom.

- Cells `1-4`: path setup, dependency installation, imports, and main config
- Cells `5-10`: text normalization, dataset download, wav conversion, and speaker-disjoint manifest preparation
- Cells `11-15`: tokenizer training and staged model training
- Cells `16-17`: greedy evaluation on `dev`, `test_all`, and `test_validated_only`
- Cells `18-20`: optional KenLM build plus beam-search evaluation on dev and test

If you want to evaluate an existing checkpoint instead of retraining, set `best_nemo` to a local `.nemo` file and run the evaluation sections.

## Training Setup

This section summarizes the current notebook configuration, not every historical run.

| Item | Value |
| --- | --- |
| Dataset | `Common Voice 24 Romanian` |
| Split strategy | speaker-disjoint, about `80 / 10 / 10` |
| Base model | `nvidia/stt_en_fastconformer_ctc_large` |
| Tokenizer | SentencePiece BPE, `128` tokens |
| Audio | cached to mono `16 kHz` wav |
| Stage 1 | frozen encoder, tokenizer update enabled |
| Stage 1 LR / warmup / limit | `2e-4` / `50` / `300` steps |
| Stage 2 | full fine-tuning from stage 1 checkpoint |
| Stage 2 LR / warmup / max epochs | `1e-4` / `400` / `45` |
| Early stopping | enabled, patience `14`, min delta `0.0005` |
| Train batch | duration-based, `32` batch size target, `128.0 s` |
| Eval batch | duration-based, `24` batch size target, `192.0 s` |
| Bucketing | Lhotse enabled, `64` train buckets, `24` eval buckets |
| Augmentation | speed perturbation, SpecAugment, MUSAN noise |
| MUSAN config | parts `noise,speech`, mix prob `0.2`, SNR `10-30 dB` |
| RIR augmentation | enabled, probability `0.2` |
| LM evaluation | optional 6-gram KenLM, beam width `96`, alpha `2.35`, beta `1.6` |

## Experiments Summary

Surviving checkpoints start at original `run3`. Earlier `run1` and `run2` existed during early experimentation but were deleted and are not published as artifacts.

| Original run | Main change | Greedy dev | Greedy test all | Greedy test validated | LM dev | LM test all | LM test validated | Published asset |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `run3` | no speed perturb, no noise | `0.1969` | `0.1442` | `0.1289` | `-` | `-` | `-` | `run3.nemo` |
| `run4` | larger duration-based batches | `0.1933` | `0.1423` | `0.1275` | `-` | `-` | `-` | `run4.nemo` |
| `run5` | speed perturb enabled | `0.0985` | `0.0670` | `0.0569` | `0.0485` | `0.0302` | `-` | `run5.nemo` |
| `run6` | stronger training and LM tuning | `0.0828` | `0.0523` | `0.0421` | `0.0325` | `0.0183` | `0.0122` | `run6.nemo` |
| `run7` | noise augmentation, stopped at epoch 31 | `0.0863` | `0.0535` | `0.0436` | `0.0302` | `0.0187` | `0.0134` | `run7.nemo` |
| `run8` | noise mix `0.2`, SNR `10-30 dB` | `0.0829` | `0.0523` | `0.0448` | `0.0311` | `0.0173` | `0.0120` | `run8.nemo` |
| `run9` | noise mix `0.2` plus `RIR 0.2` | `0.0784` | `0.0515` | `0.0433` | `0.0262` | `0.0162` | `0.0112` | `run9.nemo` |

## Inference and Evaluation

The repo does not ship a separate inference script. Evaluation lives in the notebook:

- Greedy evaluation restores a `.nemo` checkpoint with `ASRModel.restore_from(...)` and computes WER on `dev_manifest.json`, `test_manifest.json`, and `test_validated_only_manifest.json`.
- Beam-search evaluation uses NeMo's KenLM helper scripts and writes results into the notebook report directory.

For a quick checkpoint inspection flow, download a published `.nemo` file from the releases page, set `best_nemo = Path("...")` in the notebook, and run the evaluation sections.

## Repository Structure

```text
.
|-- README.md
|-- requirements.txt
|-- train_ro_asr.ipynb
`-- models/
    `-- README.md
```

## Checkpoints and Releases

The repository keeps checkpoint binaries out of git history. Published models are attached to GitHub releases:

- releases page: https://github.com/AlexMihai1804/romanian-asr-commonvoice/releases
- checkpoint mapping: [models/README.md](models/README.md)

Checkpoint file names now follow the original surviving run IDs directly: `run3.nemo` to `run9.nemo`.
