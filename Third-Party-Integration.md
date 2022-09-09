# Interfacing a device

---Coming Soon---

# HCR Serial/UART/I2C Commands

All commands are wrapped in a container `<...>` and can either be comma separated or containers can be chained in a single string.

Command | Response | Description
--- | --- | ---
**Emotions** | --- | ---
SH0 | - | Simulate Mild Happy Response
SH1 | - | Simulate Extreme Happy Response
SS0 | - | Simulate Mild Sad Response
SS1 | - | Simulate Extreme Sad Response
SM0 | - | Simulate Mild Mad Response
SM1 | - | Simulate Extreme Mad Response
SC0 | - | Simulate Mild Scared Response
SC1 | - | Simulate Extreme Scared Response
SE | - | Stimulate Overload/Electrocution Response
**Musing** | --- | ---
M1 | - | Enable Random Periodical Musing/Mumbling
M0 | - | Disable Random Periodical Musing/Mumbling
MT | - | Toggle Random Periodical Musing/Mumbling
**SD WAV** | --- | ---
CA#### | - | Play SD WAV File number 0000-9999 on Channel A
CB#### | - | Play SD WAV File number 0000-9999 on Channel A
CA0000C0005 | - | Play Random SD WAV File Number between 0 and 5 on Channel A
CB0000C0099 | - | Play Random SD WAV File Number between 0 and 99 on Channel A
**STOP** | --- | ---
PSV | - | Stop vocaliser immediately
PSG | - | Stop vocaliser gracefully (will continue to play until next 'sentence' end)
PSA | - | Stop Channel A immediately
PSB | - | Stop Channel B immediately
**Volume** | --- | ---
PVV# | - | Set Vocaliser volume 0-9
PVA# | - | Set Channel A volume 0-9
PVB# | - | Set Channel B volume 0-9
**Override** | --- | ---
O1 | - | Enable Emotion Override (Stop gradual emotional normalisation)
O0 | - | Disable Emotion Override
OR | - | Reset All Emotions to 0
OH## | - | Set Happy to 0-99
OS## | - | Set Sad to 0-99
OM## | - | Set Mad to 0-99
OC## | - | Set Scared to 0-99
**Record** | --- | ---
RRP# | - | Play from memory slot 0-9 (can be exported from app to SD card in upcoming app update, to allow use of app’s Script panel)
RRS# | - | Save to memory slot 0-9
R0 | - | Strict memory playback
R1 | - | Organic memory playback
**Query** | --- | ---
QE | `<QE,HH,SS,MM,CC>` | Gets the emotional states of each category as an integer
QEH | `<QEH,##>` | Returns an integer of the Happy emotional state
QES | `<QES,##>` | Returns an integer of the Sad emotional state
QEM | `<QEM,##>` | Returns an integer of the Mad emotional state
QEC | `<QEC,##>` | Returns an integer of the Scared emotional state
QO | `<QO,#>` | Returns an integer of the current override state
QM | `<QM,#>` | Returns an integer of the current muse state
QT | `<QT,##.##>` | Returns a float of the current vocalisation play duration (0 = not playing)
QF | `<QF,##>` | Returns an integer of how many audio WAV files detected on the SD
QPV | `<QPV,#>` | Returns an integer of the state if the vocaliser is playing or not
QPA | `<QPA,##>` | Returns the SD file number currently playing on Channel A (-1 if nothing playing)
QPB | `<QPB,##>` | Returns the SD file number currently playing on Channel B (-1 if nothing playing)
QD | `<QD,##,...,##>` | Returns a Data Frame with all the key metrics to synchronise clients to.

## Examples
Serial Commands sent to the HCR R2 Teensy vocaliser

`<SH1,QT>` - Stimulate Happy Response and Get Time of Vocalisation for use in a delay timer
