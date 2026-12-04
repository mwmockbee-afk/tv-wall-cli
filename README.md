# Multi-Display Smart TV Wall CLI Controller (`lgctl`)

Asynchronous Python WebSocket controller and Bash alias suite built on WSL2 Ubuntu (`mirrored` networking mode) to centralize power, volume, input routing, and channel control across a 4-display workstation wall (three LG webOS Smart TVs and one Roku TV).

## Features
- **Async Parallel Control (`asyncio` + `websockets`):** Sends commands concurrently across all displays (`lgctl all off`, `lgctl all mute`) over TLS (`wss://<ip>:3001`) with automatic retry handling for webOS standby states.
- **Layer-2 Wake-on-LAN (`wakeonlan`):** Wakes standby displays across subnet broadcast boundaries (`lon`, `llon`, `lron`, `allon`).
- **Roku ECP Integration (`curl`):** Controls Roku TV power, volume, and D-pad navigation via HTTP External Control Protocol (`port 8060`).
- **Zero-Hardcoded Secrets:** Reads per-display reserved IPs, MAC addresses, and persistent webOS pairing tokens from `~/.config/lgctl/tvs.json` (see `tvs.example.json`).

## Quick Setup
1. Copy `lgctl` to `~/.local/bin/lgctl` and run `chmod +x ~/.local/bin/lgctl`.
2. Copy `tvs.example.json` to `~/.config/lgctl/tvs.json` and populate your TV IPs, MACs, and webOS client keys.
3. Append `tv_aliases.sh` to `~/.bashrc` and run `source ~/.bashrc`.
