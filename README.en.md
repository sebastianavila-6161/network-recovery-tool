# Network Recovery Tool

[Español](README.md) · [English](README.en.md)

**Reparador Wi-Fi** (Wi-Fi Repair Tool) is a Windows desktop application that automates wireless adapter recovery when the device stops working properly or becomes unavailable to the user.

It was my first automation project during my internship at WallPartners, within the IT Support and Systems team. Following this experience, my supervisor suggested developing a similar solution for printing incidents, which led to [Print Spooler Manager](https://github.com/sebastianavila-6161/print-spooler-manager).

**Platform:** Windows · **Primary technology:** C# / .NET 10 · **Status:** v3.4 deployed internally

![Wi-Fi Repair Tool home screen](assets/screenshots/home.webp)

*The screenshots retain the v3.4 label in the interface. Version 3.5 was the final internal deployment.*

## Problem

On some Windows computers, the wireless adapter stops working properly or disappears from the available connectivity options. A common IT support intervention is to disable and re-enable the device, which requires checking its state and having appropriate administrative permissions.

The goal was to simplify that intervention through an accessible end-user interface, separate from administrative operations. The tool works with the existing adapter and connectivity system; it does not reinstall the driver or guarantee Internet access when the underlying issue is external.

## Features

- Identification of the physical Wi-Fi adapter and its state using WMI and Windows APIs.
- Controlled device restart through a disable-and-enable cycle, with final state verification.
- Detection of conditions that prevent safe recovery, including airplane mode, lack of an identifiable adapter, and outstanding operations.
- WLAN service, interface state, available network, and connectivity diagnostics.
- Distinct messages for confirmed results, partial results, and failures.
- Diagnostic event logging and copying technical information for IT support.

## Architecture

The solution consists of two .NET projects: a Windows Forms application and a Windows service coordinating privileged operations.

```mermaid
flowchart TD
    U["End user"] --> A["Windows Forms client"]
    A <-->|"Named Pipes · IPC"| S["Windows service"]
    S --> D["Diagnostics and validation"]
    S --> R["Recovery engine"]
    D --> W["WMI and WLAN API"]
    D --> N["Network state and connectivity"]
    R --> P["PnP device management"]
    R --> L["WLAN service"]
    S --> G["Diagnostic logging"]
```

| Component | Responsibility |
| --- | --- |
| Client | Presents status, requests recovery, and communicates results to users. Verifies service identity before sending requests. |
| Service | Receives and validates requests, coordinates diagnostics and recovery, controls concurrency, and records results. |
| Diagnostics and recovery modules | Identify the adapter, inspect WLAN and connectivity, and perform authorized operations on the device. |

### Technical decisions

Before operating on the adapter, the recovery engine checks its identity and the computer's state. If it cannot unambiguously identify a suitable device, it returns a diagnostic result instead of arbitrarily selecting one.

The service incorporates access control lists (ACLs), a limited command set, timeouts, and mutual exclusion mechanisms. The client checks the identity of the process associated with the service. During recovery, the implementation attempts to restore the adapter if an operation does not complete normally.

The result distinguishes confirmed device enablement from external connectivity. Successfully restarting the adapter does not necessarily mean Internet access has been restored.

## Technology stack

| Area | Tools |
| --- | --- |
| Application | C#, .NET 10, Windows Forms |
| Services and IPC | .NET Worker Service, Windows Services, Named Pipes |
| Windows integration | WMI (System.Management), P/Invoke, WLAN API, Configuration Manager (PnP), ServiceController |
| Network diagnostics | NetworkInterface, TCP checks, and connectivity state |
| Concurrency and observability | Task, CancellationToken, mutual exclusion mechanisms, structured JSON logging |

## User interface and workflow

| Recovery in progress | Adapter enabled |
| --- | --- |
| ![Interface while Wi-Fi is being restarted](assets/screenshots/recovery-progress.webp) | ![Result of the adapter restart operation](assets/screenshots/adapter-restored.webp) |
| Shows progress and prompts the user to wait. | Confirms the adapter state and directs the user to check available Wi-Fi networks. |

The screenshots show the actual application in Spanish. The workflow removes the need for the user to perform the administrative intervention manually. The result shown is from a single run, not an average recovery time or a guarantee of connectivity.

## Development and validation

The tool evolved through development iterations, functional testing on Windows computers, installation and uninstallation checks, and user feedback, culminating in the internal deployment of version 3.5.

The projects include test and validation routines for adapter identity, device control, the WLAN service, and recovery operations. These routines are part of the technical verification effort; they do not represent a published test coverage report or automated test suite.

I received guidance from the Head of IT Support and Systems during development and testing. I also used AI tools to assist with programming and technical troubleshooting.

## Repository scope

This repository documents the project as part of my professional portfolio. The original tool is for internal use; corporate source code, executables, diagnostic logs, and company-specific configurations are not distributed here.

Version 3.5 refers to the internal deployment, not a publicly available download.

---

Sebastián Ávila · [GitHub profile](https://github.com/sebastianavila-6161)
