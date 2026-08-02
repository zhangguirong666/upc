# Reporting Checklist

- [ ] Exact font-family split file is identified.
- [ ] No font family crosses train/validation/test.
- [ ] Unicode list and shaping contexts are reported.
- [ ] Font sources and license status are reported.
- [ ] Codebook is fitted on training families only.
- [ ] Codebook seed and feature schema are reported.
- [ ] Random seeds 42, 123, and 2024 are reported.
- [ ] Batch size and effective batch size are reported.
- [ ] Precision mode is reported per experimental stage.
- [ ] Threshold search uses validation data only.
- [ ] Manual audit sampling strategy is reported.
- [ ] Model-only timing excludes preprocessing and transfer.
- [ ] End-to-end timing includes preprocessing and transfer.
- [ ] Warm-up runs and measured runs are reported.
- [ ] Mean, standard deviation, median, and P95 are reported.
- [ ] Pixel, geometric, and topology metrics are reported.
- [ ] Failure cases are categorized and shown.
- [ ] Shared and script-specific models use comparable settings.
