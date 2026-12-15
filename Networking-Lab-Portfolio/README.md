# Networking Lab Portfolio

A collection of five completed hands-on Networking Lab missions. This repository is organized by the **five mission titles shown in the lab dashboard**, not by one shared set of phases. Each mission has its own phase folders and evidence.

## Course overview
The Networking Lab focuses on IP addressing, subnetting, routing, and hop-by-hop connectivity troubleshooting. The course dashboard screenshot confirms **5/5 missions complete**.

## Mission index

| # | Mission | Status | Evidence |
|---|---|---|---|
| 1 | New branch office: wire up the whole department floor | Done | Dashboard confirmation; no task-level screenshots were supplied |
| 2 | Branch office: three users, three different connectivity problems | Done | Dashboard confirmation; no task-level screenshots were supplied |
| 3 | Branch office can't reach anything at HQ — build the link yourself | Done | Mission brief, phase progress, end-to-end verification prompt, resolved ticket |
| 4 | New satellite office: two workstations, and the WAN route doesn't exist yet | Done | Evidence organized across all five mission phases |
| 5 | Capstone — Three-site WAN is down, and the routing tables are gone too | Done | Evidence organized across all four capstone phases |

## Skills demonstrated
- IPv4 addressing and subnet masks
- Default gateway configuration
- LAN and WAN interface configuration
- /30 point-to-point WAN subnetting
- Static routing and next-hop selection
- Router-to-router and host-to-server connectivity testing
- ICMP ping diagnostics
- Troubleshooting stale routes and incorrect interface addressing
- Validating multi-site connectivity hop by hop

## Evidence handling
- Each screenshot is stored in one location only; no screenshot is intentionally duplicated across mission folders.
- Screenshots are placed under the mission and phase they support.
- Intermediate failure screenshots are retained only when they document a meaningful troubleshooting step.
- Missions 1 and 2 are marked complete on the dashboard, but no mission-specific screenshots for those two tasks were included in the available upload set. No evidence was fabricated or borrowed from another mission.
- For Mission 5, the final checklist marks both branch workstations complete. A separate direct Branch-PC2-to-HQ-file-server ping screenshot was not present in the available evidence set.

## Repository structure

```text
Networking-Lab-Portfolio/
├── 00-course-overview/
├── 01-new-branch-office-wire-up-the-whole-department-floor/
├── 02-branch-office-three-users-three-different-connectivity-problems/
├── 03-branch-office-cant-reach-anything-at-hq-build-the-link-yourself/
│   ├── 01-phase-1-clear-the-stale-route/
│   ├── 02-phase-2-build-the-route-on-the-branch-side/
│   ├── 03-phase-3-fix-hqs-side-of-the-link/
│   ├── 04-phase-4-verify-end-to-end/
│   └── completion/
├── 04-new-satellite-office-two-workstations-wan-route-doesnt-exist-yet/
│   ├── 01-phase-1-fix-the-local-segment-first/
│   ├── 02-phase-2-build-routing-on-the-satellite-side/
│   ├── 03-phase-3-fix-the-regional-side-and-extend-to-corporate/
│   ├── 04-phase-4-fix-the-corporate-side/
│   ├── 05-phase-5-verify-both-workstations-both-destinations/
│   └── completion/
└── 05-capstone-three-site-wan-routing-tables/
    ├── 01-phase-1-fix-the-branch-segment/
    ├── 02-phase-2-rebuild-the-routing-chain-hop-by-hop/
    ├── 03-phase-3-verify-each-leg/
    ├── 04-phase-4-final-verification/
    └── completion/
```
