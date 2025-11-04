# netconfig-linux-project
This project demonstrates Linux network configuration and troubleshooting using command-line tools. It includes static IP assignment, interface status checks, routing analysis, and connectivity tests with detailed screenshots showcasing each step in Kali Linux environment. Ideal for beginners to learn Linux networking.
# Linux Network Configuration & Troubleshooting – Screenshots Guide

This repository documents a hands-on Linux networking project focused on managing network interfaces, configuring IP addresses, verifying connectivity, and troubleshooting issues using command-line tools.  
All steps are shown with **real screenshots** from Kali Linux to demonstrate each command in action.

---

## 🧭 Table of Contents
1. [Introduction](#introduction)  
2. [Implementation Steps with Screenshot Explanations](#implementation-steps-with-screenshot-explanations)  
3. [Safety Checklist (What to Hide)](#safety-checklist-what-to-hide)  
4. [Learning Outcomes](#learning-outcomes)

---

## 🧩 Introduction

This project walks through essential Linux networking tasks, including:

- Assigning and removing **static IP addresses**
- Checking **interface status** and configuration
- Viewing **routing tables**
- Testing **local and external connectivity**
- Using tools like `ip`, `ifconfig`, `ping`, `netstat`, and `traceroute`
- Simulating and troubleshooting **network failures**

Every step is supported by annotated terminal screenshots for easy understanding and reproducibility.

---

## ⚙️ Implementation Steps with Screenshot Explanations

| Screenshot | Description |
|-------------|--------------|
| **1.png** | Initial command to assign a static IP (`192.168.1.50/24`) to the `wlan0` interface using `sudo ip addr add`. Shows the setup for adding a manual IP address. |
| **2.png** | Verification using `ip addr show dev wlan0` and checking routing table with `ip route show`. Confirms the IP assignment and routing entry. |
| **3.png** | Confirming setup using `ifconfig` to view all interfaces and traffic stats. Displays IPs, subnet masks, and RX/TX packet counts. |
| **4.png** | Checking IP allocation using both `ip addr` and `ifconfig` for comparison. Ensures IP is correctly assigned. |
| **5.png** | Testing connectivity via `ping` to the local gateway (`192.168.1.1`) and Google DNS (`8.8.8.8`). Demonstrates connectivity verification. |
| **6.png** | Displaying detailed interface info including MAC, RX/TX stats, and static IP confirmation. |
| **7.png** | Simulating network failure by bringing `wlan0` down and running ping tests. Shows loss of connectivity. |
| **8.png** | Bringing `wlan0` back up and verifying successful reconnection with ping. Demonstrates problem resolution. |
| **9.png** | Final verification with `ip addr show dev wlan0` and `ip route show` to confirm routing restoration. |
| **10.png** | Running `traceroute google.com` and `netstat -tulnp` to inspect packet routes and listening network services. |
| **11.png** | Removing the temporary static IP from `wlan0` using `sudo ip addr del` and verifying cleanup. Shows good security and session hygiene. |

---

## 🎯 Learning Outcomes

By completing this project, you will:
- Understand how to manage and configure network interfaces in Linux  
- Gain practical experience with tools like `ip`, `ifconfig`, `ping`, `netstat`, and `traceroute`  
- Learn to diagnose and fix basic connectivity issues  
- Develop systematic troubleshooting and verification skills  
- Build confidence working directly with Linux networking commands  

---

