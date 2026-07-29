# CIB - California Two-Spot Octopus
<div align="center">

[![License: CC BY-NC-SA](https://img.shields.io/badge/License-CC_BY--NC--SA-purple.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![Hardware: CERN-OHL-S](https://img.shields.io/badge/License-CERN--OHL--S--2.0-purple)](https://gitlab.com/ohwr/project/cernohl/-/wikis/uploads/819d71bea3458f71fba6cf4fb0f2de6b/cern_ohl_s_v2.txt)
[![KiCAD](https://badgen.net/badge/icon/KiCAD?icon=kicad&label)](https://kicad.org/)
<!-- removed as not used in this repo ![Fusion 360](https://badgen.net/badge/icon/FUSION%20360?icon=autodesk&label) -->

</div>


| [![IchHier--15er (Diskussion), CC BY-SA 4.0 <https://creativecommons.org/licenses/by-sa/4.0>, via Wikimedia Commons](https://upload.wikimedia.org/wikipedia/commons/thumb/1/11/Abdopus_aculeatus_Saugn%C3%A4pfe.jpg/250px-Abdopus_aculeatus_Saugn%C3%A4pfe.jpg)](https://commons.wikimedia.org/wiki/File:Abdopus_aculeatus_Saugn%C3%A4pfe.jpgit) | Breakout board for Labjack U3 HV |
| ------------- |:-------------:|







Breakout board for Labjack U3 HV

### California Two-Spot Octopus -- Labjack U3 HV Breakout

This is a breakout PCB for a Labjack U3 HV, with 2.5 mm pitch screw headers to allow for quick wiring to the breakout PCB.

  * Digital IO ports are 5 V tolerant, there is no additional protection on the PCB.
  * Digital IO on ports C, E, F and M each have an LED that illuminates when 5V DC is applied
  * Digital IO port F is also set up as eight relay outputs, allowing up to eight 12/24 V (separate power supply required) to be driven from the T7 Labjack
  * Analogue in ports are taken via a potential divider to allow pre-scaling if required.
  * Additional terminals are available for 5V and Ground, as well as other pins, these are on the lower edge.


# Sub Modules

github.com/PhilipMcGaw/common_kicad

git submodule add https://github.com/PhilipMcGaw/common_kicad KiCAD/Common



