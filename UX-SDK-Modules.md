UX SDK is now split into multiple modules. With this approach developers can pick and choose only the modules that they need. This page documents the released widgets and panels per module. More modules will be added in future releases, as well as more widgets and panels for each of the existing modules.

## Core Module
 |Module|Description|
|---|---|
| `UXSDKCore` | Basic functionalities required to make a flying application. Contains all the building blocks such as base classes for widgets, panels, UX keys. **All other modules depend on the Core module.** |

<details> 
<summary markdown="span">List of Core Widgets & Panels Released</summary>

  * [[Compass | Compass-Widget]]
  * [[FPV|FPV-Widget]]
  * [[Remaining Flight Time|Remaining-Flight-Time-Widget]]
  * [[System Status List|SystemStatusListWidget]]
    * [[eMMC Status | eMMC-Status-List-Item-Widget]] 
    * [[Flight Mode | Flight-Mode-List-Item-Widget]]
    * [[Max Altitude | Max-Altitude-List-Item-Widget]]
    * [[Max Flight Distance | Max-Flight-Distance-List-Item-Widget]]
    * [[Novice Mode | Novice-Mode-List-Item-Widget]]
    * [[Overview | Overview-List-Item-Widget]]
    * [[RC Battery | RC-Battery-List-Item-Widget]]
    * [[RC Stick Mode | RC-Stick-Mode-List-Item-Widget]]
    * [[Return-To-Home Altitude | Return-To-Home-Altitude-List-Item-Widget]]
    * [[SD Card Status | SD-Card-Status-List-Item-Widget]]
    * [[SSD Status | SSD-Status-List-Item-Widget]]
    * [[Travel Mode | Travel-Mode-List-Item-Widget]]
    * [[Unit Mode | Unit-Mode-List-Item-Widget]]
  * [[Telemetry|Telemetry-Panel-Widget]]
    * [[Base Telemetry| Base-Telemetry-Widget]]
    * [[AGL Altitude|AGL-Altitude-Widget]]
    * [[AMSL Altitude|AMSL-Altitude-Widget]]
    * [[Distance Home|Distance-Home-Widget]]
    * [[Distance RC|Distance-RC-Widget]]
    * [[Horizontal Velocity|Horizontal-Velocity-Widget]]
    * [[Location|Location-Widget]]
    * [[Vertical Velocity|Vertical-Velocity-Widget]]
    * [[VPS|VPS-Widget]]
  * [[Top Bar|Top-Bar-Panel-Widget]]
    * [[AirSense|Airsense-widget]]
    * [[Battery|Battery-Widget]]
    * [[Connection|Connection-Widget]]
    * [[Flight Mode|Flight-Mode-Widget]]
    * [[GPS Signal|GPS-Signal-Widget]]
    * [[Remote Controller Signal|Remote-Controller-Signal-Widget]]
    * [[Simulator Indicator|Simulator-Indicator-Widget]]
    * [[System Status|System-Status-Widget]]
    * [[Video Signal|Video-Signal-Widget]]
    * [[Vision|Vision-Widget]]

</details> 

## Flight Module
 |Module|Description|
|---|---|
| `UXSDKFlight` | Contains widgets which enable semi-autonomous and autonomous flights. |

<details> 
<summary markdown="span">List of Flight Widgets & Panels Released</summary>

  * [[Return Home|Return-Home]]
  * [[Take Off|Take-Off-Widget]]

</details>

## Map Module
 |Module|Description|
|---|---|
| `UXSDKMap` | Contains the Map Widget. |

<details> 
<summary markdown="span">List of Map Widgets & Panels Released</summary>

* [[Map|Map-Widget]]

</details> 

## Accessories Module
 |Module|Description|
|---|---|
| `UXSDKAccessory` | Widgets for drone accessories. |

<details> 
<summary markdown="span">List of Accessories Widgets & Panels Released</summary>

* [[RTK|RTK-Widget]]
  * [[RTK Enabled Widget|RTK-Widget#rtk-enabled-widget]]
  * [[RTK Satellite Status Widget|RTK-Widget#rtk-satellite-status-widget]]

</details> 