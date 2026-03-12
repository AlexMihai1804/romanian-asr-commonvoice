# Romanian ASR on Common Voice

## Fixed Setup

| Item | Value |
| --- | --- |
| Base model | `nvidia/stt_en_fastconformer_ctc_large` |
| Tokenizer | `SentencePiece BPE`, `128` tokens |
| Dataset | `Common Voice 24 Romanian` |
| Split target | `speaker-disjoint`, about `80 / 10 / 10` |
| Stage 1 | frozen encoder |
| Stage 1 LR | `2e-4` |
| Stage 1 warmup | `50` |
| Stage 1 max steps | `300` |

## Public Notebook

The repository keeps a single notebook: [train_ro_asr.ipynb](train_ro_asr.ipynb).

## Checkpoints

Checkpoints use a minimal local naming scheme documented in [models/README.md](models/README.md), while the `.nemo` files themselves stay out of Git.

## Experiments

| ID | Run | Speed | Noise | Noise mix | Noise SNR | Train bs | Train dur | Train buckets | Eval bs | Eval dur | Val / epoch | Stage 2 LR | Warmup | Ep2 max | Pat | TopK | SpecAug | Greedy dev WER | Greedy test all | Greedy test validated | LM | Beam | Alpha | Beta | LM dev WER | LM test all | LM test validated | Duration | Model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `2026-03-21_10-11-36` | `no` | `-` | `-` | `-` | `6` | `-` | `-` | `-` | `-` | about `3.5` | `5e-5` | `100` | `-` | `-` | `-` | `-` | about `0.2150` | `-` | `-` | `-` | `-` | `-` | `-` | `-` | `-` | `-` | about `13h` | deleted |
| 2 | `2026-03-22_03-17-41` | `no` | `no` | `-` | `-` | `24` | `96.0` | `40` | `16` | `-` | `2` | `5e-5` | `100` | `-` | `-` | `-` | `-` | `0.2425` | `0.1893` | `0.1756` | `-` | `-` | `-` | `-` | `-` | `-` | `-` | about `5h 22m` | deleted |
| 3 | `2026-03-22_20-21-00` | `no` | `no` | `-` | `-` | `24` | `96.0` | `40` | `16` | `-` | `2` | `8e-5` | `300` | `30` | `6` | `1` | `-` | `0.1969` | `0.1442` | `0.1289` | `-` | `-` | `-` | `-` | `-` | `-` | `-` | about `4h 27m` | `run1.nemo` |
| 4 | `2026-03-23_02-28-15` | `no` | `no` | `-` | `-` | `32` | `128.0` | `64` | `24` | `192.0` | `2` | `1e-4` | `400` | `30` | `10` | `1` | `default` | `0.1933` | `0.1423` | `0.1275` | `-` | `-` | `-` | `-` | `-` | `-` | `-` | about `3h 04m` | `run2.nemo` |
| 5 | `2026-03-23_09-36-45` | `yes` | `no` | `-` | `-` | `32` | `128.0` | `64` | `24` | `192.0` | `2` | `1e-4` | `400` | `30` | `10` | `1` | `default` | `0.0985` | `0.0670` | `0.0569` | `KenLM 6-gram` | `64` | `1.0` | `0.5` | `0.0485` | `0.0302` | `-` | about `11h 06m` | `run3.nemo` |
| 6 | `2026-03-24_02-43-18` | `yes` | `no` | `-` | `-` | `32` | `128.0` | `64` | `24` | `192.0` | `2` | `1e-4` | `400` | `40` | `12` | `3` | `default` | `0.0828` | `0.0523` | `0.0421` | `KenLM 6-gram` | `64` | `2.0` | `1.0` | `0.0325` | `0.0183` | `0.0122` | about `16h 11m` | `run4.nemo` |
| 7 | `2026-03-24_22-27-49` | `yes` | `yes` | `0.35` | `15-25` | `32` | `128.0` | `64` | `24` | `192.0` | `2` | `1e-4` | `400` | `40` | `12` | `3` | `default` | `0.0863` | `0.0535` | `0.0436` | `KenLM 6-gram` | `64` | `2.0` | `1.0` | `0.0302` | `0.0187` | `0.0134` | stopped at `epoch 31`, about `9h 03m` | `run5.nemo` |
| 8 | `2026-03-25_11-19-49` | `yes` | `yes` | `0.2` | `10-30` | `32` | `128.0` | `64` | `24` | `192.0` | `2` | `1e-4` | `400` | `40` | `12` | `3` | `default` | `0.0829` | `0.0523` | `0.0448` | `KenLM 6-gram` | `64` | `2.0` | `1.0` | `0.0311` | `0.0173` | `0.0120` | about `14h 48m` | `run6.nemo` |
| 9 | `2026-03-26_21-58-16` | `yes` | `yes` | `0.2` | `10-30` | `32` | `128.0` | `64` | `24` | `192.0` | `2` | `1e-4` | `400` | `45` | `14` | `3` | `default` | `0.0784` | `0.0515` | `0.0433` | `KenLM 6-gram` | `96` | `2.35` | `1.6` | `0.0262` | `0.0162` | `0.0112` | about `16h 21m`, `RIR 0.2` | `run7.nemo` |

