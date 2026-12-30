# Third-Party Notices

Runs Assistant is licensed under the GNU Affero General Public License v3.0
(see `LICENSE`). It is built with the open-source components listed below. This
file is included in the source repository and in the release zips.

## JUCE Framework 8.0.15

Copyright (c) Raw Material Software Limited.

JUCE is dual-licensed under the GNU Affero General Public License v3.0 and the
commercial JUCE 8 licence. Runs Assistant uses JUCE under the AGPLv3 option.

Source: https://github.com/juce-framework/JUCE
License: https://github.com/juce-framework/JUCE/blob/8.0.15/LICENSE.md

The JUCE modules bundle further third-party libraries under their own
licences (for example AudioUnitSDK under Apache-2.0, HarfBuzz, SheenBidi,
zlib, pnglib, jpeglib, FLAC, Ogg Vorbis and CHOC). The complete list and
licence locations are in `libs/JUCE/LICENSE.md` and the module headers in the
JUCE submodule.

## VST 3 SDK

Copyright (c) 2025 Steinberg Media Technologies GmbH.

Licensed under the MIT License. The SDK is bundled with JUCE at
`libs/JUCE/modules/juce_audio_processors_headless/format_types/VST3_SDK/`.

Source: https://github.com/steinbergmedia/vst3sdk

## clap-juce-extensions

Copyright 2019-2020, Paul Walker.

Licensed under the MIT License.

Source: https://github.com/free-audio/clap-juce-extensions

## CLAP

Copyright (c) 2021 Alexandre BIQUE.

Licensed under the MIT License.

Source: https://github.com/free-audio/clap

## clap-helpers

Copyright (c) 2021 Alexandre BIQUE.

Licensed under the MIT License.

Source: https://github.com/free-audio/clap-helpers

## MIT License (VST 3 SDK, clap-juce-extensions, CLAP, clap-helpers)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Development-only tools

`pluginval` (Tracktion) is used in CI to validate the built plug-ins and is
not distributed. CMake, the compilers and GitHub Actions are build tooling
only and are not distributed.
