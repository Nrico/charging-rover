# Build the self-charging rover

**There is no driving program yet.** These steps give you a wired rover and dock, ready for code. [How it should find its dock](docking.md) describes the behavior that worked in simulation.

Nothing here has been printed or tested. The circuit charges a lithium battery, so have someone qualified check the design and wiring before you power it.

## Before you print

- **Measure your servos.** Case 22.8 × 12.2 × 22.7 mm, and 32.2 mm over the ears.
- **Measure your battery.** No thicker than 5.2 mm.
- **Measure your camera block.** No wider than 8.8 mm.
- **Check that the servos spin all the way round.** They must say 360° or continuous rotation. An ordinary servo stops after half a turn.

If your parts are a different size, the design needs changing before you print.

<img src="images/parts.png" width="760" alt="The printed parts: rear body, front cover, eye, nose, two wheels, dock tray and dock lid">

Print one of each and two wheels, in PETG. It takes about 59 g.

## Put it together

The part you're adding is in color. Parts already in place are pale.

### 1. Load and test the board first

<img src="images/step-01.png" width="620" alt="Load and test the board first">

- Clip its antenna on and plug in USB-C.
- Load a camera test, such as the CameraWebServer example in the Arduino software, and check the picture now, while everything is easy to reach.
- Unplug it before you solder.

### 2. Wire and fit the nose strips

<img src="images/step-02.png" width="620" alt="Wire and fit the nose strips">

- Cut two strips 25 mm long and round their corners.
- Solder 90 mm of 30 AWG wire flat on one end of each, away from the plastic.
- Feed the wire in through the nose's side slit and out of the back, then tuck that end in.
- Wrap the strip round the corner and tuck it into the front slit.
- With the nose pointing at you, red is on the left.

### 3. Click the nose into the cover

<img src="images/step-03.png" width="620" alt="Click the nose into the cover">

- Push it in from the inside, wires last, until both sides click behind it.
- Check with a meter that the two strips don't touch each other.

### 4. Click the eye into the cover

<img src="images/step-04.png" width="620" alt="Click the eye into the cover">

- Push it straight in from the inside, open side down, until its two legs click.

### 5. Solder the charging wire and diode

- Diode: striped end to the board's 5V pin, other end to the red nose wire.
- Black nose wire to GND.
- Cover every joint with heat-shrink.

### 6. Add the battery leads and sensing resistors

- Solder a red and a black lead to the two battery pads on the board's back. Minus is the pad nearest USB, plus is the far one. The red one goes to the switch later.
- 220 kΩ from battery plus to D3, and another from D3 to GND.
- 220 kΩ from 5V to D4, and another from D4 to GND.
- Your code can then read the battery and tell when it's docked.

### 7. Click the board into the cover

<img src="images/step-07.png" width="620" alt="Click the board into the cover">

- Peel the film off the lens and seat the camera in the eye.
- Press the board between its two springy sides, USB-C toward the roof.
- Stick the antenna flat on the inside of one side wall, away from the wires.

### 8. Tilt in the battery, unplugged

<img src="images/step-08.png" width="620" alt="Tilt in the battery, unplugged">

- Wires at the top. Lean the top toward you, slide the lower end down behind the switch cradle, then stand it up against the back.
- Never push it with a tool, and don't use a cell that is dented or swollen.

### 9. Wire and slide in the power switch

<img src="images/step-09.png" width="620" alt="Wire and slide in the power switch">

- Move the slider to the I end. With a meter, find which end pin joins the middle pin there. Cut off the other end pin.
- Cut the two pins you use to 2.5 mm. Solder a red wire to each, covered and bent toward you.
- Slide the switch in from the front, slider down through the floor slot. The I mark is on, and O is off.

### 10. Slide in both servos

<img src="images/step-10.png" width="620" alt="Slide in both servos">

- Shafts outward and nearer the bottom. Their ears run in the slots.
- Bring the leads forward, over or under the servos.

### 11. Join the servo wires

This is the whole circuit. Only the wires from the switch and to the servos are new in this step.

<img src="images/wiring.png" width="760" alt="Wiring of the rover and its dock. The steps say the same in words.">

- Leave the battery unplugged and the switch at O.
- The battery socket's red goes to the switch's middle pin. The other pin feeds the board's battery plus and both servo reds, so O cuts them all.
- Both servo browns and the battery black go to battery minus.
- Cut each servo lead to about 70 mm. Put the capacitor across the servo red and brown, striped side to minus.
- Orange wires: right servo to D0, left to D1, seen with the nose toward you.
- Cover every joint.

### 12. Check the polarity, then plug in

- Battery plugs aren't all wired alike. Check with a meter that the plug's plus meets the lead to the switch.
- Plug it in, then slide the switch to I. The board should start, and the servos should turn when told.
- Slide it to O. Everything should stop.
- If anything gets warm, unplug it at once.

### 13. Click the two halves together

<img src="images/step-13.png" width="620" alt="Click the two halves together">

- Tuck the plug and capacitor beside the board, clear of the hooks.
- Line up the tongue in the cover's floor with the switch slot.
- Push until all four hooks click.
- To open it, press the hooks in through the windows, top and bottom.

### 14. Stretch the tires onto the wheels

<img src="images/step-14.png" width="620" alt="Stretch the tires onto the wheels">

### 15. Press the horns into the wheels

<img src="images/step-15.png" width="620" alt="Press the horns into the wheels">

- Use the straight two-arm horns, flat side in, hub toward the body.

### 16. Push the wheels on and screw them

<img src="images/step-16.png" width="620" alt="Push the wheels on and screw them">

- These two screws, from the servos' bags, are the only ones.
- Stop when snug. The wheels should turn without rubbing.

### 17. Put the feet on the dock

<img src="images/step-17.png" width="620" alt="Put the feet on the dock">

- Clean the three round seats first.

### 18. Prepare the dock strips and cable

- Cut two strips 32 mm long and round their corners.
- With the charger unplugged, solder the fuse in line with the cable's red wire, then red to one strip and black to the other.
- Insulate the cable's spare wires separately. Cover the fuse and joints.

### 19. Tape the strips to the fingers

<img src="images/step-19.png" width="620" alt="Tape the strips to the fingers">

- Use thin tape along each finger's inner side, and fold the strip round the tip.
- Stand with the cable opening toward you: red goes on the left finger, black on the right.
- Keep the strips level with each other, so the nose meets both.
- Bend the cable round both posts and out of the back.

### 20. Click the lid on

<img src="images/step-20.png" width="620" alt="Click the lid on">

- To take it off, press its tabs in through the side windows.

### 21. Stick on the marker

<img src="images/step-21.png" width="620" alt="Stick on the marker">

- Print the marker that your code looks for, 30 mm square, on matte card.

### 22. Check the dock, then try it

<img src="images/step-22.png" width="620" alt="Check the dock, then try it">

- Plug the charger in. With the cable opening toward you, a meter should read about +5 V on the left finger.
- Switch the rover to I and roll it in by hand, wheels up onto the plate. The board's 5V pin should read about 4.7 V.
- The battery charges only with the switch at I. At O the board can still run from the dock, but the battery and servos are cut off.
- Stay with it for the first full charge, on a surface that won't burn. Unplug it if the battery gets warm or swells.
- Keep keys and coins away from the fingers.

