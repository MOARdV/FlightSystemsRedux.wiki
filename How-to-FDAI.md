The FDAI (Flight Director / Attitude Indicator) is a replacement for the NavBall.  It provides more information and greater control than the stock NavBall.  There are three components to the FDAI: The FDAI instrument itself, the FDAI GUID mode control panel, and the scale selector switches.  Each are described below.

## FDAI Instrument
The FDAI contains a replacement NavBall, which should be familiar to KSP'ers.  The NavBall in the FDAI functions in the same way as the stock NavBall, but without the glowing direction indicator icons.  In addition to the NavBall, there are three Error Scale needles, three Rate indicator arrows, and one roll indicator chevron.  An error flag extends when an invalid mode is selected, and a docking flag extends when the error needles are in docking port alignment mode.

(image here)

### Error Scale Needles
Error scale needles provide feedback on aligning the front of the craft with the vector selected on the GUID mode panel (see below).  There are three needles, one each for roll, yaw, and pitch.  Under normal conditions, the roll needle (the top needle) is set to the neutral position.  It is only engaged for docking port alignment.  The pitch needle (on the right) and the yaw needle (on the bottom) provide feedback on which direction the craft needs to rotate to point at the selected direction.

## FDAI GUID Mode Control Panel
The mode control panel selects which vector the error needles display.  In addition to the six cardinal orbital vectors (prograde, retrograde, radial in, radial out, normal, and anti-normal), the FDAI can be configured to show surface velocity prograde and retrograde, as well as the maneuver node vector, target direction, and target-relative prograde and retrograde.  In addition, the GUID can be used to place the FDAI in docking port alignment mode, allowing the pilot to align the craft with a targeted docking port.  Each of these modes is discussed below.  There is a mode dial, a +/- selector switch, and a Sync to SAS switch on this panel.

(image here)

### Mode Dial

### +/- Selector Switch

### Sync to SAS Switch

## Scale Selector Switches
Two switches control the scale of the error needles and rate arrows.  These rate selectors allow the pilot to switch between coarse adjustments and fine-tuning.

(image here)

The FDAI ERR SCALE switch can set the maximum range of the error needles to +/- 12 degrees, +/- 60 degrees, or +/- 120 degrees.  The FDAI RATE SCALE switch sets the maximum reported rate of the rate arrows to +/- 10 degrees, +/- 50 degrees, or +/- 100 degrees.

## Example
Here's a multi-step example of using the FDAI.  We want to align our craft with prograde, so the GUID is set to ORBITAL +.

(image here)

We've set the FDAI ERR SCALE switch to 60, and the FDAI RATE SCALE to 12, since we know we're well off the desired direction, but there's no urgent hurry to turn the craft.

(image here)

At the start of the maneuver, the FDAI looks like this:

(image here)

Prograde is to the right and slightly above our current facing, and we're almost "upside down" relative to the surface below us.

The first step is to align yaw.  Because pitch is limited to +/- 90 degrees, pitch can report the same values when pointed the opposite direction from the target vector, so best practice if the craft is way off of the desired vector is to align yaw first, and then align pitch.

Once we swing the nose around, we get something similar to this.

(image here)

Yaw is now zeroed, so we're partially aligned.  Next step is to adjust pitch, which is about 20 degrees off based on the error needle and scale (scale = 60, so each yellow tick mark on the needle's scale indicator is 10 degrees).

(image here)

Pitch is now aligned, but the craft is still pitching up.  The Pitch Rate arrow is pointing at the 5th white tick mark.  Since our rate scale is set to 10, each tick mark is 1 degree, so we're still pitching 5 degrees per second.  We'll need to make some more pitch adjustments to zero the rate and correct for the overshoot.

(image here)

And here, finally, we've rolled the craft so the crew's heads are pointed "up" relative to the surface of the planet.  There's no real need to do so, of course. but it shows the roll indicator moving around.