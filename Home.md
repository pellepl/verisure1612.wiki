### Display connection
[rpi display - connecting](https://www.raspberrypi.org/blog/the-eagerly-awaited-raspberry-pi-display/)

### Display - flip upsidedown

```
# sudo nano /boot/config.txt
```
add
```
lcd_rotate=2
```

### Not able to SSH to PI

```
# sudo rm /etc/ssh/ssh_host_*
# sudo dpkg-reconfigure openssh-server
```

### DNS
```
# sudo nano /etc/resolv.conf
```

127.0.0.1 -> 8.8.8.8

### Computer speech
```
# sudo apt-get install libttspico-utils 
# pico2wave -w test.wav -l=en-GB "I'm sorry, Dave. I cannot do that."
# aplay test.wav 
# --- supported languages pico: en-US, en-GB, de-DE, es-ES, fr-FR. it-IT
```

### Setup Snowball MIC in ALSA
```
https://wolfpaulus.com/journal/embedded/raspberrypi2-sr/
example model
http://www.speech.cs.cmu.edu/tools/product/1481552354_32667/
add to command line: -adcdev plughw:0 -nfft 512 -inmic yes -agc max
Example line:
pocketsphinx_continuous -hmm /usr/local/share/pocketsphinx/model/en-us/en-us -lm 4871.lm -dict 4871.dic -samprate 16000 -inmic yes -adcdev plughw:0 -nfft 512 -logfn /dev/null
```

### Performance difference Pi2B and Pi3
```
Performance difference Pi2B and Pi3
http://cmusphinx.sourceforge.net/2016/06/should-you-select-raspberry-pi-3-or-raspberry-pi-b-for-cmusphinx/
```

### Sparkfun mic datasheet
[sheet of data](http://media.digikey.com/pdf/Data%20Sheets/Sparkfun%20PDFs/SoundDetector_HookupGuide.pdf)

### Pulseaudio does not autostart
```
Run manually: start-pulseaudio-x11
Test: pactl stat
```

### Amazon Echo Dot teardown
```
https://www.ifixit.com/Teardown/Amazon+Echo+Dot+Teardown/61304
```
