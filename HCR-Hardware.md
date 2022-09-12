![](https://github.com/roy86/HumanCyborgRelationsAPI/blob/main/img/hcr-banner.png)

# Setup
## Teensy Hardware

The Teensy 4.1 + Audio Shield Rev D are the basis for the HCR R2 Vocalizer.

Device | Manufacturer
--- | ---
Teensy 4.1 | [PJRC Electronics Store](https://www.pjrc.com/store/teensy41.html)<br/>
Teensy Audio Shield Rev D. | [PJRC Electronics Store](https://www.pjrc.com/store/teensy3_audio.html)

## Interface Shield
## Wiring Diagram
***
# Programming

## Teensy Setup

#### Install TeensyDuino 1.57+
[PJRC Teensyduino Install Instructions](https://www.pjrc.com/teensy/td_download.html)

#### Load HCR HEX file
Connect the Teensy 4.1 via the USB to the computer and use Teensy Loader to load the HCR R2 Vocalizer HEX file.

[Teensy Loader App Instructions](https://www.pjrc.com/teensy/loader_win10.html)

![image](https://user-images.githubusercontent.com/2636340/189645150-b24c3f2f-5d53-4b6e-b295-8cacedd0d336.png)

## Teensy SD Configuration

The SD Card in the Teensy Vocaliser has a text file called `PlayerPrefs.txt` which contains a lot of information HCR uses to setup and store its configuration.

If the file is missing from the SD, insert it into a programmed HCR Teensy and power it up. It will create one if it detects the file is missing.

There are several configurations that need to be added to the file to customise your setup and will enable the right interface of your HCR Teensy Vocaliser with your preferred setup.

```obj-c++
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

## Supported Client Hardware