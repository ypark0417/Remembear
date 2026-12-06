# Remembear: A Plushie Instrument That Remembers Touch

![Image: Remembear, the plushie instrument that remembers touch.](docs/images/remembear_thumbnail.png)

## Project Description

Remembear is a plushie digital musical instrument that remembers touch. Remembear aims to make musical composition easy and playful through the touch gestures on the plushie interface, an algorithmic composition engine inspired by the "town tune" 16-step sequencer of the *Animal Crossing* series, and a synthesis engine modeled on the voice structure of early Nintendo Entertainment System (NES) 8-bit music. The user's melodic motif received through the capacitive touch sensors is stored and transformed into a musical composition with clear aesthetic and structure. The system balances the creative contributions of the user and the computer during the collaborative composition process by applying compositional motif transformation techniques to the user's original note input, adding instrumental layers, and introducing distinct musical sections over time. The result is an instrument that uses tactile gestures to enable an easy and playful human-computer collaborative composition process while keeping the user's motif at the center of the music.

Here is the [link to a demonstration video](https://youtu.be/Dh_AkyPHC1U?si=PF7qdP21LDtrpO6Y) playing the *Remembear Theme* composition.

## Implementation

### System architecture

![Image: Signal flow of Remembear.](docs/images/remembear_signal_flow_diagram.png)

The signal flow of Remembear starts from capacitive touch sensors reading the touch state and the FSRs reading the change in resistance. When the ESP32 receives data from the sensors, an Arduino sketch calibrates the data and sends it to the computer via USB serial. The software is programmed in Max, and the patch consists of two parts: the algorithmic composition engine and the synthesis engine. The algorithmic composition engine is based on a sequencer design, which is modeled from the "town tune" 16-step sequencer in the *Animal Crossing* series to learn from its ability to enable novices to compose a melody. The engine maps the data to different parameters, applies input transformations, and creates the musical structure. The processed data from the algorithmic composition engine flows to the synthesis engine consists of four layers: melody, harmony, bass, and drums. This instrumental arrangement and the sonic character of the synthesis engine are based on the structure of early NES 8-bit game music, drawing on the playful memories people already associate with it.

### Physical interface

Remembear uses three types of sensors: capacitive touch, force-sensing resistors (FSRs), and a switch. The nine touch sensors are made of conductive fabric tape and placed on the plushie's T-shirt. The T-shirt was used to increase accuracy and stability of the touch reads by eliminating interference with the fur. They can be played like a small keyboard, while the user holds the plushie naturally. The four FSRs are placed in the two arms and two ears. The switch is fabricated from two pieces of conductive fabric tape to be triggered when they touch each other, placed on the tips of the two ears. 

![Image: Schematics of Remembear ](docs/images/Remembear_schematic_final.png)

Remembear’s circuit is powered by the computer through a USB cable. Each touch sensor is wired through a 10 kΩ resistor directly to one of the ESP32’s built-in touch pins. Each FSR forms a voltage divider with a 10 kΩ resistor to ground, read by the analog pins. The ear switch uses a GPIO pin, reading digitally with the internal pull-up resistor.

### Mappings

The mapping assigns note input to touch and continuous control to squeezing. Each touch tape enters a rest or a note of the C major scale, initially as a scale degree then manipulated into a MIDI note later within the program.

| Pin | Degree | Note (when key of C) |
| ------ | ------ | --------------- |
| T0 (GPIO 4) | 1 | C4 |
| T2 (GPIO 2) | 2 | D4 |
| T3 (GPIO 15) | 3 | E4 |
| T4 (GPIO 13) | 4 | F4 |
| T5 (GPIO 12) | 5 | G4 |
| T6 (GPIO 14) | 6 | A4 |
| T7 (GPIO 27) | 7 | B4 |
| T8 (GPIO 33) | 8 | C5 |
| T9 (GPIO 32) | 0 | Rest |

*Table 1. Mapping of the touch tapes.*

Each FSR controls one effect parameter. The left arm is mapped to low pass filter cutoff of the synthesizers of the melody and the harmony layer, and the right arm is mapped to divide the note into shorter beats. The left ear is mapped to control the reverb mix, while the right ear controls the bitcrush mix.

| Pin | Location | Parameter | Range |
| ------ | -------- | --------- | ----- |
| A0 (GPIO 36) | Left arm | Melody and harmony filter cutoff | 2500–6000 Hz |
| A3 (GPIO 39) | Right arm | Note division | 1×, 2×, 4× |
| A6 (GPIO 34) | Left ear | Reverb mix | 0-1 |
| A7 (GPIO 35) | Right ear | Bitcrush mix | 0–1 |

*Table 2. Mapping of the FSRs. Left and right are from the user's perspective, facing the plushie.*

The ear switch advances the musical structure. The program counts how many times the ear switch is triggered, and maps the count to trigger different functions.

| Count | Function | Key (when in C) | Tempo (when in 120 BPM) | Motif | Effect defaults |
| --- | --- | --- | --- | --- | --- |
| 1 | Harmony layer on | C | 120 BPM | Original | – |
| 2 | Bass mode | C | 120 BPM | Original | – |
| 3 | Drums layer on | C | 120 BPM | Original | – |
| 4 | Section B | F | 60 BPM | Retrograde, augmented | Reverb mix minimum 0.7 |
| 5 | Section C | C | 120 BPM | Permutation | Reverb reset, bitcrush mix minimum 0.5 |
| 6 | Return to Section A | C | 120 BPM | Original order | Bitcrush reset |
| 7 | Stop and reset all parameters | – | – | Cleared | – |

*Table 3. Functions of each ear switch trigger count.*

### Input Transformations

The melodic motif entered by the user through the touch tapes is transformed by Remembear's algorithmic composition engine using four motif transformation techniques: tonal sequencing, augmentation, retrograde, and permutation. Tonal sequencing occurs randomly, with a chance that increases as the total loop count grows. Augmentation is applied when the music transitions into Section B on the 4th ear switch press. Retrograde is also applied during Section B by iterating through the notes stored in the `coll` object in reverse order. Permutation occurs during Section C, which is triggered by the 5th ear switch press. It is implemented by randomly shuffling the order of the notes stored in `coll`.

Beyond melodic transformations, the algorithmic composition engine also implements global transformations. These include key changes, tempo changes, and changes to the effect parameters' default values.

## Result

Remembear consistently composes a song with a clear musical structure and aesthetic from any motif input. Three aspects of the design contributed to this result. The step sequencer kept every layer aligned to a quantized rhythm and structure. The gradual addition of layers created musical development over time. The transitions between distinct sections gave the piece an overall musical arc. This suggests that the algorithmic composition engine supports the instrument's core purpose, which is to allow people to compose music in an easy, playful way.

## Limitations

The current design also has its limitations. Remembear's contribution is largely predetermined. The order of sections and the transformation applied in each are fixed, and the user cannot choose or reject a transformation. The engine does not elaborate on the user's pressure input received through the FSRs. If the engine could also build on the user's effect controls and let it influence how the motif is developed, it would build a more intricate co-creative relationship. The user cannot edit or undo a motif once it is entered. Since there is no separate reset button integrated into the plushie interface, this is only possible through pressing the reset button in the Max patch. While performing, an unwanted note therefore stays in the loop until it is overwritten, and the user's only option is to continue with it or reset the whole piece through triggering the final count of the ear switch. Giving the user more ways to respond to Remembear's transformations and letting the engine respond to more of the user's gestures could make the exchange between the two more reciprocal.

Since squeezing is a whole-hand gesture, only about two pressure controls can be used at the same time, which limits how many parameters the user can shape during a performance. Since the effect parameters and the FSRs are currently mapped one-to-one, one-to-many mappings could widen the expressive control bandwidth. The touch sensors are very sensitive, meaning the slightest brush of touch could trigger a note. The user needed to consciously avoid touching the touch sensors when orienting the plushie.
