# 🛠 IMPLEMENTATION_PLAN.md

## **Classroom Mesh CDN – Technical Execution Plan**

*(For a senior full-stack / mobile engineer)*

---

## Role Assumption

You are a **senior engineer** designing a **production-ready offline-first system**.
Prioritize simplicity, robustness, and low operational cost.

---

## Phase 0 – Constraints & Principles

**Non-negotiables**

* Works without internet after seeding
* No central classroom server
* Runs on low-cost Android tablets
* Minimal configuration by teachers

**Design Principles**

* Content-addressed, not URL-based
* Local-first
* Failure-tolerant
* Small operational footprint

---

## Phase 1 – Core Technology Setup

### 1. IPFS Node (Mobile)

Use:

* **IPFS-Lite** or **libp2p mobile bindings**

Configuration:

* Local peer discovery (mDNS)
* Private classroom swarm
* Local datastore only (no public DHT)

Responsibilities:

* Store content
* Serve content
* Discover peers

---

### 2. Content Identity Model

Each asset:

* Video
* PDF
* Interactive module

Identified solely by:

* **CID (Content Identifier)**

No filenames, no URLs, no servers.

---

## Phase 2 – Android App Architecture

### App Components

1. **IPFS Service**

   * Starts node
   * Manages peer connections
   * Exposes fetch API

2. **Content Manager**

   * Imports files
   * Adds to IPFS
   * Tracks CIDs

3. **Classroom Index**

   * Lightweight list of available CIDs
   * Shared locally (QR / broadcast)

4. **Media Player**

   * ExoPlayer
   * Streams from IPFS block store

---

## Phase 3 – Content Seeding Flow (Teacher)

Algorithm:

1. Teacher selects content
2. App adds content to IPFS
3. CID generated
4. CID registered in classroom index
5. Teacher device advertises availability

Edge cases:

* USB-only import
* No internet ever required

---

## Phase 4 – Student Consumption Flow

Algorithm:

1. Student opens lesson
2. App resolves CID
3. IPFS checks:

   * local cache
   * nearby peers
4. Fetches chunks in parallel
5. Streams progressively

This mirrors CBMEN’s **lateral dissemination model**.

---

## Phase 5 – Classroom Network Model

Networking assumptions:

* Wi-Fi router OR phone hotspot
* No routing beyond classroom

Optimizations:

* Prefer local peers
* Avoid internet fallback during class
* Opportunistic caching

---

## Phase 6 – Security & Governance

### Content Trust

* Teacher-signed content
* Read-only student nodes

### Network Isolation

* Private swarm keys
* No public IPFS exposure

### Abuse Prevention

* No student uploads
* No external peer discovery

---

## Phase 7 – MVP Scope (3–4 Months)

**Must Have**

* Video playback
* PDF distribution
* Teacher seeding
* Student P2P sharing

**Nice Later**

* Analytics
* Content expiration
* Curriculum sync

---

## Phase 8 – Operational Reality

* Zero cloud servers required
* No recurring infra cost
* Deployment = APK install

This is **software-only leverage**.


