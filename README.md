# AudioMotionBench

**Evaluating Auditory Motion Perception in Audio LLMs**  
Zhe Sun, Yujun Cai, Jiayu Yao, Yiwei Wang

[Paper](https://arxiv.org/abs/2511.13273) · [Project page](https://sunzhe12.github.io/AudioMotionBench/) · [**Download the benchmark (ZIP)**](https://github.com/sunzhe12/AudioMotionBench/releases/download/v1.0/AudioMotionBench-v1.0.zip) · [Release and checksum](https://github.com/sunzhe12/AudioMotionBench/releases/tag/v1.0)

AudioMotionBench asks whether an audio-language model can follow a moving sound source from a binaural recording. Each clip has one four-choice question and two statements to verify. For example, a listener might hear a source travel from the front left to the front and need to distinguish that path from its mirror image.

**Version 1.0 is a reconstruction.** It follows [Section 3 and Table 2 of the paper](https://arxiv.org/html/2511.13273v2#S3) and the surviving task definitions. The original recordings and complete parameter files were unavailable. This release preserves the benchmark design and item counts. Exact waveform identity, trajectory order, pitch sequences and option assignments relative to the original experiments cannot be verified. Please identify the release as *AudioMotionBench v1.0 (reconstructed)* when reporting new results.

## Download and contents

Download **AudioMotionBench-v1.0.zip** from the release and extract it. The repository contains the annotations and documentation for browsing. The full set of WAV files is in the release asset. GitHub's automatic source archives omit the recordings.

| File in the extracted folder | Use |
| --- | --- |
| `audio/` | 672 WAV files, 44.1 kHz, 16-bit PCM, left channel first |
| [questions.jsonl](questions.jsonl) | Model inputs. Each line gives an opaque question `id`, a relative `audio_path` and a complete English `prompt` |
| [benchmark.jsonl](benchmark.jsonl) | Answer key with question type, choices or statement, label and motion metadata |
| [clips.csv](clips.csv) | One row per WAV, including the task, acoustic condition, trajectory, duration and SHA-256 |
| [SHA256SUMS.txt](SHA256SUMS.txt) | File checksums relative to the extracted folder |
| [CITATION.bib](CITATION.bib) | BibTeX entry for the paper |

All paths are relative to the directory containing this README. The two JSONL files describe the same 2,016 questions in different orders. Join them by `id`, never by row number. The answer key and clip table share `clip_id`. These files are UTF-8.

## What the benchmark measures

The listener sits at the center of a 6 m × 6 m square, facing north. The source moves in a straight line between two of eight positions. N, S, W and E are front, back, left and right. The four corners are NW, NE, SW and SE. All 56 ordered pairs of distinct positions occur in each task. Each pair appears in four conditions, `clean`, `35dB`, `25dB` and `15dB`. The noisy versions use additive Gaussian noise.

| Task | Source behavior in v1.0 | Duration | Clips | MCQ | True/false |
| --- | --- | ---: | ---: | ---: | ---: |
| SCT · Spatial Consistency | Fixed pitch and uniform motion | 6 s | 224 | 224 | 448 |
| SDT · Spectral Disentanglement | Pitch varies across seven scale degrees | 6 s | 224 | 224 | 448 |
| TAT · Temporal Adaptation | Fixed pitch, twice the SCT speed on the same path | 3 s | 224 | 224 | 448 |
| **Total** | **56 minutes of stereo audio** | | **672** | **672** | **1,344** |

The paper gives doubled speed as an example. This reconstruction uses it for all TAT clips. Other reconstruction choices include B4 as the fixed pitch, 12 tone segments per clip, a 44.1 kHz sample rate and 18 cm ear spacing. The same `trajectory_id` denotes the same ordered pair across tasks and noise levels. The variants are paired evaluation conditions and share trajectories. There is no training split.

## Evaluation protocol

1. Read `questions.jsonl` and load each WAV as stereo. Provide only the audio and the prompt to the model. Use a fresh context per question. Withhold paths, identifiers, clip metadata and answers. If a model requires mono audio, disclose that change.
2. For `MCQ`, predict one letter from A to D. For `TF`, predict True or False. The false statement maps both endpoints to their opposite directions. For example, NW → N becomes SE → S. Each clip has one true statement and one false statement.
3. Save each raw reply with its question ID. Match to `answer` in `benchmark.jsonl` after inference. Normalize case and whitespace. Count unrecognized and missing responses as incorrect. Document any other parsing rules.
4. Report accuracy by task and condition. Calculate MCQ accuracy over the four-choice items and T/F accuracy over both statements per clip. For a pooled accuracy, give each question equal weight. Report clean-condition true positive rate, true negative rate and the fraction of false statements answered True (YesBias) separately.
5. To follow [the paper's evaluation protocol](https://arxiv.org/html/2511.13273v2#S4), run zero-shot at temperature 0 with three distinct seeds and consistent decoding settings. Report the seeds, mean and standard deviation. This release contains no historical model predictions.

## Citation

```bibtex
@article{sun2025audiomotionbench,
  title   = {{AudioMotionBench}: Evaluating Auditory Motion Perception in Audio {LLMs}},
  author  = {Sun, Zhe and Cai, Yujun and Yao, Jiayu and Wang, Yiwei},
  journal = {arXiv preprint arXiv:2511.13273},
  year    = {2025},
  doi     = {10.48550/arXiv.2511.13273},
  url     = {https://arxiv.org/abs/2511.13273}
}
```
