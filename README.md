# Self-charging rover

<img src="images/docking.gif" width="720" alt="A small cream rover drives up to its red and cream dock. Its eye turns green while it charges, then it backs out.">

A palm-sized rover with a camera for an eye. When its battery runs low, it is meant to look for the marker on its dock, drive in nose first and charge through two metal strips.

**This is a design to finish, not a kit that works.** The body, the dock and the wiring are drawn. The driving program isn't written. Nothing has been printed or tested. In simulation it docked even when it arrived 5 mm to one side or 8° crooked.

- **[Build it](BUILD.md)**: 22 steps with pictures, about 59 g of filament
- **[How it should find its dock](docking.md)**: the behavior from the simulation, for whoever writes the program

It charges a lithium battery from a homemade dock. Have someone qualified check the design and wiring before you power it, and stay with it while it charges.

<img src="images/step-22.png" width="620" alt="The rover on its two wheels in front of its dock, which has a marker card on the back">

## What you need

**In the rover**

- Seeed Studio XIAO ESP32-S3 Sense, without header pins soldered on
- 2 SG90-size servos, the 360° continuous-rotation kind, with horns and screws
- 3.7 V LiPo battery with its own protection circuit, size 503035, 500 mAh
- Slide switch, C&K 1101M2S3CQE2
- 1N5819 Schottky diode
- 470 µF 10 V capacitor, 8 mm across
- 4 resistors, 220 kΩ, 1/8 W
- JST-PH 2-pin plug and socket pair that matches the battery
- 2 nitrile O-rings, 40 mm inside × 3 mm thick, for tires
- Nickel strip, 5 × 0.15 mm, two pieces 25 mm long

**In the dock**

- 5 V USB-A charger, 1 A or more, from a known brand
- USB-A cable with bare ends, about 1 m
- 0.5 A resettable fuse, 6 V or more
- Nickel strip, 8 × 0.15 mm, two pieces 32 mm long
- 3 stick-on rubber feet, 8 × 2 mm
- A marker printed on matte card, 30 mm square

**For both:** 26 AWG silicone wire, 30 AWG wire-wrap wire, heat-shrink tube, thin double-sided tape and solder.

**Tools:** fine-tipped soldering iron, multimeter, calipers, wire strippers, small Phillips screwdriver, scissors and tweezers.

## Print

[charging-rover.3mf](print/charging-rover.3mf) has the rover and the dock. Use PETG. Measure your servos and battery first: they vary, and the body is drawn close around them.

## The wiring

<img src="images/wiring.png" width="760" alt="Wiring of the rover and its dock. The build steps say the same in words.">

The charger is on the board, so the dock only supplies 5 V. The switch cuts the battery and the servos, which means the battery charges only while the rover is switched on.

## The design files

`design/` holds the source of every part as plain text: the sizes, shapes and how they fit together. The parts were designed with Claude in its 3D Builds tool, and the text is written for that tool. To print, you only need the files in `print/`.

## License

[MIT](LICENSE). Build it, change it, share it.
