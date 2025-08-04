How to measure LUFS with [ebur128](https://ffmpeg.org/ffmpeg-filters.html#ebur128-1):
`ffmpeg -nostats -i file:<file> -filter_complex ebur128 -f null -`

How to change LUFS with [loudnorm](https://ffmpeg.org/ffmpeg-filters.html#loudnorm):
`ffmpeg -i file:20230519-22:28-Catherine-AgADJQIAArWZQEc.ogg -af loudnorm=I=-23:LRA=1 test.opus`

Consider using [ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize/) or [speechnorm](https://ffmpeg.org/ffmpeg-all.html#Examples-73)
