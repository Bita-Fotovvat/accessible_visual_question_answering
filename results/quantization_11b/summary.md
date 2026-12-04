# INT8 follow-up (11b) summary

Hardware: Intel(R) Xeon(R) CPU @ 2.20GHz, 2 threads, PyTorch 2.14.1+cpu.

lora: chosen on development data = int8_all with threshold 0.08 (FP32 threshold 0.24). On the test set it is 2.6x smaller (613 MB -> 237 MB) and 1.7x faster per image (249 ms -> 145 ms, measured in the same session). Answerability AP 0.9471 (FP32) vs 0.9292 (Notebook 11 INT8) vs 0.9292 (11b). Fraction answered 76.4% vs 64.5% vs 81.5%. Answerable-only VQA 27.85% vs 29.10% vs 24.68%. Overall VQA-style 39.12% vs 43.83% vs 32.42%. 61.0% of final outputs match FP32.

frozen: chosen on development data = int8_all with threshold 0.29 (FP32 threshold 0.56). On the test set it is 2.6x smaller (613 MB -> 237 MB) and 1.7x faster per image (246 ms -> 146 ms, measured in the same session). Answerability AP 0.9372 (FP32) vs 0.9197 (Notebook 11 INT8) vs 0.9197 (11b). Fraction answered 71.5% vs 66.6% vs 84.7%. Answerable-only VQA 26.24% vs 26.50% vs 21.49%. Overall VQA-style 39.82% vs 40.77% vs 28.45%. 55.0% of final outputs match FP32.
