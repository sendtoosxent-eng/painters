Put gallery photos and short videos in this folder, then list them in CONFIG.gallery inside index.html.

Example photo:  { title: "Living room, Kampala", cat: "Interior", type: "image", src: "gallery/living-room.jpg", thumb: "gallery/living-room-sm.jpg" }
Example video:  { title: "Exterior repaint, Wakiso", cat: "Exterior", type: "video", src: "gallery/wakiso.mp4", thumb: "gallery/wakiso-cover.jpg" }

Tips for fast loading on mobile data:
  Photos: JPG or WebP, about 1600px wide (under 300 KB), plus an optional 600px "thumb".
  Videos: MP4 (H.264), 720p, under 10 seconds, under 4 MB, with a cover image as "thumb".
"cat" can be any name; filter buttons are created automatically.
