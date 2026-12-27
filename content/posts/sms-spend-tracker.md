+++
title = "Turning bank SMS into a spend tracker on my homelab"
date = 2026-12-27
description = "A private spend ledger that turns bank SMS notifications into categorised transactions on my Kubernetes homelab."

[taxonomies]
tags = ["kubernetes", "homelab", "automation", "python", "telegram"]
+++

A bank notification can become a useful ledger entry without forwarding the message to a third-party finance service. This project turns transaction SMS messages into a local, queryable spend tracker on my homelab.

## Why

I wanted a simple way to see where my money goes, while keeping the transaction data under my control. The phone already receives a notification when a transaction happens, so it can pass that message to a small service in my cluster. The result is a ledger I can categorise and ask questions about from Telegram.

## How it works

The phone filters incoming messages and sends matching bank SMS messages to a webhook. The webhook runs in my Kubernetes cluster, parses the notification, and writes a structured transaction to SQLite on a Longhorn volume. Category rules file familiar merchants automatically; when a merchant is new, Telegram lets me teach the tracker a rule.

![Flow from a bank SMS on Android through MacroDroid, Cloudflare, the Kubernetes webhook and parser, to a SQLite ledger and Telegram category prompts. A second flow shows Telegram questions answered from the ledger.](/images/sms-spend-tracker.svg)

MacroDroid uses a regex filter to forward only messages that look like transaction notifications. The parser extracts the amount, merchant, account label, and whether the transaction is a debit or credit. For example, a made-up notification could become “₹250 at Cafe Example.”

## Categorising

If a merchant already has a rule, the transaction is filed silently under that category. If the merchant is unknown, the tracker asks me on Telegram; my reply saves a rule for next time.

Credits are recorded as **Income** or **Refunds**. Transfers are kept out of spend totals so moving money between accounts does not look like spending.

## Security

The public webhook endpoint sits behind Cloudflare Access and requires a service token. There are no open ports at home: Cloudflare Tunnel connects the edge to `cloudflared` pods in the cluster.

A plain parser handles every SMS. AI never reads raw message text. OTP messages are dropped and never stored. Cilium network policies restrict traffic between workloads, and Sealed Secrets keeps Kubernetes secret values encrypted in Git.

## Asking questions

I can ask the Telegram bot, “how much did I spend on food this month?” Hermes routes the question through the spend-ledger skill, which reads the ledger and returns an answer based on the recorded transactions.

## Stack

Proxmox, Talos Kubernetes, Argo CD (GitOps), Cilium, Longhorn, Sealed Secrets, Cloudflare Tunnel, MacroDroid, Hermes Agent, Python, SQLite, and Telegram.
