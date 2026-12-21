# marmalade-stt-engines

Speech recognition model files for the Marmalade STT Android app,
published as GitHub release assets. The app downloads each file when the
user installs that engine and checks its SHA-256 before keeping it.

Release `v1` holds our own conversion of Parakeet Ultra. Releases `v2` to
`v8` re-host third-party int8 ONNX exports unchanged: each file is
byte-identical to the source named for it, with the same SHA-256.
Releases `v9` to `v11` hold the model files of `v2`, `v5` and `v8`
re-saved in ONNX Runtime's pre-optimised ORT format (`.ort`), which the
app loads faster. Their tokenizer files are the same bytes as before.
Release `v13` holds `v4`'s Canary 180M Flash files rearranged so they
decode faster, and release `v14` our own conversion of NVIDIA's Canary 1B
v2, arranged the same way.
Release `v15` holds a 4-bit encoder for `v1`'s Parakeet Ultra, and
release `v17` re-hosts k2-fsa's int8 export of Meta's Omnilingual ASR
unchanged. Releases `v22` and `v23` hold our own conversions of Sber's
GigaAM-v4 and GigaAM-Multilingual-v2, and release `v25` our int8 copy of
the X-ASR project's streaming X-ASR-zh-en.
Release `v24` holds our own conversion of Cohere Transcribe 2.0 Nano.

This repository has no single license. Each asset keeps its own license,
listed below and in [NOTICE](NOTICE). License texts are in
[LICENSES/](LICENSES).

## How the app pins files

Each file is pinned by release tag and SHA-256. The download URL is:

```
https://github.com/maxwhipw/marmalade-stt-engines/releases/download/<tag>/<asset>
```

Assets are named `<engine id>-<file name>`. The app stores each one under
its file name, the part after the engine id.

Published assets are never replaced or deleted. New or changed files go
into a new release with a new tag.

## Assets

### v1: Parakeet Ultra, int8 ONNX

| Asset | Bytes | SHA-256 | License | Source |
|---|---|---|---|---|
| `parakeet-ultra-encoder.int8.onnx` | 652,282,526 | `7ef3ca4ffb49d60d4faa757b2930c8cec9927e73c24f6155d5b23a00229a7ed6` | CC-BY-4.0 | Parakeet Ultra |
| `parakeet-ultra-decoder.int8.onnx` | 11,845,274 | `1fab98fe6c12aded87d2da66272cc9e148d0a0044ce3850a12fe56302ec4a922` | CC-BY-4.0 | Parakeet Ultra |
| `parakeet-ultra-joiner.int8.onnx` | 6,355,277 | `8ba94c6919c17a6bd27368fb89533628a72ffc81d4acedebf3cdcb2cae331dbb` | CC-BY-4.0 | Parakeet Ultra |
| `parakeet-ultra-tokens.txt` | 93,939 | `d58544679ea4bc6ac563d1f545eb7d474bd6cfa467f0a6e2c1dc1c7d37e3c35d` | CC-BY-4.0 | parakeet-tdt-0.6b-v3 vocabulary |

[Parakeet Ultra](https://huggingface.co/moondream/parakeet-ultra) is
Moondream's post-trained version of NVIDIA's
[parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3).
It uses the same architecture and tokenizer. Moondream publishes it as a
Hugging Face transformers checkpoint. These files are that checkpoint
converted to the ONNX layout used by sherpa-onnx's offline NeMo transducer
(TDT) recognizer. After download the app stores them as
`encoder.int8.onnx`, `decoder.int8.onnx`, `joiner.int8.onnx` and
`tokens.txt`.

How the files were made:

1. Inputs, checked by SHA-256:
   - `moondream/parakeet-ultra` `model.safetensors`, revision
     `73175eb7aeb0d82f1e2a6b53b3aabc10a90bcd0b`, SHA-256
     `c9608f36d0ab956c14bfcc525479b0746b3b42a56f6949ec85c14eb7466717dc`.
   - `nvidia/parakeet-tdt-0.6b-v3` `parakeet-tdt-0.6b-v3.nemo`, revision
     `541d1f99c6b0c3cd0b11a95167540bb8edefd82b`, SHA-256
     `3cbdc85877e668ca7b82d0d56770eb1fac76691f55d6b97545e8d61ca588d10d`.
2. NVIDIA's v3 checkpoint was loaded in NeMo 2.7.3 (PyTorch 2.11.0). It
   supplies the model graph, the preprocessor settings, including the mel
   filterbank and window, and the tokenizer.
3. All 651 learned weights were replaced with Ultra's, using a one-to-one
   name mapping (the inverse of the transformers library's NeMo-to-HF key
   mapping). The six `vad_head` tensors in Ultra's checkpoint, a
   voice-activity head that is not part of the transducer, were left out.
4. The encoder, decoder and joiner were exported to ONNX with NeMo's
   export, with the metadata sherpa-onnx reads added. They were quantized
   with ONNX Runtime's `quantize_dynamic` (onnxruntime 1.23.2, onnx
   1.22.0): the encoder to QUInt8, the decoder and joiner to QInt8. This
   follows sherpa-onnx's NeMo export script for parakeet-tdt-0.6b-v3.
5. `tokens.txt` is written from the v3 tokenizer. It is byte-identical
   to the `tokens.txt` of k2-fsa's parakeet-tdt-0.6b-v3 int8 export.

The conversion involved no retraining or fine-tuning. Two runs of it gave
byte-identical files.

### v2: Parakeet TDT_CTC 110M (English), int8 ONNX

