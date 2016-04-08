The MOARdV Flight Systems update to the [Yarbrough Mk. 1-1A2](http://forum.kerbalspaceprogram.com/index.php?/topic/88604-wip-105-2-kerbal-command-pod-mk-1-1-a2-alpha-04-spacedock) two-kerbal command pod is a modernized design, including multiple digital displays and MFDs.

## Quickstart
Probably the first thing you'll want to find is the light switch.

![Panel Lights](http://imageshack.com/a/img923/632/Gnu1Xz.jpg)

From the Command Pilot's seat (left seat), look at the top-left corner of the central console, next to the docking port status lamps and the auxiliary timer for the switch labeled `PANEL LT`.  Once you flip this switch on, navigating the controls becomes much, much easier.

If you haven't skimmed through the "How to" pages on this wiki, you should do that before you go much farther into the IVA.  I strongly recommend [How to FDAI](How to FDAI), at the very least.

## Command Pilot's Station
The Command Pilot (left seat) is responsible for most aspects of flight management.  It consists of the command pilot console, the left bulkhead console, and the right command pilot console.

### Command Pilot Console
![Command Pilot](http://imageshack.com/a/img921/7867/ihlW70.jpg)

(TODO)

### Left Bulkhead Console
![Left Bulkhead](http://imageshack.com/a/img923/1909/VBSq9e.jpg)

The left bulkhead console provides access to commonly-used MechJeb Smart A.S.S. functions, as well as SAS mode selectors (note that SAS must be switched on for the mode selectors to take effect - the switch is on the primary switch console).

### Right Command Pilot Console
![CP Right](http://imageshack.com/a/img922/2724/6JMYzF.jpg)

The right command pilot console contains three control / instrument groups.

### Docking Group
The Docking Group provides flag indicators that show when the docking port is ready and when the docking port is docked.  It also contains a button that can be used to detach the dock.  NOTE: These controls work best when the craft has a single docking port.  They can not differentiate between multiple ports on the same vessel, and they will not control docking ports on a vessel docked to this one.

### Aux Timer
The Auxiliary Timer display provides several modes of operation, depending on the position of the knob.  Indicator flags show which mode is active.

* `MET` - The timer displays mission elapsed time.
* `ATM` - The timer displays how long until the craft next enters or exits the atmosphere, or 0 if the current orbit doesn't cross the top of the atmosphere.
* `SOI` - The timer displays how long until the craft transitions to the next Sphere of Influence, or 0 if the craft isn't leaving its current SoI.
* `KAC` - The timer displays the next Kerbal Alarm Clock alarm time, or 0 if KAC is not installed or no alarms affect the current vessel.
* `LAUNCH` - The timer displays the estimated time until launch.  The craft must be landed, and it must have a craft in orbit selected as a target.  This timer is not exact, but it'll place your craft fairly close if you follow a normal launch profile.
* `LANDING` - The timer displays the estimated time until the craft lands.  This feature requires MechJeb to be installed, and it requires the Landing Computer to be enabled (right-most switch at the top of the center console).

### Speed Display
The Speed Display shows current speed in meters per second.  It can be configured in one of four modes.

* `AUTO` - The speed display shows the same speed that is displayed above the navball in the external view.  KSP will automatically select one of these modes, or the command pilot can select it by pressing the `MODE` button near the upper left corner of the Command Pilot Console.
* `SRF`, `ORB`, `TGT` - The speed display shows the surface speed, orbital speed, or target-relative speed, regardless of the auto speed mode.

## Center Console
The center console provides common access to a number of flight status instruments as well as the primary switch console and the overhead status lamps.

### Flight Status Instruments
(todo)

### Primary Switch Console
(picture todo)

The primary switch console contains four rows of five switches.

#### Row 1
* `PANEL LT` - Toggles the panel backlights.  This makes it much easier to read the instruments.
* `OVHD LT` - Toggles the cabin lighting, so the rest of the pod is not as dark.
* `EXT LT` - Toggles external lights.
* `LDG. GEAR` - Toggles landing gear.
* `BRAKE` - Toggles brakes.

#### Row 2 and Row 3
* `AG1` through `AG0` - Action group switches are on the middle two rows of the console.

#### Row 4
* `SAS` - Toggles SAS.
* `PREC CTL` - Toggles Precision Control mode.
* `RCS` - Toggles RCS.
* `RADAR` - Enables target acquisition radar (when installed).
* `FUEL CELL` - Enables onboard generators or fuel cells (when installed).
