---
title: "My UniFi Home Network"
description: "How I split my home network into seven VLANs, set up one-way firewall rules and scheduled access, and fixed what broke along the way."
date: "Nov 27 2026"
order: 1
tags: ["UniFi", "VLANs", "Firewall rules"]
---

## Overview

I run a UniFi Cloud Gateway Max with one U6 Pro access point. I split the network into seven separate networks so that guests, smart devices, game consoles, the printer and the camera can't wander over to my main devices.

## Network layout

![UniFi topology map showing the internet connection, the Alami Home gateway, the U6 Pro access point and the wireless devices under it, with device names blurred](/projects/unifi-home-network/unifi-topology-map.webp)

- **Default:** the built-in network UniFi creates out of the box
- **Main:** my laptop and phones
- **Security:** the camera, on its own so it stays isolated
- **IoT:** my TV and the smart bulbs in my house
- **Guest:** for visitors only
- **Game:** the game consoles
- **Printers:** the printer, on its own network

![UniFi WiFi settings showing the Security, Guest, IoT and Main wireless networks, with the WiFi names blurred](/projects/unifi-home-network/unifi-wifi-networks.webp)

## IP addressing

Each VLAN got its own IP range when I created it. That keeps things tidy and makes the firewall rules much easier to write.

![UniFi networks list showing each VLAN ID and its IP range](/projects/unifi-home-network/unifi-vlans-subnets.webp)

## Bandwidth limits

I created bandwidth profiles for the Guest and IoT networks. Guest is capped at 100 Mbps download and 50 Mbps upload, and IoT is capped at 100 Mbps both ways. The Default profile has no limit.

My guest WiFi also has a speed limit that uses a Guest profile, so visitors can't use up the home connection.

![UniFi guest WiFi settings with WiFi Speed Limit turned on and the Guest profile selected, with the WiFi name blurred](/projects/unifi-home-network/unifi-guest-speed-limit.webp)

![UniFi WiFi speed limit profiles: Guest at 100 Mbps download and 50 Mbps upload, IoT at 100 Mbps download and 100 Mbps upload](/projects/unifi-home-network/unifi-wifi-speed-limits.webp)

## Firewall design

My Main network can reach into the IoT, Game, Printers and Security networks, but those networks can only answer. They can't start a conversation with my main devices. It's a one-way, stateful rule.

![UniFi firewall policy table showing allow and block rules for internal networks, online games, streaming and social media, with device names and addresses blurred](/projects/unifi-home-network/unifi-firewall-rules.webp)

## Access scheduling

I also set up schedule-based firewall policies for the household devices. Each device has its own time window for sites like YouTube, Netflix and payment websites, and downtime is enforced by the firewall. I added a separate allow rule for weekends. My own laptop doesn't have a schedule.

On weekends, the kids are allowed two hours of games, from 10 AM to noon. The rest of Saturday and Sunday, my Games Blocked Weekend rule blocks online games.

![UniFi firewall rule named Games Blocked Weekend, blocking the Online Games category on a weekly Saturday and Sunday schedule](/projects/unifi-home-network/unifi-weekend-schedule.webp)

## Region blocking

With security in mind, and the recent cyberattacks in the news, I turned on region blocking in UniFi too. I block China, Russia and Hong Kong in both directions, so devices on my network can't reach those regions and traffic from them can't get in. Nobody in my home needs to reach those regions, so blocking them shrinks what can reach my network at little cost.

![UniFi Region Blocking set to block China, Russia and Hong Kong in both directions](/projects/unifi-home-network/unifi-region-blocking.webp)

## Intrusion prevention

In UniFi's Threat Management settings, I turned on Intrusion Prevention and applied it to my Default, Main, Security, IoT and Guest networks.

![UniFi Intrusion Prevention turned on for the Default, Main, Security, IoT and Guest networks, in Notify and Block mode](/projects/unifi-home-network/unifi-intrusion-prevention.webp)

## VPN

I set up two VPN servers in UniFi, WireGuard and Teleport. All our family devices connect back home through the VPN on public Wi-Fi or away from home: my laptop and phone, my wife's phone, and the kids' laptops and iPads.

![UniFi VPN Server list showing a WireGuard server and a Teleport server, with the IPv6 subnet blurred](/projects/unifi-home-network/unifi-vpn-server.webp)

## What broke and how I fixed it

1. **The printer went quiet.** My devices on the Main network couldn't reach the printers, because the printers were sitting under the Default network and the firewall was blocking traffic between them. I moved them to the Main network and allowed the printer ports, and that made printing work again.
2. **I got the downtime backwards.** I typed the downtime start time into the end-time field by mistake, so the schedule ran at the wrong hours. I caught it and swapped the times.
3. **The TV slipped past my firewall rules.** The TV was connected by cable and Wi-Fi at the same time, so UniFi saw it as two separate devices, each with its own MAC address. I had only picked the wired one in my rules, so its Wi-Fi traffic wasn't covered. After a lot of troubleshooting, I figured it out and fixed it by adding both the wired and Wi-Fi connections to the rule.

## What I learned

Building this network taught me that setting things up is the easy part, and making them work the way I expect takes patience. Seven VLANs, firewall rules, schedules for the kids and region blocking all looked simple on screen, but some of them broke things I didn't see coming. When I swapped the downtime times, the schedule ran at the wrong hours. When the TV was wired and on Wi-Fi at the same time, UniFi saw two devices and my rule only caught one. Each time I had to slow down, look at what UniFi was really showing me, and test until it worked. Security isn't one setting. It's layers: VLANs, firewall rules, intrusion prevention, region blocking and a VPN, each covering what the others miss. Now I double-check every rule from both sides, and I make sure a rule covers every connection a device has, wired and Wi-Fi, since each one shows up as its own device.

## Why I Chose UniFi

What I love most about UniFi is the user interface. I'm new to networking and don't come from a Cisco background, and UniFi let me do real networking without ever going to the terminal. Firewall rules are a good example: in UniFi they're easy to understand and easy to make, because I just pick the source, the destination and what to allow or block, and I can see every rule laid out in one table. From one app I built my VLANs, wrote firewall rules, set game schedules for the kids, blocked regions, turned on intrusion prevention, set speed limits and ran a VPN for my whole family. The interface is easy to work with, and the topology map showed me every device and how it connects, which helped a lot when I was troubleshooting. For anyone starting out in networking, I think UniFi is a great way to learn.
