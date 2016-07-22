## Action
Action modules contain components that perform some sort of physical action. All action modules take in 1 analog input, use that input to perform an action, and propagate the input signal unchanged to 3 analog outputs. 

| Module | Description | Input Type | Output Type |
| :-- | :-- | :-- | :-- |
| [SingleLight](../tree/master/Modules/Action/SingleLight) | Contains a single color LED that is lit with brightness corresponding to input voltage | 1 x Analog | 3 x Analog |
| [MultiColorLight](../tree/master/Modules/Action/MultiColorLight) | Contains a multicolor (RGB) LED. Different input voltages correspond to different colors. As the voltage increases from 0 to 5V, colors are displayed in the following order: Blue, Cyan, Green, Orange, Red, Purple, White | 1 x Analog | 3 x Analog |
| [LightBar](../tree/master/Modules/Action/LightBar) | Contains 4 LEDs. A higher input voltage causes more of the LEDs to be turned on | 1 x Analog | 3 x Analog |
| [SoundMaker](../tree/master/Modules/Action/SoundMaker) | Contains a speaker. Higher input voltages cause musical notes of higher pitches to be played. 7 different notes can be played | 1 x Analog | 3 x Analog |
| [Vibration](../tree/master/Modules/Action/Vibration) | Contains a vibration motor. Higher input voltages increases the intensity of vibration | 1 x Analog | 3 x Analog |
| [Spinner](../tree/master/Modules/Action/Spinner) | Contains a DC motor. Higher input voltages increases the speed of rotation | 1 x Analog | 3 x Analog |
| [Number](../tree/version-1.2/Modules/Action/Number) | Contains a 7-segment display. The input voltage is displayed on the display as a number in the range 0 - 9 | 1 x Analog | 3 x Analog |
| [Sender](../tree/version-1.2/Modules/Action/Sender) | Contains an IR LED. The input voltage is transmitted using IR codes that can be picked up by the [Receiver](../tree/master/Modules/Sensor/Receiver) module | 1 x Analog | 3 x Analog |
| [Rotator](../tree/master/Modules/Action/Rotator) | Contains a servo motor. The input voltage controls the angle of rotation of the motor | 1 x Analog | 3 x Analog |

---

### Sensor
| Module | Description | Input Type | Output Type |
| :-- | :-- | :-- | :-- |
| MotionDetector | | | |
| ColorDetector | | | |
| DistanceSensor | | | |
| TiltSensor | | | |
| ImpactSensor | | | |
| Button | | | |
| LightSensor | | | |
| SunLightDetector | | | |
| TemperatureSensor | | | |
| Receiver | | | |

---

### Modifier
| Module | Description | Input Type | Output Type |
| :-- | :-- | :-- | :-- |
| [Threshold](../tree/version-1.2/Modules/Modifier/Threshold) | Has a potentiometer on top to determine a threshold voltage. If the input is greater than this threshold the module will output HIGH, else it will output LOW. | 1 x Analog | 3 x Analog |
| [Inverter](../tree/version-1.2/Modules/Modifier/Inverter) | Inverts the input signal by subtracting it from the HIGH voltage level. | 1 x Analog | 3 x Analog |
| [Fade](../tree/version-1.2/Modules/Modifier/Inverter) | When a HIGH input signal is received, starts outputting a fading signal. Duration of fade is determined by a potentiometer on top. | 1 x Analog | 3 x Analog |
| [VolumeKnob](../tree/version-1.2/Modules/Modifier/VolumeKnob) | Has a potentiometer on top. Turning the potentiometer will vary output signal anywhere from 0 to input value. | 1 x Analog | 3 x Analog |
| [SquareGenerator](../tree/version-1.2/Modules/Modifier/SquareGenerator) | Outputs a square wave that alternates between 0 and input value. Period of wave is determined by potentiometer on top. | 1 x Analog | 3 x Analog |
| [SineGenerator](../tree/version-1.2/Modules/Modifier/SineGenerator) | Outputs a sine wave that changes between 0 and input value. Period of wave is determined by potentiometer on top. | 1 x Analog | 3 x Analog |
| [Counter](../tree/version-1.2/Modules/Modifier/SineGenerator) | Output voltage increases by a set amount every time a falling edge is detected. There are 10 discreet output levels, after the tenth it goes back down to the first level.| 1 x Analog | 3 x Analog |

---

### Power
| Module | Description | Input Type | Output Type |
| :-- | :-- | :-- | :-- | :-- |
| Power | | | |

---

### Other
| Module | Description | Input Type | Output Type |
| :-- | :-- | :-- | :-- |
| DIY | | | |
| Wire | | | |
| Dummy | | | |