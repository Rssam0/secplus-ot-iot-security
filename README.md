# The same question, answered twice

Security+ (SY0-701) notes, day 36. ICS, SCADA, embedded and IoT security, written as the questions that get one answer in an office and a different answer on a plant floor. The plant, the vendor and the numbers here are made up.

## Why the second answer exists

In IT the worst case is usually data: confidentiality first, then integrity, then availability. In operational technology it inverts. Availability and safety come first, because a stopped pump or a stuck valve is a physical event, not an outage ticket. Add a twenty-year asset life, vendors who ship appliances with no patch path, and change windows that have to be agreed with the people running the line, and "just patch it" stops being an answer.

## The Purdue model, briefly

- Level 0: the process, sensors and actuators.
- Level 1: controllers, PLCs and RTUs.
- Level 2: supervisory, the SCADA and HMI screens.
- Level 3: operations, historians and engineering workstations.
- Level 3.5: the IT/OT boundary, usually a firewall and a DMZ.
- Level 4: enterprise IT. Level 5: the outside world.

The rule of thumb: data may flow upward for reporting. Control should not flow downward without a designed path, which is why an HMI on level 2 should never be reachable from a laptop on the office wifi.

## The same question, answered twice

| Question | Office answer | Plant answer |
| --- | --- | --- |
| How often do we patch? | Monthly ring | Only in an agreed window, vendor-tested, sometimes never on old controllers |
| Can we scan the network? | Weekly credentialed scan | Passive monitoring only on fragile kit; active scans have crashed PLCs |
| What is the worst outcome? | Data loss or leak | Injury, environmental release, a stopped production line |
| How long does an asset live? | Three to five years | Fifteen to twenty-five, often outliving the vendor |
| Remote support access? | VPN with MFA | Time-boxed vendor session through a jump host, logged and recorded |
| Authentication? | SSO and MFA everywhere | Often none: Modbus and many field protocols have no authentication at all |

## What actually goes wrong

- Default credentials on an HMI, a camera or a switch, never changed.
- A flat network where the engineering workstation is reachable from the guest wifi.
- A cellular router somebody installed for remote support and forgot, with port forwarding left on.
- A PLC or historian exposed to the internet, found by a search engine before any attacker looks for it.
- USB sticks carrying updates and malware, because the plant has no other way to move a file.

## Defences that fit the environment

- Segment first, then enforce the boundary with a firewall, or a data diode where the flow has to be one-way.
- Inventory the OT assets, including the ones nobody admits to: the contractor's laptop, the old HMI in a cupboard, the cellular router above.
- Monitor passively with a span port and traffic analysis instead of scans.
- Remote access that is time-boxed, through a jump host, with the session logged.
- Change windows agreed with operations, and a rollback plan written before the change, the same discipline as the change request on day 29.
- Physical controls: locked cabinets, disabled USB ports, no shared password on a note stuck to the panel.

## IoT and embedded, the consumer-shaped problem

- Firmware that never updates, or updates with no signature to check.
- Default passwords, and a phone app as the only way to control the device.
- The device phones home to a vendor cloud you cannot audit and did not choose.
- Live physical ports, USB or serial, on a device sitting in a public space.
- The fix is a buying decision as much as a configuration one: a supported device, signed firmware, local control where possible, and its own network segment.

## The exam angle

- OT priorities: availability and safety ahead of confidentiality.
- Purdue levels and the IT/OT boundary are the vocabulary to use.
- Passive monitoring for fragile devices; active scanning is the wrong answer inside a plant.
- Segmentation, not patching, is the realistic control for legacy OT.

---

The plant, the vendor, the cellular router and the timelines above are made up. The Purdue levels, the Modbus authentication gap and the priority inversion in OT are the real concepts.
