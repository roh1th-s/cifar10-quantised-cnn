# RGB CIFAR-10 CNN and coprocessor export

The model is configured for RGB CIFAR-10 input (`model.greyscale: false`) and four convolution blocks with channels `[16, 32, 64, 64]`, max-pooling, batch normalization, ReLU, global average pooling, and a 10-class linear head. Inputs are scaled to `[0, 1]` without mean-centering so the hardware's zero padding matches training; `negative_slope` must remain zero because CNN_CONV supports ReLU.

Train the INT4 QAT model and export the trained checkpoint:

```bash
uv run python main.py
uv run python -m scripts.export_coprocessor
```

The exporter writes `models/INT4/cnn_model_bundle.bin` and JSON metadata. The binary contains two 4096-word weight-DPRAM banks, 11-word CNN_CONV headers in the tail of weight bank 0, 1000 planar RGB CIFAR test images (100 per class, interleaved), quantized classifier parameters, and their expected labels. The coprocessor header addresses passed to CNN_CONV are byte offsets; metadata reports them alongside the legacy weight-blob layout, quantization scales, and the sample-0 software-reference prediction.

The exporter follows the `CNN_CONV` instruction header and the DPRAM/INT4 layout described in the supplied hardware specification and dataflow document. The firmware runs GAP and the small classifier from XIP flash. The hardware result still requires running the built firmware on the CNN-enabled SoC/FPGA.
