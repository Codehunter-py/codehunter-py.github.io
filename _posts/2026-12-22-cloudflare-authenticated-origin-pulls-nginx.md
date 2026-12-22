---
layout: post
title: "Cloudflare Authenticated Origin Pulls with nginx, step by step"
date: 2026-12-22 22:57:02 +0100
description: "How to make nginx accept only traffic from your own Cloudflare zone, using a client certificate instead of an IP allowlist."
---

**Summary:** If your server sits behind Cloudflare, anyone who finds its IP address can try to go around Cloudflare. I first planned to block that with a list of Cloudflare's IP addresses. A client certificate that only your Cloudflare zone has works better. Here's why, and how to set it up with nginx.

## The setup

I run a small VPS with Docker. A chatbot on it needs one public port, 443, to receive webhooks. Cloudflare sits in front and filters the traffic.

That only helps if requests actually go through Cloudflare. So I wanted the server to refuse everything else.

## Why I dropped the IP list

Cloudflare publishes its IP ranges, so my first version was a firewall rule that allowed only those. ([Docker made that harder than I expected](https://codehunter-py.github.io/docker-bypasses-ufw/).)

The bigger problem was the list. If Cloudflare adds a range and my list is old, real requests get dropped, and nothing tells me why.

The list also can't tell Cloudflare customers apart. Someone who knows my IP could point their own Cloudflare domain at my server, and the traffic would come from an allowed address.

## Check the certificate instead

With Authenticated Origin Pulls, Cloudflare presents a client certificate when it connects to your server. nginx rejects anyone who doesn't have it.

There are three levels:

| Level | Certificate | What it proves |
|---|---|---|
| Global | Cloudflare's, shared by all customers | The request came through Cloudflare |
| Zone-level | Yours | It came through your zone |
| Per-hostname | Yours | It came through that hostname |

Global is quicker to set up, but it has the same weakness as the IP list. This guide uses zone-level. All three work on every plan, including Free, but your SSL/TLS mode must be Full or Full (strict).

## Set it up

**1. Create a small CA and a client certificate.**

```bash
openssl req -x509 -newkey rsa:4096 -nodes -sha256 -days 3650 \
  -keyout ca.key -out ca.pem -subj "/CN=example.com origin pull CA"

openssl req -newkey rsa:2048 -nodes -sha256 \
  -keyout client.key -out client.csr -subj "/CN=example.com origin pull"

printf 'basicConstraints=critical,CA:FALSE\nextendedKeyUsage=clientAuth\n' > client.ext

openssl x509 -req -in client.csr -CA ca.pem -CAkey ca.key -CAcreateserial \
  -sha256 -days 365 -extfile client.ext -out client.pem
```

Use this CA for nothing else. nginx will trust every certificate it signs.

**2. Put each file in the right place.**

- `client.pem` and `client.key` go to Cloudflare.
- `ca.pem` goes to your server.
- `ca.key` stays offline. Never put it on the server.

**3. Turn it on in Cloudflare first.** Go to SSL/TLS, Origin Server, Authenticated Origin Pulls. Under Zone-level, upload the client certificate and key, then switch it on.

**4. Then make nginx require it,** in the `server` block for your hostname:

```nginx
ssl_client_certificate /etc/nginx/certs/ca.pem;
ssl_verify_client on;
```

The order matters. If nginx checks before Cloudflare sends the certificate, every request fails with a 400.

## Test it

Go around Cloudflare on purpose, using your server's real IP:

```bash
curl -k -si --resolve example.com:443:203.0.113.10 https://example.com/ | head -1
```

You want a **400**. Then open the site normally, through Cloudflare, and check that it still works. The first test shows strangers are blocked, the second shows Cloudflare isn't.

## What you still have to do

- **Renew the client certificate.** The one above lasts a year. Cloudflare can alert you 30 and 14 days before it expires, so switch that on.
- **Keep other checks.** This proves the request came through your zone, not that it's harmless. My webhook also needs a secret token.

## Takeaways

- Hiding your server's IP isn't protection. Make the server refuse direct requests.
- An IP list needs upkeep, and it fails silently when it's outdated.
- The shared certificate proves "Cloudflare". Your own proves "my zone".
- Turn it on in Cloudflare first, then in nginx.

How do you keep traffic from going around your proxy?
