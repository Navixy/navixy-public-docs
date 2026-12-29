---
description: >-
  Electronic lock models that work with Navixy, by vendor, with the commands
  that lock and unlock them and the limits of each vendor.
tags:
  - reference
  - beta
---

# Supported electronic locks

This page lists the electronic locks that report their state to Navixy, and the command text that locks and unlocks each of them. Use it to choose a lock, or to fill in the command when you [lock and unlock with a flow](README.md#id-3.-lock-and-unlock-with-a-flow).

In the tables, the **GraphQL API** column says whether your own app can lock and unlock the model through Navixy GraphQL API. **From the vendor** means that you find the command in the vendor's documentation.

## HHD

| Models | Command to lock | Command to unlock | GraphQL API |
|---|---|---|---|
| G-300N, G-300P, G-312N, G-316N, G-316P, G-360N, G-380N, G-380P, G-508N, G-508P, G-508S, G-508L, G-666N, A-616L, M-180P, M-182T, M-316N, T-90, T-100, T-120 | **01240101** | **01240100** | Yes |

Set the lock to stay connected between its reports. In its short-connection mode, an HHD lock disconnects right after each report, and a command doesn't reach it.

## Jointech

| Models | Command to lock | Command to unlock | GraphQL API |
|---|---|---|---|
| JT701, JT701D, JT705A, JT707A, JT709A, JT709C, JT710D | From the vendor | From the vendor | No |

The command that unlocks a Jointech lock contains the lock's password. Everyone whose role lets them view the flow can read it.

## Meitrack

| Models | Command to lock | Command to unlock | GraphQL API |
|---|---|---|---|
| K211L | **D82,0** | **D82,1** | Yes |

A K211L can report that its state is unknown. **Tracking** then doesn't show the **locked** reading.

## TopFlyTech

| Models | Command to lock | Command to unlock | GraphQL API |
|---|---|---|---|
| SolarGuardX 100, SolarGuardX 200 | **lock#** | **unlock#** | Yes |
| SolarGuardX 110, TLP2-SFB | From the vendor | From the vendor | No |
