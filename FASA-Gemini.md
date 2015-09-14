#OVERVIEW
_FASA Gemini Familiarization Manual_

The FASA Gemini pod is part of the [Frizzank Aeronautical Space Administration](http://forum.kerbalspaceprogram.com/threads/24867) mod package (FASA).  It provides a KSP-adapted version of the Gemini pod flown by NASA in the 1960s.  The MOARdV Flight Systems version 3.0 edition of the FASA Gemini IVA provides a functional interior based on the original Project Gemini cockpit layout, with a number of allowances made to fit in with KSP play and the expanded utility of the pod in ahistorical missions.  This version of the IVA is compatible with FASA versions 5.36 and later (and likely many earlier versions).

The documentation below reflects an in-progress development of this IVA.  It may include incomplete features and temporary props.  It may also describe some features that are not available yet.

#FEATURES
In addition to a new IVA configuration, detailed below, the FSR edition includes Module Manager overrides to make the following changes to FASA:

<a target="_blank" href="https://imageshack.com/i/nm3s8zj"><img src="http://imagizer.imageshack.us/v2/640x480q90/850/3s8z.jpg" border="0"></a>
* The FASA Probe Camera includes an RPM-compatible external camera, providing periscope functionality.

<a target="_blank" href="https://imageshack.com/i/exEOOdoup"><img src="http://imagizer.imageshack.us/v2/640x480q90/537/EOOdou.png" border="0"></a>
* The FASA Gemini Docking Nosecone likewise includes an RPM-compatible external camera.  In addition, the nose cone includes a radar capable of locking on to targets within 200km of the craft and 30 degrees of the nose.

#INSTRUMENT PANELS
This section details the instruments and controls found within the FASA Gemini pod.  This section uses the historical terminology to refer to the crew: the _Command Pilot_ sat in the left seat and was responsible for flying the space craft; the _Pilot_ sat in the right seat, and (in later missions) was responsible for EVA and certain scientific experiments.

This overview will progress from left to right within the cockpit, starting with the Command Pilot's consoles, crossing over the center console, and ending with the Pilot's consoles.

## Left Switch and Circuit Breaker Panel
<a target="_blank" href="https://imageshack.com/i/ey503ccUj"><img src="http://imagizer.imageshack.us/v2/640x480q90/538/503ccU.jpg" border="0"></a>

_Left Switch and Circuit Breaker Panel_

The Left Switch and Circuit Breaker Panel provides the Command Pilot access to the action group controls.  AG1 through AG5 are on the top row, while AG6 through AG0 (AG10) are on the bottom row.  In the above illustration, AG1 is on, all other AGs are off.

In addition, the Command Pilot's EVA hatch lever is positioned on the left sidewall above and aft of the panel.

## Command Pilot Main Instrument Panel
<a target="_blank" href="https://imageshack.com/i/p1bznEbtj"><img src="http://imagizer.imageshack.us/v2/640x480q90/901/bznEbt.jpg" border="0"></a>

_Command Pilot Main Instrument Panel_

The Command Pilot Main Instrument Panel provides most of the instrumentation required to operate the Gemini capsule during all phases of flight.  It is divided into several sections.

### Engine Control
<a target="_blank" href="https://imageshack.com/i/iprOzf32j"><img src="http://imagizer.imageshack.us/v2/640x480q90/673/rOzf32.jpg" border="0"></a>
_Engine Control Group_

The Engine Control Group consists of a master Engine Arm switch located on the left side of the panel, Full Throttle and Cut Throttle illuminated control buttons on the lower left corner of the panel, engine throttle and thrust indicators on the upper right side of the panel, and Engine Overheat and Engine Fault warning lamps adjacent to the throttle / thrust instrument.

### Flight Director
<a target="_blank" href="https://imageshack.com/i/idXAjznPj"><img src="http://imagizer.imageshack.us/v2/640x480q90/661/XAjznP.jpg" border="0"></a>

_Flight Director Group_

The Flight Director Group is a multi-mode instrument cluster design to assist in multiple phases of the flight.  It consists of the Nav Ball, the FDN Mode selector switch, the Flight Director Needle display (center MFD), the Range / Range-Rate display (far right MFD), an LED time display, and an LED distance / velocity display.

#### Nav Ball
The Nav Ball should be familiar to anyone who's played Kerbal Space Program.

#### Flight Director Mode Selector Switch
The FD Mode Selector switch controls the behavior of the remainder of the instruments in this group.  It has four settings: Standby, Maneuver, Target, and Blunt End Forward.

When set to Standby (STBY), the Flight Director is idle.  The FDN display, the Range/Range-Rate display, and the LED distance / velocity display are in standby mode and do not display information.  If a target is selected and the Gemini craft is landed or in a pre-launch configuration, the LED time display will show the countdown to launch-to-rendezvous _(upcoming feature)_.

When set to Maneuver (MNV), the Flight Director is configured to execute a maneuver node.  The Range/Range-Rate display is in standby mode.  The FDN display will show the yaw/pitch offset to align the craft with an active maneuver node.  The needles display alignment within 20 degrees of the axis.  The LED time display will display time until the next maneuver node (or time since the node, if counting upwards), while the LED d/v display will show the delta-V remaining for the active maneuver node.

When set to Target (TGT), the Flight Director provides information needed to rendezvous with a targeted vessel.  The FDN display shows the yaw/pitch offset to align the craft with a target, within 20 degrees.  The Range/Range-Rate display shows distance (out to 10km) and closure rate (in m/s) as numeric values, while the crosshairs show X and Y relative velocity (up to 5 m/s).  The LED time display shows the time to closest approach to the target within the next orbit, and the LED d/v display shows the closest distance in kilometers (with 100 meter accuracy).

When set to Blunt End Forward (BEF), the Flight Director provides information relevant to re-entry - keeping the blunt end (the side with the heat shields) pointed towards the direction of travel.  In this mode, the Range/Range-Rate display is in standby mode, as is the LED d/v display.  The FDN display shows the yaw/pitch offset to align the back of the craft with the surface velocity vector, with a range of +/- 20 degrees on each axis.  The LED time display shows estimated time to landing, if available.

#### Flight Director Needle Display
The FDN Display uses a MFD prop to simulate the needles found on the Gemini Flight Director instrument.  The needles are represented by a crosshairs symbol that moves across the screen to help align the craft.  The object that the crosshairs point at depend on the mode of the flight director switch, above.

#### Range / Range-Rate Display
The R/RR Display uses a MFD prop to simulate the Gemini Range/Range-Rate Instrument used for rendezvous and docking.  This instrument is only used in Target (TGT) mode.  It provides information about the distance to the target (out to 10km), the rate of closure to the target, and the lateral and vertical relative velocity components.

#### LED Time Display
The LED time display, located directly below the Nav Ball, provides time information relevant to the current FD mode.  The time is displayed with four hours digits, two minutes digits, and two seconds digits (HHHH:MM:SS).

#### LED Distance / Velocity Display
The LED d/v display reports either velocity or distance information, depending on the current FD mode.  When the FD is set to Maneuver (MNV), the display shows delta-V (in m/s) remaining on the current maneuver.  When the FD is in Target (TGT), the display reports the distance at closest approach to the target, in km.  The LED is a five-segment display with one decimal of precision (####.#).

### Altitude
<a target="_blank" href="https://imageshack.com/i/p3Pxf4p2j"><img src="http://imagizer.imageshack.us/v2/640x480q90/903/Pxf4p2.jpg" border="0"></a>

_Altitude Group_

The Altitude Group provides information related to craft altitude.  Most of these instruments operate during launch / reentry.  The Altitude group consists of a radar altimeter, an atmosphere gauge, a vertical speed indicator, and an altimeter.

The radar altimeter is placed at the top left of the panel, next to the indicator lamps of the Recovery Group.  The radar altimeter operates when the craft is below 1500 meters.  The knob on the lower right corner of the radar altimeter can be used to adjust the warning altitude.  The warning altitude provides an audible cue that the craft is near the ground.  The current setting of the warning altitude can be determined by looking at the orange triangle on the edge of the dial.

The atmosphere gauge provides an approximate atmospheric depth.

The vertical speed indicator provides information on whether the craft is climbing or descending, with a range of +/- 200 meters per second.  This indicator operates in orbit as well as in the atmosphere.

The altimeter, located on the bottom of the panel adjacent to the Engine Control Group, reports craft altitude up to 100,000 meters.

### Speed
<a target="_blank" href="https://imageshack.com/i/pbmHCJPHj"><img src="http://imagizer.imageshack.us/v2/640x480q90/911/mHCJPH.jpg" border="0"></a>

_Speed Group_

The Speed Group provides readouts related to craft speed.  The Speed Group consists of a Mach Speed gauge, an LED Speed Display, a Speed Mode button, and Speed Mode indicator lamps.

The Mach Speed gauge operates only in the atmosphere, and it indicates speeds of Mach 3.0 or lower (Mach 2.0 or lower on the dial gauge).

The LED Speed Display displays the current speed in one of three modes: Surface Speed, Orbital Speed, or Target Relative Speed.  The three speed mode indicator lamps to the left of the display report the current speed: the bottom green lamp illuminates when the speed is surface-relative.  The middle blue lamp illuminates when the speed is orbital speed.  The upper yellow-white lamp illuminates when the display is in Target Relative mode.

The Speed Mode button selects which mode is active.

### Rendezvous Operations
<a target="_blank" href="https://imageshack.com/i/ey5EF81Fj"><img src="http://imagizer.imageshack.us/v2/640x480q90/538/5EF81F.jpg" border="0"></a>

_Rendezvous Operations Group_

The Rendezvous Operations Group provides controls and instruments related to rendezvous.  It consists of the RCS translation controls, the Precision Mode switch, the Monopropellant Fuel gauge, and the RCS Enabled and Approach indicator lamps.  The Precision Mode switch can be used to allow for finer control of the craft during docking operations.  The Monopropellant Fuel Gauge reports the fuel available for docking operations.  The RCS enabled lamp illuminates when RCS has been switched on.  The Approach indicator lamp lights up when the spacecraft is getting closer to its target.

### Recovery
<a target="_blank" href="https://imageshack.com/i/exdgmGQTj"><img src="http://imagizer.imageshack.us/v2/640x480q90/537/dgmGQT.jpg" border="0"></a>

_Recovery Group_

The Recovery Group provides information during the reentry and landing phases of the mission.

On the left side of the console are a Parachute Armed indicator, the emergency Parachute Deploy illuminated button, and three indicator lamps.  The upper lamp illuminates green when Periapsis is between 25km and 35km, providing for a nominal reentry profile.  The middle lamp illuminates at 8.5km to indicate that the drogue chute should deploy, since the craft is subsonic at this altitude during nominal reentry.  The lower lamp illuminates at 3.0km to indicate that the main chute should be deployed.

_(The Parachute Armed indicator functions only when RealChute is installed.  The 8.5km and 3.0km altitudes were chosen for use with RealChute, although the ModuleManager configs included in RealChute for FASA Gemini have not been updated for KSP 1.0.4)_

On the upper right side of the console is a G-meter gauge to report g-forces on the pod.  There are also four indicators: Air Braking, illuminated when at least 0.05g of atmospheric drag is affecting the craft while the craft is unpowered; Ablation, illuminated when the heat shield is ablating; High G, illuminated when the craft is undergoing at least 3g of acceleration; and Speed, which illuminates when the craft is less than 1500 meters from the surface and descending at a rate that will cause catastrophic impact damage.

### Abort
<a target="_blank" href="https://imageshack.com/i/f091tzLXj"><img src="http://imagizer.imageshack.us/v2/640x480q90/540/91tzLX.jpg" border="0"></a>

_Abort Group_

The Abort Group on the Command Pilot's main panel consists of the abort button on the left side of the panel.  The button is a two-stage system, consisting of a safety cover to prevent accidental presses as well as the abort button.  Typical flight procedures have the Command Pilot open the safety cover prior to launch, and close the cover once the craft has passed the abort point during ascent.

## Overhead Switch and Circuit Breaker Panel
(illustration goes here)

## Center Console (Upper Assembly)
(illustration goes here)

## Center Console (Lower Assembly)
(illustration goes here)

## Pilot Main Instrument Panel
(illustration goes here)

## Right Switch and Circuit Breaker Panel
(illustration goes here)
