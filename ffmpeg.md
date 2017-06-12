## References

* [ffmpeg documentation](https://ffmpeg.org/ffmpeg.html)

## Processing steps

~~~
input file ---> encoded data ---> raw data ---> raw data ---> encoded data ---> output file
            |                 |             |             |                 |
         demuxer           decoder        filter       encoder            muxer
~~~

## Command line syntax

~~~
ffmpeg [global options]                        \
       [input file 0 options] -i input_file_0  \
       [input file 1 options] -i input_file_1  \
       ... other input files                   \
       [output file options] output_file       \
       ... other output files                  \
~~~

## Useful global options

Global option `-hide_banner` suppresses the display of build settings.

Global option `-y` means overwrite output files without asking.

## Help system

~~~
ffmpeg -filters         # display list of available filters
ffmpeg -h filter=fade   # display information about the filter named 'fade'

ffmpeg -formats         # display list of file formats
ffmpeg -h muxer=wav     # display information about the muxer named 'wav'
ffmpeg -h demuxer=wav   # display information about the demuxer named 'wav'

ffmpeg -codecs          # display list of available codecs
ffmpeg -decoders        # display list of available decoders
ffmpeg -encoders        # display list of available encoders
ffmpeg -h decoder=h264  # display information about the decoder named 'h264'
ffmpeg -h encoder=h264  # display information about the encoder named 'h264'
~~~

## Example of the map option

~~~
ffmpeg -i input.mov -i input.wav -map 0:v -map 1:a output.mov
~~~

## Controlling duration

Use `-t seconds` to limit duration.

In this course you will experiment with the generation of video.
You will create a sequence of raw video frames and feed them to an instance of ffmpeg,
which will compress them using mpeg4 encoding into a playable file.
Here is the command that we will use:

~~~
        stringstream cmd;
        cmd << "ffmpeg "           ;
        cmd << "-y "               ;
        cmd << "-hide_banner "     ;
        cmd << "-f rawvideo "      ;
        cmd << "-pix_fmt rgb24 "   ;
        cmd << "-s:v 720x480 "     ;
        cmd << "-r 60 "            ;
        cmd << "-i - "             ;
        cmd << "-pix_fmt yuv420p " ;  // to render with Quicktime
        cmd << "-vcodec mpeg4 "    ;
        cmd << "-an "              ;  // no audio
        cmd << "-q:v 5 "           ;  // quality level; 1 <= q <= 32
        cmd << "output.mp4"        ;
~~~

See [https://github.com/csusbdt/201-2017-fall/blob/master/gen_video.cpp].

