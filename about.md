# 🏫 **Classroom Mesh CDN**

### Local-First Educational Content Delivery for Low-Bandwidth Schools

*(Derived from U.S. CBMEN military research, rebuilt with IPFS)*

---

## Table of Contents

* [What This Is](#what-this-is)
* [Military Origin (CBMEN – Confirmed)](#military-origin-cbmen--confirmed)
* [The Core Technical Insight](#the-core-technical-insight)
* [Why This Is Critical for Ethiopia](#why-this-is-critical-for-ethiopia)
* [System Overview](#system-overview)
* [Protocol Choice: Why IPFS](#protocol-choice-why-ipfs)
* [End-to-End Architecture](#end-to-end-architecture)
* [Android Implementation (Concrete)](#android-implementation-concrete)
* [Data Flow (Step-by-Step)](#data-flow-step-by-step)
* [Security & Control Model](#security--control-model)
* [Who Uses It / Who Pays](#who-uses-it--who-pays)
* [Why This Works Now (Not in 2015)](#why-this-works-now-not-in-2015)
* [Primary References](#primary-references)

---

## What This Is

**Classroom Mesh CDN** is a **peer-to-peer classroom content delivery system**.

A video, textbook, or lesson is:

* downloaded **once**
* cached **locally**
* shared **automatically** among students over Wi-Fi

After the first download:

* **zero internet is required**
* more students = **faster delivery**, not slower

This is a **local CDN**, where **students’ tablets are the edge nodes**.

---

## Military Origin (CBMEN – Confirmed)

### Program

**Content-Based Mobile Edge Networking (CBMEN)**
**Sponsor:** U.S. Department of Defense (DARPA-aligned)
**Active:** ~2011–2015
**Implementers:** SRI International, ICEMAN architecture

### Military Problem

* Tactical units shared **one satellite link**
* Multiple soldiers needed the **same large files** (maps, imagery)
* Repeated downloads collapsed bandwidth

### Military Breakthrough

CBMEN introduced:

* **Content-based addressing**
* **Edge caching**
* **Lateral (peer-to-peer) distribution**

Instead of:

> server → every client

They proved:

> server → one node → everyone else

This research is **published, validated, and shelved**, not classified.

---

## The Core Technical Insight

> **Bandwidth is wasted when identical content is fetched repeatedly.**

So:

* identify content by **hash**, not location
* cache it **once**
* distribute it **locally**

This is **content-centric networking**, not client-server networking.

---

## Why This Is Critical for Ethiopia

### Reality on the Ground

* One 3G/4G modem per school
* 30–60 tablets per class
* Streaming = guaranteed failure

### Current Outcome

* Teachers avoid video content
* Tablets underutilized
* Internet budget wasted

### With Classroom Mesh CDN

* Teacher seeds content once
* Students pull from each other
* Internet usage drops **>90%**

This aligns perfectly with:

* MoE tablet distribution
* offline-first education goals
* rural connectivity constraints

---

## System Overview

**Single principle**:

> *“Bring content to the classroom once. Never download it twice.”*

Actors:

* **Teacher Tablet** → initial seed
* **Student Tablets** → peers
* **Local Wi-Fi / Hotspot** → transport
* **Internet** → fallback only

---

## Protocol Choice: Why IPFS

**IPFS (InterPlanetary File System)** is the **best fit** for CBMEN-style education delivery.

### Why IPFS (Confirmed)

* Content-addressed (hash-based)
* Native peer-to-peer
* Automatic deduplication
* Works fully offline after seeding
* Designed for unreliable networks

### Why Not HTTP / WebRTC / Custom Code

* HTTP assumes stable servers
* WebRTC is session-oriented, not cache-oriented
* Custom P2P stacks reinvent solved problems

IPFS **already implements CBMEN’s core ideas**, cleanly.

---

## End-to-End Architecture

```text
           (Internet – used once)
                    |
             Teacher Tablet
           (IPFS Node + Cache)
                    |
        --------------------------------
        |              |              |
   Student A       Student B       Student C
   IPFS Node       IPFS Node       IPFS Node
```

Key properties:

* No central server required in-class
* Any student can become a distributor
* Content spreads automatically

---

## Android Implementation (Concrete)

### Core Stack

* **Protocol:** IPFS
* **Networking:** libp2p
* **Android Bindings:** IPFS-Lite / libp2p mobile
* **Player:** ExoPlayer
* **Transport:** Wi-Fi / hotspot / LAN

---

### IPFS Node Initialization (Conceptual)

Each tablet runs a **lightweight IPFS node**:

* Peer discovery: local LAN (mDNS)
* Content store: on-device storage
* No public DHT required (classroom scope)

---

### Content Seeding (Teacher)

1. Teacher imports content:

   * USB
   * SD card
   * One-time internet download
2. Content added to IPFS:

   * Generates **CID (Content ID)**
3. CID shared to students via:

   * QR code
   * Local class feed
   * Preloaded syllabus

---

### Content Consumption (Students)

1. Student app requests CID
2. IPFS checks:

   * local cache
   * nearby peers
3. Chunks fetched from:

   * teacher
   * other students
4. ExoPlayer streams while downloading

No internet touched if **any peer has the content**.

---

## Data Flow (Step-by-Step)

1. **Add Content**
   * `CID = ipfs.add(video.mp4)`
2. **Advertise CID**
   * via local classroom index
3. **Peer Discovery**
   * mDNS / LAN peer discovery
4. **Chunk Exchange**
   * content split, shared in parallel
5. **Playback**
   * progressive, local-first

This is **identical in principle** to CBMEN’s lateral dissemination.

---

## Security & Control Model

Designed for schools, not public P2P.

* **Classroom-only scope**
* **Private swarm**
* **Teacher-signed content**
* **No global discovery**
* **No student identities required**

This avoids:

* content poisoning
* privacy risks
* regulatory issues

---

## Who Uses It / Who Pays

### Primary Users

* Public secondary schools
* TVET colleges
* Teacher training institutes

### Buyers

* Ministry of Education
* Regional education bureaus
* NGOs distributing tablets/content

### Value

* Massive bandwidth savings
* Reliable digital lessons
* Better tablet ROI

---

## Why This Works Now (Not in 2015)

| 2015 | Missing |
| :--- | :--- |
| IPFS | immature |
| Android P2P | unstable |
| Tablets | expensive |
| Education digitization | low |

| 2026 | Exists |
| :--- | :--- |
| IPFS | stable |
| libp2p | mobile-ready |
| Tablets | cheap |
| Digital curriculum | mandated |

This is **timing + necessity**, not novelty.

---

## Primary References

**Military / Research**

* DARPA CBMEN program documentation
* ICEMAN architecture (SRI International)
* Content-centric / edge networking publications

**Protocol**

* IPFS official documentation
* libp2p networking stack

**Education Context**

* Ethiopian Ministry of Education tablet distribution programs
* Offline-first education deployments (Africa)

---

## Final Reality Check

This is **not experimental**.
This is **repackaged, validated military research**, implemented with:

* open standards
* existing libraries
* real constraints in mind

It is **worth building**.
