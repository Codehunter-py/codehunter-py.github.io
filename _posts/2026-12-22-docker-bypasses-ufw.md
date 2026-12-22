---
layout: post
title: "Why Docker bypasses your ufw firewall, and how to fix it"
date: 2026-12-22
description: "Why Docker's published ports bypass ufw, how to check your own server, and two ways to fix it: bind to one address, or filter in DOCKER-USER."
---

**In short:** I needed to open one public port on a server where everything else was meant to stay behind a VPN. While working out how to protect it, I found that Docker had already published another port that ufw listed as VPN-only. Here's why that happens, how to check your own server, and two ways to fix it.

## The setup

I run a small VPS where my services run in Docker. ufw is the firewall, and admin pages should only be reachable over my WireGuard VPN.

Then I needed an exception. A chatbot I was building checked for new messages every 10 seconds, which added about 5 seconds of delay to each one. Webhooks fix that, but they need a port that's open to the internet.

So I had two goals:

- Open port 443, but only to Cloudflare, which sits in front of the server.
- Keep everything else behind the VPN.

## What I found

My first idea was a ufw rule for port 443. It wouldn't have worked, because ports published by Docker bypass ufw's normal rules.

The same problem was already on my server. `ufw status` showed an admin page on port 8443 as allowed from the VPN only. Docker had published it on `0.0.0.0`, which means every network interface.

My design said VPN-only too. I even had a test for it, but the test checked my service manifest, not the network.

## Why ufw didn't help

ufw's normal allow and deny rules filter traffic going to the host itself. When you publish a container port, Docker rewrites the destination and forwards the packet to the container:

```text
Service on the host:  internet -> ufw rules -> service
Docker container:     internet -> Docker rewrites the address -> container
```

So ufw wasn't broken. It was never asked.

## Check your own server

List what Docker publishes:

{% raw %}
```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```
{% endraw %}

`0.0.0.0:8443` or `[::]:8443` means every interface. Then test from another network, such as your phone's hotspot. A test from the server itself proves very little.

## Fix 1: bind to one address

```yaml
ports:
  - "10.8.0.1:8443:8443"   # your VPN address
```

Use `127.0.0.1` if only the host needs it. If only other containers need it, don't publish it at all.

Test again after a reboot. If the VPN address isn't up yet, the container can fail to start.

This is the right fix for admin pages.

## Fix 2: filter in DOCKER-USER

Port 443 had to stay public, so binding it to the VPN wasn't an option. For that case there's the `DOCKER-USER` chain. With Docker's iptables setup, it's checked before Docker's own rules.

My first rule matched `--dport 443`. That can never match, because my container listens on 8443 and Docker has already changed the port by then. Match the original port instead:

```bash
iptables -I DOCKER-USER -i eth0 ! -s 203.0.113.0/24 -p tcp -m conntrack --ctorigdstport 443 --ctdir ORIGINAL -j DROP
```

This drops everything on port 443 that doesn't come from the allowed range. Replace `eth0` and the example range with your own. Cover IPv6 separately, and make the rule survive a reboot.

## What I did in the end

- **The admin page:** I removed the whole service a week later. It was barely used and wasn't worth the exposure.
- **Port 443:** I dropped the IP filter. Cloudflare's address list can change, and an outdated list would silently block real traffic. The server now checks Cloudflare's client certificate instead. That's a topic for the next post.

## Takeaways

- ufw's normal rules don't protect ports published by Docker.
- `8443:8443` in a Compose file means every interface. Check this line first, especially if an AI agent wrote the file.
- Bind admin pages to your VPN address or `127.0.0.1`.
- A firewall rule tells you what you intended. Only a test from outside tells you what's open.

When did you last check your server from the outside?
