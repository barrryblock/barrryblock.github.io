---
title: "Quantum-Proofing a Medical Smartwatch (Part 1): Why All the 'Obvious' Solutions Break"
date: 2026-12-13
categories: [security, research, pqc, iomt]
tags: [post-quantum, ble, iot, cryptography, kerberos, acm-ccs]
---

*Part 1 of a 3-part series breaking down the engineering behind my paper, **PQ-LiteKEM**, presented at CPSIoTSec '26.*

---

It has been a long time since my last blog post. Last time I was here, I was over-engineering my homelab, So it's been a while. Since then, I’ve been deep in research mode, trying to answer a simple question:

**How do you protect a tiny, medical wearable against next-generation attacks… without draining its battery?**

When I started working on this problem earlier this year, the security community largely treated Post-Quantum Cryptography (PQC) migration as a steady, multi-year marathon with a comfortable **2030** finish line. Over the past two weeks, that timeline has been effectively blown apart.

## Wait, Why Do Quantum Computers (and AI) Care About My Heart Rate?

Let's clear up the biggest myth first. Whenever I tell people I work on PQC for medical wearables (smartwatches, ECG patches, SpO₂ monitors), the first reaction is usually:

> *"Quantum computers aren't even breaking encryption yet. And even if they do in 10 years, who cares what my heart rate was on a Tuesday in 2026?"*

Fair question. And if we were only talking about a single heartbeat reading, they’d be right.

First, there is **Harvest Now, Decrypt Later (HNDL)**. Today, almost every wireless medical wearable talks to a nearby phone or edge gateway over Bluetooth Low Energy (BLE) using classical elliptic-curve cryptography (ECDH). An attacker doesn't need a quantum computer today, they just need a cheap radio receiver to quietly record and archive that encrypted traffic. Once a Cryptographically Relevant Quantum Computer (CRQC) arrives running Shor's algorithm, they can retroactively crack those old handshakes and decrypt the archived data.

> **Quick pointer::: What even is Shor's algorithm?**
> Most of today's internet encryption (RSA, Diffie-Hellman, and the elliptic-curve maths inside Bluetooth) relies on one-way puzzles that are easy to scramble and brutally slow to reverse, like multiplying two gigantic prime numbers together (instant) versus figuring out which two primes produced that giant number.
> In 1994, mathematician Peter Shor showed that a quantum computer doesn't have to brute-force those puzzles one guess at a time. Instead, it uses quantum interference to spot a **hidden repeating rhythm (period)** buried inside the maths, collapsing a "heat-death-of-the-universe" calculation down to hours or minutes. The catch? Shor's algorithm specifically wrecks classical public-key maths (RSA and elliptic curves), it *doesn't* break symmetric encryption like AES-256 or newer lattice-based maths like ML-KEM, because they don't have that neat repeating pattern to exploit.

Second, **we may not even get to wait for a full-scale quantum computer.** Just two weeks ago, on 2 December 2026, the [NSA, CISA, and ONCD issued an urgent advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) revealing that US frontier AI models have demonstrated mathematical breakthroughs affecting some cryptography currently in use, calling for an *immediate* push toward NIST post-quantum standards rather than waiting around for 2030. On the very same day, [nine major tech and AI companies—including Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle—released a joint statement](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) backing that warning and urging organisations to accelerate their PQC transition as soon as possible. (Coming right after Anthropic's late-November lattice research papers and the UK NCSC's response, the message across industry and government is loud and clear: stop treating classical crypto as safe for the rest of the decade.)

And here is why "expired" medical data doesn't actually expire: **a stream of ordinary readings over months or years turns into a permanent medical profile.** Long-term ECG trends, sleep patterns, or mental-health monitoring (like tracking bipolar episodes) can reveal hidden chronic conditions long after the data was collected. Imagine an insurer or data broker getting hold of a multi-year health history harvested in 2027. They could essentially deny millions of customers or patients insurance just based on their older health records(which could not be relevant anymore).

Even before this month's wake-up call, the regulatory clock was already ticking:
- **NIST** finalised its first Post-Quantum Cryptography standards in August 2024 (**ML-KEM**, **ML-DSA**, **SLH-DSA**).
- The **EU Cyber Resilience Act (CRA)** kicks into full enforcement in **2027**, requiring connected devices (including medical IoT) to ship secure-by-default with authenticated onboarding.
- **US Executive Order 14412** (June 2026) and **EU/UK roadmaps** had targeted **2030–2031** for high-priority key establishment—deadlines that suddenly look like the absolute *latest* backstop rather than an early target.

