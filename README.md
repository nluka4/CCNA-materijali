# CCNA 200-301 Study Materials

Cisco Packet Tracer labs, Anki flashcards and practice exams collected while preparing for the **CCNA 200-301** exam. Day numbers follow the order of the Jeremy's IT Lab CCNA course.

## Repository structure

```text
.
├── labs/
│   ├── topics/               Labs grouped by CCNA topic
│   ├── own-labs/             Larger multi-topic labs, most with write-ups
│   ├── boson/                Boson-style exam labs
│   ├── revisions/            Repeated course labs, grouped by date
│   └── original-lab-files/   Zips of the course labs as downloaded
├── theory/
│   ├── anki-flashcards/      Flashcard decks, Days 1-63
│   └── boson-practice-exams/ Exams A-E, reordered to follow the course
└── archive/                  Duplicates and files unrelated to CCNA
```

## Getting started

| To open | You need |
|---|---|
| `.pkt` labs | [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) |
| `.apkg` flashcards | [Anki](https://apps.ankiweb.net/) (File → Import) |
| `.pdf` exams | Any PDF reader |

```bash
git clone https://github.com/nluka4/CCNA-materijali.git
```

**Suggested workflow for each topic:**

1. Import the Anki deck for the day and review it.
2. Do the matching lab. For a fresh copy, use the zips in [original-lab-files](labs/original-lab-files/).
3. Answer that topic's questions in the practice exams.
4. Combine topics with the larger labs in [own-labs](labs/own-labs/).

## Labs by topic

| Topic | Covers |
|---|---|
| [01 VLANs](labs/topics/01-vlans/) | Trunking, router-on-a-stick, management VLANs, multilayer switching, LACP |
| [02 STP](labs/topics/02-stp/) | STP analysis, Rapid STP, PortFast, BPDU Guard, root bridge selection |
| [03 EtherChannel](labs/topics/03-etherchannel/) | EtherChannel configuration |
| [04 Routing](labs/topics/04-routing/) | Floating static routes, RIP, EIGRP, OSPF |
| [05 FHRP](labs/topics/05-fhrp/) | HSRP |
| [06 IPv6](labs/topics/06-ipv6/) | IPv6 configuration, parts 1 and 2 |
| [07 ACLs](labs/topics/07-acl/) | Standard and extended ACLs |
| [08 DNS](labs/topics/08-dns/) | Basic DNS |
| [09 Security](labs/topics/09-security/) | Port security, DHCP snooping, Dynamic ARP Inspection |

NTP, DHCP, SSH, FTP/TFTP, NAT and CDP/LLDP labs are in [revisions](#revisions).

## Own labs

| Lab | Focus |
|---|---|
| [Lab 01](labs/own-labs/lab-01/) | NorthStar enterprise network challenge: a timed, from-scratch practical exam |
| [Lab 02](labs/own-labs/lab-02/) | Hierarchical redundancy: VLSM, Rapid PVST+, LACP, HSRP, OSPF |
| [Lab 03](labs/own-labs/lab-03/) | Layer 3 high availability: routed EtherChannel, OSPF, HSRP |
| [Lab 04](labs/own-labs/lab-04/) | Enterprise switching and routing: VLANs, LACP, Rapid PVST+, HSRP, OSPF |
| [Lab 05](labs/own-labs/lab-05/) | Advanced HSRP: load sharing, tracking and recovery |
| [Lab 06](labs/own-labs/lab-06/) | VLAN and VLSM design (subnet calculations only, no write-up) |

The write-ups record results as submitted, including known mistakes, so don't treat them as answer keys.

## Boson-style labs

| Lab | Focus |
|---|---|
| [Exam A, Lab 1](labs/boson/exam-a/lab-01-vlan-etherchannel/) | VLANs, 802.1Q trunking, LACP EtherChannel |
| [Exam A, Lab 4](labs/boson/exam-a/lab-04-ospf-dr-bdr/) | OSPF DR/BDR election |

## Revisions

| Date | Labs |
|---|---|
| [2026-11-26](labs/revisions/2026-11-26/) | Days 4-18: device security, switching, IPv4, static routes, VLSM, VLANs |
| [2026-12-04](labs/revisions/2026-12-04/) | Days 9-45: routing, switching, IPv6, ACLs, IP services, NAT |
| [2026-12-20](labs/revisions/2026-12-20/) | Days 36-45: CDP/LLDP, NTP, DNS, DHCP, SSH, FTP/TFTP, NAT |

## Theory

- [Anki flashcards](theory/anki-flashcards/): decks from network devices (Day 1) to Terraform (Day 63)
- [Practice exams](theory/boson-practice-exams/): Exams A-E with answers and explanations, sorted by course day

## Credits

The course labs and flashcards come from [Jeremy's IT Lab](https://www.jeremysitlab.com/), and the practice exam questions from Boson. All rights to those materials belong to their respective owners. This repository is not affiliated with Cisco, Boson or Jeremy's IT Lab.
