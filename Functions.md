# Glitch functions

## Oscillators

### sin(freq)

Sine oscillator. Plays a sine wave with the given frequency.

### tri(freq)

Triangular oscillator. Plays a symmetric triangular wave with the given frequency.

### saw(freq)

Saw-tooth oscillator. Plays a saw-tooth wave with the given frequency. The wave ramps upward and then sharply drops.

### sqr(freq, pwm=0.5)

Square wave oscillator with controlled pulse width (duty cycle). The amplitude alternates with the given frequency. Default duty cycle is 50%. Dynamically changing the duty cycle is called "pulse width modulation", an effect used in 8-bit or 1-bit synthesizers.