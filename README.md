# DIMENSION / 5

**Wider space. Anchored center. Analog-inspired motion.**

Dimension5 is a BBD-inspired stereo enhancer and spatial modulation instrument. Drawing on the classic Dimension chorus concept, it combines opposed delay modulation, cross-inverted wet summing and mid/side processing to create width and depth without relying on conspicuous cyclic pitch movement.

A compact, portable C99 DSP core powers a native VST3 plugin, a WebAssembly audio laboratory and an STM32H562-oriented embedded integration. The aim is a practical spatial instrument for guitars, vocals, keyboards, synthesizers and stereo mixes — with measurable behavior and explicit control over the stereo image.

[![Build and validation](https://github.com/ovelhaaa/Dimension5/actions/workflows/ci.yml/badge.svg)](https://github.com/ovelhaaa/Dimension5/actions/workflows/ci.yml)
[![Web demo](https://github.com/ovelhaaa/Dimension5/actions/workflows/deploy-web.yml/badge.svg)](https://github.com/ovelhaaa/Dimension5/actions/workflows/deploy-web.yml)
![C99](https://img.shields.io/badge/DSP-C99-555555)
![VST3](https://img.shields.io/badge/format-VST3-F36B2B)
![STM32](https://img.shields.io/badge/target-STM32H562-555555)
![WebAssembly](https://img.shields.io/badge/audio-WebAssembly-654ff0)

<p align="center">
  <img src="docs/snapshots/ui212/01_closed_minimum.png" width="780" alt="Dimension5 native plugin, UI 2.1.2 closed advanced panel">
</p>

*Actual plugin development snapshot, not a concept rendering.*

**[Explore the web demo](https://ovelhaaa.github.io/Dimension5/)** ·
[Windows VST3 build artifacts](https://github.com/ovelhaaa/Dimension5/actions/workflows/ci.yml) ·
[DSP architecture](docs/architecture.md) ·
[Embedded integration](platform/stm32h562/README_STM32H562.md)

> **Development status:** active DSP and plugin prototype. The shared C core, VST3 wrapper, web application and native validation tools are implemented. Physical STM32 realtime qualification, broad DAW compatibility and formal listening evaluation remain separate tasks. Dimension5 is an independent, inspired design, not an official Roland/BOSS product or a circuit-exact clone.

---

## Space rather than obvious chorus

The design explores how short, opposed modulation and a controlled side field can add a sense of size while retaining a recognizable central image.

| Musical territory | How Dimension5 approaches it |
| --- | --- |
| **Subtle depth** | Complementary motion and cross-inverted wet summing create a diffuse stereo impression. |
| **Stereo expansion** | Mid/side reconstruction and Width scaling from 0–200% let the user control the resulting image. |
| **Anchored low end** | Bass Focus reduces low-frequency side energy, with a selectable cutoff up to 400 Hz. |
| **Analog-inspired character** | Companding, filtering, gentle nonlinearity and clock-dependent BBD-inspired temporal/spectral behavior. |
| **Sound design** | Four factory modes plus Custom mode expose progressively different delay/modulation relationships and deeper DSP tuning. |

These are design goals, not guarantees of mono compatibility or an unchanged center under every source, width setting and mix. The stereo monitor makes those trade-offs visible.

## Four starting modes

The documented mode table defines four combinations of delay and modulation depth:

| Mode | Base delay | Modulation depth |
| --- | ---: | ---: |
| I | 7.0 ms | 0.9 ms |
| II | 8.5 ms | 1.4 ms |
| III | 10.0 ms | 1.8 ms |
| IV | 11.5 ms | 2.4 ms |

Start with Mode I for restrained motion or explore III and IV for larger excursions. Custom mode opens the underlying delay, modulation and analog-inspired parameters. The spatial controls remain available independently of the factory mode.

## A stereo instrument with an honest monitor

The native VST3 interface separates everyday musical controls from advanced DSP tuning. Mode, factory presets, Input, Output, Width, Mix and Bypass are complemented by A/B comparison, Bass Focus, BBD Character and stereo monitoring.

<table>
<tr>
<td width="50%"><img src="docs/snapshots/ui21/05_field_mode.png" alt="Field monitor"></td>
<td width="50%"><img src="docs/snapshots/ui21/06_vector_mode.png" alt="Vector monitor"></td>
</tr>
<tr>
<td align="center"><strong>FIELD</strong> — stereo distribution</td>
<td align="center"><strong>VECTOR</strong> — stereo geometry</td>
</tr>
<tr>
<td><img src="docs/snapshots/ui21/07_delta_mode.png" alt="Input and output comparison"></td>
<td><img src="docs/snapshots/ui212/03_open_standard.png" alt="Advanced DSP controls"></td>
</tr>
<tr>
<td align="center"><strong>DELTA</strong> — input/output comparison</td>
<td align="center"><strong>ADVANCED</strong> — deeper sound shaping</td>
</tr>
</table>

*Versioned UI 2.1/2.1.2 development captures. The JUCE overlay is retained in accordance with the framework's licensing requirements.*

The monitor derives its metrics from actual audio:

- **Correlation:** indicates the relationship between left and right, without equating negative correlation alone with audible cancellation.
- **Mono sum:** estimates attenuation when the stereo signal is summed.
- **Stereo Delta:** compares input and output side-to-mid energy.
- **Validity states:** silence, mono, side-only and single-channel cases are handled explicitly rather than displaying invented values.

Display-only gain is applied equally to both axes; in DELTA, the input and output share the same visual gain. The monitor does not alter audio gain.

See the [metric definitions and validity rules](docs/ui_metrics.md), [plugin documentation](plugin/README.md) and [JUCE licensing note](docs/juce_watermark.md).

## Try it in the browser

**[Open Dimension5 Web](https://ovelhaaa.github.io/Dimension5/)**

Load a local audio file and explore the four modes and stereo controls. The web frontend handles audio routing, parameters and UI; processing uses the actual portable C core compiled with Emscripten.

The web application includes an AudioWorklet implementation and is a core experimentation environment, not necessarily identical to every native-plugin feature. Browser audio behavior depends on the device, permissions, scheduling and a successful Pages deployment.

## Engineering the dimension

### Shared core, three integration paths

```mermaid
flowchart TB
    CORE["dimension5_core · C99"]
    CORE --> NATIVE["JUCE 8 / VST3"]
    CORE --> WEB["Emscripten / WASM"]
    CORE --> MCU["STM32H562 integration"]
    CORE --> TEST["Native validation / WAV tools"]
    NATIVE --> UI["Stereo monitor / host state"]
    WEB --> AW["WebAudio / AudioWorklet"]
    MCU -.-> DMA["SAI / I2S / DMA / codec"]
```

The portable core has no dependency on JUCE, browser APIs or STM32 HAL. Its caller owns the DSP instance, audio buffers and synchronization. Native and WASM hosts share source code, not a blanket promise of bit-identical output under different build flags or automation schedules.

### Conceptual signal flow

```mermaid
flowchart LR
    IN["Stereo input"] --> TRIM["Input trim"]
    TRIM --> HP["Wet HPF / compander"]
    HP --> DEL["Opposed modulated delays"]
    DEL --> BBD["BBD character / filtering"]
    BBD --> EXP["Color / expansion"]
    EXP --> MAT["Cross-inverted wet matrix"]
    TRIM --> MAT
    MAT --> MS["Mid / Side"]
    MS --> BF["Bass Focus / Width"]
    BF --> OUT["Reconstruction / stereo output"]
    MOD["Clock-aware modulation"] -.-> DEL
    MOD -.-> BBD
```

*Conceptual diagram of the main processing stages. The source defines the exact filters, gains, smoothers and limiter behavior.*

### Spatial Engine 2.0

The spatial layer reconstructs the signal in mid/side coordinates, scales the side field and controls its low-frequency content. Width is distinct from the legacy wet-matrix width parameter. Bass Focus is intended to improve control of low-end stereo dispersion, not to guarantee perfect mono compatibility for arbitrary signals.

### BBD Character Engine

The BBD-inspired model uses the physical clock-delay relationship for a 1024-stage reference device:

```text
delay_seconds = 512 / clock_hz
clock_hz = 512000 / delay_ms
```

Rather than simulating individual charge-transfer events, Dimension5 uses a baseband equivalent model incorporating curved LFO turnaround, a small transport-lag approximation and clock-dependent spectral dispersion.

The model separates physically motivated equations from heuristic musical approximations. It is not a transistor-level, bucket-by-bucket or calibrated device emulation.

With BBD Character at 0%, the additional character layer is bypassed; the documented Phase A.4 comparisons recovered bit-exact audio against the frozen neutral reference on the tested configurations.

[Architecture, equations and validation](docs/architecture.md) · [DSP implementation](src/dimension_dsp.c) · [Public API](src/dimension_dsp.h) · [Clock model](src/dimension_bbd_clock.h)

## Designed for constrained hardware

| Core property | Reference configuration |
| --- | --- |
| Embedded target | STM32H562 / Cortex-M33 |
| Processing | Planar stereo float32, portable C99 |
| Validated sample rates | 44.1, 48 and 96 kHz |
| Default sample rate | 48 kHz |
| Recommended processing chunk | 32 stereo frames |
| Maximum frames per core call | 64 |
| Delay storage | 2 × 2,048 float samples |
| Memory ownership | Caller-owned DSP state; no dynamic allocation by the core |

The [benchmark report](bench/README_BENCH.md) records a 16,640-byte DSP instance for the documented build. Exact struct size can depend on ABI and alignment. At 48 kHz, 32-frame chunks, the reported desktop benchmark measured 473.7 ns/sample at neutral BBD Character and 577.6 ns/sample at 50% character (about 2.27% and 2.77% of one host CPU core's realtime budget).

These are host results, not STM32 measurements. The M33 cycle figures in the benchmark document are analytical projections and should not be used as established MCU utilization. The hardware path still requires codec integration, DMA timing, buffer/cache management and on-target DWT or GPIO instrumentation.

## Measured spatial and temporal behavior

The project preserves deterministic audio fixtures, spectral analyses, clock traces, numerical comparisons and explicit acceptance criteria.

| Documented Phase A.4 result | Evidence |
| --- | --- |
| **Neutral character** | Bit-exact identity to frozen reference e153da5 at 0% character, across the tested modes, rates and blocks. |
| **Host segmentation** | Zero sample differences across host chunks of 64–1,024 frames in the documented fixture. |
| **Core block invariance** | Maximum sample difference 1.267 × 10⁻⁶ across the tested core blocks (1, 7, 16, 32 and 64 frames). |
| **Clock accuracy** | Steady-state relative error ≤ 0.0007%; automation peak error ≤ 0.0995% versus the physical reference equation. |
| **Spectral characterization** | No newly introduced foldover components above -55 dBc in the specified carrier/rate scan relative to baseline. |
| **Validator robustness** | 24/24 deliberately introduced negative cases rejected by spectral/summary validation tools. |
| **Native portability** | 5/5 CTest passes and zero warnings in the documented strict GCC/Clang campaign. |

The results belong to the particular source revisions, test signals and configurations described in the [Phase A.4 technical validation matrix](docs/architecture.md#7-phase-a4-technical-validation-reliability--sign-off). They do not guarantee universal absence of aliasing, perceptual transparency or sonic superiority. Formal listening remains pending; the audio boundary jump metric is explicitly not measured in that report.

<p align="center">
  <img src="docs/spectral/clock_accuracy_instantaneous.png" width="700" alt="Documented instantaneous BBD clock accuracy analysis">
</p>

*Archived clock validation plot.*

CI builds and tests native GCC/Clang with sanitizer options, produces WAV and spectral artifacts, builds the web application, and builds the Windows VST3 wrapper with JUCE 8.0.6. See the [workflow](.github/workflows/ci.yml) for the exact checks.

## Build and experiment

```bash
git clone https://github.com/ovelhaaa/Dimension5.git
cd Dimension5
```

### 1. Native DSP and regression suite

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

For host hardening with a supported sanitizer toolchain:

```bash
cmake -S . -B build-asan -DDIMENSION5_ENABLE_ASAN=ON -DDIMENSION5_ENABLE_UBSAN=ON
cmake --build build-asan --parallel
ctest --test-dir build-asan --output-on-failure
```

Fast math is off by default. Enable it only intentionally and revalidate numerical and musical behavior. For strict CI-equivalent analysis, install the Python packages in [tools/requirements-validation.txt](tools/requirements-validation.txt) and configure with `DIMENSION5_STRICT_CI=ON`.

### 2. Native VST3 plugin

The JUCE wrapper is optional so core and web development do not require JUCE.

```bash
cmake -S . -B build-plugin -DDIMENSION5_BUILD_JUCE_PLUGIN=ON -DDIMENSION5_JUCE_DIR=/path/to/JUCE -DCMAKE_BUILD_TYPE=Release
cmake --build build-plugin --config Release --parallel
ctest --test-dir build-plugin -C Release --output-on-failure
```

Use a compatible JUCE checkout (the CI pins 8.0.6) and platform toolchain. Windows VST3 bundles are uploaded as `dimension5-vst3-windows` by the [CI workflow](https://github.com/ovelhaaa/Dimension5/actions/workflows/ci.yml) when successful; retention and availability depend on the run. The current plugin CMake target specifies VST3 only. AU, Standalone and other formats are not advertised as shipped.

### 3. WebAssembly

Install Node.js 18+ (CI uses Node 20), npm and activate the Emscripten SDK:

```bash
cd web
npm ci
npm run build:wasm
npm run dev
```

For a production bundle, run `npm run build`. The output is staged by the [Pages deployment workflow](.github/workflows/deploy-web.yml).

### 4. Render and listen

Generate deterministic mode WAVs:

```bash
cmake --build build --target dimension5_offline_render
./build/dimension5_offline_render out
```

Outputs include `out/dimension5_mode1.wav` through `dimension5_mode4.wav`. For advanced spectral analysis, use the renderer's `--spectral` option and follow the analysis commands in the CI workflow.

Run `./build/dimension5_bench` for local throughput measurements. Adjust executable paths for Windows and multi-configuration builds.

### 5. Integrate on STM32

Use the [platform example and checklist](platform/stm32h562/README_STM32H562.md) to implement the hardware boundary. The core is not a complete CubeMX project or flashed board-specific product.

A minimal processing pattern:

```c
#include "dimension_dsp.h"

static DimensionDSP effect;

void prepare(void) {
    Dimension_Init(&effect, 48000.0f);
    Dimension_SetMode(&effect, DIMENSION_MODE_I);
}

void process(const float* inL, const float* inR,
             float* outL, float* outR, uint32_t frames) {
    /* Caller supplies no more than DIMENSION_MAX_BLOCK_SIZE frames. */
    Dimension_ProcessBlock(&effect, inL, inR, outL, outR, frames);
}
```

Split larger DMA or host buffers into supported chunks before calling the core. Keep HAL, conversion, DMA/cache management and thread synchronization in the platform layer.

## Repository map

| Location | Purpose |
| --- | --- |
| [src](src) | Portable core, parameters, BBD model and WASM bridge |
| [plugin](plugin) | JUCE VST3 integration, UI and host behavior |
| [web](web) | Vite / WebAudio / WASM laboratory |
| [platform/stm32h562](platform/stm32h562) | Embedded integration example |
| [tests](tests) | Numerical, wrapper, plugin and baseline regressions |
| [tools](tools) | WAV generation and spectral/clock validation |
| [bench](bench) | DSP performance tools and documented host measurements |
| [docs](docs) | Architecture, snapshots, plots and research evidence |

## Direction

The immediate priorities are musical listening across realistic sources, native host qualification, refinement of the spatial workflow and physical STM32H562 timing. Dimension5 is the canonical development repository; the earlier dimensionH5 project is retained as migration context. See [migration guidance](docs/MIGRATION_FROM_DIMENSIONH5.md).

## License

No project-wide license file is currently present. Public access does not itself grant redistribution or reuse rights. JUCE and other third-party components retain their respective terms; an explicit project license remains an author decision.

---

**Dimension5** is an independent audio DSP project by [Alexandre Lunelli da Silva](https://github.com/ovelhaaa), Brazil.

Built for exploring spatial motion, analog-inspired character and accessible embedded audio. Technical discussion, musical feedback and reproducible bug reports are welcome through [GitHub Issues](https://github.com/ovelhaaa/Dimension5/issues).
