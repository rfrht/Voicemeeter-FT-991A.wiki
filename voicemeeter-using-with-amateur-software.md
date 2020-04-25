# Configuring your Amateur Radio Software with VoiceMeeter

In this example, I'll provide example on how to configure a few popular Digital Modes amateur radio softwares; [FLDigi](http://www.w1hkj.com/), [FreeDV](https://freedv.org/) and [MSHV](http://lz2hv.org/mshv).

# FLDigi
FLDigi is a multiple-mode amateur radio software, supporting a number of different of digitalmodes, like RTTY, PSK, CW, etc.

1. Open FLDigi
2. Go to **Configure** menu and select **Config Dialog**
3. Click on the `+` sign next to the **Soundcard** category. Click on **Devices**.
4. Check the `PortAudio` clause. 
5. In **Capture**, select `VM RX Radio B2 (VB-Audio VoiceMeeter AUX VAIO)` from the drop-down menu
6. In **Playback**, select `VM TX Radio (VB-Audio VoiceMeeter AUX VAIO)` from the drop-down menu
7. Click **Save** and then **Close**.

You are all set. Remember to bridge the Radio RX to the `B2` bus! See [example here](/rfrht/Voicemeeter-FT-991A/wiki/voice-meeter-991a-data-chart)

![FLDigi Audio Setup with VoiceMeeter](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/voicemeeter-fldigi.png)

*FLDigi Audio Setup with VoiceMeeter Interfaces*

# FreeDV
FreeDV is a Digital Voice mode for HF radio, aimed to allow communications with a low incoming signal. It is especially challenging to configure because of the multitude of audio interfaces that it requires - and its less than intuitive user interface. Here is how to configure its audio.

1. Open FreeDV
2. Go to **Tools** menu, select **Audio Config**
3. You will be in **Receive** tab (check bottom of screen).
4. In **From Radio** list, select `VM RX Radio B2 (VB-Audio VoiceMeeter AUX VAIO)` interface. The *Windows Direct...* interface **not** the `MME` type.
5. In **To Speaker/Headphones** list, select `VM Audio Apps (VB-Audio VoiceMeeter VAIO)` interface. Again, the *Windows Direct...* interface **not** the `MME` type.

![FreeDV Receive Audio Config](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/voicemeeter-freedv-setup-receive.png)

*FreeDV Receive Audio Interface Configuration*

6. Now move to the **Transmit** tab.
7. In **From Microphone**, select `VM General B1 (VB-Audio VoiceMeeter VAIO)` interface; the *Windows Direct...* interface **not** the `MME` type.
8. In **To Radio**, choose `VM TX Radio (VB-Audio VoiceMeeter AUX VAIO)` interface. The *Windows Direct...* interface **not** the `MME` type.
9. (phew) Click OK and you are now all set.

![FreeDV Transmit Audio Config](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/voicemeeter-freedv-setup-transmit.png)

*FreeDV Transmit Audio Interface Configuration*

This is how you should set your audio routing for FreeDV:

![FreeDV VoiceMeeter Audio Routing](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/voicemeeter-freedv-setup-mixer.png)

*FreeDV VoiceMeeter Audio Routing*

For extra context, this is the audio routing and flow in both TX and RX chains:

![FreeDV VoiceMeeter Audio Flowchart](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/freedv-audio-flow.png)

*FreeDV VoiceMeeter Audio Flowchart*

# MSHV
MSHV is an alternative FT-8 software and I confess that it is my favorite. I don't fancy WSJT-X very much. So here it is how to configure it.

1. Open MSHV
2. In **Options** menu, select **Sound Settings**
3. In **Direct Sound Output Devices**, select `VM TX Radio (VB-Audio VoiceMeeter AUX VAIO)`
4. In **Direct Sound Input Devices**, select `VM RX Radio B2 (VB-Audio VoiceMeeter AUX VAIO)`
5. Click on the (X) at the top of the screen to close it, since there's no OK button

![MSHV Audio Setup with VoiceMeeter](/rfrht/Voicemeeter-FT-991A/blob/master/images/wiki/voicemeeter-mshv.png)

*MSHV Audio Setup with VoiceMeeter Interfaces*

You are all set. Remember to bridge the Radio RX to the `B2` bus! See [example here](/rfrht/Voicemeeter-FT-991A/wiki/voice-meeter-991a-data-chart)