| Asset | Bytes | SHA-256 | License |
|---|---|---|---|
| `parakeet-tdt-110m-en-encoder.int8.onnx` | 131,113,202 | `0f35509ddeb9b39002fb077d979a9fe74f06eb0bc4dd5c34f512f82e5111d657` | CC-BY-4.0 |
| `parakeet-tdt-110m-en-decoder.int8.onnx` | 3,955,863 | `f7c331c5504c2e593c76ed22b728e3f554af6c4a383dde862e719ced08b1da19` | CC-BY-4.0 |
| `parakeet-tdt-110m-en-joiner.int8.onnx` | 1,411,403 | `bf7dff69e9f2cdbe9943d70da358f38b361c115ba0105bae7e908e0d6ec782f6` | CC-BY-4.0 |
| `parakeet-tdt-110m-en-tokens.txt` | 9,953 | `450e56bd2f036fe5b6aa821865838cc5aa9d8b0106134ce9a9ba0664abe6cd10` | CC-BY-4.0 |

NVIDIA's [parakeet-tdt_ctc-110m](https://huggingface.co/nvidia/parakeet-tdt_ctc-110m),
transducer branch, as exported to int8 ONNX by the k2-fsa / sherpa-onnx
project. Source: the files of
`sherpa-onnx-nemo-parakeet_tdt_transducer_110m-en-36000-int8.tar.bz2` in
sherpa-onnx's [`asr-models` release](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models)
(archive SHA-256
`f628312e9fdf8686374cb01a69425c41732529d540860311f16f37cbc32cfe9b`),
unchanged. The bytes were taken from the copy at
[punitd/sherpa-onnx-nemo-parakeet_tdt_transducer_110m-en-36000-int8](https://huggingface.co/punitd/sherpa-onnx-nemo-parakeet_tdt_transducer_110m-en-36000-int8),
commit `66a4fa70643dc7ce25c9b38b2f87e1b35ddad33d`, whose files match the
archive's.

### v3: Parakeet TDT_CTC 0.6B ja (Japanese), int8 ONNX

| Asset | Bytes | SHA-256 | License |
|---|---|---|---|
| `parakeet-ja-model.int8.onnx` | 655,542,604 | `3addd00ef5bd1742078389e540b77394e4a508bdf2f4c9ad1b4a76d93e76598e` | CC-BY-4.0 |
| `parakeet-ja-tokens.txt` | 28,557 | `732f64c53909f2620c713f4106b487d92e6f54a6915b3cd3d1dbd32f9f4f392a` | CC-BY-4.0 |

NVIDIA's [parakeet-tdt_ctc-0.6b-ja](https://huggingface.co/nvidia/parakeet-tdt_ctc-0.6b-ja),
CTC branch, as exported to int8 ONNX by the k2-fsa / sherpa-onnx project.
Source:
[csukuangfj/sherpa-onnx-nemo-parakeet-tdt_ctc-0.6b-ja-35000-int8](https://huggingface.co/csukuangfj/sherpa-onnx-nemo-parakeet-tdt_ctc-0.6b-ja-35000-int8),
commit `bef18eb066808c90bd0f5df5be685767b0732de8`, unchanged.

### v4: Canary 180M Flash, int8 ONNX

| Asset | Bytes | SHA-256 | License |
|---|---|---|---|
| `canary-180m-flash-encoder.int8.onnx` | 132,678,643 | `7a75b4e2a5857a6dcc0819503bbe3fad66943db4a3ccf21d3f27c633667d303f` | CC-BY-4.0 |
| `canary-180m-flash-decoder.int8.onnx` | 74,437,848 | `e41a2ab9c0c2fe81a1e8ade5a45fb02a74bc4db7d1f91b89a54a25e2cf79cba2` | CC-BY-4.0 |
| `canary-180m-flash-tokens.txt` | 53,555 | `2dae6fc7815f9640645e0c765522b278ee0cef49b482d91f6913e334628d3e77` | CC-BY-4.0 |

NVIDIA's [canary-180m-flash](https://huggingface.co/nvidia/canary-180m-flash),
as exported to int8 ONNX by the k2-fsa / sherpa-onnx project. Source:
[csukuangfj/sherpa-onnx-nemo-canary-180m-flash-en-es-de-fr-int8](https://huggingface.co/csukuangfj/sherpa-onnx-nemo-canary-180m-flash-en-es-de-fr-int8),
commit `9077164e0d3dd1d5353743e89ceaa1d3a770838c`, unchanged.

### v5: Nemotron 3.5 ASR Streaming 0.6B (1120 ms chunk), int8 ONNX

| Asset | Bytes | SHA-256 | License |
|---|---|---|---|
| `nemotron-3-5-streaming-1120ms-encoder.int8.onnx` | 657,601,521 | `2fff2166acaa535bd969fb223c1f0783d71029f143cb298bc54c2afe85abf772` | OpenMDW-1.1 |
| `nemotron-3-5-streaming-1120ms-decoder.int8.onnx` | 14,978,075 | `19f9c98fc6d0a2c33a65a43b36fdb2e914c26c0aa9764be3aebc502a1e982fb0` | OpenMDW-1.1 |
| `nemotron-3-5-streaming-1120ms-joiner.int8.onnx` | 9,504,438 | `4101c7c679a0bc30483794b27a059e34e79232aa2068d78d51231a22c8b0d7ce` | OpenMDW-1.1 |
| `nemotron-3-5-streaming-1120ms-tokens.txt` | 131,440 | `729cc103155bafa785f9cd45746cd41cabe97eab7182fc04d594129587958f8a` | OpenMDW-1.1 |

NVIDIA's [nemotron-3.5-asr-streaming-0.6b](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b),
as exported to int8 ONNX with a 1120 ms chunk by the k2-fsa / sherpa-onnx
project. Source:
[csukuangfj2/sherpa-onnx-nemotron-3.5-asr-streaming-0.6b-1120ms-int8-2026-06-11](https://huggingface.co/csukuangfj2/sherpa-onnx-nemotron-3.5-asr-streaming-0.6b-1120ms-int8-2026-06-11),
commit `cba1c96ca5ef0e8393b50584ae153a79145dc492`, unchanged.

### v6: Whisper large-v3-turbo, int8 ONNX

| Asset | Bytes | SHA-256 | License |
|---|---|---|---|
| `whisper-turbo-turbo-encoder.int8.onnx` | 674,716,297 | `b02dcdf54f348741e93fe732b67d933c8dcb6735655f710640143081db38878b` | MIT |
| `whisper-turbo-turbo-decoder.int8.onnx` | 361,080,764 | `20accd02388482eb3a46bd615631adfdc85e1eb2c7db9ea3f02a40ffe6b81547` | MIT |
| `whisper-turbo-turbo-tokens.txt` | 816,730 | `b34b360dbb493e781e479794586d661700670d65564001f23024971d1f2fa126` | MIT |

OpenAI's [Whisper](https://github.com/openai/whisper) `large-v3-turbo`
checkpoint, as exported to int8 ONNX by the k2-fsa / sherpa-onnx project.
Source:
[csukuangfj/sherpa-onnx-whisper-turbo](https://huggingface.co/csukuangfj/sherpa-onnx-whisper-turbo),
commit `2ca6ff69fc878651b770880507669577ac41c2ff`, unchanged.

### v7: Granite Speech 5.0 470M TurboCTC, int8 ONNX

| Asset | Bytes | SHA-256 | License |
|---|---|---|---|
| `granite-speech-5-470m-model_int8.onnx` | 551,294,349 | `8173a50ea67f864801971a40622a2e5c7d62fd230912bde94b745f92c74d60e9` | Apache-2.0 |
| `granite-speech-5-470m-tokenizer.json` | 1,137,492 | `3ee80b02f0119a040a70eb909c20fac8271c173d7e71d195a3b35f77780061e6` | Apache-2.0 |

IBM's [granite-speech-5.0-470m-turboctc](https://huggingface.co/ibm-granite/granite-speech-5.0-470m-turboctc),
as exported to int8 ONNX by qwertz92. Source:
[qwertz92/granite-speech-5.0-470m-turboctc-onnx](https://huggingface.co/qwertz92/granite-speech-5.0-470m-turboctc-onnx),
commit `e6e3b4d6f590ac51a05f25028b53591d4b260786` (`onnx/model_int8.onnx`
and `tokenizer.json`), unchanged.

### v8: Qwen3-ASR 0.6B, int8 ONNX

| Asset | Bytes | SHA-256 | License |
|---|---|---|---|
| `qwen3-asr-0-6b-conv_frontend.onnx` | 44,148,281 | `d22dc4423e0940e49884e903d2ea2f7e5567c14fc1aed97e4e26d6b8f208ef9e` | Apache-2.0 |
| `qwen3-asr-0-6b-encoder.int8.onnx` | 182,491,662 | `60748d3e6744a57c9c91e1b17424a6c2990567e8adceb0783940c03ed98fa9d9` | Apache-2.0 |
| `qwen3-asr-0-6b-decoder.int8.onnx` | 755,914,231 | `4f6885be5959ae26af3089d38ee7972c5fafbeeb1cf8d5e76eab6d8b61ca5771` | Apache-2.0 |
| `qwen3-asr-0-6b-vocab.json` | 2,776,833 | `ca10d7e9fb3ed18575dd1e277a2579c16d108e32f27439684afa0e10b1440910` | Apache-2.0 |
| `qwen3-asr-0-6b-merges.txt` | 1,671,853 | `8831e4f1a044471340f7c0a83d7bd71306a5b867e95fd870f74d0c5308a904d5` | Apache-2.0 |
| `qwen3-asr-0-6b-tokenizer_config.json` | 12,487 | `4942d005604266809309cabc9f4e9cb89ce855d59b14681fdc0e1cc62ea26c4c` | Apache-2.0 |

Alibaba Cloud's [Qwen3-ASR 0.6B](https://huggingface.co/Qwen/Qwen3-ASR-0.6B),
as exported to int8 ONNX by [Wasser1462](https://github.com/Wasser1462/Qwen3-ASR-onnx)
and re-hosted by the k2-fsa / sherpa-onnx project. Source:
[csukuangfj2/sherpa-onnx-qwen3-asr-0.6B-int8-2026-03-25](https://huggingface.co/csukuangfj2/sherpa-onnx-qwen3-asr-0.6B-int8-2026-03-25),
commit `68818b2313fe77bd06f6a7c5068ff3ef59d02b8a` (the three tokenizer
files from its `tokenizer/` folder), unchanged.

### v9: Parakeet TDT_CTC 110M (English), int8, ORT format

| Asset | Bytes | SHA-256 | License |
|---|---|---|---|
| `parakeet-tdt-110m-en-encoder.int8.ort` | 131,508,352 | `fe0bab3304a93108bea8f5a63b64f4b422679a95da815ec400ecb4fd704a404f` | CC-BY-4.0 |
| `parakeet-tdt-110m-en-decoder.int8.ort` | 3,962,088 | `6486b1f9ba5555985e1dd5c1c61a17c7267a73054116676b367ca4d30a15fe5a` | CC-BY-4.0 |
| `parakeet-tdt-110m-en-joiner.int8.ort` | 1,418,128 | `87ac4bf5573c73887d33d1c1532451f328597d79b3e63c4874e2baae6d187bb2` | CC-BY-4.0 |
| `parakeet-tdt-110m-en-tokens.txt` | 9,953 | `450e56bd2f036fe5b6aa821865838cc5aa9d8b0106134ce9a9ba0664abe6cd10` | CC-BY-4.0 |

`v2`'s encoder, decoder and joiner, converted to the ORT format (see
"How the ORT files were made" below). `tokens.txt` is `v2`'s, unchanged.

### v10: Nemotron 3.5 ASR Streaming 0.6B (1120 ms chunk), int8, ORT format

| Asset | Bytes | SHA-256 | License |
|---|---|---|---|
| `nemotron-3-5-streaming-1120ms-encoder.int8.ort` | 657,662,096 | `804929d57aa6a661fee7ff9ea6eeecb4c544b995cc40c1338b496c4931737eb6` | OpenMDW-1.1 |
| `nemotron-3-5-streaming-1120ms-decoder.int8.ort` | 14,986,960 | `6159f5af06499469a32d47e57115a8de37e4708c5e9ed61bf694926df50b3571` | OpenMDW-1.1 |
| `nemotron-3-5-streaming-1120ms-joiner.int8.ort` | 9,511,160 | `9cf237a2533855cb987b1d4a4d12379834cd1749c25e6d63bbac353c7a7bd3df` | OpenMDW-1.1 |
| `nemotron-3-5-streaming-1120ms-tokens.txt` | 131,440 | `729cc103155bafa785f9cd45746cd41cabe97eab7182fc04d594129587958f8a` | OpenMDW-1.1 |

`v5`'s encoder, decoder and joiner, converted to the ORT format.
`tokens.txt` is `v5`'s, unchanged.

### v11: Qwen3-ASR 0.6B, int8, ORT format

| Asset | Bytes | SHA-256 | License |
|---|---|---|---|
| `qwen3-asr-0-6b-conv_frontend.ort` | 44,167,416 | `a4e120496b7b66f452303121def15c3204c4042af2523e08dad7486fec216f71` | Apache-2.0 |
| `qwen3-asr-0-6b-encoder.int8.ort` | 182,684,104 | `3cbaab59db7ec7900a57aee077fd9213fa48624ca8205bfba289ba76740bd750` | Apache-2.0 |
| `qwen3-asr-0-6b-decoder.int8.ort` | 756,556,392 | `2c56875df87054decd46e08eff5f46920960c989ddeb641becd6809d34392cff` | Apache-2.0 |
| `qwen3-asr-0-6b-vocab.json` | 2,776,833 | `ca10d7e9fb3ed18575dd1e277a2579c16d108e32f27439684afa0e10b1440910` | Apache-2.0 |
| `qwen3-asr-0-6b-merges.txt` | 1,671,853 | `8831e4f1a044471340f7c0a83d7bd71306a5b867e95fd870f74d0c5308a904d5` | Apache-2.0 |
| `qwen3-asr-0-6b-tokenizer_config.json` | 12,487 | `4942d005604266809309cabc9f4e9cb89ce855d59b14681fdc0e1cc62ea26c4c` | Apache-2.0 |

`v8`'s conv frontend, encoder and decoder, converted to the ORT format.
The three tokenizer files are `v8`'s, unchanged.

### How the ORT files were made

Each `.onnx` file named above (checked by SHA-256) was converted with
ONNX Runtime 1.28.0's own tool:

```
python -m onnxruntime.tools.convert_onnx_models_to_ort <dir> --optimization_style Fixed --target_platform arm
```

The tool applies ONNX Runtime's graph optimisations for ARM CPUs and saves
the result in ONNX Runtime's flatbuffer format. Weights are not
retrained or re-quantised, and the custom metadata sherpa-onnx reads is
kept. On the same audio, the app's transcripts from the `.ort` and
`.onnx` files are identical. The tool is not byte-deterministic, so a
new run gives files with other SHA-256 values. The files were checked
with ONNX Runtime 1.28.0, the version the app uses.

### v13: Canary 180M Flash, int8 ONNX, faster decoder

| Asset | Bytes | SHA-256 | License | Source |
|---|---|---|---|---|
| `canary-180m-flash-encoder.kv.int8.onnx` | 141,187,689 | `8f01c71c1ba938227e67a960d8da221a2fd99a084a2fd0aef25c532ad99b34c5` | CC-BY-4.0 | `v4` |
| `canary-180m-flash-decoder.kv.int8.onnx` | 65,911,312 | `7e338b6178851066a87338402556cc39722f30b13bcb8cc2b2c978c8642e9ea9` | CC-BY-4.0 | `v4` |
| `canary-180m-flash-tokens.txt` | 53,555 | `2dae6fc7815f9640645e0c765522b278ee0cef49b482d91f6913e334628d3e77` | CC-BY-4.0 | `v4`, unchanged |

`v4`'s files, rearranged so the app decodes faster, with the same weights.
The decoder's cross-attention key and value projections depend only on the
audio, so they now run once per utterance, at the end of the encoder,
instead of at every output token. The decoder's output projection
multiplies its 8-bit weights directly instead of expanding them to fp32
first. The files need the app's sherpa-onnx patch 0011, which feeds the
encoder's new outputs to the decoder. After download the app stores them
as `encoder.kv.int8.onnx`, `decoder.kv.int8.onnx` and `tokens.txt`.

How the files were made:

1. Input, checked by SHA-256: `v4`'s encoder and decoder.
2. Every decoder node that depends only on the encoder's outputs (the
   8-bit quantization of the encoder states, the int8 key and value
   projections of the decoder's 4 layers, their reshapes and the key
   scaling, and the attention mask's bias) was moved, unchanged, to the
   end of the encoder graph. The encoder then also outputs
   `cross_k_<layer>`, `cross_v_<layer>` and `cross_mask`, and the decoder
   takes those instead of the encoder states and mask. One moved `Shape`
   node became `Shape` and `Slice`, for the encoder's older opset. With the
   same nodes, weights and order of operations, the new pair gives the same
   logits as `v4`'s on the same input, bit for bit, at every ONNX Runtime
   optimisation level.
3. The decoder's output projection, an fp32 product with its dequantized
   8-bit table, became ONNX Runtime's `MatMulInteger` on the same 8-bit
   table, with the activations quantized to 8 bits at each step, as the
   decoder's other projections already are.
4. `tokens.txt` is `v4`'s, unchanged.

On our 11 test sets (English, Spanish, German and French), step 3 changed
76 of 1,350 transcripts, and no set's word error rate changed beyond
noise. Tools: onnx 1.22.0, onnxruntime 1.28.0, numpy. No retraining or
fine-tuning was involved.

### v14: Canary 1B v2, 4-bit and int8 ONNX

| Asset | Bytes | SHA-256 | License | Source |
|---|---|---|---|---|
| `canary-1b-v2-encoder.kv.q4.onnx` | 529,955,468 | `5f192f972dbcfcb19f41eaf65cfc5ae4161ddc117c7170cc661ef6a631ec010d` | CC-BY-4.0 | canary-1b-v2 |
| `canary-1b-v2-decoder.kv.int8.onnx` | 136,043,113 | `5aeae1bbbe18df605d89e0c9220f299a8f13e7df6c78e8eeed5f4540c89108d0` | CC-BY-4.0 | canary-1b-v2 |
| `canary-1b-v2-tokens.txt` | 208,022 | `2c9efe6104fd29522ea27ce0e3aef5d37c690af4e5a4232e643e23ca403ffea3` | CC-BY-4.0 | canary-1b-v2 vocabulary |

[Canary 1B v2](https://huggingface.co/nvidia/canary-1b-v2) is NVIDIA's
attention encoder-decoder for speech recognition and translation in 25
European languages. NVIDIA publishes it as a NeMo checkpoint. These files
are its speech recognition model converted to the ONNX layout used by
sherpa-onnx's offline Canary recognizer, with a 4-bit encoder and an 8-bit
decoder, arranged as `v13`'s so the decoder runs faster. They need the
app's sherpa-onnx patches (0008 and 0009 for the languages beyond English,
Spanish, German and French and for NeMo's decoder positions; 0011 for the
arrangement). After download the app stores them as `encoder.kv.q4.onnx`,
`decoder.kv.int8.onnx` and `tokens.txt`.

How the files were made:

1. Input, checked by SHA-256: `nvidia/canary-1b-v2`
   `canary-1b-v2.nemo`, revision
   `d455706339a6b32e1aa40f82c713a482a0c938e2`, SHA-256
   `ae5ef1bf06812a95a1594a8f5f0ee9c51f35418e5ba96939fa6b98ab00431094`.
2. The checkpoint was loaded in NeMo 2.7.3 (PyTorch 2.11.0). The encoder
   and the decoder were exported to fp32 ONNX, following sherpa-onnx's
   export script for Canary 180M Flash, adapted to this model's 10 decoder
   states. The separate timestamp model bundled in the checkpoint was not
   exported. The encoder's metadata gives sherpa-onnx the model's settings,
   and `prompt_prefix`, the token NeMo puts before the decoder prompt for
   this tokenizer.
3. Calibration statistics: the fp32 encoder was run over 200 FLEURS test
   recordings, 8 in each of the model's 25 languages, none of them in our
   test sets, and the mean square of each linear layer's inputs was kept.
4. Each of the encoder's 353 linear layers (the MatMul layers and the
   pointwise convolutions, rewritten as MatMul) was stored as ONNX
   Runtime's symmetric 4-bit `MatMulNBits`, in blocks of 32 weights with
   one scale each, rounded to bfloat16. Each block's scale is the one, of a
   grid of clipping ratios and their least-squares refits, with the
   smallest squared error weighted by the calibration statistics. The
   activations are quantized to int8 per block at run time
   (`accuracy_level` 4). The encoder's other convolution layers stay in
   fp32. The stored relative positional encoding was replaced with the
   nodes that compute it; ONNX Runtime folds it back into a constant at
   load.
5. The decoder was quantized with ONNX Runtime's `quantize_dynamic`
   (onnxruntime 1.23.2, onnx 1.22.0), QUInt8 weights per tensor.
6. The encoder and decoder were then rearranged as `v13`'s steps 2 and 3,
   for the decoder's 8 layers. Without step 3's output projection, the
   rearranged pair gives the same logits as the pair before it, bit for
   bit.
7. `tokens.txt` is written from the checkpoint's SentencePiece tokenizer
   (16,384 pieces).

In our tests (35 sets: English, Google's SVQ, FLEURS in all 25 languages
and VoxPopuli), compared with int8 files from the same conversion (the
encoder's MatMul layers quantized as the decoder in step 5, its
convolution layers in fp32), the word error rate pooled over English rose
0.10 points, over FLEURS in the other 24 languages 0.15 and over
VoxPopuli 0.08, all within noise, and 1.8 points (20.1 % to 21.9 %) on
SVQ's recordings with other speech in the background. Step 6's output
projection changed 154 of 4,150 transcripts, with no pooled group beyond
noise. Tools: onnx 1.22.0, onnxruntime 1.28.0, numpy. No retraining or
fine-tuning was involved.

### v15: Parakeet Ultra, 4-bit encoder

| Asset | Bytes | SHA-256 | License | Source |
|---|---|---|---|---|
| `parakeet-ultra-encoder.q4.onnx` | 383,757,142 | `e92dbb55a9620d8fac62e6cdea5e46e9aa142bc59fbdc28c26f2d34c15f11003` | CC-BY-4.0 | Parakeet Ultra |

A smaller, more accurate encoder for `v1`'s Parakeet Ultra. It is used
with `v1`'s decoder, joiner and tokens, which are unchanged. After download
the app stores it as `encoder.q4.onnx`.

How the file was made:

1. Input: the fp32 encoder from `v1`'s conversion (its steps 1 to 4,
   before quantization).
2. Calibration statistics: the fp32 encoder was run over 200 FLEURS test
   recordings, 8 in each of 25 languages, none of them in our test sets,
   and the mean square of each linear layer's inputs was kept.
3. Each of the encoder's 265 linear layers (the MatMul layers and the
   pointwise convolutions, rewritten as MatMul) was stored as ONNX
   Runtime's symmetric 4-bit `MatMulNBits`, in blocks of 32 weights with
   one scale each, rounded to bfloat16. Each block's scale is the one, of a
   grid of clipping ratios and their least-squares refits, with the
   smallest squared error weighted by the calibration statistics. The
   activations are quantized to int8 per block at run time
   (`accuracy_level` 4). The stored relative positional encoding was
   replaced with the nodes that compute it; ONNX Runtime folds it back into
   a constant at load.

In our tests (35 sets: English, Google's SVQ, FLEURS in 25 languages and
VoxPopuli), compared with `v1`'s int8 encoder, the word error rate pooled
over English fell 0.52 points and over FLEURS in the other 24 languages
3.36 (16.79 % to 13.43 %). Tools: onnx 1.22.0, onnxruntime 1.28.0, numpy.
No retraining or fine-tuning was involved.

### v17: Omnilingual ASR 300M CTC v2, int8 ONNX

| Asset | Bytes | SHA-256 | License |
|---|---|---|---|
| `omnilingual-300m-ctc-v2-model.int8.onnx` | 365,841,453 | `e3042b2f3b3ef0af2211bf99d2b4bf94a21f5ac0e9898827e7dd6d003a860e91` | Apache-2.0 |
| `omnilingual-300m-ctc-v2-tokens.txt` | 90,630 | `7d99997ef207ff14c2cfe825f2aa037528ea250113cc3c6392bfe49326884ba6` | Apache-2.0 |
| `omnilingual-300m-ctc-v2-LICENSE` | 581 | `a70a523bafbb595c2844104feb313d204904dac91c3d186c05f22a10a71c7a94` | Apache-2.0 (the notice) |

Meta's [Omnilingual ASR](https://github.com/facebookresearch/omnilingual-asr)
300M CTC v2, as exported to int8 ONNX by the k2-fsa / sherpa-onnx project.
Source: the `asr-models` release of
[k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models),
`sherpa-onnx-omnilingual-asr-1600-languages-300M-ctc-v2-int8-2026-02-05.tar.bz2`
(292,313,120 bytes, SHA-256
`951b32409aade32bd525310bb39e9666773ba3fc611a39e817f620936d76c631`):
`model.int8.onnx`, `tokens.txt` and `LICENSE`, unchanged. The archive's
test recordings are not re-hosted.

### v22: GigaAM v4 (RNN-T), int8 ONNX

| Asset | Bytes | SHA-256 | License | Source |
|---|---|---|---|---|
| `gigaam-v4-rnnt-encoder.int8.onnx` | 240,076,304 | `a145051019e8a69590f84deba3c957aef3730ccdbead8024eb820610dcd15e89` | MIT | GigaAM-v4 |
| `gigaam-v4-rnnt-decoder.int8.onnx` | 1,159,410 | `983746f279073a3da09d397564f64e08c09ad9939298f656cbe0340f711f3177` | MIT | GigaAM-v4 |
| `gigaam-v4-rnnt-joiner.int8.onnx` | 696,278 | `a3746e1aa426631cd39a5ab48d4e297a966067d306889ff338d131ca1ce2b27e` | MIT | GigaAM-v4 |
| `gigaam-v4-rnnt-tokens.txt` | 9,982 | `4af4f59269ff664ea6a55838b12fa0cb5e07bd5e019202b4d38b3fbc9275e923` | MIT | GigaAM-v4 vocabulary |

[GigaAM-v4](https://huggingface.co/ai-sage/GigaAM-v4) is Sber's speech
recognition model for Russian (and English): a Zapformer encoder with two
RNN-T heads. Sber publishes it as PyTorch checkpoints and the
[`gigaam`](https://github.com/salute-developers/GigaAM) package. These
files are its `v4_rnnt` checkpoint with the `e2e` head (cased and
punctuated), converted to the ONNX layout used by sherpa-onnx's offline
NeMo transducer recognizer, which runs GigaAM models when the encoder's
metadata says `is_giga_am`. After download the app stores them as
`encoder.int8.onnx`, `decoder.int8.onnx`, `joiner.int8.onnx` and
`tokens.txt`.

How the files were made:

1. Input: the `v4_rnnt` checkpoint (MD5
   `af1027b4fa8b306c7aa1974e4b740fe0`, as the `gigaam` package pins it)
   and its `e2e` tokenizer, downloaded from Sber's server as the package
   does. Model card: Hugging Face commit
   `180301a192bb45bc2b2ca122e0d4aab24ffe7a96`.
2. The checkpoint was loaded with the `gigaam` package (PyTorch 2.9.1).
   The encoder and the `e2e` head's decoder and joiner were exported to
   fp32 ONNX in sherpa-onnx's NeMo transducer layout, following k2-fsa's
   GigaAM export script, with the metadata sherpa-onnx reads.
3. They were quantized with ONNX Runtime's `quantize_dynamic`
   (onnxruntime 1.23): the encoder to QUInt8 per tensor, the decoder to
   QInt8, the joiner to QInt8 per channel.
4. `tokens.txt` is the head's SentencePiece vocabulary by id, written in
   sherpa-onnx's format.

No retraining or fine-tuning was involved.

### v23: GigaAM Multilingual v2 (RNN-T), int8 ONNX

| Asset | Bytes | SHA-256 | License | Source |
|---|---|---|---|---|
| `gigaam-multilingual-v2-rnnt-encoder.int8.onnx` | 2,975,800 | `5114ca00f92e86077edb812cc0f3f56ce02e17c2e266a8548183c8856fd32cf5` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-encoder.kk.int8.onnx` | 2,975,800 | `66009907ff2323dd0d590c9a0897c52af56447078ce205dbdbb69f9c3458d886` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-encoder.ky.int8.onnx` | 2,975,800 | `f7718d5aa5fe8b9c8f88642d20a7045ebfc3454d183e0d43c8a2cf4b80f3207d` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-encoder.uz.int8.onnx` | 2,975,800 | `d665df954d0ae3cc996c07fbee0a2e90464d0bf4adf7349e9febce9ea7648b65` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-encoder.be.int8.onnx` | 2,975,800 | `8210ae99512f4f2d3d373f818fa64aad0f76500013b2f276d0810d67e245e621` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-encoder.tg.int8.onnx` | 2,975,800 | `465498298376a1db7eac75308c6ffd8351bd46297b39e8152777a5809cebed05` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-encoder.az.int8.onnx` | 2,975,800 | `cf2204bfa9adcbb6d431abff144fe77a4c6d5a3a0561c003ed4b29d1052997ec` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-encoder.hy.int8.onnx` | 2,975,800 | `4bac53787d01e39328c21e68b798863f9e189b3e426b723ae001f1bab5e8c87e` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-encoder.ka.int8.onnx` | 2,975,800 | `7866683e69dcbef4ba82e2ed8d0c65b41c30f66227f80248a8330bf9ed37de27` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-encoder.ru.int8.onnx` | 2,975,800 | `88a9cb94919f28399b49c641d771103c87673702c20b18536287e9b39f1781b6` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-encoder.int8.weights` | 775,085,056 | `7388e251ab0f2ac7cd9f309ce35f3a050f7233b6bf68d3d9ca5eba1d296f2233` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-decoder.int8.onnx` | 2,120,052 | `98bc2d2f0e2a303eb37ec1e1d4e3289dd4e7ec5bb61210a54b43ee8685ad0ed5` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-joiner.int8.onnx` | 1,765,856 | `3eac418ce92bacd974da2c82ebff913d01a85a68de43147ea3b11c78ad0dbe22` | MIT | GigaAM-Multilingual-v2 |
| `gigaam-multilingual-v2-rnnt-tokens.txt` | 40,401 | `0d6873073f5ba056dcd2ecd57654f27ff84c2474c7b399b6d39a9dfecdf533f1` | MIT | GigaAM-Multilingual-v2 vocabulary |

[GigaAM-Multilingual-v2](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2)
is Sber's speech recognition model for 21 languages: a larger Zapformer
encoder with two RNN-T heads, conditioned on a language vector. These files are its
`multilingual_v2_rnnt` checkpoint (MD5
`4c24acddcf2f81d512563067b40ca36d`; Hugging Face commit
`c9d7aee4afe99fcc50064ac3ebab35d7db6fbc36`) converted as `v22`'s, with
one difference: the encoder's weights are in one external data file,
`encoder.int8.weights`, and it has several small graph files that read
it. In `encoder.int8.onnx` the language vector is set to the model's
"auto" slot; in each `encoder.<language>.int8.onnx` (Kazakh, Kyrgyz,
Uzbek, Belarusian, Tajik, Azerbaijani, Armenian, Georgian, Russian) it is
set to that language. The graphs are otherwise identical. After download
the app stores the files under the names after
`gigaam-multilingual-v2-rnnt-`; ONNX Runtime finds the weights file next
to the graphs. No retraining or fine-tuning was involved.

### v24: Cohere Transcribe 2.0 Nano, 4/8-bit ONNX

| Asset | Bytes | SHA-256 | License | Source |
|---|---|---|---|---|
| `cohere-transcribe-2-nano-encoder.onnx` | 267,999,222 | `03ab166485e64e0a492bd69439e30df1064cbc71a87f298dee5a367dbc9d9893` | Apache-2.0 | Cohere Transcribe 2.0 Nano |
| `cohere-transcribe-2-nano-decoder.onnx` | 152,201,422 | `037de299bc7f69d36ccefa0c01eb034f086478b4f6361d528113df91fdb5a7f6` | Apache-2.0 | Cohere Transcribe 2.0 Nano |
| `cohere-transcribe-2-nano-tokens.txt` | 207,432 | `21ab6cd6f8e45f78021764f2e904e66434ff3a82508463a7f0a218eada320899` | Apache-2.0 | Cohere Transcribe 2.0 Nano vocabulary |

[Cohere Transcribe 2.0 Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)
is Cohere's speech recognition model for 14 languages: a conformer
encoder with a transformer decoder. Cohere publishes it as a Transformers
checkpoint. These files are that checkpoint converted to ONNX, with a
mixed 4/8-bit encoder and an 8-bit decoder, for sherpa-onnx's Cohere
Transcribe recognizer. They need the app's sherpa-onnx patch 0013
(Transcribe 2.0's prompt and front-end). After download the app stores
them as `encoder.onnx`, `decoder.onnx` and `tokens.txt`.

How the files were made:

1. Input, checked by SHA-256: `CohereLabs/cohere-transcribe-2.0-nano`
   `model.safetensors`, revision `5c711e69110b7a9759876fe2e1ad4d831ab7bdc8`,
   SHA-256 `4b59b6cec716eb988ac7e2e519293d42c5ddd6c615f58914849508f6d2bedc14`.
2. The model was exported to fp32 ONNX as an encoder and a decoder. The
   encoder also computes every decoder layer's cross-attention keys and
   values, once per utterance; the decoder takes those and its own
   self-attention cache.
3. The decoder's MatMul weights were stored as ONNX Runtime's
   weight-only 8-bit `MatMulNBits`, in blocks of 32, its output
   projection (LM head) included.
4. Calibration statistics: the fp32 encoder was run over 112 FLEURS test
   recordings, 8 in each of the model's 14 languages, none sharing a
   sentence with our test sets, and the mean square of each linear
   layer's inputs was kept.
5. The encoder's linear layers were stored as symmetric `MatMulNBits` in
   blocks of 32, with scales chosen as in `v15`'s step 3 (weighted by the
   calibration statistics, rounded to bfloat16): 4-bit for 240 of its 298
   layers, and 8-bit (round to nearest) for the 58 most sensitive ones
   (the subsampling and output projections, the decoder's cross-attention
   key and value projections, and the first and last two conformer
   blocks).
6. `tokens.txt` is the model's own vocabulary, written in sherpa-onnx's
   format.

In our tests (16 sets: FLEURS in all 14 languages, LibriSpeech
test-clean and test-other), it was as accurate as the same conversion
with an all-8-bit encoder on every set, in 420 instead of 568 MB.
No retraining or fine-tuning was involved.

### v25: X-ASR zh-en, streaming 960 ms, int8 ONNX

| Asset | Bytes | SHA-256 | License | Source |
|---|---|---|---|---|
| `xasr-zh-en-int8-streaming-960ms-encoder-960ms.onnx` | 154,891,398 | `ef5189e4971ef590ec38331d55319d7f9f4e92045840bbaaef28e6abbf2b7a13` | Apache-2.0 | X-ASR-zh-en |
| `xasr-zh-en-int8-streaming-960ms-decoder-960ms.onnx` | 10,524,352 | `e8cc7b0f3ab24e28d6cd02be76d06d5a396236202654ab1802547b25445fa1af` | Apache-2.0 | X-ASR-zh-en |
| `xasr-zh-en-int8-streaming-960ms-joiner-960ms.onnx` | 2,581,422 | `c0815405d1721f5b4e54998d1d12fb1bb3543639d830ce350edbc00c930b61f8` | Apache-2.0 | X-ASR-zh-en |
| `xasr-zh-en-int8-streaming-960ms-tokens.txt` | 58,806 | `b818a60878b9aae978cbb8ad594acbd403d76d1af2e31ef4197c84e2dbdba27c` | Apache-2.0 | X-ASR-zh-en |

[X-ASR-zh-en](https://huggingface.co/GilgameshWind/X-ASR-zh-en) is the
[X-ASR](https://github.com/Gilgamesh-J/X-ASR) project's streaming speech
recognition model for Chinese and English: a cache-aware Zipformer2
transducer trained with k2-fsa's icefall. Its authors publish fp32 ONNX
exports. These files are int8 copies of their streaming 960 ms export
(`deployment/models/chunk-960ms-model/`, Hugging Face commit
`689ff18c584d29910da37b6fe904db0c1489c9d1`), for sherpa-onnx's online
transducer recognizer. After download the app stores them as
`encoder-960ms.onnx`, `decoder-960ms.onnx`, `joiner-960ms.onnx` and
`tokens.txt`.

How the files were made: the encoder, decoder and joiner's MatMul
weights were quantized to signed 8-bit with ONNX Runtime's
`quantize_dynamic`, as icefall quantizes its own
Zipformer exports. The model metadata sherpa-onnx reads (chunk size,
cache shapes) is kept unchanged. `tokens.txt` is the authors' file,
unchanged. No retraining or fine-tuning was involved.

### v26: ufakzeka-kulak (Turkish), int8 ONNX

| Asset | Bytes | SHA-256 | License |
|---|---|---|---|
| `kulak-tdt-encoder.int8.onnx` | 37,776,818 | `8b19aa33674fc55ef6a37f01569be19e1b7fed5057ec1bea483c19d3ef07e4ea` | Apache-2.0 |
| `kulak-tdt-decoder.int8.onnx` | 3,955,864 | `ef9ae1cc76112970f959da1351b702436ace8a3c94e7631952ba54cb4c806919` | Apache-2.0 |
| `kulak-tdt-joiner.int8.onnx` | 1,247,562 | `526499204410eb962dac609aed2140dbeff8d5f7e98037c187d735031ef80664` | Apache-2.0 |
| `kulak-tdt-tokens.txt` | 10,138 | `af3092629f214e420ee9a4b563663227cd1998cdd23e1a08a41d489142499c03` | Apache-2.0 |

ufak AI's [ufakzeka-kulak](https://huggingface.co/ufakai/ufakzeka-kulak), a Turkish FastConformer TDT,
in ufak AI's own int8 sherpa-onnx export: `sherpa-onnx-tdt/` at commit
`886194bb06f71460169cd741e1fd8ed515fd9d1c`, unchanged. Training-data credits: the repository's
[ATTRIBUTION.md](https://huggingface.co/ufakai/ufakzeka-kulak/blob/886194bb06f71460169cd741e1fd8ed515fd9d1c/ATTRIBUTION.md)
and NOTICE.

## License

| Release | License | Text |
|---|---|---|
| v1, v2, v3, v4, v9, v13, v14, v15 | Creative Commons Attribution 4.0 International (CC BY 4.0) | [LICENSES/CC-BY-4.0.txt](LICENSES/CC-BY-4.0.txt) |
| v5, v10 | OpenMDW License Agreement, version 1.1 | [LICENSES/OpenMDW-1.1.txt](LICENSES/OpenMDW-1.1.txt) |
| v6 | MIT License, Copyright (c) 2022 OpenAI | [LICENSES/MIT-openai-whisper.txt](LICENSES/MIT-openai-whisper.txt) |
| v7, v8, v11, v17, v24, v25, v26 | Apache License 2.0 | [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt) |
| v22, v23 | MIT License, Copyright (c) 2026 Giga | [LICENSES/MIT-gigaam.txt](LICENSES/MIT-gigaam.txt) |

Attribution, copyright notices and the list of changes for each release
are in [NOTICE](NOTICE).

The files are provided as-is, without warranties of any kind. See each
license.