The catch? All those shiny new NIST post-quantum algorithms were designed and benchmarked on laptops and servers and not on a coin-cell-powered sensor strapped to a patient's wrist.

## The Perception Layer

In a medical IoT (IoMT) setup, your data travels from a **Tier-1 sensor** (a wearable watch or skin patch) → an **Edge Gateway** (a smartphone or Raspberry Pi) → the **Cloud**.

The Edge Gateway and the Cloud have plenty of power, RAM, and CPU. The Tier-1 sensor does not. It runs on a tiny microcontroller, a small battery, and a noisy, low-power wireless link (usually BLE) that loses packets whenever your arm moves behind your torso (*body shadowing*).

So when I started this project, I didn't immediately jump to inventing a brand-new protocol. Like any lazy, sorry, *pragmatic* engineer, I asked: **"Can't we just reuse something that already exists?"**

Here is the gauntlet of "obvious" possibilities we looked at and why every single one of them was not feasible.

---

## The "Why Didn't You Just Use 'X'?" 

### Possibility 1: Just keep BLE Secure Connections (or Wi-Fi WPA3)?
Bluetooth Low Energy already has built-in encryption (BLE Secure Connections), and Wi-Fi has WPA3. Why reinvent the wheel?

Because both of them rely on **classical elliptic-curve math** (ECDH P-256 for BLE, Dragonfly/SAE for WPA3). They are fine against simple eavesdroppers today, and completely defenceless against Shor's algorithm or any accelerated classical/AI-assisted cryptanalysis targeting legacy public-key math. Relying on them leaves the door wide open to Harvest Now, Decrypt Later.

**Verdict:** Built for yesterday's threat model, increasingly fragile in the future.

### Possibility 2: Just drop PQC into TLS 1.3!
This is what the web is doing (and what browsers like Chrome, Safari, and Firefox are rapidly rolling out with hybrid key exchange), and researchers have even proposed TLS 1.3 with lattice-based PQC (like ML-KEM and ML-DSA) for e-health systems.

On a laptop over Wi-Fi or fibre? Awesome.
On a wearable over BLE? Brutal.

TLS 1.3 carries a ton of application-layer baggage: certificates, extensions, handshake state machines which are designed for TCP/IP networks. Shoving post-quantum keys and signatures through TLS 1.3 over a low-power BLE link causes massive packet fragmentation, extra round trips, and high energy burn on a device that just wants to send 48 bytes of heart-rate data.

**Verdict:** Like putting a semi-truck engine inside a scooter.

### Possibility 3: What about LoRaWAN, Thread, or Zigbee?
Maybe BLE is the problem? Let's look at other low-power IoT standards.

Turns out, *every* classic IoT wireless standard was built around one cosy assumption: **public keys are small (32 to 64 bytes).**

Post-quantum keys are *not* small. Even NIST's smallest standardised KEM (**ML-KEM-512**) has an **800-byte public key** and a **768-byte ciphertext**. Jump up to ML-KEM-1024 and you're looking at **1,568 bytes**: a **12× to 25× explosion** in size.

Look what happens when you try to shove an 800-byte key through standard IoT wireless pipes:
- **LoRaWAN:** Regional duty-cycle rules can cap payloads to just **51 bytes**.
- **Thread / 6LoWPAN (IEEE 802.15.4):** Hard MTU limit of **127 bytes**.
- **BLE (default):** Starts at an ATT MTU of **23 bytes** (only 20 bytes of actual payload!) unless you explicitly negotiate it up to 512 bytes.
- **Zigbee:** Relies on rigid, centrally managed pre-shared keys via a Trust Centre which is painful to upgrade to ephemeral post-quantum key exchange.

A fun graphic for you to try: **try squeezing a quantum key through these wireless channels yourself:**