## Notebook Preset For Next Run

### Data And Loader

| Setting | Value |
| --- | --- |
| `train_batch_size` | `32` |
| `train_batch_duration` | `128.0` |
| `train_use_bucketing` | `true` |
| `train_num_buckets` | `64` |
| `eval_batch_size` | `24` |
| `eval_batch_duration` | `192.0` |
| `eval_use_bucketing` | `true` |
| `eval_num_buckets` | `24` |
| `final_eval_batch_size` | `32` |
| `speed_perturb_enabled` | `true` |
| `speed_perturb_note` | `Lhotse uses 0.9 / 1.0 / 1.1 when enabled` |
| `epoch_estimate_multiplier_when_speed_perturb_enabled` | `3.0` |
| `max_duration` | `8.0` |
| `min_duration` | `0.1` |
| `num_workers` | `8` |
| `pin_memory` | `true` |
| `use_lhotse` | `true` |
| `pretokenize` | `false` |
| `exp_root` | `/home/alex/NEMO/workspace/ro_cv24_official/experiments_wsl` |
| `report_root` | `/home/alex/NEMO/workspace/ro_cv24_official/reports` |

### Optimization And Validation

| Setting | Value |
| --- | --- |
| `accumulate_grad_batches` | `1` |
| `precision` | `16` |
| `allow_tf32` | `true` |
| `benchmark` | `true` |
| `gradient_clip_val` | `1.0` |
| `validations_per_epoch` | `2` |
| `decoding_strategy` | `greedy_batch` |
| `stage2_lr` | `1e-4` |
| `stage2_warmup_steps` | `400` |
| `stage2_max_epochs` | `40` |
| `stage2_early_stopping_enabled` | `true` |
| `stage2_early_stopping_patience` | `12` |
| `stage2_early_stopping_min_delta` | `0.0005` |

### Regularization And Checkpoints

| Setting | Value |
| --- | --- |
| `spec_augment_enabled` | `true` |
| `spec_augment_freq_masks` | `2` |
| `spec_augment_time_masks` | `10` |
| `spec_augment_freq_width` | `27` |
| `spec_augment_time_width` | `0.05` |
| `checkpoint_save_top_k` | `3` |
| `checkpoint_save_last` | `false` |
| `checkpoint_always_save_nemo` | `false` |

### Noise (MUSAN)

| Setting | Value |
| --- | --- |
| `musan_noise_enabled` | `true` |
| `musan_download_if_missing` | `true` |
| `musan_root` | `/home/alex/NEMO/workspace/ro_cv24_official/musan` |
| `musan_parts` | `music, noise, speech` |
| `noise_mix_prob` | `0.2` |
| `noise_snr` | `10.0 - 30.0 dB` |
| `noise_path` | `musan/musan_cuts_music_noise_speech.jsonl.gz` |

### Decoding (LM)

| Setting | Value |
| --- | --- |
| `lm_enabled` | `false` |
| `kenlm_ngram_order` | `6` |
| `kenlm_model_file` | `lm/ro_cv24_6gram.binary` |
| `kenlm_bin_path` | `NeMo/decoders/kenlm/build/bin` |
| `beam_width` | `96` |
| `beam_alpha` | `2.35` |
| `beam_beta` | `1.6` |
| `lm_eval_batch_size` | `16` |
| `lm_eval_manifest` | `dev_manifest.json` |

### Logging And Samples

| Setting | Value |
| --- | --- |
| `console_log_every_n_steps` | `200` |
| `profile_log_every_n_steps` | `200` |
| `sample_prediction_count` | `5` |
| `sample_prediction_every_n_validations` | `4` |
| `sample_prediction_batch_size` | `16` |
