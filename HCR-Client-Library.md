![](https://github.com/roy86/HumanCyborgRelationsAPI/blob/main/img/hcr-banner.png)

# SD Card Configuration

The SD Card in the Teensy Vocaliser has a text file called `PlayerPrefs.txt` which contains a lot of information HCR uses to setup and store its configuration.

If the file is missing from the SD, insert it into a programmed HCR Teensy and power it up. It will create one if it detects the file is missing.

There are several configurations that need to be added to the file to customise your setup and will enable the right interface of your HCR Teensy Vocaliser with your preferred setup.

```
Connection=XXXXX
DeviceID=###
BaudRate=###
EnableSwitches=#
```

Variable | Description | Values
--- | --- | ---
Connection | Which port the teensy will use to communicate | I2C, Serial (Default), Serial1, Serial2, Serial3, Serial4
DeviceID | Used mostly in I2C this is the **Decimal Number** of the ID the device is | Decimal Integer between 0 and 127 (e.g. 0x22 = 34)
BaudRate | Integer of the speed of the Port or connection | e.g. 9600 for Serial or 400000 for I2C
EnableSwitches | Integer to enable external Trigger Switches | 0 to disable (Default) or 1 to Enable
MemStrict | - | Not Used
PersonalityOverride | - | Not Used
InitializedParameters | - | Not Used
PersonalityLock | - | Not Used
Drawl | - | Not Used
Speed | - | Not Used
Range | - | Not Used
DistortionIntensity | - | Not Used
TremoloIntensity | - | Not Used
RingModIntensity | - | Not Used
RingModRate | - | Not Used
FlangerIntensity | - | Not Used
FlangerRate | - | Not Used
Personality | - | Not Used

***
# Command Library

## Structure

The C++/Arduino Code structure is within the format below. It is important that commands are issued before the update and queries are run after as the cycle of the HCR loop is Command > Update/Execute > Respond

```
// Initialize Vocalizer

void setup() {
  // Setup Vocalizer Parameters
}

void loop() {
  // Issue Commands to Vocalizer
  // Update Vocaliser
  // Get Responses from Vocalizer
}

```
## Initilise

### HCRVocalizer
HCRVocalizer is the primary class of the API for your client device.
In this demo we call it "HCR" but use what is best fit for your code.

There are a number of options to declare but the syntax is as follows:
```
HCRVocalizer HCR( <DEVICEID>, <CONNECTION PORT>, <REFRESH SPEED>);
```

The **Device ID** is used for identifying the specific device on a connection BUS. In I2C this is important as it will only send commands to that specific device. In Serial, it is not really required but should be used for future implementation.

The **Connection Port** is defining how you have connected your device to the HCR Teensy Vocaliser. If you are using I2C or Serial, you can specify which port will be setup and utilised for the HCR communications.

The **Refresh Speed** is the time period in milliseconds how often HCR will idly update its information from the Teensy Vocaliser. Lower numbers increase the refresh rate with a recommended minimum of 125. It will also update after every command is sent to the board.

PARAM | Port
--- | ---
CONN_SERIAL0 | Serial
CONN_SERIAL1 | Serial1
CONN_SERIAL2 | Serial2
CONN_SERIAL3 | Serial3
CONN_SERIAL4 | Serial4
CONN_I2C | I2C
CONN_I2C2 | I2C2

### Initilise Examples
Serial 4 Connection with HCR as Serial Bus ID#: 40 refreshing status every 125ms
```obj-c++
HCRVocalizer HCR(40,CONN_SERIAL4,125);
```

I2C Connection with HCR as bus ID: 0x02 refreshing status every 500ms
```obj-c++
HCRVocalizer HCR(0x02,CONN_I2C,500);
```

---

## Setup

### Begin()
Used in the setup function to create the needed connections
```obj-c++
class Setup() {
    HCR.begin();
}
```

You can also prepare the first package of commands to be sent in the first send such as emotional state overrides, musing etc.

#### Setup Examples
```obj-c++
class Setup() {
    HCR.begin();
    HCR.OverrideEmotions(1);
    HCR.SetEmotion(HAPPY,89);
    HCR.SetEmotion(SAD,22);
}
```

---

## Loop
The loop with HCR has a very specific cycle of Command > Update > Respond where commands are issued to the HCR Teensy Vocaliser, it will execute and respond with a dataframe with all the current state data. This current state data is also periodically refereshed based on your initialisation parameters.

```
void loop() {
  // Issue Stimulation or Trigger Commands to Vocalizer
  // Update Vocaliser
  // Get Responses from Vocalizer
}

```

### Emotion Commands
These commands can be run in setup or in a loop function. Commands used in the `setup()` are not sent to the HCR Board until the loop is first run.

#### Stimulate( {int/string}, {int} )
Stimulate a response from the HCR AI with either a moderate or strong response.

Emotion Categories to use
Emotion | Value | String
--- | --- | ---
HAPPY | 0 | "Happy"
SAD | 1 | "Sad"
MAD | 2 | "Mad"
SCARED | 3 | "Scared"

Emotion Strength Setting
Variable | Value
--- | ---
EMOTE_MODERATE | 0
EMOTE_STRONG | 1

Happy
```obj-c++
HCR.Stimulate(HAPPY,EMOTE_MODERATE);
// or
HCR.Stimulate(HAPPY,0);
```

Sad
```obj-c++
HCR.Stimulate(SAD,EMOTE_STRONG);
```

Mad
```obj-c++
HCR.Stimulate(MAD,EMOTE_MODERATE);
```

Scared
```obj-c++
HCR.Stimulate(SCARED,EMOTE_MODERATE);
```

Overload (Electrocution)
```obj-c++
HCR.Overload();
```

#### GetEmotions()
Returns an integer array of all the emote scores

Happy | Sad | Mad | Scared
--- | --- | --- | ---
`INT` 0-99 | `INT` 0-99 | `INT` 0-99 | `INT` 0-99

```obj-c++
HCR.GetEmotions();
```

#### GetEmotion(<int>)
Returns int of the emote score for HAPPY out of `100`

```obj-c++
HCR.GetEmotion(HAPPY);
```

Returns int of the emote score for SAD out of `100`
```obj-c++
HCR.GetEmotion(SAD);
```

Returns int of the emote score for MAD out of `100`
```obj-c++
HCR.GetEmotion(MAD);
```

Returns int of the emote score for SCARED out of `100`
```obj-c++
HCR.GetEmotion(SCARED);
```

#### GetDuration()
Returns float of current emote duration

```obj-c++
HCR.GetDuration();
```

#### StopEmote()
Stops the current Emote from playing

```obj-c++
HCR.StopEmote();
```

#### IsPlaying()
Returns a binary integer if a vocalisation is playing
```obj-c++
HCR.IsPlaying();
```

---

### Overrides

#### OverrideEmotions(<int>)
Stops the normalisation of emotional states and allows each state to remain at its current level

Enable
```obj-c++
HCR.OverrideEmotions(1);
```

Disable
```obj-c++
HCR.OverrideEmotions(0);
```

#### GetOverride()
Returns integer if override is enabled

```obj-c++
HCR.GetOverride();
```

#### SetEmotion(<int>,<int>)
Sets the specific emotion score based on the integer of `0-99`
Reminder that without override, the scores will normalise to 0 over time

```obj-c++
HCR.SetEmotion(HAPPY,89);
```

```obj-c++
HCR.SetEmotion(SAD,22);
```

```obj-c++
HCR.SetEmotion(MAD,0);
```

```obj-c++
HCR.SetEmotion(SCARED,0);
```

#### ResetEmotions()
Resets all emotional states to `0`

```obj-c++
HCR.ResetEmotions();
```

---

### Musing

#### SetMuse(<int>)
Turn on/off random periodical mumbling audio animation

Enable
```obj-c++
HCR.SetMuse(1);
```

Disable
```obj-c++
HCR.SetMuse(0);
```

#### GetMuse()
Returns the binary integer state if Muse is enabled or disabled

```obj-c++
HCR.GetMuse();
```

---
### SDCARD AUDIO

`Reminder all files must have a suffix of ..._<0000-9999>.WAV`

#### PlayWAV(<Channel>,<File>)
Play a WAV file from the SD from either A or B channel with either a name or the file number.

Channel | Value | String | Description
--- | --- | --- | ---
CH_V | 0 | "Vocalizer" | Vocalizer Channel
CH_A | 0 | "WAV_A" | WAV Channel A
CH_B | 0 | "WAV_B" | WAV Channel B


WAV Channel A with a specific file name
```obj-c++
HCR.PlayWAV(CH_A,"String.WAV");
```

WAV Channel B with a file number
```obj-c++
HCR.PlayWAV(CH_B,1);
```

#### StopWAV(<int/string>,<int>)
Stops the WAV file being played and if it should be slowly faded out

WAV Channel A
```obj-c++
HCR.StopWAV(CH_A,FADE);
```

WAV Channel B
```obj-c++
HCR.StopWAV(CH_B);
```

#### GetWAVCount()
Returns an interger of the number of compatible WAV files detected on the SD Card

```obj-c++
HCR.GetWAVCount();
```

#### GetPlayingWAV()
Returns the ID number of the WAV file playing or returns -1 if nothing is playing

WAV Channel A
```obj-c++
HCR.GetPlayingWAV(CH_A);
```

WAV Channel B
```obj-c++
HCR.GetPlayingWAV(CH_B);
```

---
### Volume Controls

#### SetVolume(<int/string>,<int>)
`TBD` Sets the float volume from 0-1 of each available channel

Vocalizer Channel
```obj-c++
HCR.SetVolume(CH_V,9);
```

WAV Channel A
```obj-c++
HCR.SetVolume(CH_A,5);
```

WAV Channel B
```obj-c++
HCR.SetVolume(CH_B,5);
```
