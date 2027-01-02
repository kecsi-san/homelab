# A 10-inch rack for the homelab

Researched 2027-01-02. No decision yet.

The goal is one small rack for four HP mini PCs (EliteDesk and ProDesk), their power bricks and a TP-Link LS1210GP switch.

## What has to fit

A 10-inch rack has about 222 mm between its posts, and one rack unit (U) is 44.45 mm high.

| Item | Size, W x D x H (mm) | Fits in |
|---|---|---|
| HP mini, each | 177 x 175 x 34 | 1U |
| LS1210GP | 209 x 126 x 26 | 1U, on a shelf |
| HP 65W brick | 106 x 47 x 28 | four side by side (188 mm) on one 1U shelf |
| HP 90W brick | 127 x 50 x 29 | four side by side (200 mm) on one 1U shelf |
| Switch power adapter | not found | measure it |

The switch is made for a desk or a wall and has no rack ears. It takes an external adapter, so there are five power supplies, or six with a USB backup disk.

### Height

| Use | U |
|---|---|
| Four minis | 4 |
| Switch | 1 |
| Bricks | 1 to 2 |
| Power strip | 1 |
| Total | 7 to 8 |

Take 9U or more to leave room for a patch panel, airflow or the backup disk from the [file server plan](homelab-file-server-replacement.md).

### Depth

This is the measurement most likely to go wrong. A mini is 175 mm deep, and the power plug and network cable need room behind it. In a rack with 200 to 212 mm of depth that leaves about 25 to 37 mm, which looks too tight. At 250 mm or more it is comfortable. These are estimates from the dimensions, so check the real plugs with a ruler.

### Power sockets

The 10-inch power strips found have three or four sockets, which is not enough. The choices are two strips, or an ordinary power strip fixed at the back or bottom.

## Options

### A. Printed frame and printed mounts

| Design | Notes |
|---|---|
| [KWS Rack v2](https://makerworld.com/en/models/2139130) | the family behind the [KWS Rack Planner](https://kwslabs.com/racks/), popular, many add-ons, MakerWorld Exclusive License |
| [Lab Rax](https://makerworld.com/en/collections/5813742-lab-rax) | free, modular in 1U to 5U sections, has a [bolted version](https://makerworld.com/en/models/1464819-lab-rax-10-server-rack-bolted-version-5u) without brass inserts. Printed parts get weaker above about 10U |

Depth, hardware list and print bed size for these were not confirmed: the model pages block automated reading. Open them before choosing. A 10-inch panel is 254 mm wide, so a printer with a small bed needs split parts.

### B. Bought frame, printed mounts

| Frame | Height, depth | Price seen |
|---|---|---|
| [DeskPi RackMate T2](https://computingforgeeks.com/best-10-inch-rack/) | 12U, about 260 mm | $126 to $150 in the US |
| DeskPi RackMate T1 | 8U, 200 mm | about $102 to $120 in the US, €185 at one EU shop. Too shallow and short here |

### C. Wall cabinet

The [Digitus DN-10-09U](https://www.reichelt.com/de/en/shop/product/10_wall-mounted_housing_9u_300mm_depth_black-370639) is 9U and 300 mm deep with a glass door, about €80, rated for 30 kg. It is the cheapest option with enough depth. A closed cabinet holds more heat, and four minis plus bricks may need a fan or the door left open.

## Mounts and shelves

- Minis: [Hobbyist Notes mount](https://www.printables.com/model/1363706-hp-elitedesk-600-g6-g9-mini-pc-10inch-rack-mount), [farhoodliquor mount](https://www.printables.com/model/585091-10-inch-rackmount-for-mini-hp-prodesk-elitedesk-g1) (tested on the 800 G6). Check that the one you pick covers the 800 G5. Finished prints sell for about $15 to $51.
- Switch: [1U TP-Link shelf](https://makerworld.com/en/models/1304250-1u-shelf-for-tp-link-switch-for-10-rack). It lists the LS1210GP, but its author only tested another model.
- Bricks: a plain [1U open shelf](https://makerworld.com/en/models/1297318-1u-open-shelf-for-10-rack) with cable ties.

Print in PETG rather than PLA, because the machines run warm.

## Getting rid of the bricks

A USB-C PD charger with barrel adapters can replace several bricks. [One builder](https://github.com/geerlingguy/mini-rack/issues/212) ran an EliteDesk 800 G5 that way and found that 90W machines did not work cleanly. Some mini PCs also want the original brick on first boot. Treat this as a later experiment.

## Suggestion

Option B or C: buy the frame and print only the mounts. The frame is the largest and most stressed part to print, and a deep enough one costs €80 to $150. If printing the whole rack is part of the fun, compare KWS and Lab Rax on depth first.

## To check before buying

- The wattage printed on each HP brick.
- The size of the switch's power adapter.
- The room the plugs need behind a mini.
- Whether you print at home or order prints, and the printer's bed size.
- Where the rack will stand, and how much fan noise and door space that allows.

Prices are from search results with mixed dates. No Hungarian prices were found.
