# Electric Piano Using a 555 Timer IC

A small push-button piano built on a breadboard. Pressing different buttons makes the speaker play different pitches.

![First prototype on a breadboard](images/first-prototype.jpg)

*An early prototype. The setup in the videos is wired differently.*

## Demo
- [Playing the piano](videos/demo-playing.mp4)
- [Another view of the build](videos/demo-overview.mp4)

https://github.com/user-attachments/assets/25039885-fbaf-42f2-a384-75e46355f61d



## Main parts
- 555 timer IC
- Push buttons
- Resistors and capacitors
- Speaker
- Breadboard and jumper wires
- USB power from a power bank

## How it works
The 555 timer runs in **astable mode**: its output keeps switching between high and low, producing a square wave that drives the speaker. Pressing a button changes the resistance in the timing circuit, which changes the frequency, and so the pitch.

For the standard astable circuit:

    f ≈ 1.44 / ((R1 + 2 × R2) × C)

Here R1 and R2 are the timing resistances and C is the timing capacitor. More resistance or capacitance gives a lower pitch.

## What this project covers
- Astable operation of the 555 timer
- RC timing
- Building a circuit on a breadboard

## Possible improvements
- Add a verified circuit diagram and component values
- Use shorter jumper wires
- Tune each button to a musical note
- Mount the circuit in an enclosure

This was a college team project.
