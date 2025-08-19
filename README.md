# Class-AB-Stereo-Audio-Amplifier-with-Pre-Amplifier
This project implements a Class-AB stereo audio amplifier with an integrated pre-amplifier for enhanced sound quality. It is designed to drive 4 Ω or 8 Ω speakers, making it suitable for home audio systems, multimedia setups, and DIY electronics projects. The inclusion of the pre-amplifier ensures compatibility with low-level input sources such as microphones and mobile devices.

Features

Class-AB push-pull topology with Darlington emitter followers

Wilson current source for stable biasing, reduced distortion, and improved PSRR

Adjustable gain (~16 dB) to minimize clipping on 4 Ω loads

Bandwidth-limited (20 Hz – 40 kHz) for clear bass and treble response

LTspice simulation and breadboard implementation with real test results

Components Used

BC547 / BC557 (small-signal transistors)

BD139 / BD140 (driver & output stage transistors)

Resistors & capacitors for biasing and filtering

8 Ω speakers and audio input jacks

Implementation

Simulation: Frequency response and stability verified using LTspice.

Hardware Assembly: Built and tested on a breadboard.

Testing & Results: Demonstrated effective amplification with low distortion.

Observations

Capacitors ensure effective filtering and bandwidth control.

Complementary transistor pairs maintain balanced push-pull operation.

Wilson current source stabilizes quiescent current and minimizes thermal drift.
