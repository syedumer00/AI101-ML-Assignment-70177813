# C1 completion checklist

- [ ] Run in Colab/Kaggle with GPU; save checkpoints and download executed notebook.
- [ ] Verify cleaning counts for empty, duplicate, length-ratio, over-30-token and no-Urdu-script filters.
- [ ] Report English/Urdu mean and median lengths, vocabulary sizes and test OOV rates.
- [ ] Train GRU/LSTM encoder-decoder with additive/Bahdanau or Luong attention, teacher forcing and validation-loss early stopping.
- [ ] Compare greedy decoding with beam search k=4 for the trained model.
- [ ] Evaluate both trained model and Helsinki MarianMT on the same 2,000 test pairs using sacreBLEU and chrF.
- [ ] Add BLEU by source-length bucket, two attention heatmaps and ten source/reference/model translation examples.
- [ ] Analyse model gap, possible pretraining data overlap, dominant error types, sentence length and beam-search effect.
- [ ] Export plots and complete the IEEE report using actual notebook output only.
