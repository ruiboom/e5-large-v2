# e5-large-v2 (zipped model)

A complete copy of the [`intfloat/e5-large-v2`](https://huggingface.co/intfloat/e5-large-v2)
model, packaged as a single zip archive.

Because the zip is **~4.3 GB**, it exceeds GitHub's 2 GB per-file limit, so it is
split into parts and attached to the [latest Release](../../releases/latest).

## Download & reassemble

1. Download all `e5-large-v2.zip.part-*` files and `checksum.txt` from the
   [Releases page](../../releases/latest) into the same folder.

2. Reassemble the original zip:

   ```bash
   cat e5-large-v2.zip.part-* > e5-large-v2.zip
   ```

   On Windows (PowerShell):

   ```powershell
   cmd /c copy /b e5-large-v2.zip.part-00 + e5-large-v2.zip.part-01 + e5-large-v2.zip.part-02 e5-large-v2.zip
   ```

3. (Optional) Verify the result matches the original:

   ```bash
   shasum -a 256 -c checksum.txt
   ```

   It should print `e5-large-v2.zip: OK`.

4. Unzip:

   ```bash
   unzip e5-large-v2.zip
   ```

You'll get an `e5-large-v2/` folder with the full model: `model.safetensors`,
`pytorch_model.bin`, ONNX and OpenVINO exports, and all tokenizer/config files.

## Contents

| File | Description |
|------|-------------|
| `model.safetensors` | Model weights (safetensors) |
| `pytorch_model.bin` | Model weights (PyTorch) |
| `onnx/` | ONNX exports (fp32 + quantized) |
| `openvino/` | OpenVINO exports (fp32 + quantized) |
| `tokenizer.json`, `vocab.txt`, `*config*.json` | Tokenizer & config |
| `README.md` | Original model card |
