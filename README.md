# Delta Robot

![The delta robot moving](Media/movement.gif)

A small three-arm pick-and-place robot, modeled part by part in SOLIDWORKS 2026.
It has 22 different parts, 120 in the full assembly, with a 27-step exploded view and a motion study.

**© 2026 Youssef Mohamed ([yusuf-unipd](https://github.com/yusuf-unipd)). For educational use, no commercial use. See [License](#license).**

| Key figure | Value |
|---|---|
| Work area | Ø290 × 100 mm |
| Drive | 3 × NEMA 17 stepper motors with 5.18:1 planetary gearboxes |
| Upper arm / forearm rod | 130 mm / 300 mm |
| Tool | Vacuum suction cup |
| Frame | 30 × 60 mm aluminum profiles and 10 mm plates |
| Payload | About 0.3 kg (estimate, not tested) |

## Look at it

- **In your browser:** [open the 3D model](Export/Delta%20Robot.stl) and turn it around
- **Video:** [time-lapse of the design process](Media/design-timelapse.mp4) (1:19)

![The robot coming together piece by piece](Media/assembly.gif)

## Files

| File | What it's for |
|---|---|
| [Delta Robot.step](Export/Delta%20Robot.step) | Opens in almost any CAD program |
| [Delta Robot.stl](Export/Delta%20Robot.stl) | 3D view in the browser |
| [Media](Media) | Picture, animations and video |

The editable SOLIDWORKS files are not included.

## Status

This is a design concept. It was checked for collisions at 20 positions in the work area.
Strength, tolerances, spring forces, wiring and control have not been checked, so don't build it as it is.

## License

© 2026 Youssef Mohamed, licensed under [CC BY-NC-SA 4.0](LICENSE)
([short version](https://creativecommons.org/licenses/by-nc-sa/4.0/)).

"Educational use only" on the model means:

- You can use, change and share it for learning, teaching and other non-commercial projects.
- You must credit Youssef Mohamed and share your changes under the same license.
- Commercial use needs my written permission.

## Credits

Modeled with the help of an AI assistant. The gear motor is a simplified model of the StepperOnline 17HS19-1684S-PG5.
