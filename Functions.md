# Instruments

## Oscillators

### sin(freq)

Sine oscillator. Plays a sine wave with the given frequency.

### tri(freq)

Triangular oscillator. Plays a symmetric triangular wave with the given frequency.

### saw(freq)

Saw-tooth oscillator. Plays a saw-tooth wave with the given frequency. The wave ramps upward and then sharply drops.

### sqr(freq, pwm=0.5)

Square wave oscillator with controlled pulse width (duty cycle). The amplitude alternates with the given frequency. Default duty cycle is 50%. Dynamically changing the duty cycle is called "pulse width modulation", an effect used in 8-bit or 1-bit synthesizers.

## Syntherizers

### fm(freq, m1, v1, m2, v2, m3, v3)

FM-synthesizer with 3 operators, v1..v3 is operator strength, m1..m3 is operator multiplier.
Operators 1 and 2 are connected in parallel, operator 3 is sequential to operator 1.
Oscillator phases are reset when frequency is NaN.

### pluck(freq, decay=0.5, fill=r())

Karplus-Strong plucked string synthesizer. `fill` is a function used to prepare the initial values in the delay buffer, by default the buffer is filled with random values in the range [-1..1]. `decay` determines how fast the sound fades out. Lower values add more sustain, higher values damp the string faster. Decay must be in the range [0..1].

## Samplers

### piano(freq)

A very basic piano sound, built of only 3 samples played with different speed. Good enough to quickly play a tune.

### tr808(drum, volume=1, pitch=0)

Roland TR808 samples. Drum is a number in the range [0..8]. There are helpful variables for drum names:

* BD = 0 (bass drum)
* SD = 1 (snare drum)
* MT = 2 (middle tom)
* MC = 3 (maracas)
* RS = 4 (rimshot)
* CL = 5 (clap)
* CB = 6 (cowbell)
* OH = 7 (open hat)
* HH = 8 (hi hat)

`pitch` adjusts the playback speed of a given sample, allowing to alter the drum note.

### user_sample(index, volume, pitch)


Create a directory called "samples" inside the working directory of Glitch. Omit it if you already have one.
Then create a subdirectory for each sampled instrument.
For example you have 3 samples of a cat meowing, they are called "meow.wav", "howl.wav" and "yowl.wav", and we want to call our instrument "cat". Put 3 WAV samples into "samples/cat" directory. Samples must be in WAV format, 44.1 kHz, 16-bit, mono. Alphabetically they will be sorted like this:

* 0 = howl.wav
* 1 = meow.wav
* 2 = yowl.wav

Now if you open Glitch - you may use your samples as `cat(0)` to play howl.wav, `cat(1)` to play meow.wav and `cat(2)` to play yowl.wav. You can change the pitch of the sound with the third parameter, for example to meow major chord notes you may do the following:

```
n = seq(120, 0, 4, 7)
cat(0, 1, n)
```
