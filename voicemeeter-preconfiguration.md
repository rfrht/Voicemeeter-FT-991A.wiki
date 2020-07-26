# VoiceMeeter and Computer Audio Pre-Configuration

One *very* important thing is to have the Windows audio ports labelled in a way it make sense, so you can choose the right ports when using your applications - and to grok them easily when configuring VoiceMeeter.

## Renaming your Audio Devices Instructions.

1. Right click your speaker in the system tray, select *Playback Devices*

![](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/vm-rename-01.png)

2. Look for `USB Audio CODEC` port. That is your radio interface, that VoiceMeeter will use to upload the audio to the radio. Double-click it.

![](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/vm-rename-02.png)

3. Give it a friendly name. Mine is `FT-991A TX to Radio`. While you are still here, click in *Change Icon* and choose some icon that resembles a radio.

![](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/vm-rename-03.png)

4. Now, move to the **Advanced tab**. In **Default Format**, set the value `16 bit, 44100 Hz (CD Quality)`

![](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/vm-rename-sampling.png)

5. This is how it should look!

![](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/vm-rename-04.png)

Rinse and repeat for **all** other sound devices over there (especially unifying the sample rate to 44100 Hz). Some devices might not support 44.1 kHz sampling rate, it is okay to leave it at its setting.

While you are still here:

* Rename your `VB-Audio VoiceMeeter AUX VAIO` to `VM TX Audio`
* Rename `VB-Audio VoiceMeeter VAIO` to `VM Audio Apps`

Set **VM Audio Apps** as the default device, by clicking *Set Default*.

This is how it should look:

![](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/vm-rename-05-playback.png)

Now in **Recording** Tab:

* Rename your `VB-Audio VoiceMeeter AUX VAIO` to `VM RX Radio B2`
* Rename `VB-Audio VoiceMeeter VAIO` to `VM General B1`

And it should look like:

![](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/vm-rename-06-recording.png)

Restart your computer.

### Why is this important?

Actually, the most important step here is harmonize every device to 44100 Hz/16 bit sampling rate. If you have different sampling rates, Windows and VoiceMeeter will have to add an extra step converting the audio stream to the target sampling rate - which adds up to the audio latency and CPU usage. And we don't want it.

With regards to interface renaming, it is important that you give meaningful names, so you won't confound or make mistakes.

**Remember, this is important:** Your applications will be using the VoiceMeeter interfaces, not the radio interfaces directly! We will explain in an latter chapter.

Next step:

## [3. Radio Pre-Configuration tasks](ft-991a-usb-audio-voicemeeter-configuration)