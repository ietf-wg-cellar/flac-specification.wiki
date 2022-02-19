# Decoders

Name                                    | Programming language | License                | Container support   | Remarks
:---------------------------------------|:---------------------|:-----------------------|:--------------------|:-------------------------
[libFLAC](https://github.com/xiph/flac) | C and C++            | 3-clause BSD           | FLAC, OGG           | Reference implementation
[libavcodec](https://ffmpeg.org/)       | C                    | LGPL                   | FLAC, OGG, MKV, MP4 | 
[dr_flac](https://github.com/mackron/dr_libs) | C | public domain or MIT no attribution | FLAC, OGG, MP4      | Header-only library
[libfoxenflac](https://github.com/astoeckel/libfoxenflac) | C  | AGPL 3.0               | FLAC                | Focus on low resource usage, embedded use
[flac](https://github.com/mewkiz/flac)  | Go                   | Unlicense              | FLAC                |
[FLAC-library-Java](https://github.com/nayuki/FLAC-library-Java) | Java | GPL 3.0       | FLAC                |
[Claxon](https://github.com/ruuda/claxon)| Rust                | Apache 2.0             | FLAC, OGG, MP4      | No seeking support
[Symphonia](https://github.com/pdeljanov/Symphonia) | Rust     | MPL 2.0                | FLAC, OGG, MKV, MP4 |



# Decoder wrapper and language bindings

Name                                                | Wraps       | Programming language | License      | Remarks
:---------------------------------------------------|:------------|:---------------------|:-------------|:--------
[libsndfile](http://www.mega-nerd.com/libsndfile/)  | libFLAC     | C                    | LGPL         |
[avcpp](https://github.com/h4tr3d/avcpp)            | libavcodec  | C++                  | LGPL or BSD  |
[ExoPlayer](https://github.com/google/ExoPlayer)    | libFLAC     | Java (Android)       | Apache 2.0   |
[libflacjs](https://www.npmjs.com/package/libflacjs)| libFLAC     | Javascript/WASM      | MIT          |
[PyAV](https://github.com/PyAV-Org/PyAV)            | libavcodec  | Python               | 3-clause BSD |
[pyFLAC](https://github.com/sonos/pyFLAC/)          | libFLAC     | Python               | Apache 2.0   |
[pysndfile](https://pypi.org/project/pysndfile/)    | libFLAC     | Python               | LGPL         |
