# INT8 quantization summary

Hardware: Intel(R) Xeon(R) CPU @ 2.20GHz, 2 threads, PyTorch 2.14.1+cpu.

CLIP image preprocessing takes about 14 ms per photo for both versions.

lora: INT8 is 2.6x smaller (613 MB -> 237 MB) and 1.9x faster per image on CPU (257 ms -> 137 ms). Overall VQA-style score changes by +4.71 points (39.12% -> 43.83%), answerability AP by -0.0179, and 61.0% of final outputs are identical to FP32.

frozen: INT8 is 2.6x smaller (613 MB -> 237 MB) and 1.8x faster per image on CPU (252 ms -> 141 ms). Overall VQA-style score changes by +0.95 points (39.82% -> 40.77%), answerability AP by -0.0175, and 61.1% of final outputs are identical to FP32.
