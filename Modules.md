## Action
Action modules contain components that perform some sort of physical action. All action modules take in 1 analog input, use that input to perform an action, and propagate the input signal unchanged to 3 analog outputs. 

| Module | Description | Input Type | Output Type |
| :-- | :-- | :-- | :-- |
| [SingleLight](https://github.com/myjeeed/MakerWear/tree/master/Modules/Action/SingleLight) | Contains a single color LED that is lit with brightness corresponding to input voltage | 1 x Analog | 3 x Analog |
| [MultiColorLight](https://github.com/myjeeed/MakerWear/tree/master/Modules/Action/MultiColorLight) | Contains a multicolor (RGB) LED. Different input voltages correspond to different colors. As the voltage increases from 0 to 5V, colors are displayed in the following order: Blue, Cyan, Green, Orange, Red, Purple, White | 1 x Analog | 3 x Analog |
| [LightBar](https://github.com/myjeeed/MakerWear/tree/master/Modules/Action/LightBar) | Contains 4 LEDs. A higher input voltage causes more of the LEDs to be turned on | 1 x Analog | 3 x Analog |
| [SoundMaker](https://github.com/myjeeed/MakerWear/tree/master/Modules/Action/SoundMaker) | Contains a speaker. Higher input voltages cause musical notes of higher pitches to be played. 7 different notes can be played | 1 x Analog | 3 x Analog |
| [Vibration](https://github.com/myjeeed/MakerWear/tree/master/Modules/Action/Vibration) | Contains a vibration motor. Higher input voltages increases the intensity of vibration | 1 x Analog | 3 x Analog |
| [Spinner](https://github.com/myjeeed/MakerWear/tree/master/Modules/Action/Spinner) | Contains a DC motor. Higher input voltages increases the speed of rotation | 1 x Analog | 3 x Analog |
| [Number](https://github.com/myjeeed/MakerWear/tree/master/Modules/Action/Number) | Contains a 7-segment display. The input voltage is displayed on the display as a number in the range 0 - 9 | 1 x Analog | 3 x Analog |
| [Sender](https://github.com/myjeeed/MakerWear/tree/master/Modules/Action/Sender) | Contains an IR LED. The input voltage is transmitted using IR codes that can be picked up by the [Receiver](https://github.com/myjeeed/MakerWear/tree/master/Modules/Sensor/Receiver) module | 1 x Analog | 3 x Analog |
| [Rotator](https://github.com/myjeeed/MakerWear/tree/master/Modules/Action/Rotator) | Contains a servo motor. The input voltage controls the angle of rotation of the motor | 1 x Analog | 3 x Analog |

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
| Threshold | | | |
| Invdrter | | | |
| Fade | | | |
| VolumeKnob | | | |
| SquareGenerator | | | |
| SineGenerator | | | |
| Counter | | | |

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