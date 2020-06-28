Welcome to the ytdash wiki!

Examples:

To play a single video with id lrX6ktLg8WQ, these are all equivalent:
- ytdash "https://www.youtube.com/watch?v=lrX6ktLg8WQ" or
- ytdash "//youtube.com/watch?v=lrX6ktLg8WQ" or
- ytdash "https://youtu.be/lrX6ktLg8WQ" or
- ytdash "lrX6ktLg8WQ"

To search for live videos that match the term "live+news" and return a max of 5 results to choose from:

- ytdash -s live+news

To search for live videos in a particular channel URL and return a max of 10 results to choose from, these are all equivalent:

- ytdash "https://www.youtube.com/channel/UCqUowrZdd95X_L7prqCd22Q" -s -maxresults 10
- ytdash "//youtube.com/channel/UCqUowrZdd95X_L7prqCd22Q" -s -maxresults 10
- ytdash "https://www.youtube.com/user/skynews" -s -maxresults 10

Extreme example:

To play first 5 live videos if found in a particular channel one by one with a max height of 720, max FPS of 30, using a max bandwidth of 400 kB/s, with a time offset of 30 minutes ago and with bandwidth adaptative mode disabled:

- ytdash "https://www.youtube.com/channel/UCSyg9cb3Iq-NtlbxqNB9wGw" -s -f -maxresults 5 -offset 30m -maxfps 30 -maxheight 720 -maxband 400

That will ignore all qualities of the video/s above the first lowest limit reached and play the maximum quality left in fixed mode (the selected quality will be not switched to a lower one even if delays or bandwidth drops are detected.)

Non-live videos:

It is possible to play some non-live non-restricted public videos but that is not a priority for this project and there are many others, more complete and mature tools to do it, however, the connection errors handling and reconnecting (infinite retry)  development needed for the live streams can be an advantage for long videos, these may be better handled than playing them  with a player that uses ffmpeg, with it is more difficult to pass/have complex http options/errors, like long reconnect tries, because the C Curl library used here has more polished and mature code to deal specifically with http/s, and ffmpeg is used just as a muxer/demuxer.

Recommended and default player is mpv >=0.28 but any player that can play from pipe should work, configured correctly.

MPV player tips: Shift + I keys to see video and audio live details, "q" to close the player, "m" to mute, "/" and "*" for volume control.

Recommended ffmpeg >=4.0 ( or better the tiny specific ffmpeg x86_64 build from this repo.)
