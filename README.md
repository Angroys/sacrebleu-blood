# sacrebleu-blood: a sacreBLEU port in Blood for machine translation evaluation

sacrebleu-blood is an independent port of [sacreBLEU](https://github.com/mjpost/sacrebleu) 2.6.0 written in [Blood](https://github.com/anomalyco/blood) that scores machine translations with BLEU, chrF, and TER and prints a signature showing how the score was made. It is for command-line machine translation evaluation where faster scoring and lower memory use matter, using the same options, output, and exit codes as sacreBLEU. This is an independent port, not made or endorsed by the sacreBLEU project. Blood is pre-alpha, so check important numbers with the original.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

Blood 0.0.23 is needed.

```sh
blood build sacrebleu.main --release -o sacrebleu-blood
blood test .
```

## Use

The options, their short names, the output and the exit codes are those of the original.

```sh
sacrebleu-blood ref.txt -i system.txt                        # BLEU, as JSON
sacrebleu-blood ref1.txt ref2.txt -i system.txt -m bleu chrf ter -f text
sacrebleu-blood ref.txt -i system.txt -ci                    # with a confidence interval
sacrebleu-blood ref.txt -i base.txt new.txt --paired-bs -f text
sacrebleu-blood -t wmt17 -l en-de --echo src > source.txt    # a known test set
sacrebleu-blood --help
```

Test sets are kept in `~/.sacrebleu`, or in the folder that `SACREBLEU` names. `SACREBLEU_SEED`, `SACREBLEU_FORMAT` and `NO_COLOR` work as in the original.

## Missing

- The tokenizers `ja-mecab`, `ko-mecab`, `spm`, `flores101`, `flores200` and `spBLEU-1K`. They need MeCab or SentencePiece. The program stops with a message. As in the original, Japanese and Korean targets (`-l en-ja`) choose MeCab unless `-tok` says otherwise.
- Python's East Asian encodings for `-e`, such as `shift_jis` and `gb18030`, and a few rare ones. UTF-8, UTF-16, UTF-32, Latin-1 and 70 code pages work.
- The Python API.

## Different

- Where the original stops with a Python traceback, only the last lines are printed. The exit code is the same.
- Downloads use the program `curl`.
- `--paired-jobs` is accepted, but the systems are tested one after another.
- WMT files with several translators list their references in the order of the file; the original's order changes from run to run.
- Known faults of the original are kept, such as `--citation` ending with a `TypeError` and `--paired-bs -f json` failing for chrF and TER.

## Measured

Apple silicon Mac, other work running at the same time, so times are approximate. The original ran on Python 3.15. The texts were made up; each figure is the middle of three runs.

| Task | sacreBLEU 2.6.0 | sacrebleu-blood |
|---|---|---|
| `--version` | 0.11 s, 37 MB | under 0.01 s, 2.5 MB |
| BLEU, 100 segments | 0.12 s, 38 MB | under 0.01 s, 3.1 MB |
| BLEU, 3,000 segments | 0.82 s, 74 MB | 0.02 s, 4.7 MB |
| chrF, 3,000 segments | 1.64 s, 149 MB | 0.03 s, 4.8 MB |
| TER, 3,000 segments | 3.10 s, 49 MB | 0.05 s, 4.7 MB |
| BLEU with an interval, 3,000 segments | 0.86 s, 230 MB | 0.04 s, 4.9 MB |
| Paired test, 1,000 trials, 3,000 segments | 1.22 s, 123 MB | 0.08 s, 5.3 MB |
| BLEU, 100,000 segments (17 MB a file) | 27 s, 1,115 MB | 0.79 s, 56 MB |

## Credit and licence

sacreBLEU is by Matt Post and its contributors, under the Apache License 2.0. This port translates its code and copies its help texts and its list of test sets, so it has the same licence: see `LICENSE`. `NOTICE` and `LICENSE-UNICODE` hold the notices of the other works it draws on.

The paper to cite is Matt Post, "A Call for Clarity in Reporting BLEU Scores", WMT 2018.

## Questions

### Can sacrebleu-blood replace sacreBLEU?

It can handle many command-line BLEU, chrF, and TER runs, but Blood is pre-alpha so important numbers should be checked against sacreBLEU. It also omits the Python API, East Asian encodings like `shift_jis` and `gb18030` for `-e`, and the `ja-mecab`, `ko-mecab`, `spm`, `flores101`, `flores200`, and `spBLEU-1K` tokenizers.

### How fast is sacrebleu-blood compared to sacreBLEU?

In approximate benchmarks measured by this project on an Apple silicon Mac (middle of three runs, against sacreBLEU 2.6.0 on Python 3.15), BLEU on 3,000 segments took 0.02 s and 4.7 MB versus 0.82 s and 74 MB, and TER took 0.05 s and 4.7 MB versus 3.10 s and 49 MB. On 100,000 segments (17 MB a file), BLEU took 0.79 s and 56 MB versus 27 s and 1,115 MB.

### Which sacreBLEU features and environment variables work in sacrebleu-blood?

It supports BLEU, chrF, and TER scoring, confidence intervals (`-ci`), paired bootstrap tests (`--paired-bs`), known test sets stored in `~/.sacrebleu` via `curl`, and the `SACREBLEU`, `SACREBLEU_SEED`, `SACREBLEU_FORMAT`, and `NO_COLOR` environment variables. Note that `--paired-jobs` is accepted but runs systems one after another.
