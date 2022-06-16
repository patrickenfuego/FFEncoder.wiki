> **DISCLAIMER:** The script <u>does not</u> provide a copy of the DEE encoder, only the compiled wrapper program. I do not claim to own a copy myself - I've simply added support for those who might have it.

> **NOTE:** DEE wrapper binaries are only included for **Windows** and **Linux** systems. I have not heard of a macOS version yet, although the Linux binary should *technically* work for both.

The DEE Encoder (AKA Dolby Encoding Engine) is an officially sanctioned command-line tool for encoding Dolby audio streams. FFEncoder supports audio encoding with DEE and uses a custom-compiled version of [deew](https://github.com/pcroland/deew) to parse the parameters passed to the script; while the script is written in Python, you do not need Python installed to use the compiled wrapper.

I made a few changes to the XML templates used in `deew` based on recommendations from audio engineers. Otherwise, all credit goes to pcroland for writing the code (although I've contributed a bit to the repo).

To encode audio with DEE, use the following arguments for either the `Audio` or `Audio2` parameters:

> **NOTE:** If you do not choose a supported bitrate, audio encoding will fail without any error message as it's encoded as a separate process.

| Codec                                     | Argument              | Supported Bitrates                                                                                                                                                                       |
| ----------------------------------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dolby Digital Plus (E-AC3) 7.1            | `dee_ddp`, `dee_eac3` | 384, 448, 576, 640, 704, 768, 832, 896, 960, 1008, 1024, 1280, 1536, 1664                                                                                                                |
| Dolby Digital Plus (E-AC3) 5.1            | `dee_ddp`, `dee_eac3` | 192, 200, 208, 216, 224, 232, 240, 248, 256, 272, 288, 304, 320, 336, 352, 368, 384, 400, 448, 512, 576, 640, 704, 768, 832, 896, 960, 1008, 1024                                        |
| Dolby Digital Plus (E-AC3) 2.0 LtRt / 1.0 Mono | `dee_ddp`, `dee_eac3` | 96, 104, 112, 120, 128, 144, 160, 176, 192, 200, 208, 216, 224, 232, 240, 248, 256, 272, 288, 304, 320, 336, 352, 368, 384, 400, 448, 512, 576, 640, 704, 768, 832, 896, 960, 1008, 1024 |
| Dolby Digital (AC3) 5.1                   | `dee_ac3`, `dee_dd`   | 224, 256, 320, 384, 448, 512, 576, 640                                                                                                                                                   |
| Dolby Digital (AC3) 2.0 LtRt / 1.0 Mono       | `dee_ac3`, `dee_dd`   | 96, 112, 128, 160, 192, 224, 256, 320, 384, 448, 512, 576, 640                                                                                                                           |
| TrueHD                                    | `dee_thd`             | Variable                                                                                                                                                                                 |

When a DEE option is selected, the audio is encoded in a separate process to improve speed - when both encodes are completed, the script multiplexes the audio back into the primary container for you. If the video encode finishes before the DEE audio, you must add it in yourself manually.


