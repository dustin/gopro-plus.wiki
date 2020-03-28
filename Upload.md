In the most simple case, uploading a single file (jpg, mp4, etc...) to GoPro Plus looks like this:

[[https://github.com/dustin/gopro-plus/blob/master/upload.png|alt=upload sequence]]

Note that a single `medium` may have multiple files associated with it.  The most obvious example is a time lapse or burst sequence, but you can also have multi-part video segments, etc...  In those case, the derivative is registered with multiple files, and each file gets its own upload (which, in turn, has multiple parts).