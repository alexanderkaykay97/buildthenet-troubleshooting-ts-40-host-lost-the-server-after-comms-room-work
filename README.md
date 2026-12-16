# Troubleshooting #40: Host Lost the Server After Comms Room Work

_Level: Easy — BuildTheNet 3D Sandbox troubleshooting — Cabling_

**Status: Verified.** Completed on 2026-12-16; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-16. Built in a simulation — no physical or production equipment was involved.

## The ticket

**Reported symptom:** Host-1 lost App-Server after a contractor worked in the comms room; nothing was reconfigured.

Helpdesk Ticket #140: A Cisco-attached host lost reach to App-Server behind a Juniper switch. Nothing was reconfigured — a contractor was working in the comms room and re-patched the link between the two switches. Both switches have auto-MDIX turned off, per an old standard.

_Area: Cabling_

## Required resolution

Find and repair the broken segment between Host-1 and App-Server. Nothing was reconfigured, so nothing needs reconfiguring.

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | Host-1 to App-Server works | Passed | Sandbox check |
| 2 | Host-1 keeps its documented addressing | Passed | Sandbox check |
| 3 | App-Server keeps its documented addressing | Passed | Sandbox check |

## Root cause

SW-Access and JUN-CORE are joined with a straight-through cable; two switches are like devices and need a crossover.

## The fix

What was changed to resolve the ticket, compared with the network as it was reported:

Compared with the starting topology, the learner replaced 1 cable with a different type.

- Re-cabled SW-Access Fa0/2 to JUN-CORE ge-0/0/0: straight-through → crossover

## Result

Every check passed on this snapshot:

> The inter-switch segment is cabled correctly and Host-1 reaches App-Server.

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| Host-1 | FastEthernet0 | 10.30.0.11/24 | 255.255.255.0 | VLAN 1 |  |
| App-Server | FastEthernet0 | 10.30.0.12/24 | 255.255.255.0 | VLAN 1 |  |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [SW-Access](configs/SW-Access.txt)
- [JUN-CORE](configs/JUN-CORE.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
