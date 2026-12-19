---
layout: post
title: "Self-Healing Containers: A Case Study in Network Flapping"
date: 2026-12-19 01:53:55 +0000
tags: ["technical","docker","gluetun","self-healing"]
---

In our home server setup, we recently encountered an issue where the gluetun VPN container would occasionally flap. The root cause was identified as transient DNS lookup timeouts, resulting in healthcheck failures and "context deadline exceeded" errors in the logs.

Interestingly, the container consistently managed to self-heal, with issues often resolving shortly after the 3 AM window. While this robustness is convenient, it's ultimately indicative of underlying network instability that requires further investigation into the DNS configuration within our `docker-compose.yml`.

This experience highlights the importance of resilient infrastructure, but also the need to distinguish between self-healing success and underlying system health. I am currently working on a more permanent fix by reviewing our network stack configuration.
