# FLAC playback hard- and software

- There is a quite extensive list of hardware vendors selling devices capable of playing back FLAC files [at the homepage of the FLAC project](https://xiph.org/flac/links.html).
- For a (non-exhaustive) list of playback hardware and software tested against [this set of FLAC test files](https://github.com/ietf-wg-cellar/flac-test-files) see [this page at the Hydrogenaud.io wiki](https://wiki.hydrogenaud.io/index.php?title=FLAC_decoder_testbench).
- For of a list of web browsers capable of playing FLAC files, see [caniuse](https://caniuse.com/flac).
- As the list of devices and software would grow too large, the rest of this page only deals with decoder libraries, library wrappers, encoders and analysis tools.

# Operating systems with FLAC supporting libraries built-in

Name of library/SDK    | Operating system                    | Remarks
:----------------------|:------------------------------------|:-----------------------
Media Foundation       | Windows 10 and later, XBox          | Encoding and decoding, [details](https://docs.microsoft.com/en-us/windows/win32/medfound/audio-subtype-guids)
Core Audio             | MacOS 10.15+, iOS 13+, others       | Encoding and decoding, [details](https://developer.apple.com/documentation/coremedia/cmformatdescription/mediasubtype/3242056-flac/)
MediaPlayer<br/>MediaCodec<br/>MediaExtractor<br/>MediaRecorder<br/>ExoPlayer | Android | Decoding since 3.1, encoding since 4.1, FLAC-in-MP4 since 10, [details](https://developer.android.com/guide/topics/media/media-formats)
libAudio               | SerenityOS                          | Decoding only, open-source implementation (BSD), [details](https://github.com/SerenityOS/serenity/blob/master/Userland/Libraries/LibAudio/FlacLoader.cpp)

# FLAC decoding libraries

Name                                    | Programming language | License                | Container support   | Remarks
:---------------------------------------|:---------------------|:-----------------------|:--------------------|:-------------------------
[libFLAC](https://github.com/xiph/flac) | C and C++            | 3-clause BSD           | FLAC, OGG           | Reference implementation
[libavcodec](https://ffmpeg.org/)       | C                    | LGPL                   | FLAC, OGG, MKV, MP4 | 
[dr_flac](https://github.com/mackron/dr_libs) | C | public domain or MIT no attribution | FLAC, OGG           | Header-only library
[libfoxenflac](https://github.com/astoeckel/libfoxenflac) | C  | GPL 2.0                | FLAC                | Focus on low resource usage, embedded use
[flac](https://github.com/mewkiz/flac)  | Go                   | Unlicense              | FLAC                |
[FLAC-library-Java](https://github.com/nayuki/FLAC-library-Java) | Java | GPL 3.0       | FLAC                |
[Claxon](https://github.com/ruuda/claxon)| Rust                | Apache 2.0             | FLAC, OGG, MP4      | No seeking support
[Symphonia](https://github.com/pdeljanov/Symphonia) | Rust     | MPL 2.0                | FLAC, OGG, MKV, MP4 |

# FLAC encoder implementations

Name                                    | Programming language | License        | Container support   | Remarks                  | Limitations
:---------------------------------------|:---------------------|:---------------|:--------------------|:-------------------------|:------
[libFLAC](https://github.com/xiph/flac) | C and C++            | 3-clause BSD   | FLAC, OGG           | Reference implementation | <ul><li>Produces only fixed blocksize streams<li>Using rice escape code is implemented but disabled</ul>
[libavcodec](https://ffmpeg.org/)       | C                    | LGPL           | FLAC, OGG, MKV, MP4 | Based on libflake        | <ul><li>Produces only fixed blocksize streams<li>Using rice escape code is not implemented<li>Does not mix verbatim, fixed predictor and linear predictor subframes in a stream</ul>
[libflake](http://flake-enc.sourceforge.net/) | C              | LGPL           | FLAC                | First implementation of variable blocksize encoding, partly merged into libavcodec, development has stalled | <ul><li>At most 24 bits per sample<li>Using rice escape code is not implemented<li>Sample rate limited to 655350Hz<li>Does not mix verbatim, fixed predictor and linear predictor subframes in a stream</ul>
[FLAC-library-Java](https://www.nayuki.io/page/flac-library-java) | Java | GPL  | FLAC                |                          | <ul><li>Rather slow</ul>
[FLACCL](https://github.com/gchudov/cuetools.net) | C#         | GPL            | FLAC                | Not a library, uses OpenCL acceleration | Not yet checked

# FLAC library wrappers and language bindings

This is a non-exhaustive list of wrappers available for libraries capable of decoding and/or encoding from/to FLAC.

Name                                                | Wraps       | Programming language | License      | Remarks
:---------------------------------------------------|:------------|:---------------------|:-------------|:--------
[libsndfile](http://www.mega-nerd.com/libsndfile/)  | libFLAC     | C                    | LGPL         |
[avcpp](https://github.com/h4tr3d/avcpp)            | libavcodec  | C++                  | LGPL or BSD  |
[flac](https://hackage.haskell.org/package/flac)    | libFLAC     | Haskell              | 3-clause BSD |
[hsndfile](https://hackage.haskell.org/package/hsndfile) | libFLAC | Haskell             | LGPL         | wraps libFLAC through libsndfile
[ExoPlayer](https://github.com/google/ExoPlayer)    | libFLAC     | Java (Android)       | Apache 2.0   |
[Klipspringer FLAC library](https://klipspringer.avadeaux.net/guide/flac-decoding/) | libFLAC| Java| GPL| 
[libflacjs](https://www.npmjs.com/package/libflacjs)| libFLAC     | Javascript/WASM      | MIT          |
[libsndfile](https://juliahub.com/ui/Packages/LibSndFile/yIqel/2.4.0?page=0) | libFLAC | Julia | MIT    | wraps libFLAC through libsndfile
[audioread](https://nl.mathworks.com/help/matlab/ref/audiowrite.html) and [audiowrite](https://www.mathworks.com/help/matlab/ref/audiowrite.html) | libFLAC | MATLAB | N/A |
[PyAV](https://github.com/PyAV-Org/PyAV)            | libavcodec  | Python               | 3-clause BSD |
[pyFLAC](https://github.com/sonos/pyFLAC/)          | libFLAC     | Python               | Apache 2.0   |
[pysndfile](https://pypi.org/project/pysndfile/)    | libFLAC     | Python               | LGPL         | wraps libFLAC through libsndfile
[pyminiaudio](https://pypi.org/project/miniaudio/)  | dr_flac     | Python               | MIT          | decoding only 
[libvlc](https://wiki.videolan.org/LibVLC/)         | libFLAC or libavcodec | [C++, C#, Swift, Java, Python, Rust, Go](https://www.videolan.org/vlc/libvlc.html) | LGPL |

# ICs or bare-metal capable FLAC decoder implementations

Name                                                           | Remarks
:--------------------------------------------------------------|:---------------------
[libfoxenflac](https://github.com/astoeckel/libfoxenflac)      | C library capable of running on bare-metal (no runtime necessary)
[ESP8266Audio](https://github.com/earlephilhower/ESP8266Audio) | Library for ESP8266, ESP32 and RP2040 chips
[VS1053 and VS1063](https://www.vlsi.fi/en/products.html)      | FLAC decoder IC. 1053 with software plugin, 1063 without modification



# FLAC analysis tools

* [`flac`](https://github.com/xiph/flac), tool usually bundled with libFLAC to encode from and decode to uncompressed file formats like WAV and AIFF. It also has an analysis mode to represent a FLAC file in human-readable form
* [`metaflac`](https://github.com/xiph/flac), tool usually bundled with libFLAC to view and modify the file-level metadata of FLAC files
* [`fq`](https://github.com/wader/fq), tool to help analyse a FLAC file (among other file formats) by representing it in human-readable form
* [`flac.tcl`](https://github.com/wader/flac.tcl), tool that decodes a FLAC file with a very verbose human-readable analysis of it
