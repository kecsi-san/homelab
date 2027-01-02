# Replacing the `prolion` file server

Researched 2027-01-02. No decision yet.

`prolion` is an HP ProLiant MicroServer Gen8 with two 8TB Seagate disks in RAID1. One disk is failing, the box is large, and its last BIOS release is from 2019. The question is whether to repair it or move to something smaller with flash storage.

## What the data says

- `/stuff` holds 6.5 TiB of 7.3 TiB (95% full). The owner can cut this down a lot.
- The healthy disk, `sda`, has about 11.7 TB written over 28,330 power-on hours.
- A 4TB drive gives about 3.6 TiB, so the data should come down to roughly 3 TiB or less.

## Drive lifetime

Neither type of drive has a fixed lifetime. The ratings say how much work each is built for.

| | IronWolf 8TB `ST8000VN002` | 4TB consumer NVMe SSD |
|---|---|---|
| Rated workload | 180 TB/year, reads and writes | 2,400 TB written or more, in total |
| MTBF | 1,000,000 hours | not compared |
| Warranty | 3 years | usually 5 years |
| Typical failure | mechanical wear, bad sectors | controller or firmware fault, often without warning |

At the write rate measured on `sda`, a 2,400 TBW drive would take centuries to wear out. Even at fifty times that rate it would outlast its warranty many times over. Write endurance should not drive this decision. Random failure still can, so either type needs a backup.

An SSD left without power for a very long time can lose data. Weeks or a few months off are normally fine. A flash drive is a poor choice for a copy that sits in a drawer for years.

## Options

Prices are late 2026 US listings. Sources disagree widely, no Hungarian prices were found, and flash is expensive because of the NAND shortage.

| Option | New hardware | Rough cost | For | Against |
|---|---|---|---|---|
| A. Repair `prolion` | 1x 8TB HDD | $310 to $590 | least work, keeps the capacity | keeps the big, old box |
| B. Add a drive to a mini that stays in the cluster | 4TB NVMe | $600 to $850 | no extra machine | files share a node with cluster workloads, Longhorn and rebuilds |
| C. Take `hped800g61` out of the cluster and make it the file server | 4TB NVMe | $600 to $850 | already owned, small, independent of the cluster | cluster drops to three nodes, 1GbE |
| D. Small all-flash NAS (Beelink ME mini, TerraMaster F4 SSD) | box and drives | $320 to $450 plus drives | four to six M.2 slots, 2.5 or 5GbE | another machine to buy and run, Debian support not checked |

Two new 8TB disks would cost about $620 to $1,180. Two 4TB NVMe drives would cost $1,200 or more.

## Suggestion

Option C, with one 4TB NVMe drive for live data and `sda` reused as the backup disk.

- `hped800g61` is the only node that is not in the control plane or etcd. It has an i5-10500T, whose Quick Sync suits Jellyfin.
- A backup on a separate disk protects against deletion and ransomware, which a mirror does not.
- `sda` in a USB enclosure can hold a full copy of today's data before anything is deleted. Power it only for backups. It is the same age as the failed disk, so don't treat it as the only copy of anything.

If a failed SSD must not mean downtime, mirror two 4TB drives instead. The mini has two M.2 slots for storage and one 2.5" bay, so the operating system could go on a small SATA SSD. The backup disk is still needed.

Services to move: the photo gallery (thumbsup and Apache), Jellyfin, Minecraft leftovers, Transmission, the restic repository the legacy EC2 host used, and the Postgres dump.

## To check before buying

- Which M.2 slots and 2.5" bay are free on `hped800g61`. The nodes were off during this research, so the slot layout comes from HP's datasheets.
- The largest NVMe drive the mini accepts. The datasheets found give no limit.
- Whether three nodes have enough memory and Longhorn space for the current workloads. `hped800g61` has 16GB.
- How much data is left after the cleanup.
- Whether the 8TB replacement disk expected around 2027-01-08 can be cancelled or returned, or should serve as the backup disk instead of `sda`.

Until the move, `/stuff` has one healthy copy. Copy anything irreplaceable elsewhere first.

## Sources

- [Seagate IronWolf datasheet](https://www.seagate.com/content/dam/seagate/en/content-fragments/products/datasheets/ironwolf-12tb/ironwolf-16tb-DS1904-23-2509US-en_US.pdf)
- [IronWolf 8TB price tracker](https://cloudzat.com/seagate-ironwolf-8tb-price/)
- [WD Black SN7100 4TB price history](https://ramlist.com/ssd/sandisk-wd-black-sn7100-m-2-2280-4tb-pci-express-4-0-x4-tlc-3d-nand-internal-solid-state-drive-ssd-wds400t4x0e)
- [4TB NVMe comparison with TBW figures](https://thunderboltlaptop.com/4tb-nvme-ssds-compared/)
- [HP EliteDesk 800 G6 Mini datasheet](https://www.bw-notebook.uni-freiburg.de/downloads/datasheets/datenblatt-bwpc-hp-elitedesk-800-g6.pdf)
- [TerraMaster F4 SSD](https://shop.terra-master.com/products/f4-ssd)
- [All-flash NAS comparison](https://computingforgeeks.com/best-all-flash-nvme-nas/)
