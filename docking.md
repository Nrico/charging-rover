# How the rover should find its dock

There is no program for the rover yet. This is the behavior that worked in simulation, written down for whoever writes one. The simulation gave the rover its exact position. A real rover has to get that from the camera, and that part is untested.

## What the program needs to know

| It needs | Where it comes from |
|---|---|
| How far away the dock is, how far to one side, and at what angle | The camera, looking at the 30 mm marker on the dock |
| Whether it is touching the dock | D4 reads about half of the 5 V supply when it is, and about zero when it isn't |
| How full the battery is | D3 reads half of the battery's voltage |

The right servo is on D0 and the left one on D1. They face opposite ways, so driving straight means turning them in opposite directions.

## Drive in

1. **Turn toward the middle line of the dock.** For every millimeter off to one side, aim about 1.1° back toward the line, up to 65°.
2. **Turn on the spot first** if it is more than 25° away from where it should aim. Then drive.
3. **Drive at 65 mm a second.** Slow to 45 mm a second for the last stretch.
4. **Keep pushing gently for half a second** after it touches, then stop.

## Try again

If it is close to the dock but more than 5 mm to one side or 9° crooked, it backs straight out at 65 mm a second and starts over.

If it ends up beside or behind the dock, it drives around to the front before it turns in.

## Leave

When the battery is full, it backs straight out until it is clear, then turns and drives away. In the simulation it came back when the battery fell to 78%. That number made a short demonstration. Pick a sensible one for your battery.

## Keep it safe

- Stop both servos if the camera loses the marker, or if the rover pushes for more than a second or two without touching.
- Stop driving when the battery gets low, wherever it is.
- Don't count on the program to protect the battery. That is the job of the cell's own protection circuit and the charger on the board.
