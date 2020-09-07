This mod adds four modules to provide functionality for the Spectrum Device without the Contact DLC being activated. This means that the Spectrum Device can be used in multiplayer without all players requiring the Contact DLC. 

**Please Note**: This **only** displays signals, none of the functionality from Contact such as hearing or transmitting on the signals is possible with this mod. **If you want the full Spectrum Device experience, you must use the Contact Platform.** That said, I’m adding features where I can.

There are some limitations with this mod currently, please read the module descriptions and tooltips to find out more.

The attachment for the Spectrum Device **doesn't matter**, the frequency range displayed on the Spectrum Device will remain the same as defined in the Device Settings module.

**Device Settings** – This first module is used to configure what is displayed on the Spectrum Device. This module is **required**, but it can be left on its default settings with no problem, so long as you take note of the minimum and maximum device frequency.

**Minimum Device Frequency** – Sets the minimum frequency on the Spectrum Device.

**Maximum Device Frequency** – Sets the maximum frequency on the Spectrum Device.

**Minimum Signal Strength** – Sets the minimum signal strength on the Spectrum Device.

**Maximum Signal Strength** – Sets the maximum signal strength on the Spectrum Device.

**Minimum Selection Range** – Sets the minimum selection range on the Spectrum Device.

**Maximum Selection Range** – Sets the maximum selection Range on the Spectrum Device.


![](https://i.imgur.com/heq5Jf7.png)

![](https://i.imgur.com/1KDjauE.png)

**Signal Receiver** – This module will determine how the receiver for signals is determined.

**Receiving Method** – The methods available for receiving signals, there are two options:

-Units – Units to receive signals are defined in the Signal Source module. (Recommended in large scale multiplayer environments)

-One Device – A **SINGLE** device can be used by players in the mission and passed between them, the signal will always be accurate for the player holding the device. Anything that results from multiple devices being used is unintended. (Not recommended in large scale multiplayer environments)

-All Players - All players will receive all signals.

**Signal Receiver Update** – When using the One Device method, this determines how often the receiver is updated. Lower values mean that the receiver will be updated more often, but can cause poorer performance.

Please note: These methods should not be used simultaneously in the same mission.

![](https://i.imgur.com/KwobyrY.png)

**Signal Source** – This module sets which object(s) can be the source of a signal, and various configurations for that signal. This module can be activated by trigger.

**Signal Name** – A custom name to identify the signal. Can be used by Disable Signal module.

**Signal Source** – Variable name of object(s) that will be the source of signal, can enter multiple variable names and one will be chosen at random.

**Signal Range** – The maximum range that the signal will be detectable by the Spectrum Device. The signal strength will increase as the receiver gets closer to the source object.

**Signal Frequency** – The frequency the signal will use, must be between the minimum and maximum device frequency.

**Update Delay** – How often the signal will update on the Spectrum Device.

**Angle Degradation Coefficient** – How much the signal will degrade based on the angle offset between the source and receiver. Higher values mean the source will degrade more; lower values mean the source will degrade less. 0 will mean the source will not be degraded.

**Signal Receiver** - When using the 'Units' method in the Signal Receiver module, units entered here will be the receiver for the specified signal.

**Add Disable Action** – Option to automatically add a hold action on the signal source object, this action will kill the object, stopping the signal.

**Disable Action Duration** – How long the hold option will need to be held to disable the source.

Please note: When using multiple signal receivers in editor testing/singleplayer the last receiver will act as the true receiver that controls the signal strength, and the signals will be displayed globally.

i.e, if a signal has yourself and another unit as the receiver listed in that order, the signal won't change when you approach it, and if another signal only has another unit as the receiver, then you will see it on your device if that unit is within range.

![](https://i.imgur.com/0jrCpSN.png)

**Disable Signal** – Permanently disable a signal when activated. Can be activated by trigger.

**Signal Name** – The custom name of the signal to disable. Must be a name already defined in a Signal Source module.

**Signal Timeout** – How long after the module is activated will the signal be disabled.

![](https://i.imgur.com/iwZHIgg.png)

**How is Signal Strength determined?**
The strength of a signal is based on the following:

Firstly, is the signal source object within 90 degrees in front of the receiver, if not, then the signal strength will always be at its minimum.
If the signal source is within 90 degrees, then the strength of the signal is determined by the distance between the source and receiver. If the receiver is over the maximum signal range as defined in the Signal Source module, then the signal strength will always be at its minimum.
If the receiver is within the maximum range, then the strength of the signal is inversely proportional to the distance between the source and receiver; the strength increases as the distance decreases.

Example: If the maximum range is 100 meters:

Distance: 100 – Strength: 0

Distance: 75 – Strength: 25

Distance: 50 – Strength: 50

Distance 25 – Strength: 75

Distance 0 – Strength: 100

After the distance is the angle between the source and receiver. If the receiver is looking directly at the source, then the signal will not degrade at all, however if the receiver is looking 5 degrees to the left or right of the signal, the strength of the signal will be decreased by 5. This may seem a bit harsh, so the ‘Angle Degradation Coefficient’ (ADC) option is available on the Signal Source module, which determines how much the signal was be decreased.

Examples:

ADC: 1 – Lose 1 signal strength for every 1 degree

ADC: 2 – Lose 2 signal strength for every 1 degree

ADC: 0.5 – Lose 1 signal strength for every 2 degrees

ADC: 0 – Lose 0 signal strength