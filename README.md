# TryHackMe-Advent-of-Cyber-2026-Writeups
Documented walkthroughs, notes, and practical solutions for TryHackMe's Advent of Cyber 2026 challenges-covering SOC operations, threat detection, log analysis and offensive/defensive security labs.

# TryHackMe — Advent of Cyber: Day 1 (elfOS)

## Objective
Investigate local user accounts, group memberships, Windows-style Security Event Logs, and internal notice board context on **elfOS** to identify anomalous accounts, privilege escalation indicators, and security log activity.

## Environment & Tools
* **Target:** elfOS (`AoC Day 1 - elfOS`, date shown: `1 Dec 2026`)
* **GUI Utilities:** Local Users and Groups, Event Viewer (`ElfOS-Security-Auditing`), Notice Board

## Walkthrough & Evidence

### 1. Desktop & Initial Reconnaissance
* Reviewed the elfOS desktop and available administrative tools.
* <img width="678" height="646" alt="1 1" src="https://github.com/user-attachments/assets/cee3b18a-d5dc-46b0-ae11-d3e2e96e16aa" /> 
* elfOS desktop showing Local Users and Groups, Event Viewer, Mail, Notice Board, Snake, and Recycle Bin.

### 2. Local Users & Administrators Group Audit
* Enumerated local accounts and checked members of the **Administrators** group.
* <img width="674" height="646" alt="1 2" src="https://github.com/user-attachments/assets/632835a8-c714-4191-8501-22cd5fe70272" /> 
* Local user account list (`Administrator`, `betti_user`, `buzz`, `Guest`, `holly`, `McSkidy_Admin`, `svc_backup`, `vihari`).
* <img width="672" height="647" alt="1 3" src="https://github.com/user-attachments/assets/1cfedde9-5cbb-4ed0-aa98-f2c0ac23a68d" />
* **Administrators** group membership showing `Administrator`, `betti_user`, `McSkidy_Admin`, and `vihari`.

| Account | Role / Description | In Administrators? | Notes |
| :--- | :--- | :--- | :--- |
| `Administrator` | Built-in admin account | Yes | Notice Board states emergencies-only use |
| `betti_user` | Betti Dangs | Yes | Observed in remote logon (`4624`, Type 10) and disabled in <img width="676" height="645" alt="1 9" src="https://github.com/user-attachments/assets/1efc6000-d50a-4201-a4ee-1f105e0e3935" /> |
| `buzz` | Buzz (intern) | No | Standard user |
| `Guest` | Built-in guest account | No | Disabled/guest icon shown |
| `holly` | Holly — Town Records | No | Reported off until 2 Jan |
| `McSkidy_Admin` | McSkidy — SOC Lead | Yes | Expected privileged account |
| `svc_backup` | Nightly backup service account | No | Service account |
| `vihari` | Vihari — IT Lead | Yes | Expected IT/admin account |

### 3. Security Event Log Triage
* Inspected **Windows Logs → Security** (15 events initially; 16 visible by <img width="671" height="645" alt="1 8" src="https://github.com/user-attachments/assets/db1edfd7-0a61-439e-80d4-c5fa27eeda74" /> / <img width="676" height="645" alt="1 9" src="https://github.com/user-attachments/assets/31501940-a17e-41a5-97e5-eae49dc861fb" />).
* Filtered by Event ID to separate account management from logon activity.
* <img width="676" height="646" alt="1 4" src="https://github.com/user-attachments/assets/32789c9e-4d60-4bd8-b5bb-b08732d1ab67" /> — Unfiltered Security log overview (mostly `4624` Logon and `4720` User Account Management).
* <img width="671" height="647" alt="1 5" src="https://github.com/user-attachments/assets/eb4335f1-0189-44d1-a26e-65ad8be49ca3" /> — Filtered for **Event ID 4720** (3 events: `30/11/2026 10:05:22`, `29/11/2026 23:47:36`, `18/11/2026 11:20:14`).
* <img width="671" height="647" alt="1 6" src="https://github.com/user-attachments/assets/ce2e55ca-0cb0-43a4-969d-413bcf7be147" /> — Filtered for **Event ID 4624** (12 events shown).

### 4. Notice Board Context & Anomalous Logon Verification
* Checked the Notice Board for operational baselines (nightly 2:00 AM backups, built-in `Administrator` emergencies-only policy, `holly` out until 2 Jan).
* Correlated an Event `4624` record with account property changes.
* <img width="674" height="624" alt="1 7" src="https://github.com/user-attachments/assets/da8d9ee5-b73b-4387-971d-c105fa0e77f0" /> — Notice Board sticky notes.
* <img width="671" height="645" alt="1 8" src="https://github.com/user-attachments/assets/07d3aae4-ae86-4a69-8158-22eeb3abd697" /> — Event `4624` (`ElfOS-Security-Auditing`) showing **Logon Type: 10 (Remote)** for `betti_user` at `01/12/2026 03:12:47`.
* <img width="676" height="645" alt="1 9" src="https://github.com/user-attachments/assets/c9fdc2a0-63c0-4e64-b4cb-b6e1bbbf14b0" /> — `betti_user` Properties showing **Account is disabled** checked.

## Key Findings
* **Privilege & State Mismatch:** `betti_user` holds membership in **Administrators** while also appearing in a remote `4624` (Type 10) logon event and having **Account is disabled** checked in the final screenshot.
* **Account Activity Baseline:** Three `4720` (User Account Management) events occurred between `18/11/2026` and `30/11/2026`, warranting correlation against newly created/modified accounts and group changes.
* **Policy Baseline:** Built-in `Administrator` usage should be strictly limited to emergencies per Notice Board guidance.

## Remediation / Next Steps
* Confirm whether `betti_user` was legitimately disabled during containment and verify no active sessions or scheduled tasks remain.
* Inspect the full XML/Details pane for the `4720` events and `4624` Type 10 source IP to determine root cause.
* Audit `svc_backup` and remaining local accounts for least privilege.
