# TryHackMe : Windows Basics

**Series:** TryHackMe Room Walkthroughs · Room 06
**Platform:** [TryHackMe](https://tryhackme.com/)
**Module:** Windows Basics
**Focus:** Navigating the Windows 10/Server GUI, managing files, applications, and utilizing native security tools.
**Companion article:** [hashnode](https://darajat.hashnode.dev/windows-basics)

> **Series note:** This is Room 06 of an ongoing TryHackMe Room Walkthroughs series. Each entry documents method and understanding, not flags or quiz answers, so the rooms keep their learning value for other beginners.

---

## Objective

Get comfortable with the Windows operating system from a user and defender's perspective. Learn the interface, how to manage applications, explore system information, and utilize Windows' built-in security tools.

---

## Scope & Ethics

This report documents method and understanding, not the room's flags or quiz answers. Answers are intentionally omitted so the room retains its learning value for others. This is a study artifact, not a solution key.

---

## Environment

- Platform: TryHackMe, Windows Server 2019 virtual machine
- Room type: Foundational GUI navigation and security management
- Prerequisite knowledge assumed: None, beginner-friendly

---

## Lesson 1 : Introduction & The Windows Desktop

**Core idea:** The GUI makes complex system management accessible through visual elements.

Before Windows, there was MS-DOS—a black screen where you typed commands. Windows introduced the Graphical User Interface (GUI), making computers accessible to everyone. 

When you log in, you are authenticated and assigned a specific role. 
- **Guest:** Restricted, temporary access.
- **Standard:** Everyday tasks, no system-wide changes.
- **Administrator:** Full control over the system (the default for this lab).

**The Interface:**
- **Desktop:** The main workspace.
- **Taskbar:** The control strip for apps, settings, and notifications.
- **Start Menu:** The launchpad for everything.
- **File Explorer:** The directory map for managing files.

**Hands-on Practical:** 
I navigated the Windows Server 2019 interface. I explored the Start menu, opened File Explorer, and navigated the hierarchical folder structure. I used the "About your PC" settings to view system specifications.

---

## Lesson 2 : Configuring & Securing Windows

**Core idea:** Managing applications and system settings is the first line of defense.

**Application Management:**
- **Updating:** Essential for security patches and performance.
- **Installing:** Via the Microsoft Store or trusted vendor installers (.exe/.msi).
- **Uninstalling:** Removing unused software to reduce the attack surface.

**System Monitoring:**
- **Task Manager:** Provides real-time visibility into running processes, CPU/Memory usage, and logged-in users. 
- **Windows Settings & Control Panel:** The modern and legacy interfaces for configuring the system.

**Native Windows Security:**
Windows comes with built-in defenses:
- **Virus & Threat Protection:** Real-time scanning and threat removal.
- **Windows Defender Firewall:** Controls inbound and outbound network traffic using profiles (Domain, Private, Public).
- **App & Browser Control:** Protects against unsafe websites and downloads.
- **Device Security:** Hardware-based protections.

**Hands-on Practical:**
I performed a custom security scan on a specific folder to detect threats. I also explored the Task Manager to view system processes and the Windows Defender Firewall to understand inbound/outbound rules.

---

## Key Takeaways

| Concept | Meaning |
| --- | --- |
| Windows OS | The world's most widely used desktop operating system. |
| Account Types | Guest (restricted), Standard (everyday), Administrator (full control). |
| File Explorer | The hierarchical file management system. |
| Task Manager | The tool for real-time system monitoring. |
| Windows Security | The central dashboard for built-in antivirus and firewall settings. |

---

## Lessons Learned

- The Windows GUI is powerful, but true system configuration requires diving into Settings and the Control Panel.
- Security is baked into Windows by default. Understanding the Windows Defender Firewall profiles is crucial for network defense.
- Task Manager isn't just for closing frozen apps; it's a vital tool for spotting malicious processes consuming resources.
- Managing software installations and updates is a critical habit for preventing vulnerabilities.

---

## Next Steps

- Continue the TryHackMe Room Walkthroughs series. Next room: Windows CLI Basics.
- Practice using PowerShell or Command Prompt to perform the same tasks completed in the GUI.
- Explore advanced firewall rules and event viewer logs.

---

*Part of the TryHackMe Room Walkthroughs series. Companion article on Hashnode, link: https://darajat.hashnode.dev/windows-basics.*

*Until then, keep exploring, keep experimenting, and keep learning.*