<div class="pq-sim-card" id="pq-packet-sim">
  <div class="pq-sim-header">
    <strong>Interactive: The Quantum Packet Squeeze</strong>
    <span class="pq-sim-sub">Pick a key type and a wireless channel to see how badly it fragments.</span>
  </div>
  <div class="pq-sim-controls">
    <div class="pq-sim-group">
      <label class="pq-sim-label">1. Cryptographic Key Size</label>
      <div class="pq-sim-btns" id="pq-key-btns">
        <button type="button" class="pq-btn" data-key="ecdh">ECDH P-256 (64 B)</button>
        <button type="button" class="pq-btn active" data-key="ml512">ML-KEM-512 (800 B)</button>
        <button type="button" class="pq-btn" data-key="ml1024">ML-KEM-1024 (1,568 B)</button>
      </div>
    </div>
    <div class="pq-sim-group">
      <label class="pq-sim-label">2. Wireless Channel (Usable Payload / Packet)</label>
      <div class="pq-sim-btns" id="pq-chan-btns">
        <button type="button" class="pq-btn" data-chan="ble23">BLE Default (20 B)</button>
        <button type="button" class="pq-btn" data-chan="lora">LoRaWAN (51 B)</button>
        <button type="button" class="pq-btn" data-chan="thread">Thread / 802.15.4 (102 B)</button>
        <button type="button" class="pq-btn active" data-chan="ble512">BLE Negotiated (509 B)</button>
      </div>
    </div>
  </div>
  <div class="pq-sim-stats">
    <div class="pq-stat">
      <span class="pq-stat-num" id="pq-stat-frags">2</span>
      <span class="pq-stat-lbl">Packets Needed</span>
    </div>
    <div class="pq-stat">
      <span class="pq-stat-num" id="pq-stat-mult">12.5×</span>
      <span class="pq-stat-lbl">Size vs. Classical</span>
    </div>
    <div class="pq-stat">
      <span class="pq-stat-num" id="pq-stat-q">Yes</span>
      <span class="pq-stat-lbl">Quantum-Safe?</span>
    </div>
  </div>
  <div class="pq-sim-visual" id="pq-packet-grid" aria-live="polite"></div>
  <div class="pq-sim-verdict" id="pq-verdict"></div>
</div>
<style>
.pq-sim-card {
  margin: 1.8rem 0;
  padding: 1.25rem;
  border-radius: 12px;
  border: 1px solid #d0d7de;
  background: #ffffff;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.05);
}
.dark-mode .pq-sim-card {
  background: #1c1f26;
  border-color: #30363d;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
}
.pq-sim-header {
  margin-bottom: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}
