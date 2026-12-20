# PC speaker sounds (sfx --chip PCSPK)

`sfx --chip PCSPK`: the seventh entry of procwright's chip-era catalog (since 0.89.0). The IBM PC speaker is driven by channel 2 of the Intel 8253/8254 timer (1193182 Hz), gated through port 61h. In mode 3 it plays one 50 % square wave, f = 1193182 / d for a 16-bit divisor d, with no volume, no envelope and no noise. procwright writes one driver segment per 1/60 s and checks every divisor and PWM setting against those limits (`breaks` must be 0).

**Use it for:** DOS-era or retro PC jam games, beeper-style sounds, or divisors a real driver could write to ports 42h/43h (`frames`: `div` timer divisor, or `pwm` segments with carrier `div`, LFSR `hold` and `amp`).

```
python skills/procwright/scripts/pcg.py sfx --chip PCSPK --preset jingle --seed 1 --mp4 jingle.mp4
python skills/procwright/scripts/pcg.py sfx --chip PCSPK --preset explosion --seed 1 --wav boom.wav
python skills/procwright/scripts/pcg.py sfx --chip PCSPK --preset coin --range 100   # breaks, distinct, tuning
```

Mapping: square, saw and sine all become the timer square, tuned to within 2 cents. The timer cannot fade, so a tone stops once its envelope drops under a quarter. Noise sounds use PWM sample playback: timer channel 0 interrupts at 18.6 kHz (PIT / 64) and each interrupt sets a one-shot high time of 1..63 ticks, a 6-bit DAC, playing a seeded LFSR whose amplitude follows the envelope. The jingle is one voice that arpeggiates the chord every 1/60 s on held notes, with a PWM noise tick on the beats. Simplified: the cone is a one-pole 10 kHz low-pass and interrupt jitter is ignored. Details and sources: kb/chip-era.md.

## Listen

**▶ jump, seed 1**

https://github.com/user-attachments/assets/4182d0be-7711-4e5a-93d6-666bb700928e

**▶ coin, seed 1**

https://github.com/user-attachments/assets/6ceff6d2-62d3-4ff0-916d-4f8353763d34

**▶ laser, seed 1**

https://github.com/user-attachments/assets/a21201a9-a1b4-433e-b08f-86eafc13e095

**▶ explosion, seed 1**

https://github.com/user-attachments/assets/7ea54d52-6b12-4cdd-98de-ae4463ced2f7

**▶ powerup, seed 1**

https://github.com/user-attachments/assets/2031b1a7-52ae-4fbc-b938-9cc271627609

**▶ hit, seed 1**

https://github.com/user-attachments/assets/31e448bc-1987-4604-8b9c-44ed99363bd7

**▶ blip, seed 1**

https://github.com/user-attachments/assets/71f0f3ab-db98-46a4-a082-b4d25c3ac7dd

**▶ jingle, seed 1**

https://github.com/user-attachments/assets/0642830c-6964-424a-8e67-e0cd1fc4c573

See also [Apple II speaker sounds](Generator-chip-APPLE2), [Commodore 64 SID chip sounds](Generator-chip-SID), [NES chip sounds](Generator-chip-NES), [Gallery: Chip-era sound](Gallery-Audio-Chips), [Recipes: Chip-era sound](Recipes-Audio-Chips).
