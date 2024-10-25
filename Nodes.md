| Node      | Description                                                  |
|-----------|--------------------------------------------------------------|
| `Dust`    | A randomly timed impulse generator with an audio-rate density control.|
| `SaH`     | An alternative sample and hold unit with an audio-rate trigger. |
| `SaH Bank`| A bank of four identical sample and hold units.              |
| `Slew`    | A slew limiter to smooth out the rise and fall times of an audio signal. |

# Dust

Inputs:
- Density (audio)
- Density offset (float)

Outputs:
- Impulse output


# SaH
Inputs:
- Signal (audio)
- Trigger (audio)
- Trigger threshold (float)

Outputs:
- Sampled output


# SaH Bank

# Slew