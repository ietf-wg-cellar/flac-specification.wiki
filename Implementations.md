# FLAC playback hard- and software

For a (non-exhaustive) list of playback hardware and software tested against [this set of FLAC test files](https://github.com/ietf-wg-cellar/flac-test-files) see [this page at the Hydrogenaud.io wiki](https://wiki.hydrogenaud.io/index.php?title=FLAC_decoder_testbench).

# FLAC decoding libraries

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

# FLAC decoding library wrappers and language bindings

This is a non-exhaustive list of wrappers available for the libraries listed in the previous section.

Name                                                | Wraps       | Programming language | License      | Remarks
:---------------------------------------------------|:------------|:---------------------|:-------------|:--------
[libsndfile](http://www.mega-nerd.com/libsndfile/)  | libFLAC     | C                    | LGPL         |
[avcpp](https://github.com/h4tr3d/avcpp)            | libavcodec  | C++                  | LGPL or BSD  |
[ExoPlayer](https://github.com/google/ExoPlayer)    | libFLAC     | Java (Android)       | Apache 2.0   |
[libflacjs](https://www.npmjs.com/package/libflacjs)| libFLAC     | Javascript/WASM      | MIT          |
[PyAV](https://github.com/PyAV-Org/PyAV)            | libavcodec  | Python               | 3-clause BSD |
[pyFLAC](https://github.com/sonos/pyFLAC/)          | libFLAC     | Python               | Apache 2.0   |
[pysndfile](https://pypi.org/project/pysndfile/)    | libFLAC     | Python               | LGPL         |

# FLAC encoding libraries

Name                                    | Programming language | License        | Container support   | Remarks                  | Limitations
:---------------------------------------|:---------------------|:---------------|:--------------------|:-------------------------|:------
[libFLAC](https://github.com/xiph/flac) | C and C++            | 3-clause BSD   | FLAC, OGG           | Reference implementation | <ul><li>At most 24 bits per sample<li>Produces only fixed blocksize streams<li>Using rice escape code is implemented but disabled<li>Sample rate limited to 655350Hz</ul>
[libavcodec](https://ffmpeg.org/)       | C                    | LGPL           | FLAC, OGG, MKV, MP4 | Based on libflake        | <ul><li>At most 24 bits per sample<li>Produces only fixed blocksize streams<li>Using rice escape code is not implemented<li>Sample rate limited to 655350Hz<li>Does not mix verbatim, fixed predictor and linear predictor subframes in a stream</ul>
[libflake](http://flake-enc.sourceforge.net/) | C              | LGPL           | FLAC                | First implementation of variable blocksize encoding, partly merged into libavcodec, development has stalled | <ul><li>At most 24 bits per sample<li>Using rice escape code is not implemented<li>Sample rate limited to 655350Hz<li>Does not mix verbatim, fixed predictor and linear predictor subframes in a stream</ul>

# FLAC analysis tools

* [`flac`](https://github.com/xiph/flac), tool usually bundled with libFLAC to encode from and decode to uncompressed file formats like WAV and AIFF. It also has an analysis mode to represent a FLAC file in human-readable form
* [`metaflac`](https://github.com/xiph/flac), tool usually bundled with libFLAC to view and modify the file-level metadata of FLAC files
* [`fq`](https://github.com/wader/fq), tool to help analyse a FLAC file (among other file formats) by representing it in human-readable form
* [`flac.tcl`](https://github.com/wader/flac.tcl), tool that decodes a FLAC file with a very verbose human-readable analysis of it
