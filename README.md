# YSH HUB

YSH HUB is my attempt at making my own open PCB USB HUB. :D
The idea is simple: 1 doenstream to 4 upstreams - usb hub ! 
I'm making the Hub from scratch in EasyEDA, so this project is also a way for me to learn more about PCB design and power supply.
![front](./ss/3dfront.png)
![back](./ss/3dback.png)
![pcb](./ss/pcb.png)
![sch](./ss/sch.png)

## Project Files

- [SCH](./YSH-Hub/YSH_HUB.kicad_sch) — Schematic File 
- [PCB](./YSH-Hub/YSH_HUB.kicad_pcb) — PCB File
- [Gerber Folder](./production) 

## Build using 

- Kicad
- started on EasyEda then moved to Kicad

## Status

The initial schematic and PCB design are ready. The next step is to review the design, get the PCB made, and test it.
On Screen it is Completed ! 

## Links

- [Forge Project](https://forge.hackclub.com/projects/4486)

## BOM 

| Designator | Footprint | Quantity | Value | LCSC Part # |
| --- | --- | --- | --- | --- |
| C1, C2, C3, C4, C5, C8, C9 | C0603 | 7 | 10uF | |
| D1 | SOD-323_L1.8-W1.3-LS2.5-RD | 1 | NSR0320MW2T1G | |
| U1 | SOP-16_L10.0-W3.9-P1.27-LS6.0-BL | 1 | SL2.1A | |
| USB1, USB2, USB3, USB5 | USB-A-TH_C46407 | 4 | USB-AF-90-14.4X13.6-H7.0-DIP | |
| USB4 | USB-AM-TH_AM90 | 1 | AM90 | |

[BMO](./production/YSH_Hub_bom.csv)
