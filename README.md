# Smučarski Sejem — Ski Swap Fair POS

An offline-first, multi-station point-of-sale system for consignment ski swaps
(Slovenian: *sejem rabljene smučarske opreme*). Intake stations check in sellers'
gear and print stickers, cashiers sell it, a guard's phone verifies nothing walks
out unpaid — all coordinated by a single laptop-grade master server that lives on
the venue's WiFi, with no internet dependency during the event.

<p align="center">
  <img src="assets/station-intake.png" alt="Intake station: seller details, item entry, live cart" width="820">
</p>

<p align="center">
  <img src="assets/cashier-search.png" alt="Cashier: scan a sticker into the cart" width="404">&nbsp;
  <img src="assets/cashier-sold.png" alt="Cashier: already-sold guard" width="404">
</p>

<p align="center">
  <img src="assets/master-pregled.png" alt="Master dashboard: Pregled with the sidebar nav" width="820">
</p>

<p align="center">
  <img src="assets/exit-idle.png" alt="Exit PWA: scan a receipt QR" width="280">&nbsp;
  <img src="assets/exit-mid.png" alt="Exit PWA: checking stickers on a sale" width="280">
</p>

## Why it exists

A ski swap is a hostile environment for software: hundreds of consignors, a few
dozen volunteers, consumer WiFi, and zero tolerance for "the server is down."
Smučarski Sejem is built around that reality:

- **Works with the internet off.** Stations auto-discover the master over mDNS
  and replicate to it over plain TCP on the venue LAN. Nothing needs an uplink.
- **One writer for money.** All sales and payouts are linearized through the
  master — two cashiers scanning the same sticker at the same instant produce a
  deterministic conflict, not a double sale.
- **Survives losing half of itself.** An optional second master runs on a public
  VPS and stays paired with the LAN master over a WSS 443 link. If either
  side goes silent for 30+ seconds, the other automatically takes over its role.
- **Everyone gets their money.** Consignors scan a QR on their receipt to see,
  from anywhere, which of their items sold and what they're owed.

## Architecture

```mermaid
flowchart LR
    subgraph venue["Venue LAN (no internet required)"]
        direction TB
        subgraph stations["Intake stations (Electron)"]
            S1["Postaja A"]
            S2["Postaja B"]
            S3["Postaja C"]
        end
        C["Cashier<br/>(Electron, thin HTTP client)"]
        M["Master (Node.js)<br/>mDNS advertise · TCP replication<br/>single writer: sales · payouts<br/>dashboard · public seller pages"]
        X["Exit PWA<br/>(guard's phone)"]

        S1 -- "mDNS discovery +<br/>hypercore replication (TCP)" --> M
        S2 -- "mDNS discovery +<br/>hypercore replication (TCP)" --> M
        S3 -- "mDNS discovery +<br/>hypercore replication (TCP)" --> M
        C -- "HTTP: sales / payouts" --> M
        X -- "HTTPS: QR + sticker<br/>exit verification" --> M
    end

    subgraph cloud["Public VPS (optional pair)"]
        V["VPS Master<br/>same codebase, role=vps<br/>behind Traefik + Let's Encrypt"]
        P["Seller status page<br/>/s/&lt;publicId&gt; on receipts"]
    end

    M <-. "WSS 443 peer link<br/>cross-replication +<br/>auto-escalation on peer loss" .-> V
    X -. "LTE failover" .-> V
    C -. "failover URL" .-> V
    V --- P
```

Each intake station owns an **append-only, signed hypercore** — its log of intake
events survives a crash mid-fair and replays to the master when the connection
returns. The master projects all station logs into a Hyperbee database and is
the only process that writes financial events. Cashiers don't replicate at all;
they're thin HTTP clients, which keeps them trivially stateless. The exit
security PWA runs on an ordinary phone, scanning receipt and sticker QR codes
against the master before gear leaves the building.

In the two-master deployment, the LAN master stays authoritative for stations
and cashiers while the VPS master serves the public-facing half (the seller
status URLs printed on receipts, and the guard's phone over LTE). The pair
replicates each other's event logs over the DHT; on a 30-second silence from its
peer, either side escalates and accepts the full event range, so the fair keeps
running through partitions — and reconciliation tooling surfaces any conflict
for the operator afterwards.

## Status

Production-used at a real ski swap. Slovenian UI. Source is private —
this repository is a public overview. Get in touch if you'd like a demo.

---

© All rights reserved.
