# Tips, tricks, hints, notes and notices

### PTT
By configuring your transceiver to use the USB audio, it will not hinder/disable the front mic / PTT port. However, if a PTT event comes from the front port, your radio will expect that the *audio* is also coming from the front mic port and not from the USB. Thus, your front mic/PTT will work normally.

### PTT II
By configuring the equipment for USB audio, the **MOX** command will expect the audio to come from the USB port.

### PTT III
How do I engage the transmit mode via USB? You can either use **VOX** (I use it sometimes, but not my favourite) or add a switch to the rear port and make a footswitch / hand switch; whatever suits you better: It is as simple as shorting two pins on `RTTY/DATA` rear port. See [Green and Pink leads here](https://github.com/rfrht/Voicemeeter-FT-991A/blob/master/images/ft-991-a-port-wiring.png). No need to overthink and think decoupling, ESD, debouncing, etc. - Just a switch. Shorted, TX. Open, RX. KISS.