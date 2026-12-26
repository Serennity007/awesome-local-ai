# Contributing

One project per pull request. Link the canonical repository, state which model types it runs, which hardware backends it supports (CPU, CUDA, ROCm, Metal, Vulkan, mobile, browser) and one practical limitation. Check the license and whether the project still accepts issues. Edit `data/catalog.json`, then run:

```bash
python scripts/build.py
python scripts/build.py --check
python -m unittest discover -s tests -v
```

`README.md` and `README.zh-CN.md` are generated; do not edit them by hand. Benchmarks must include prompts, hardware and decoding settings to be accepted as performance claims.
