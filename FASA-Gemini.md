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

_Command Pilot Main Instrument Panel_

The Command Pilot Main Instrument Panel provides most of the instrumentation required to operate the Gemini capsule during all phases of flight.  It is divided into several sections.

### Engine Control

_Engine Control Group_

The Engine Control Group consists of a master Engine Arm switch located on the left side of the panel, Full Throttle and Cut Throttle illuminated control buttons on the lower left corner of the panel, engine throttle and thrust indicators on the upper right side of the panel, and Engine Overheat and Engine Fault warning lamps adjacent to the throttle / thrust instrument.

### Flight Director

_Flight Director Group_

The Flight Director Group is a multi-mode instrument cluster design to assist in multiple phases of the flight.  It consists of the Nav Ball, the FDN Mode selector switch, the Flight Director Needle display (center MFD), the Range / Range-Rate display (far right MFD), an LED time display, and an LED distance / velocity display.

#### Nav Ball

#### Flight Director Mode Selector Switch
#### Range / Range-Rate Display

#### LED Time Display

#### LED Distance / Velocity Display

### Altitude

_Altitude Group_

The Altitude Group provides information related to craft altitude.  Most of these instruments operate during launch / reentry.  The Altitude group consists of a radar altimeter, an atmosphere gauge, a vertical speed indicator, and an altimeter.

The radar altimeter is placed at the top left of the panel, next to the indicator lamps of the Recovery Group.  The radar altimeter operates when the craft is below 1500 meters.  The knob on the lower right corner of the radar altimeter can be used to adjust the warning altitude.  The warning altitude provides an audible cue that the craft is near the ground.  The current setting of the warning altitude can be determined by looking at the orange triangle on the edge of the dial.

The atmosphere gauge provides an approximate atmospheric depth.

The vertical speed indicator provides information on whether the craft is climbing or descending, with a range of +/- 200 meters per second.  This indicator operates in orbit as well as in the atmosphere.

The altimeter, located on the bottom of the panel adjacent to the Engine Control Group, reports craft altitude up to 100,000 meters.

### Speed

_Speed Group_

The Speed Group provides readouts related to craft speed.  The Speed Group consists of a Mach Speed gauge, an LED Speed Display, a Speed Mode button, and Speed Mode indicator lamps.

The Mach Speed gauge operates only in the atmosphere, and it indicates speeds of Mach 3.0 or lower (Mach 2.0 or lower on the dial gauge).

The LED Speed Display displays the current speed in one of three modes: Surface Speed, Orbital Speed, or Target Relative Speed.  The three speed mode indicator lamps to the left of the display report the current speed: the bottom green lamp illuminates when the speed is surface-relative.  The middle blue lamp illuminates when the speed is orbital speed.  The upper yellow-white lamp illuminates when the display is in Target Relative mode.

The Speed Mode button selects which mode is active.

### Rendezvous Operations

_Rendezvous Operations Group_

The Rendezvous Operations Group provides controls and instruments related to rendezvous.  It consists of the RCS translation controls, the Precision Mode switch, the Monopropellant Fuel gauge, and the RCS Enabled and Approach indicator lamps.  The Precision Mode switch can be used to allow for finer control of the craft during docking operations.  The Monopropellant Fuel Gauge reports the fuel available for docking operations.  The RCS enabled lamp illuminates when RCS has been switched on.  The Approach indicator lamp lights up when the spacecraft is getting closer to its target.

### Recovery

_Recovery Group_

The Recovery Group provides information during the reentry and landing phases of the mission.

On the left side of the console are a Parachute Armed indicator, the emergency Parachute Deploy illuminated button, and three indicator lamps.  The upper lamp illuminates green when Periapsis is between 25km and 35km, providing for a nominal reentry profile.  The middle lamp illuminates at 8.5km to indicate that the drogue chute should deploy, since the craft is subsonic at this altitude during nominal reentry.  The lower lamp illuminates at 3.0km to indicate that the main chute should be deployed.

_(The Parachute Armed indicator functions only when RealChute is installed.  The 8.5km and 3.0km altitudes were chosen for use with RealChute, although the ModuleManager configs included in RealChute for FASA Gemini have not been updated for KSP 1.0.4)_

On the upper right side of the console is a G-meter gauge to report g-forces on the pod.  There are also four indicators: Air Braking, illuminated when at least 0.05g of atmospheric drag is affecting the craft while the craft is unpowered; Ablation, illuminated when the heat shield is ablating; High G, illuminated when the craft is undergoing at least 3g of acceleration; and Speed, which illuminates when the craft is less than 1500 meters from the surface and descending at a rate that will cause catastrophic impact damage.

### Abort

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
