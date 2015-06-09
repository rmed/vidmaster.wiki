A complete and functional example of a video script.

```
// Source clip definitions
#do define
name = screen
type = video
source = /home/rafa/Videos/gultalks/abril_15/android/android_wear_screen.mp4
hasaudio = 0
#end

#do define
name = speaker
type = video
source = /home/rafa/Videos/gultalks/abril_15/android/android_wear_speaker.mp4
hasaudio = 0
#end

#do define
name = speaker_audio
type = audio
source = /home/rafa/Videos/gultalks/abril_15/android/wear.mp3
#end

// Sync speaker video and audio
#do subclip
clip = speaker
start = 00:03:17
end = 01:18:51
out = speaker
#end

#do subclip
clip = speaker_audio
start = 00:03:09
out = speaker_audio
#end

#do setaudio
clip = speaker
audio = speaker_audio
out = speaker
#end

// Sync screen and speaker
#do subclip
clip = screen
start = 00:00:11
end = 01:15:34
out = screen
#end

// Resizing and positioning
#do resize
clip = speaker
height = 175
width = 311
out = speaker
#end

#do position
clip = speaker
x = 965
y = 491
out = speaker
#end

#do resize
clip = screen
height = 720
width = 960
out = screen
#end

#do position
clip = screen
x = 0
y = 0
out = screen
#end

// Static images
#do define
name = gul_logo
type = image
source = /home/rafa/Videos/gultalks/membrete_gul_blanco.png
duration_from = screen
#end

#do position
clip = gul_logo
x = 1031
y = 30
out = gul_logo
#end

#do define
name = bg
type = image
source = /home/rafa/Videos/gultalks/bg.png
duration_from = screen
#end

// Create composition
#do composition
clips = bg screen speaker gul_logo
out = final

height = 720
width = 1280
#end

// Export video
#do export
clip = final
out = /tmp/test.mp4
fps = 30
codec = libx264
#end
```