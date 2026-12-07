# SOC Home Lab with Wazuh

**Status:** In progress · **Completed:** _add date_

## Overview

Set up a free, open-source SIEM, collected Windows logs from my Active Directory lab, simulated a brute-force login attack and built an alert that detects it.

## Skills demonstrated

- Installing and configuring Wazuh on Ubuntu
- Deploying agents to Windows machines
- Reading Windows security event logs (e.g. event IDs 4624, 4625, 4740)
- Simulating an attack in a safe lab
- Writing and tuning detection rules
- Investigating and documenting an alert

## Lab setup

| Machine | Operating system | Role | IP address |
| --- | --- | --- | --- |
| WAZUH01 | Ubuntu Server | Wazuh manager, indexer and dashboard |  |
| DC01 | Windows Server 2025 | Wazuh agent |  |
| CLIENT01 | Windows 11 | Wazuh agent |  |

_Add a simple diagram here if you can (draw.io is free)._

## Steps

### 1. _First step_

What you did and why. Include the exact commands or settings.

![Screenshot description](screenshots/01-example.png)

### 2. _Next step_

## Results

What worked, with screenshots as evidence.

## Problems and how I fixed them

Recruiters love this section. List anything that broke and how you worked it out.

## What I learned

## Next steps

What you would add or improve next.

---

_All testing in this project was done in my own isolated lab. No real systems were targeted._
