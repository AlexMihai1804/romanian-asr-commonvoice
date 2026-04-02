# Checkpoints

Checkpoint binaries are published through GitHub releases instead of git history. File names follow the original surviving run IDs directly.

## Mapping

| Original run | Local file | GitHub release | Note |
| --- | --- | --- | --- |
| `run3` | `run3.nemo` | [run3](https://github.com/AlexMihai1804/romanian-asr-commonvoice/releases/tag/run3) | first surviving checkpoint |
| `run4` | `run4.nemo` | [run4](https://github.com/AlexMihai1804/romanian-asr-commonvoice/releases/tag/run4) | larger duration-based batches |
| `run5` | `run5.nemo` | [run5](https://github.com/AlexMihai1804/romanian-asr-commonvoice/releases/tag/run5) | first strong LM-evaluated checkpoint |
| `run6` | `run6.nemo` | [run6](https://github.com/AlexMihai1804/romanian-asr-commonvoice/releases/tag/run6) | best clean-data checkpoint |
| `run7` | `run7.nemo` | [run7](https://github.com/AlexMihai1804/romanian-asr-commonvoice/releases/tag/run7) | noise-augmented run stopped at epoch 31 |
| `run8` | `run8.nemo` | [run8](https://github.com/AlexMihai1804/romanian-asr-commonvoice/releases/tag/run8) | noise mix `0.2`, SNR `10-30 dB` |
| `run9` | `run9.nemo` | [run9](https://github.com/AlexMihai1804/romanian-asr-commonvoice/releases/tag/run9) | current best released checkpoint |

## Notes

- Original `run1` and `run2` were deleted before publication.
- Each published checkpoint is about `440 MB`.
- The current best result comes from original `run9`, published as release `run9` with asset `run9.nemo`.
