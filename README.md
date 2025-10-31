# Sports and Gaming Blocklist

A comprehensive blocklist for Pi-hole that blocks sports streaming services, gaming platforms, and related sites.

## Overview

This blocklist is designed to help block access to:
- **Gaming Platforms**: Steam, Epic Games, PlayStation, Xbox, Nintendo, Origin, Ubisoft
- **Gaming Streaming**: Twitch, Discord, YouTube Gaming, Kick
- **Sports Streaming**: ESPN, NFL, NBA, MLB, NHL, Fox Sports, DAZN, Peacock
- **Gaming Communities**: IGN, GameSpot, MetaCritic, WoW Head
- **Esports**: ESL, LiquiPedia, DreamHack
- **Mobile Gaming**: Roblox, Minecraft, Pokémon
- **Gaming Hardware**: Razer, Corsair, SteelSeries, Logitech
- **Sports Betting**: DraftKings, FanDuel, Bet365

## Installation

### Pi-hole Web Interface

1. Go to **Adlists** in your Pi-hole admin interface
2. Click **Add a new adlist**
3. Enter the raw GitHub URL or paste the domain list
4. Click **Add**
5. Go to **Tools → Gravity** and click **Update gravity** to apply changes

### Manual Setup

Copy the domains from `sports-gaming-blocklist.txt` into your Pi-hole's adlist configuration.

## File Format

Each line contains a single domain name. The format is compatible with Pi-hole's standard blocklist format and dnsmasq.

Example:
```
steam.com
twitch.tv
espn.com
xbox.com
```

## File Contents

- **sports-gaming-blocklist.txt**: Complete blocklist with 200+ domains covering sports and gaming services

## Maintenance

This blocklist is manually maintained. Regular updates may be needed to include new gaming services and remove deprecated domains.

## Common Issues

- **Legitimate services blocked**: Some services may have subdomains that are blocked unintentionally. Add exceptions in Pi-hole's whitelist as needed.
- **VPN/Proxy blocking**: Some gaming platforms may detect Pi-hole blocking and attempt to circumvent it. This is expected behavior.
- **Family members**: If multiple users on your network need gaming access, consider using Pi-hole's user groups to create selective blocking.

## Notes

- This blocklist blocks access at the DNS level, so users cannot access these services from any application
- Some gaming updates may fail if game servers are blocked; consider whitelisting specific CDNs if needed
- This blocklist is conservative and prefers blocking subdomains rather than entire domains where possible

## License

This blocklist is provided as-is for personal use.
