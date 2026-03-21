# Wihda App Backend

This repository contains the backend source code for the **Wihda App**, a community-driven platform for food sharing, neighborhood cleaning, and local engagement. The system is built using a **serverless architecture** on Cloudflare Workers.

---

## Technology Stack

* **Framework:** [Hono](https://hono.dev/) (Lightweight web framework)
* **Runtime:** Cloudflare Workers
* **Database:** Cloudflare D1 (SQLite)
* **Object Storage:** Cloudflare R2 (Media & Images)
* **Key-Value Store:** Cloudflare KV (Rate limiting & Sessions)
* **Queues:** Cloudflare Queues (Background jobs & Matching)
* **Real-time:** Cloudflare Durable Objects (WebSockets for Chat)
* **Authentication:** JWT (Stateless)

---

## Core Features

### 1. Leftovers Matching
An automated matching engine that connects users who have surplus food ("Offers") with those in need ("Needs") within the same neighborhood.
* **Scoring Criteria:** Food type, dietary constraints, portions, pickup time, and distance.

### 2. Cleanify
A community action module where users submit "before and after" photos of cleaned local areas to earn rewards.

### 3. Reward System (Coins)
An append-only ledger system that awards "Coins" for positive community actions.
* **Activities:** Successful food matches, approved Cleanify submissions, and referrals.

### 4. Real-time Chat
Real-time communication between matched users powered by WebSockets and Durable Objects.

### 5. Identity Verification
A mandatory KYC (Know Your Customer) flow ensuring community safety through document and selfie verification via external providers.

---

## API Structure

The API is versioned under `/v1` and includes the following main groups:

| Endpoint | Description |
| :--- | :--- |
| `/v1/auth` | Signup, Login, and Token Refresh |
| `/v1/neighborhoods` | Lookup and Join local communities |
| `/v1/leftovers` | Manage food Offers, Needs, and Matches |
| `/v1/chats` | Real-time messaging and history |
| `/v1/cleanify` | Submission and moderation of cleaning tasks |
| `/v1/verification` | KYC document upload and status tracking |

---

## Security & Architecture

* **Rate Limiting:** Implemented at the edge using KV to prevent abuse of Auth and Upload endpoints.
* **Multi-tenancy:** Data is strictly scoped by `neighborhood_id`.
* **Event-Driven:** Uses Cloudflare Queues for asynchronous tasks like processing matches and sending push notifications.
* **Middleware Pipeline:** Every request passes through CORS, Rate Limiting, JWT Validation, and Verification checks before reaching the handler.

---

## System Overview

The system architecture follows a TB (Top-Bottom) flow from the Client through the Cloudflare Edge Network, interacting with various storage and external services:

```mermaid
flowchart TB
    subgraph Client["Mobile App / Web Client"]
        APP[Wihda App]
    end

    subgraph Cloudflare["Cloudflare Edge Network"]
        WORKER[Workers API Server]
        DO[Durable Objects]
        D1[(D1 Database)]
        R2[(R2 Storage)]
        KV[(KV Namespace)]
    end

    APP --> WORKER
    WORKER --> D1
    WORKER --> R2
    WORKER --> KV
    WORKER --> DO
```
