This course is under development.

[ffmpeg documentation](https://ffmpeg.org/ffmpeg.html)

ffmpeg processing steps:

|     input    | component |    output    |
|--------------|-----------|--------------|
| input file   | demuxer   | encoded data |
| encoded data | decoder   | raw data     |
| raw data     | filter    | raw data     |
| raw data     | encoder   | encoded data |
| encoded data | muxer     | output file  |

~~~
input file
    |
    | demuxer
    |
encoded data
    | decoder
raw data
~~~

~~~
         demuxer           decoder        filter       encoder            muxer
input file ---> encoded data ---> raw data ---> raw data ---> encoded data ---> output file
~~~

~~~
# add '-hide_banner' to the following commands to omit basic info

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