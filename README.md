# Qwen3-TTS for Windows

A portable Windows (x64) build of [qwentts.cpp](https://github.com/ServeurpersoCom/qwentts.cpp),
the C++ program that runs the Qwen3-TTS voice models. Faceless Machine's Setup page downloads it
from this repository's [releases](../../releases) when you click **Install Qwen3-TTS**, checks its
size and SHA-256, and unpacks it on your computer.

## What is in the zip

| File | What it is |
|---|---|
| `bin/qwen-tts.exe` | the program |
| `bin/ggml-vulkan.dll` | runs it on AMD, NVIDIA and Intel graphics cards (Vulkan) |
| `bin/ggml-cpu-*.dll` | the processor fallbacks; the fastest one your processor supports is picked when it starts |
| `bin/ggml.dll`, `bin/ggml-base.dll` | the ggml library |
| `licenses/` | the licences of qwentts.cpp and ggml (MIT) and the Vulkan headers (MIT) |
| `README.txt` | where it was built from |

Nothing else: the C runtime is linked in, so it needs only Windows and your graphics driver (which
provides `vulkan-1.dll`). The voice models are not in the zip: Faceless Machine downloads them
separately from [Serveurperso/Qwen3-TTS-GGUF](https://huggingface.co/Serveurperso/Qwen3-TTS-GGUF)
on Hugging Face, converted from Qwen3-TTS by the Qwen team (Alibaba Cloud) and licensed under the
Apache License 2.0.

## Where it comes from

Built unmodified from the official sources:

- qwentts.cpp [`2edb35f87b709a070b2d5379f77e5c52a1daa585`](https://github.com/ServeurpersoCom/qwentts.cpp/tree/2edb35f87b709a070b2d5379f77e5c52a1daa585)
- ggml [`ef4555b7aede4467a5de803b103615e0a5f30dd8`](https://github.com/ServeurpersoCom/ggml/tree/ef4555b7aede4467a5de803b103615e0a5f30dd8), its submodule

with the Visual Studio 2026 Build Tools (MSVC 19.51, x64), the Vulkan SDK 1.4.363.0, CMake and
Ninja, from an x64 Native Tools prompt:

```
git clone https://github.com/ServeurpersoCom/qwentts.cpp src
cd src
git checkout 2edb35f87b709a070b2d5379f77e5c52a1daa585
git submodule update --init --recursive
cmake -S . -B build -G "Ninja Multi-Config" -DBUILD_SHARED_LIBS=ON -DGGML_NATIVE=OFF -DGGML_BACKEND_DL=ON -DGGML_CPU_ALL_VARIANTS=ON -DGGML_VULKAN=ON -DGGML_OPENMP=OFF -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreaded
cmake --build build --config Release
```

`build/Release/qwen-tts.exe` and `build/Release/ggml*.dll` are the files in `bin/`.

## Checksum

`qwentts-win-x64-vulkan-2edb35f.zip`: 17,839,764 bytes, SHA-256
`58e39be8449db45c309c4313d2b8b669e3edb3676c7f9a7011ac88544c40c4b9`

## Licences

qwentts.cpp and ggml are under the MIT License; their notices are in [`licenses/`](licenses) and in
the zip. The Qwen3-TTS models are under the Apache License 2.0.
