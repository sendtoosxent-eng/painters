Put the hero background videos here, named exactly:
  hero-1.mp4  hero-2.mp4  hero-3.mp4  hero-4.mp4
(or change the names in CONFIG.heroSlides inside index.html)

Best settings for phones and Vercel:
  MP4, H.264, 1280x720, 8-15 seconds, no audio, under 4 MB each
Free compressor: HandBrake, or: ffmpeg -i in.mp4 -vf scale=1280:-2 -an -crf 28 -preset slow hero-1.mp4
