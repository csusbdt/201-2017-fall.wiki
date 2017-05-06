This course is under development.

[ffmpeg documentation](https://ffmpeg.org/ffmpeg.html)

ffmpeg processing steps:

~~~
input file ---> encoded data ---> raw data ---> raw data ---> encoded data ---> output file
            |                 |             |             |                 |
         demuxer           decoder        filter       encoder            muxer
~~~

ffmpeg command line:

~~~
ffmpeg [global options]                        \
       [input file 1 options] -i input_file_1  \
       [input file 2 options] -i input_file_2  \
       ... other input files                   \
       [output file options] output_file       \
       ... other output files                  \
~~~

Useful global options:

Global option `-hide_banner` suppresses the display of build settings.

Global option `-y` means overwrite output files without asking.


ffmpeg help system:

(Add `-hide_banner` to the following commands to omit basic info.)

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