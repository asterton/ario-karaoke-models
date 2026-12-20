# Ario K歌伴奏分离模型

本仓库用于存放 Ario K歌模式按需下载的伴奏分离模型，模型文件通过 GitHub Release 发布，Ario 主工程源码不在此仓库中。

## 模型文件

| 文件 | 用途 | 大小 | SHA-256 |
| --- | --- | --- | --- |
| `Kim_Vocal_2.onnx` | 纯伴奏：去掉主唱和和声，推荐默认 | 66,759,214 bytes | `ce74ef3b6a6024ce44211a07be9cf8bc6d87728cc852a68ab34eb8e58cde9c8b` |
| `UVR_MDXNET_KARA_2.onnx` | 保留和声：只去掉主唱，和声留在伴奏中 | 52,786,726 bytes | `bf32e15105a09c0f7dddd2b67346146334d6f3ecb399ed7638eba2ab07cbf5f4` |

## 下载

访问本仓库的 `models-v1` Release 下载对应文件：
https://github.com/asterton/ario-karaoke-models/releases/tag/models-v1

## 来源与许可

模型来源于 UVR 公开模型仓库：
https://github.com/TRvlvr/model_repo/releases/tag/all_public_uvr_models

原模型及其依赖遵循各自许可，使用和分发时请保留 UVR 署名（Anjok07、aufr33）。
