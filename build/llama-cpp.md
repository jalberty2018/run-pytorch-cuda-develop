# Build llama.cpp with CUDA — Ampere to Blackwell

## Build Versions

Configuration updated: **2026-12-27**

- `llama.cpp`: **[v1.2.0](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0)** (`7b923e60af99239b876f33c192b736623ab573cf`)
- CUDA Toolkit: **13.0.x**
- Build image: `run-pytorch-cuda-develop`
- Platform: Ubuntu 24.04, x86_64

The CUDA 13.0.x build must be validated using the checks below. Record the
exact toolkit patch version reported by `nvcc --version` with the build.

The release tag and full commit SHA are pinned so the build can be reproduced. Update
`LLAMA_CPP_VERSION` and `LLAMA_CPP_COMMIT` together deliberately after checking the upstream release notes and
repeating the binary and runtime verification below.

Unlike [`llama-cpp-python.md`](llama-cpp-python.md), this guide builds the
native `llama.cpp` command-line tools and shared libraries. It does not create
or install a Python wheel.

## Official Sources

- [llama.cpp GitHub](https://github.com/ggml-org/llama.cpp)
- [Official build guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)
- [llama.cpp releases](https://github.com/ggml-org/llama.cpp/releases)
- [CUDA CMake configuration](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-cuda/CMakeLists.txt)
- [NVIDIA compute capability table](https://developer.nvidia.com/cuda/gpus)

## Supported GPU Architectures

This configuration builds one set of binaries with native CUDA code for the
principal Ampere, Ada, Hopper and Blackwell targets used by this CUDA 13.0.x build:

| Architecture | Compute Capability | Native Build Target | Examples |
|---|---:|---:|---|
| Ampere data center | 8.0 | `sm_80` | A100, A30 |
| Ampere | 8.6 | `sm_86` | RTX 3090, RTX A6000, A40, A10 |
| Ada Lovelace | 8.9 | `sm_89` | RTX 4090, RTX 6000 Ada, L40, L40S |
| Hopper | 9.0 | `sm_90` | H100, H200, GH200 |
| Blackwell data center | 10.0 | `sm_100a` | B100, B200, GB200 |
| Blackwell workstation/consumer | 12.0 | `sm_120a` | RTX 5090, RTX 5080, RTX 5070 Ti |

The `a` suffix is intentional for architecture-specific Blackwell code. The
`-real` suffix asks CMake to emit native SASS only, rather than both SASS and
PTX for every target. This guide uses CUDA Toolkit 13.0.x for compilation.

GPUs with another compute capability require an additional target or a
suitable `-virtual` PTX target. Removing unused targets reduces build time and
artifact size.

---

## Verify the Build Environment

```bash
git --version
cmake --version
ninja --version
nvcc --version
g++ --version

nvidia-smi --query-gpu=name,compute_cap --format=csv
```

The image must contain Git, CMake, Ninja, a supported C/C++ compiler, `nvcc`
and the CUDA development libraries. A GPU is not required during compilation
because the architecture list is explicit.

Confirm that `nvcc --version` reports CUDA release 13.0 and that CMake selects
the same toolkit. The CUDA version shown by `nvidia-smi` describes driver
compatibility, not the installed toolkit version.

If CMake or Ninja is missing, install them in the build image:

```bash
python -m pip install --upgrade cmake ninja
```

---

## Configuration

```bash
export LLAMA_CPP_VERSION="v1.2.0"
export LLAMA_CPP_COMMIT="7b923e60af99239b876f33c192b736623ab573cf"
export CUDAARCHS="80-real;86-real;89-real;90-real;100a-real;120a-real"

export LLAMA_CPP_SOURCE="/workspace/llama.cpp"
export LLAMA_CPP_BUILD="/workspace/llama.cpp/build-cuda"
export LLAMA_CPP_PREFIX="/workspace/llama-cpp-dist"
export CMAKE_BUILD_PARALLEL_LEVEL=16
```

Verify the values before building:

```bash
echo "LLAMA_CPP_VERSION=${LLAMA_CPP_VERSION}"
echo "LLAMA_CPP_COMMIT=${LLAMA_CPP_COMMIT}"
echo "CUDAARCHS=${CUDAARCHS}"
echo "LLAMA_CPP_SOURCE=${LLAMA_CPP_SOURCE}"
echo "LLAMA_CPP_BUILD=${LLAMA_CPP_BUILD}"
echo "LLAMA_CPP_PREFIX=${LLAMA_CPP_PREFIX}"
```

Expected architecture configuration:

```text
80-real;86-real;89-real;90-real;100a-real;120a-real
```

`GGML_NATIVE=OFF` in the next section prevents the CPU backend from being
tuned only for the build machine and avoids automatic GPU detection.

---

## Get the Pinned Source

Clone the release tag, verify its full commit SHA and check out that commit.
The check stops the shell if the tag does not match the pinned commit.
Start from a clean workspace path:

```bash
cd /workspace
rm -rf /workspace/llama.cpp /workspace/llama-cpp-dist

git clone \
    --branch "${LLAMA_CPP_VERSION}" \
    --depth 1 \
    https://github.com/ggml-org/llama.cpp.git \
    "${LLAMA_CPP_SOURCE}"

if [ "$(git -C "${LLAMA_CPP_SOURCE}" rev-parse HEAD)" != "${LLAMA_CPP_COMMIT}" ]; then
    echo "ERROR: ${LLAMA_CPP_VERSION} does not match ${LLAMA_CPP_COMMIT}" >&2
    exit 1
fi
git -C "${LLAMA_CPP_SOURCE}" checkout --detach "${LLAMA_CPP_COMMIT}"

git -C "${LLAMA_CPP_SOURCE}" rev-parse HEAD
git -C "${LLAMA_CPP_SOURCE}" describe --tags --exact-match
```

Expected:

```text
7b923e60af99239b876f33c192b736623ab573cf
v1.2.0
```

---

## Configure and Build

```bash
cmake \
    -S "${LLAMA_CPP_SOURCE}" \
    -B "${LLAMA_CPP_BUILD}" \
    -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_CUDA_ARCHITECTURES="${CUDAARCHS}" \
    -DCMAKE_INSTALL_PREFIX="${LLAMA_CPP_PREFIX}" \
    -DCMAKE_BUILD_WITH_INSTALL_RPATH=ON \
    -DCMAKE_INSTALL_RPATH='$ORIGIN/../lib;$ORIGIN' \
    -DGGML_CUDA=ON \
    -DGGML_NATIVE=OFF \
    -DBUILD_SHARED_LIBS=ON \
    -DLLAMA_BUILD_TESTS=OFF \
    -DLLAMA_BUILD_TOOLS=ON \
    -DLLAMA_TOOLS_INSTALL=ON \
    -DLLAMA_BUILD_EXAMPLES=ON \
    -DLLAMA_BUILD_SERVER=ON

cmake \
    --build "${LLAMA_CPP_BUILD}" \
    --config Release \
    --parallel "${CMAKE_BUILD_PARALLEL_LEVEL}"
```

During CMake configuration, confirm this line is present:

```text
Using CMAKE_CUDA_ARCHITECTURES=80-real;86-real;89-real;90-real;100a-real;120a-real
```

The main build products are under:

```text
/workspace/llama.cpp/build-cuda/bin/
```

---

## Install into a Portable Prefix

```bash
cmake \
    --install "${LLAMA_CPP_BUILD}" \
    --config Release

find "${LLAMA_CPP_PREFIX}" -maxdepth 2 -type f \
    | sort
```

Make the installed tools and shared libraries available in the current shell:

```bash
export PATH="${LLAMA_CPP_PREFIX}/bin:${PATH}"
export LD_LIBRARY_PATH="${LLAMA_CPP_PREFIX}/lib:${LD_LIBRARY_PATH:-}"
```

Check the installed binaries and dynamic libraries:

```bash
llama-cli --version
llama-server --version
llama-cli --list-devices

ldd "${LLAMA_CPP_PREFIX}/bin/llama-cli" \
    | grep -E '(ggml|llama|cuda|cublas)'
```

`llama-cli --list-devices` must list a CUDA device when run on a host with a
compatible NVIDIA driver and GPU.

---

## Verify Native CUDA Architectures

Require every configured architecture in the shared library:

```bash
for arch in sm_80 sm_86 sm_89 sm_90 sm_100a sm_120a; do
    if cuobjdump --list-elf "${CUDA_SO}" | grep -q "${arch}"; then
        echo "OK ${arch}"
    else
        echo "MISSING ${arch}"
        exit 1
    fi
done
```

Expected:

```text
OK sm_80
OK sm_86
OK sm_89
OK sm_90
OK sm_100a
OK sm_120a
```

This inspects the actual CUDA images in `libggml-cuda`, which is stronger
evidence than the CMake output or artifact filename alone.

---

## Functional GPU Test

Download a small public GGUF model with the current `hf` CLI:

```bash
mkdir -p /workspace/models

hf download \
    TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF \
    tinyllama-1.1b-chat-v1.0.Q8_0.gguf \
    --local-dir /workspace/models
```

Run inference with all model layers offloaded to the GPU:

```bash
export LLAMA_LOG_LEVEL=info

llama-cli \
    --model /workspace/models/tinyllama-1.1b-chat-v1.0.Q8_0.gguf \
    --n-gpu-layers 99 \
    --ctx-size 2048 \
    --predict 64 \
    --prompt "Hello, I am PyTorch. Who are you?"
```

The startup log must report that the CUDA backend loaded, identify the NVIDIA
device and show model layers being offloaded. Repeat the runtime test on each
GPU family for which the artifact is published; binary inspection proves code
is embedded, while inference also validates the driver and runtime libraries.

An optional benchmark provides a second functional check:

```bash
llama-bench \
    --model /workspace/models/tinyllama-1.1b-chat-v1.0.Q8_0.gguf \
    --n-gpu-layers 99 \
    --prompt 512 \
    --generation 128
```

---

## Optional Multimodal Vision-Language Test

This additional test validates `llama-mtmd-cli`, the CUDA backend and the
multimodal projector with an image-to-text prompt. It uses a Qwen3.8 27B
language-model quantization and the matching base-model vision projector.
The language model requires about 16.8 GB of storage and the F16 projector
about 928 MB.

Download both GGUF files:

```bash
mkdir -p /workspace/models

hf download \
    theresa00l/Qwen3.8-27B-Uncensored-FP8-Q4_K_M-GGUF \
    qwen3.8-27b-uncensored-fp8-q4_k_m.gguf \
    --local-dir /workspace/models

hf download \
    unsloth/Qwen3.8-27B-GGUF \
    mmproj-F16.gguf \
    --local-dir /workspace/models
```

Download the public test image used by the model card:

```bash
curl -L \
    https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/p-blog/candy.JPG \
    -o /workspace/candy.jpg
```

Run the vision-language test:

```bash
llama-mtmd-cli \
    --model /workspace/models/qwen3.8-27b-uncensored-fp8-q4_k_m.gguf \
    --mmproj /workspace/models/mmproj-F16.gguf \
    --image /workspace/candy.jpg \
    --prompt "/no_think Beschrijf deze afbeelding kort in maximaal drie zinnen Nederlands." \
    --jinja \
    --image-min-tokens 1024 \
    --n-gpu-layers 99 \
    --ctx-size 8192 \
    --predict 2048 \
    --temp 0.2
```

`--predict 2048` is an upper limit; generation stops earlier when the model
emits its end token. In the verified run, the model identified an open hand,
five colored objects and turtle-like symbols, then returned a complete Dutch
answer.

The previously verified b10218 experimental multimodal CLI emitted warnings about unused
`blk.64` tensors and non-consecutive token positions. These warnings did not
prevent image encoding or a correct response in the verified run. The
`blk.64` tensors belong to the model's extra next-token-prediction component
and are ignored by this inference path. That CLI also did not accept the
`--reasoning` option in that release; `/no_think` is included in the prompt to
request a concise response. The active Jinja template may still produce a
short reasoning section before the final answer.

Repeat this test with v1.2.0; the observations above describe the earlier
b10218 run and have not been revalidated for this pinned build.

Treat a failed image encode, a projector/model incompatibility error, a CUDA
backend load failure or an absent final description as a failed test. Because
the projector is architecture-specific, use it only with a Qwen3.8 27B model
that retains the base model's vision architecture.

---

## Optional Qwen4-35B-A3B Vision-Language Test

Download the Q4_K_M language model and its matching BF16 vision projector:

```bash
hf download aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF \
    Qwen4-35B-A3B-heretic-uncensored-Q4_K_M.gguf \
    mmproj-Qwen4-35B-A3B-heretic-uncensored-BF16.gguf \
    --local-dir /workspace/models
```

In a fresh shell, activate the installed tools and libraries:

```bash
export PATH="/workspace/llama-cpp-dist/bin:${PATH}"
export LD_LIBRARY_PATH="/workspace/llama-cpp-dist/lib:${LD_LIBRARY_PATH:-}"
llama-mtmd-cli --version
```

Download the test image and run inference:

```bash
curl -fL \
    https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/p-blog/candy.JPG \
    -o /workspace/candy.jpg

QWEN4_DIR=/workspace/models
llama-mtmd-cli \
    --model "${QWEN4_DIR}/Qwen4-35B-A3B-heretic-uncensored-Q4_K_M.gguf" \
    --mmproj "${QWEN4_DIR}/mmproj-Qwen4-35B-A3B-heretic-uncensored-BF16.gguf" \
    --image /workspace/candy.jpg \
    --prompt "Wat ligt er op de hand? Beschrijf kort in het Nederlands wat je ziet." \
    --n-gpu-layers 99 \
    --ctx-size 8192 \
    --predict 2048
```

Check that the log reports CUDA layer offloading and successful image
encoding. The Dutch answer should describe the colored objects on the hand.

On llama.cpp v1.2.0 (commit `7b923e6`), a pod run used
`Qwen4-35B-A3B-heretic-uncensored-Q4_K_M.gguf` and the same BF16 projector,
both under `/workspace/models`. Image encoding took 299 ms. The Dutch answer
identified five turquoise, orange and green candies on an open hand.

The log showed layer 1 assigned to CUDA0 and reported that the direct
depthwise convolution optimization was disabled. Inference completed.
For grounding tasks that require locating objects precisely, the runtime
recommends adding `--image-min-tokens 1024`.

---

## Package the Native Build

```bash
LLAMA_CPP_PREFIX=/workspace/llama-cpp-dist
LLAMA_CPP_VERSION=v1.2.0
archive="llama-cpp-${LLAMA_CPP_VERSION}-cu130-linux-x86_64.tar.gz"

cd /workspace &&
    tar -czf "$archive" -C "$LLAMA_CPP_PREFIX" . &&
    tar -tzf "$archive" ./bin/llama-mtmd-cli &&
    sha256sum "$archive" > "$archive.sha256" &&
    sha256sum -c "$archive.sha256"
```

The runtime needs a CUDA 13.0-compatible NVIDIA driver and CUDA 13.0 runtime libraries,
but not Git, CMake, Ninja, CUDA headers, `nvcc` or a C/C++ compiler.

---

# Short Build Version

```bash
export LLAMA_CPP_VERSION="v1.2.0"
export LLAMA_CPP_COMMIT="7b923e60af99239b876f33c192b736623ab573cf"
export CUDAARCHS="80-real;86-real;89-real;90-real;100a-real;120a-real"
export LLAMA_CPP_SOURCE="/workspace/llama.cpp"
export LLAMA_CPP_BUILD="/workspace/llama.cpp/build-cuda"
export LLAMA_CPP_PREFIX="/workspace/llama-cpp-dist"

cd /workspace
rm -rf "${LLAMA_CPP_SOURCE}" "${LLAMA_CPP_PREFIX}"

git clone --branch "${LLAMA_CPP_VERSION}" --depth 1 \
    https://github.com/ggml-org/llama.cpp.git \
    "${LLAMA_CPP_SOURCE}"

if [ "$(git -C "${LLAMA_CPP_SOURCE}" rev-parse HEAD)" != "${LLAMA_CPP_COMMIT}" ]; then
    echo "ERROR: ${LLAMA_CPP_VERSION} does not match ${LLAMA_CPP_COMMIT}" >&2
    exit 1
fi
git -C "${LLAMA_CPP_SOURCE}" checkout --detach "${LLAMA_CPP_COMMIT}"

cmake -S "${LLAMA_CPP_SOURCE}" -B "${LLAMA_CPP_BUILD}" -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_CUDA_ARCHITECTURES="${CUDAARCHS}" \
    -DCMAKE_INSTALL_PREFIX="${LLAMA_CPP_PREFIX}" \
    -DCMAKE_BUILD_WITH_INSTALL_RPATH=ON \
    -DCMAKE_INSTALL_RPATH='$ORIGIN/../lib;$ORIGIN' \
    -DGGML_CUDA=ON \
    -DGGML_NATIVE=OFF \
    -DBUILD_SHARED_LIBS=ON \
    -DLLAMA_BUILD_TESTS=OFF \
    -DLLAMA_BUILD_TOOLS=ON \
    -DLLAMA_TOOLS_INSTALL=ON \
    -DLLAMA_BUILD_EXAMPLES=ON \
    -DLLAMA_BUILD_SERVER=ON

cmake --build "${LLAMA_CPP_BUILD}" --config Release --parallel 16
cmake --install "${LLAMA_CPP_BUILD}" --config Release
```

---

# Short Verification Version

```bash
export LLAMA_CPP_PREFIX="/workspace/llama-cpp-dist"
export PATH="${LLAMA_CPP_PREFIX}/bin:${PATH}"
export LD_LIBRARY_PATH="${LLAMA_CPP_PREFIX}/lib:${LD_LIBRARY_PATH:-}"

llama-cli --version
llama-cli --list-devices

CUDA_SO=$(find "${LLAMA_CPP_PREFIX}" \
    -type f -name 'libggml-cuda.so*' -print -quit)
test -n "${CUDA_SO}"

for arch in sm_80 sm_86 sm_89 sm_90 sm_100a sm_120a; do
    cuobjdump --list-elf "${CUDA_SO}" | grep -q "${arch}" \
        && echo "OK ${arch}" \
        || exit 1
done
```

---

# Result

One pinned native `llama.cpp` build containing `llama-cli`, `llama-server`,
`llama-bench`, the shared libraries and native CUDA code for:

```text
SM80   -> Ampere data center
SM86   -> Ampere
SM89   -> Ada Lovelace
SM90   -> Hopper
SM100a -> Blackwell data center
SM120a -> Blackwell workstation/consumer
```