.pq-sim-sub {
  font-size: 0.88rem;
  opacity: 0.8;
}
.pq-sim-controls {
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
  margin-bottom: 1.1rem;
}
.pq-sim-label {
  display: block;
  font-size: 0.82rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  margin-bottom: 0.4rem;
  opacity: 0.85;
}
.pq-sim-btns {
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
}
.pq-btn {
  font-family: inherit;
  font-size: 0.85rem;
  padding: 0.45rem 0.8rem;
  border-radius: 8px;
  border: 1px solid #c5cdd6;
  background: #f4f6f8;
  color: #222;
  cursor: pointer;
  transition: all 0.15s ease;
}
.pq-btn:hover {
  border-color: #2a5298;
}
.pq-btn.active {
  background: #1e3c72;
  color: #fff;
  border-color: #1e3c72;
  font-weight: 600;
}
.dark-mode .pq-btn {
  background: #282c34;
  color: #e6edf3;
  border-color: #3e4451;
}
.dark-mode .pq-btn.active {
  background: #3b82f6;
  border-color: #3b82f6;
  color: #fff;
}
.pq-sim-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0.7rem;
  margin-bottom: 1rem;
}
.pq-stat {
  padding: 0.7rem;
  border-radius: 8px;
  background: #f4f6f8;
  text-align: center;
}
.dark-mode .pq-stat {
  background: #252932;
}
.pq-stat-num {
  display: block;
  font-size: 1.25rem;
  font-weight: 600;
  color: #1e3c72;
}
.dark-mode .pq-stat-num {
  color: #60a5fa;
}
.pq-stat-lbl {
  font-size: 0.76rem;
  opacity: 0.8;
}
.pq-sim-visual {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  padding: 0.85rem;
  border-radius: 8px;
  background: #f8f9fa;
  border: 1px dashed #cfd8e3;
  min-height: 48px;
  align-items: center;
  margin-bottom: 0.9rem;
}
.dark-mode .pq-sim-visual {
  background: #14171d;
  border-color: #353b45;
}
.pq-pkt {
  font-size: 0.72rem;
  padding: 3px 7px;
  border-radius: 5px;
  background: #1e3c72;
  color: #fff;
  font-weight: 600;
}
.pq-pkt.warn {
  background: #c2410c;
}
.pq-pkt.ok {
  background: #15803d;
}
.dark-mode .pq-pkt {
  background: #2563eb;
}
.dark-mode .pq-pkt.warn {
  background: #ea580c;
}
.dark-mode .pq-pkt.ok {
  background: #16a34a;
}
.pq-sim-verdict {
  font-size: 0.9rem;
  padding: 0.75rem 0.9rem;
  border-radius: 8px;
  background: rgba(30, 60, 114, 0.08);
  border-left: 4px solid #1e3c72;
}
.dark-mode .pq-sim-verdict {
  background: rgba(96, 165, 250, 0.12);
  border-left-color: #60a5fa;
}
@media (max-width: 600px) {
  .pq-sim-stats {
    grid-template-columns: 1fr;
  }
}
</style>
<script>
(function () {
  const keys = {
    ecdh: { name: "ECDH P-256", bytes: 64, qsafe: "No" },
    ml512: { name: "ML-KEM-512", bytes: 800, qsafe: "Yes (FIPS 203)" },
    ml1024: { name: "ML-KEM-1024", bytes: 1568, qsafe: "Yes (FIPS 203)" }
  };
  const chans = {
    ble23: { name: "BLE Default (23 B ATT MTU)", payload: 20 },
    lora: { name: "LoRaWAN", payload: 51 },
    thread: { name: "Thread / 802.15.4", payload: 102 },
    ble512: { name: "BLE Negotiated (512 B ATT MTU)", payload: 509 }
  };
  let curKey = "ml512";
  let curChan = "ble512";
  function render() {
    const k = keys[curKey];
    const c = chans[curChan];
    const frags = Math.ceil(k.bytes / c.payload);
    const mult = (k.bytes / 64).toFixed(1).replace(/\.0$/, "") + "×";
    document.getElementById("pq-stat-frags").textContent = frags;
    document.getElementById("pq-stat-mult").textContent = mult;
    document.getElementById("pq-stat-q").textContent = k.qsafe;
    const grid = document.getElementById("pq-packet-grid");
    grid.innerHTML = "";
    const showMax = 45;
    for (let i = 1; i <= Math.min(frags, showMax); i++) {
      const rem = i === frags ? k.bytes - (frags - 1) * c.payload : c.payload;
      const el = document.createElement("span");
      el.className = "pq-pkt" + (frags > 10 ? " warn" : frags <= 2 ? " ok" : "");
      el.textContent = "#" + i + " (" + rem + "B)";
      grid.appendChild(el);
    }
    if (frags > showMax) {
      const more = document.createElement("span");
      more.className = "pq-pkt warn";
      more.textContent = "+ " + (frags - showMax) + " more packets...";
      grid.appendChild(more);
    }
    const v = document.getElementById("pq-verdict");
    if (curKey === "ecdh") {
      v.innerHTML = "<strong>Fast, tiny, and on borrowed time:</strong> " + k.name + " fits easily (" + frags + " packet" + (frags > 1 ? "s" : "") + "), which is why legacy standards love it—but Shor's algorithm (and increasingly urgent cryptanalysis warnings) put it squarely in the danger zone.";
    } else if (curChan === "ble23") {
      v.innerHTML = "<strong>The 25-second nightmare:</strong> Chopping " + k.bytes + " bytes into " + frags + " tiny BLE packets kills latency and battery. In our early prototype, forgetting to negotiate MTU turned a 1-second handshake into ~25 seconds!";
    } else if (curChan === "lora") {
      v.innerHTML = "<strong>Duty-cycle disaster:</strong> Sending " + frags + " fragments over LoRaWAN in a noisy clinical environment invites packet loss and runs straight into regulatory airtime limits.";
    } else if (curChan === "thread") {
      v.innerHTML = "<strong>Heavy fragmentation:</strong> " + frags + " packets over 802.15.4/6LoWPAN means more retransmissions and radio-on time every time a session starts.";
    } else if (curKey === "ml512") {
      v.innerHTML = "<strong>The sweet spot:</strong> With BLE ATT MTU negotiated to 512 bytes, ML-KEM-512's 800-byte public key fits in just <strong>" + frags + " packets</strong>—quantum-safe and practical on a wearable.";
    } else {
      v.innerHTML = "<strong>Overkill for a wrist sensor:</strong> ML-KEM-1024 doubles the payload to " + frags + " packets (~25× classical size), burning extra radio energy that a Tier-1 wearable doesn't need to spend.";
    }
  }
  document.getElementById("pq-key-btns").addEventListener("click", function (e) {
    if (!e.target.dataset.key) return;
    curKey = e.target.dataset.key;
    this.querySelectorAll(".pq-btn").forEach(b => b.classList.remove("active"));
    e.target.classList.add("active");
    render();
  });
  document.getElementById("pq-chan-btns").addEventListener("click", function (e) {
    if (!e.target.dataset.chan) return;
    curChan = e.target.dataset.chan;
    this.querySelectorAll(".pq-btn").forEach(b => b.classList.remove("active"));
    e.target.classList.add("active");
    render();
  });
  render();
})();
</script>

