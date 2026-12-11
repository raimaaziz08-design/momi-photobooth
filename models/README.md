# Models

## rvm_mobilenetv3_fp32.onnx (stored as `.part1` + `.part2`)

Robust Video Matting (MobileNetV3, fp32) by Shanchuan Lin, Linjie Yang, Imran Saleemi and Soumyadip Sengupta.

- Source: https://github.com/PeterL1n/RobustVideoMatting/releases/tag/v1.0.0 (`rvm_mobilenetv3_fp32.onnx`)
- Licence: GPL-3.0 (https://github.com/PeterL1n/RobustVideoMatting/blob/master/LICENSE)

The booth uses it for smooth, steady body and hair edges. It runs in the visitor's browser with ONNX Runtime Web, in a background thread.

### Why two parts

The file is 15 MB, over the size GitHub's web upload accepts in one go, so it is stored as two halves. The booth downloads both and joins them back together before loading the model, so it is byte-for-byte the same file. To rebuild it locally: `cat rvm_mobilenetv3_fp32.onnx.part1 rvm_mobilenetv3_fp32.onnx.part2 > rvm_mobilenetv3_fp32.onnx`

SHA-256 of the joined file: `9e6ed25bc24ac9e9ee2b14e510a31abfa69a0b734875371df8f7a05c817bb235`

### One change from the original file

The model has three `AveragePool` layers with `ceil_mode = 1`. ONNX Runtime's WebGPU engine (the fast, graphics-chip one) can't run that setting yet. The booth always feeds the model 512 × 288 frames at a downsample ratio of 0.5, so every pooled size divides evenly, and rounding up gives exactly the same result as rounding down. Those three values were therefore changed from 1 to 0 (3 bytes in the file, nothing else). Keep the input size at a multiple of 16 after downsampling if you change it.

SHA-256 of the original release file: `88d4531297118f595bf2fd60f6f566aec2e559393802d1f436c380f0cbbd2828`
