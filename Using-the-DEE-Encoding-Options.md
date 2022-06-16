> **DISCLAIMER:** The script <u>does not</u> provide a copy of the DEE encoder, only the compiled wrapper program. I do not claim to own a copy myself - I've simply added support for those who might have it.

> **NOTE:** DEE wrapper binaries are only included for **Windows** and **Linux** systems. I have not heard of a macOS version yet, although the Linux binary should *technically* work for both.

The DEE Encoder (AKA Dolby Encoding Engine) is an officially sanctioned command-line tool for encoding audio provided by Dolby. FFEncoder supports audio encoding with DEE and uses a custom-compiled version of [deew](https://github.com/pcroland/deew) to parse the parameters passed to the script; while the script is written in Python, you do not need Python installed to use the compiled wrapper.

I made a few changes to the XML templates used in `deew` based on recommendations from audio engineers. Otherwise, all credit goes to pcroland for writing the code (although I've contributed a bit).

To encode audio with DEE, use the following arguments for either the `Audio` or `Audio2` parameters:

| Codec                      | Argument              |
| -------------------------- | --------------------- |
| Dolby Digital Plus (E-AC3) | `dee_ddp`, `dee_eac3` |
| Dolby Digital (AC3)        | `dee_ac3`, `dee_dd`   |
| TrueHD                     | `dee_thd`             |

When a DEE option is selected, the audio is encoded in a separate process to speed things up - when both encodes are completed, the script multiplexes the audio back into the primary container for you. If the video encode finishes before the DEE audio, you must add it in yourself manually.


