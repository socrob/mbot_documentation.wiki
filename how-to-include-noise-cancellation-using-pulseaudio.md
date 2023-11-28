To reduce noise:

 - sudo nano /etc/pulse/default.pa
 - load-module module-echo-cancel (Add the following line anywhere on the file, but I recommend almost at the end where you will find a comment about Echo Cancellation stuff (~line 140))
 - pulseaudio -k (Reload PulseAudio)
 - go to sound settings, input and select the echo canceled option

To make this a default behavior:

 - load-module module-echo-cancel source_name=logitechsource
 - set-default-source logitechsource

Ref: https://askubuntu.com/questions/18958/realtime-noise-removal-with-pulseaudio