# Pico-DSP-Garden

A C++ framework for audio DSP on the Raspberry Pi Pico 2 (RP2350) and Pico (RP2040). Wire up a PCM510x DAC, write an audio callback, and flash it from the Arduino IDE.

This is an older snapshot. The DSP library now lives on its own as [rpdsp](https://github.com/IC-Alchemy/rpdsp).

- **Two cores:** core 0 runs the audio callback, core 1 is free for sequencing and UI.
- **I2S out:** stereo to a PCM510x DAC, driven by PIO and DMA.
- **rpdsp:** header-only oscillators, filters, dynamics, reverb, envelopes and sequencing helpers, with no external dependencies.
- **pico_audio_i2s:** the PIO/DMA I2S driver from `pico-extras` (BSD-3-Clause).

## Hardware

A Pico 2, a PCM510x or compatible I2S DAC, and an audio output stage.

| Signal | GPIO |
|---|---|
| DATA | 15 |
| LRCK | 16 |
| BCLK | 17 |

Change the pins at the top of each sketch.

## Get started

```sh
git clone https://github.com/IC-Alchemy/Pico-DSP-Garden-Old.git
```

Copy or symlink `libraries/rpdsp` and `libraries/pico_audio_i2s` into your sketchbook's `libraries/` folder. Then open a sketch from `Examples/` with the board set to **Raspberry Pi Pico 2** on the earle-philhower arduino-pico core.

With arduino-cli you can skip the copy:

```sh
arduino-cli compile \
  --fqbn "rp2040:rp2040:rpipico2:flash=4194304_0,freq=200,opt=Optimize3,usbstack=picosdk" \
  --library libraries/rpdsp \
  --library libraries/pico_audio_i2s \
  Examples/SuperSaw
```

## The two-core pattern

```cpp
// Core 0: audio. Never blocks.
void loop() {
    audio_buffer_t *buf = take_audio_buffer(producer_pool, true);
    if (buf) {
        fill_audio_buffer(buf);
        give_audio_buffer(producer_pool, buf);
    }
}

// Core 1: everything else.
void loop1() {
    hypersaw.setFreq(rpdsp::midiNoteToHz(scale[note_index] + 48));
    note_index = (note_index + 1) % SCALE_LENGTH;
    delay(122);
}
```

## Examples

- **SuperSaw:** a seven-voice hypersaw playing a 32-step arpeggio at 48 kHz.
- **Oscillators:** 12 sine oscillators with LFO amplitude modulation.
- **SimpleOscillators:** a band-limited hard-sync saw with a slow timbre sweep.
- **TwoChannelOscillator:** a stereo sine tuned by four ADC sliders.

Notes on real-time rules, RP2350 tuning and the algorithm catalog are in `Docs/`.
