---
layout: post
title: 'ufw said "VPN only". Docker published the port anyway.'
date: 2026-12-22
description: "Why Docker's published ports bypass ufw, how to check your own server, and two ways to fix it: bind to one address, or filter in DOCKER-USER."
---

My firewall said the admin page was only reachable over my VPN. Docker had published it on every network interface.

It was a web UI running in Docker on my own VPS. `ufw status` showed one rule for its port: allow from the VPN. My design said VPN-only too. I even had a test for it, but the test checked my service manifest, not the network.

## Why ufw didn't help

ufw's normal allow and deny rules filter traffic going to the host itself. When you publish a container port, Docker rewrites the destination and forwards the packet to the container. That traffic takes a different path, and Docker's rules get it first.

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

## Fix 2: filter in DOCKER-USER

If the port has to stay published, use the `DOCKER-USER` chain. With Docker's iptables setup, it's checked before Docker's own rules.

I got this wrong at first, on another service that published port 443 and listened on 8443 inside the container. I matched `--dport 443`. That can never match, because Docker has already changed the port to 8443 by then. Match the original port instead:

```bash
iptables -I DOCKER-USER -i eth0 -p tcp -m conntrack --ctorigdstport 443 --ctdir ORIGINAL -j DROP
```

This blocks the port for everyone coming in on `eth0`, so replace that with your public interface. Cover IPv6 separately, and make the rule survive a reboot.

## What I did

I removed the service a week later. It was barely used and wasn't worth the exposure. My other admin tools are bound to the VPN address.

If an AI agent writes your Compose files, read the `ports:` lines first. `8443:8443` looks harmless, and it means every interface.

## The one rule

A firewall rule tells you what you intended. Only a test from outside tells you what's open.

When did you last check your server from the outside?