### Possibility 4: Just use lightweight symmetric crypto?
Symmetric algorithms like **AES-256** and **ASCON** are already quantum-resistant (Grover's algorithm only halves their effective security, so 256-bit keys still give you 128-bit quantum security). And some proposals only solve post-quantum *signatures* (like LiteQSign) or let a powerful gateway handle PQC on the sensor's behalf.

The problem?
- Pure symmetric crypto doesn't give you **ephemeral key agreement**: if you never establish fresh, independent session keys, one leaked long-term key ruins everything.
- Letting the gateway proxy PQC on the sensor's behalf leaves the **wearable-to-gateway wireless hop**, the exact link an attacker with a Bluetooth sniffer can record, completely unprotected.

---

## "Why Didn't You Just Use Kerberos?"

After presenting PQ-LiteKEM at **ACM CCS in The Hague**, someone from the **Max Planck Institute** came up with a genuinely sharp question:

> *"Why didn't you just use Kerberos? Core Kerberos is symmetric-key based, so isn't it already post-quantum ready?"*

Honestly, I loved this question: because on paper, it sounds *so* reasonable! Classic Kerberos (RFC 4120) uses symmetric encryption (like AES-256) and a trusted Key Distribution Centre (KDC) to hand out session tickets. Since it doesn't rely on RSA or elliptic curves by default, Shor's algorithm doesn't directly break it.

So why didn't we just slap Kerberos onto our smartwatch and call it a day? Four very real engineering reasons:

1. **No Perfect Forward Secrecy (The HNDL Trap):**
   This is the killer. In pure symmetric Kerberos, the KDC encrypts your session key under your *long-term* shared key. That means if an attacker records your wireless traffic today and compromises the KDC—or extracts the long-term key from a lost or decommissioned medical watch five years later—they can go back and **decrypt every past session**.
   Wait: can't Kerberos get forward secrecy using PKINIT with a post-quantum KEM? Yes! *Except* now you're right back to transmitting 800-byte PQC keys over BLE, only this time you're also dragging along all of Kerberos's ticket and ASN.1 machinery.

2. **It demands an always-online KDC:**
   Kerberos expects a multi-step dance with a live Key Distribution Centre (Authentication Server → Ticket-Granting Ticket → Ticket-Granting Server → Service Ticket) before you ever talk to the actual service. A BLE medical wearable doesn't even speak IP directly—and if a patient walks outside or loses home Wi-Fi, their ECG sensor still needs to authenticate *locally* to its edge gateway without phoning a hospital server first.

3. **Strict wall-clock synchronisation:**
   Anyone who has ever debugged Active Directory knows Kerberos's most famous headache: **clock skew**. Kerberos relies on synchronised wall-clock timestamps (usually within 5 minutes) to stop replay attacks. Tiny medical sensors often don't have NTP access or a battery-backed Real-Time Clock, their clock resets every time they reboot. (In Part 2, you'll see how we avoided wall-clock time altogether using simple monotonic device-local counters.)

4. **Enterprise-sized protocol bloat:**
   Kerberos was built for corporate LANs, not coin-cell wearables. ASN.1 DER encoding, realms, principal names, and bulky encrypted tickets are fine over gigabit Ethernet, and painful over a noisy BLE link with kilobytes of RAM.

In short: Kerberos is battle-tested and brilliant for enterprise networks, and yes, its symmetric core sidesteps Shor's algorithm, but it wasn't built for offline-capable, clock-less, battery-starved medical wearables that need **true post-quantum forward secrecy** against HNDL.

---

## How it shaped up?

After hitting all of those walls, one realisation completely changed how we designed our protocol:

> **On a constrained wireless wearable, post-quantum *math* isn't the bottleneck. The *radio* is.**

Most people assume lattice cryptography will melt a tiny microcontroller's CPU. As we discovered later on real hardware, an ESP32-S3 can generate an ML-KEM-512 keypair in **3 milliseconds**. What actually drains the battery and stalls the handshake is pushing ~1.8 kB of post-quantum key material over a low-power radio, especially now that December 2026's advisories have turned PQC on embedded hardware from a "2030 nice-to-have" into an immediate engineering requirement.

Once you see that, the design goal becomes crystal clear:
- **Never** run PQC for strangers (authenticate cheaply first).
- **Never** run PQC per packet (do it once per session, then switch to fast AES-256-GCM).
- **Never** store cloneable secrets in plain flash memory, and **wipe** ephemeral keys the instant you're done.

In **Part 2**, I'll explain how ML-KEM-512 actually works, walk through the 4 engineering tricks behind **PQ-LiteKEM**.