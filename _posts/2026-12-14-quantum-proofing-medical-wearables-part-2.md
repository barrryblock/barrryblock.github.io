---
title: "Quantum-Proofing a Medical Smartwatch (Part 2): Designing PQ-LiteKEM Around Real Hardware"
date: 2026-12-14
categories: [security, research, pqc, iomt]
tags: [post-quantum, ml-kem, ble, iot, cryptography, formal-verification]
---

*Part 2 of a 3-part series breaking down the engineering behind my paper, **PQ-LiteKEM**, presented at CPSIoTSec '26. If you missed the it read [Part 1: Why All the 'Obvious' Solutions Break](/security/research/pqc/iomt/quantum-proofing-medical-wearables-part-1/).*

---

At the end of Part 1, we landed on a plot twist that changed how we approached the whole project: on a medical wearable, **post-quantum maths is not the bottleneck. The radio is.**

Generating a post-quantum key on a tiny microcontroller takes just a few milliseconds. Pushing big keys over a noisy Bluetooth Low Energy (BLE) link is what eats latency and battery.

So if we cannot just drop TLS 1.3 or Kerberos onto a smartwatch, how do we design a lightweight post-quantum handshake from scratch? In this post, I will explain how NIST's **ML-KEM-512** works, walk through the four engineering decisions behind **PQ-LiteKEM**, and show how we formally verified our protocol as well.

## ML-KEM

Before we design a protocol around **ML-KEM** (standardised by NIST as FIPS 203, formerly known as Kyber), it helps to know how it differs from the classic key exchange (Diffie-Hellman / ECDH) it replaces.

Classic Diffie-Hellman is usually explained with the "mixing paint" analogy: Alice and Bob each pick a secret colour, mix it with a shared public colour, swap the mixtures, and end up with the same secret shade.

**ML-KEM is not a paint-mixing exchange.** It is a **Key Encapsulation Mechanism (KEM)**, which works more like sending an open padlock through the post:

1. **KeyGen (Alice):** Alice creates a temporary **open padlock** (public key `pk`) and keeps the matching **key** (`sk`) private or secret. She sends `pk` to Bob over the public network.
2. **Encapsulate (Bob):** Bob generates a brand-new random 256-bit **shared secret** (`ss`), locks it inside a box using Alice's open padlock to produce a **ciphertext** (`ct`), and sends `ct` back. Notice that `ss` itself never travels over the network.
3. **Decapsulate (Alice):** Only Alice holds `sk`, so only Alice can unlock `ct` and pull out the exact same 256-bit secret `ss`.

Why can't an eavesdropper (Eve), even with a quantum computer, pick this padlock? Under the hood, ML-KEM is built on **lattice maths** (specifically, *Module Learning With Errors*). Picture a huge multi-dimensional grid of points where Bob hides the secret on a grid point and nudges it slightly with a tiny amount of random noise. With Alice's secret key `sk`, removing the noise and snapping back to the exact grid point is fast and easy. Without `sk`, finding the original point in hundreds of dimensions is brutally hard, and unlike RSA or elliptic curves, there is no hidden repeating pattern for Shor's algorithm to exploit.

Try walking through how Alice and Bob establish a shared secret with ML-KEM while Eve watches the public wire:

<div class="pq-kem-card" id="pq-kem-lab">
  <div class="pq-kem-header">
    <div>
      <strong>Interactive: How ML-KEM Works (Alice, Bob &amp; Eve)</strong>
      <div class="pq-kem-sub">Step through KeyGen, Encapsulate, and Decapsulate to see how two parties agree on a quantum-safe secret.</div>
    </div>
    <button type="button" class="pq-kem-reset" id="pq-kem-reset">New Keys</button>
  </div>
  <div class="pq-kem-actions">
    <button type="button" class="pq-kem-btn active" id="pq-kem-s1">1. Alice: KeyGen()</button>
    <button type="button" class="pq-kem-btn" id="pq-kem-s2" disabled>2. Bob: Encaps(pk)</button>
    <button type="button" class="pq-kem-btn" id="pq-kem-s3" disabled>3. Alice: Decaps(sk, ct)</button>
  </div>
  <div class="pq-kem-parties">
    <div class="pq-kem-party" id="pq-kem-alice-box">
      <div class="pq-kem-ptitle">Alice</div>
      <div class="pq-kem-kv"><span>Private key <code>sk</code>:</span><code id="pq-kem-sk">--</code></div>
      <div class="pq-kem-kv"><span>Public key <code>pk</code>:</span><code id="pq-kem-pk-a">--</code></div>
      <div class="pq-kem-kv"><span>Shared secret <code>ss</code>:</span><code class="pq-kem-ss" id="pq-kem-ss-a">--</code></div>
    </div>
    <div class="pq-kem-channel">
      <div class="pq-kem-ptitle">Public Network (Eve is watching)</div>
      <div class="pq-kem-wire-slot" id="pq-kem-wire-1">Waiting for Step 1...</div>
      <div class="pq-kem-wire-slot" id="pq-kem-wire-2">Waiting for Step 2...</div>
      <div class="pq-kem-eve-note" id="pq-kem-eve-note"><strong>Eve sees:</strong> Nothing yet.</div>
    </div>
    <div class="pq-kem-party" id="pq-kem-bob-box">
      <div class="pq-kem-ptitle">Bob</div>
      <div class="pq-kem-kv"><span>Alice's <code>pk</code>:</span><code id="pq-kem-pk-b">--</code></div>
      <div class="pq-kem-kv"><span>Ciphertext <code>ct</code>:</span><code id="pq-kem-ct-b">--</code></div>
      <div class="pq-kem-kv"><span>Shared secret <code>ss</code>:</span><code class="pq-kem-ss" id="pq-kem-ss-b">--</code></div>
    </div>
  </div>
  <div class="pq-kem-viz-wrap">
    <div class="pq-kem-viz-bar">
      <span class="pq-kem-viz-label">Under the Hood: 2D Lattice Noise Intuition (Real ML-KEM uses 512 to 1024 dimensions)</span>
      <label class="pq-kem-toggle">
        <input type="checkbox" id="pq-kem-eve"> View as Eve (no <code>sk</code>)
      </label>
    </div>
    <svg id="pq-kem-svg" viewBox="0 0 420 140" class="pq-kem-svg" role="img" aria-label="2D lattice point and noise visualization"></svg>
    <div class="pq-kem-legend">
      <span><i class="pq-dot grid"></i>Lattice grid</span>
      <span><i class="pq-dot sec"></i>Bob's secret point (<code>ss</code>)</span>
      <span><i class="pq-dot noisy"></i>Noisy point sent on wire (<code>ct</code>)</span>
    </div>
  </div>
  <div class="pq-kem-status" id="pq-kem-status">
    Click <strong>1. Alice: KeyGen()</strong> to start. Alice will generate a public/private lattice keypair and send <code>pk</code> to Bob.
  </div>
</div>
<style>
.pq-kem-card {
  margin: 1.6rem 0 2rem;
  padding: 1.25rem;
  border-radius: 12px;
  border: 1px solid #d0d7de;
  background: #ffffff;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.05);
}
.dark-mode .pq-kem-card {
  background: #1c1f26;
  border-color: #30363d;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
}
.pq-kem-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 0.75rem;
  margin-bottom: 0.9rem;
}
.pq-kem-sub {
  font-size: 0.85rem;
  opacity: 0.8;
}
.pq-kem-reset {
  font-family: inherit;
  font-size: 0.8rem;
  padding: 0.35rem 0.7rem;
  border-radius: 7px;
  border: 1px solid #c5cdd6;
  background: transparent;
  color: inherit;
  cursor: pointer;
}
.dark-mode .pq-kem-reset {
  border-color: #3e4451;
}
.pq-kem-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
  margin-bottom: 1rem;
}
.pq-kem-btn {
  font-family: inherit;
  font-size: 0.82rem;
  padding: 0.45rem 0.85rem;
  border-radius: 8px;
  border: 1px solid #c5cdd6;
  background: #f4f6f8;
  color: #222;
  cursor: pointer;
  transition: all 0.15s ease;
}
.pq-kem-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}
.pq-kem-btn.active {
  background: #1e3c72;
  border-color: #1e3c72;
  color: #fff;
  font-weight: 600;
}
.pq-kem-btn.done {
  background: #15803d;
  border-color: #15803d;
  color: #fff;
}
.dark-mode .pq-kem-btn {
  background: #282c34;
  color: #e6edf3;
  border-color: #3e4451;
}
.dark-mode .pq-kem-btn.active {
  background: #3b82f6;
  border-color: #3b82f6;
  color: #fff;
}
.dark-mode .pq-kem-btn.done {
  background: #16a34a;
  border-color: #16a34a;
  color: #fff;
}
.pq-kem-parties {
  display: grid;
  grid-template-columns: 1fr 1.25fr 1fr;
  gap: 0.75rem;
  margin-bottom: 0.9rem;
}
.pq-kem-party, .pq-kem-channel {
  padding: 0.8rem;
  border-radius: 9px;
  background: #f4f6f8;
  border: 1px solid #dde3ea;
}
.pq-kem-channel {
  background: #f8f9fa;
  border-style: dashed;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 0.45rem;
}
.dark-mode .pq-kem-party {
  background: #252932;
  border-color: #363c48;
}
.dark-mode .pq-kem-channel {
  background: #14171d;
  border-color: #353b45;
}
.pq-kem-ptitle {
  font-size: 0.78rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: #1e3c72;
  margin-bottom: 0.5rem;
}
.dark-mode .pq-kem-ptitle {
  color: #60a5fa;
}
.pq-kem-kv {
  font-size: 0.8rem;
  margin-bottom: 0.45rem;
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.pq-kem-kv span {
  opacity: 0.8;
  font-size: 0.75rem;
}
.pq-kem-kv code {
  font-size: 0.8rem;
  word-break: break-all;
}
.pq-kem-ss.match {
  color: #15803d;
  font-weight: 700;
}
.dark-mode .pq-kem-ss.match {
  color: #4ade80;
}
.pq-kem-wire-slot {
  font-size: 0.78rem;
  padding: 0.45rem 0.6rem;
  border-radius: 6px;
  background: rgba(100, 116, 139, 0.14);
  text-align: center;
}
.pq-kem-wire-slot.sent {
  background: #1e3c72;
  color: #fff;
  font-weight: 600;
}
.pq-kem-wire-slot.sent-b {
  background: #0f766e;
  color: #fff;
  font-weight: 600;
}
.dark-mode .pq-kem-wire-slot.sent {
  background: #2563eb;
}
.dark-mode .pq-kem-wire-slot.sent-b {
  background: #0d9488;
}
.pq-kem-eve-note {
  font-size: 0.76rem;
  padding: 0.45rem 0.55rem;
  border-radius: 6px;
  background: rgba(234, 88, 12, 0.1);
  border-left: 3px solid #ea580c;
}
.pq-kem-viz-wrap {
  padding: 0.75rem;
  border-radius: 9px;
  background: #f8f9fa;
  border: 1px solid #dde3ea;
  margin-bottom: 0.9rem;
}
.dark-mode .pq-kem-viz-wrap {
  background: #14171d;
  border-color: #353b45;
}
.pq-kem-viz-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin-bottom: 0.45rem;
  font-size: 0.77rem;
}
.pq-kem-viz-label {
  font-weight: 600;
  opacity: 0.85;
}
.pq-kem-toggle {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  cursor: pointer;
}
.pq-kem-svg {
  width: 100%;
  height: auto;
  display: block;
}
.pq-kem-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 0.85rem;
  margin-top: 0.4rem;
  font-size: 0.75rem;
  opacity: 0.85;
}
.pq-dot {
  display: inline-block;
  width: 9px;
  height: 9px;
  border-radius: 50%;
  margin-right: 4px;
  vertical-align: middle;
}
.pq-dot.grid { background: #94a3b8; }
.pq-dot.sec { background: #15803d; }
.pq-dot.noisy { background: #ea580c; }
.pq-kem-status {
  font-size: 0.88rem;
  padding: 0.75rem 0.9rem;
  border-radius: 8px;
  background: rgba(30, 60, 114, 0.08);
  border-left: 4px solid #1e3c72;
  line-height: 1.5;
}
.dark-mode .pq-kem-status {
  background: rgba(96, 165, 250, 0.12);
  border-left-color: #60a5fa;
}
@media (max-width: 760px) {
  .pq-kem-parties {
    grid-template-columns: 1fr;
  }
}
</style>
<script>
(function () {
  const svg = document.getElementById("pq-kem-svg");
  const s1 = document.getElementById("pq-kem-s1");
  const s2 = document.getElementById("pq-kem-s2");
  const s3 = document.getElementById("pq-kem-s3");
  const resetBtn = document.getElementById("pq-kem-reset");
  const eveChk = document.getElementById("pq-kem-eve");
  const skEl = document.getElementById("pq-kem-sk");
  const pkAEl = document.getElementById("pq-kem-pk-a");
  const pkBEl = document.getElementById("pq-kem-pk-b");
  const ctBEl = document.getElementById("pq-kem-ct-b");
  const ssAEl = document.getElementById("pq-kem-ss-a");
  const ssBEl = document.getElementById("pq-kem-ss-b");
  const w1 = document.getElementById("pq-kem-wire-1");
  const w2 = document.getElementById("pq-kem-wire-2");
  const eveNote = document.getElementById("pq-kem-eve-note");
  const statusEl = document.getElementById("pq-kem-status");
  let phase = 0;
  let st = {};
  function randHex(len) {
    const chars = "0123456789abcdef";
    let out = "";
    for (let i = 0; i < len; i++) out += chars[Math.floor(Math.random() * 16)];
    return out;
  }
  function drawLattice() {
    const eve = eveChk.checked;
    let html = "";
    const cols = 9, rows = 3;
    const dx = 44, dy = 38, ox = 34, oy = 26;
    for (let r = 0; r < rows; r++) {
      for (let c = 0; c < cols; c++) {
        const x = ox + c * dx;
        const y = oy + r * dy;
        if (!eve && phase >= 1) {
          if (c < cols - 1) html += '<line x1="' + x + '" y1="' + y + '" x2="' + (x + dx) + '" y2="' + y + '" stroke="#94a3b8" stroke-opacity="0.28" stroke-width="1"/>';
          if (r < rows - 1) html += '<line x1="' + x + '" y1="' + y + '" x2="' + x + '" y2="' + (y + dy) + '" stroke="#94a3b8" stroke-opacity="0.28" stroke-width="1"/>';
        }
        html += '<circle cx="' + x + '" cy="' + y + '" r="3.2" fill="#94a3b8" fill-opacity="0.72"/>';
      }
    }
    if (phase >= 2) {
      const tx = ox + st.gc * dx;
      const ty = oy + st.gr * dy;
      const nx = tx + st.ex;
      const ny = ty + st.ey;
      if (!eve) {
        html += '<circle cx="' + tx + '" cy="' + ty + '" r="6.5" fill="#15803d"/>';
        html += '<line x1="' + tx + '" y1="' + ty + '" x2="' + nx + '" y2="' + ny + '" stroke="#ea580c" stroke-width="2" stroke-dasharray="4 3"/>';
        if (phase >= 3) {
          html += '<circle cx="' + tx + '" cy="' + ty + '" r="11.5" fill="none" stroke="#15803d" stroke-width="2"/>';
        }
      } else {
        html += '<circle cx="' + nx + '" cy="' + ny + '" r="20" fill="none" stroke="#ea580c" stroke-opacity="0.5" stroke-width="1.5" stroke-dasharray="3 3"/>';
        html += '<text x="16" y="132" font-size="11" fill="#ea580c" font-weight="600">Without Alice\'s sk, Eve cannot tell which grid point ct came from.</text>';
      }
      html += '<circle cx="' + nx + '" cy="' + ny + '" r="5.5" fill="#ea580c"/>';
    }
    svg.innerHTML = html;
  }
  function reset() {
    phase = 0;
    st = {
      pk: "0x" + randHex(8) + "...",
      sk: "0x" + randHex(8) + "... (secret)",
      ct: "0x" + randHex(8) + "...",
      ss: "0x" + randHex(8),
      gc: 2 + Math.floor(Math.random() * 5),
      gr: 1,
      ex: (Math.random() > 0.5 ? 1 : -1) * (11 + Math.floor(Math.random() * 7)),
      ey: (Math.random() > 0.5 ? 1 : -1) * (9 + Math.floor(Math.random() * 7))
    };
    s1.disabled = false; s1.className = "pq-kem-btn active";
    s2.disabled = true;  s2.className = "pq-kem-btn";
    s3.disabled = true;  s3.className = "pq-kem-btn";
    skEl.textContent = "--";
    pkAEl.textContent = "--";
    pkBEl.textContent = "--";
    ctBEl.textContent = "--";
    ssAEl.textContent = "--"; ssAEl.className = "pq-kem-ss";
    ssBEl.textContent = "--"; ssBEl.className = "pq-kem-ss";
    w1.textContent = "Waiting for Step 1..."; w1.className = "pq-kem-wire-slot";
    w2.textContent = "Waiting for Step 2..."; w2.className = "pq-kem-wire-slot";
    eveNote.innerHTML = "<strong>Eve sees:</strong> Nothing yet.";
    statusEl.innerHTML = "Click <strong>1. Alice: KeyGen()</strong> to start. Alice will generate a public/private lattice keypair and send <code>pk</code> to Bob.";
    drawLattice();
  }
  s1.addEventListener("click", function () {
    phase = 1;
    s1.disabled = true; s1.className = "pq-kem-btn done";
    s2.disabled = false; s2.className = "pq-kem-btn active";
    skEl.textContent = st.sk;
    pkAEl.textContent = st.pk;
    pkBEl.textContent = st.pk;
    w1.innerHTML = "Alice &rarr; Bob: <code>pk</code> (" + st.pk + ")";
    w1.className = "pq-kem-wire-slot sent";
    eveNote.innerHTML = "<strong>Eve sees:</strong> <code>pk</code> (useless without <code>sk</code>).";
    statusEl.innerHTML = "<strong>Step 1 (KeyGen):</strong> Alice generated a lattice keypair. She keeps <code>sk</code> private and sends her open padlock (<code>pk</code>) to Bob.";
    drawLattice();
  });
  s2.addEventListener("click", function () {
    phase = 2;
    s2.disabled = true; s2.className = "pq-kem-btn done";
    s3.disabled = false; s3.className = "pq-kem-btn active";
    ctBEl.textContent = st.ct;
    ssBEl.textContent = st.ss;
    w2.innerHTML = "Bob &rarr; Alice: <code>ct</code> (" + st.ct + ")";
    w2.className = "pq-kem-wire-slot sent-b";
    eveNote.innerHTML = "<strong>Eve sees:</strong> <code>pk</code> and <code>ct</code>. Still cannot recover <code>ss</code>, even with a quantum computer!";
    statusEl.innerHTML = "<strong>Step 2 (Encapsulate):</strong> Bob generated a fresh random secret <code>ss</code>, sealed it into a noisy lattice point <code>ct</code> using Alice's <code>pk</code>, and sent <code>ct</code> back. Notice <code>ss</code> never touched the wire!";
    drawLattice();
  });
  s3.addEventListener("click", function () {
    phase = 3;
    s3.disabled = true; s3.className = "pq-kem-btn done";
    ssAEl.textContent = st.ss + " (MATCH!)";
    ssBEl.textContent = st.ss + " (MATCH!)";
    ssAEl.className = "pq-kem-ss match";
    ssBEl.className = "pq-kem-ss match";
    statusEl.innerHTML = "<strong>Step 3 (Decapsulate):</strong> Alice used her secret key <code>sk</code> to cancel out Bob's random noise and snap back to the exact lattice point. Alice and Bob now share the identical secret <code>ss</code>!";
    drawLattice();
  });
  eveChk.addEventListener("change", drawLattice);
  resetBtn.addEventListener("click", reset);
  reset();
})();
</script>

For our wearable protocol, we specifically chose **ML-KEM-512** because it is the most compact FIPS 203 parameter set (800 B public key, 768 B ciphertext). 

## Building PQ-LiteKEM: Four Engineering Decisions

Instead of throwing a wall of protocol equations at you, let's build **PQ-LiteKEM** the same way we designed it: one engineering problem at a time.

![PQ-LiteKEM Protocol Flow Diagram](/assets/images/PQCResearch/PQLite-simple.png)

*Figure: PQ-LiteKEM simple message flow between the Medical Sensor Node (MSN) and Edge Gateway (EG).*

### 1. Authenticate Cheaply First
Imagine an attacker sitting in a hospital waiting room spamming Bluetooth connection requests at a patient's ECG watch. If the watch immediately generates ML-KEM keys and transmits 800-byte payloads to every stranger that says hello, its battery will be dead before lunch.

So in **Phase 1**, nobody touches post-quantum crypto yet.

Before deployment (**Phase 0**, offline at the clinic), a Key Provisioning Authority (KPA) loads a per-device 256-bit pre-shared key (`K_psk`) and a lifecycle nonce (`n_KPA`) onto the watch and gateway. When the watch connects, both sides run a fast, 64-byte mutual authentication exchange (`M1` and `M2`) using **AES-256-GCM**, fresh random nonces (`n_MSN`, `n_EG`), and monotonic device-local timestamps (`T_MSN`, `T_EG`).

Two small details here saved us from big headaches:
- **No wall-clock sync needed:** Instead of relying on NTP or a battery-backed Real-Time Clock, `T_MSN` and `T_EG` are simple monotonic time-since-boot counters. We check relative timing and fresh nonces, so a watch reboot never breaks anything.
- **Stopping reflection attacks:** In `M2`, the gateway binds the watch's own nonce (`n_MSN`) inside the authenticated data (AAD). That stops an attacker from catching the watch's challenge and echoing it right back as a fake reply.

If `M1` or `M2` fails, the connection drops immediately. Strangers never get anywhere near Phase 2.

### 2. Anti-Cloning Without Expensive Hardware
What if an attacker steals a patient's watch, dumps its flash memory (NVS), and copies it onto a cheap off-the-shelf ESP32 board to inject fake vitals into the hospital gateway?

To stop simple flash cloning without requiring specialised security chips on cheap wellbeing wearables, the watch computes a hardware-bound fingerprint (`Q_MSN`) at every boot. It feeds three chip-specific identifiers into HKDF-SHA3-256:
- The factory-fused **Silicon ID** (from the ESP32-S3 eFuse registers),
- The device's **BLE MAC address**, and
- The **64-bit unique flash chip ID** (which differs even across identical boards and is never broadcast over the air).

The crucial rule: **`Q_MSN` is never written to flash storage.** It is recomputed from silicon on every boot and mixed with `K_psk` to derive the authentication key `K_auth`. If someone copies the flash onto counterfeit hardware, the silicon IDs don't match, `Q_MSN` comes out wrong, `K_auth` is wrong, and Phase 1 rejects the clone on the spot.

*(And if a deployment faces an attacker who can physically extract and spoof silicon IDs too, `Q_MSN` is a clean plug-in slot: you can swap it for a real hardware PUF or TPM/secure element without changing a single other line of the protocol.)*

### 3. Ephemeral PQC + Instant Memory Wipe (Perfect Forward Secrecy)
Only after both sides prove who they are in Phase 1 do we enter **Phase 2: Post-Quantum Key Encapsulation**.

1. The watch generates a fresh, single-use ML-KEM-512 keypair (`pk`, `sk`) and sends `pk` (800 bytes + timestamp + HMAC tag = 840 bytes total) in `M3`.
2. The Raspberry Pi verifies the HMAC and freshness, encapsulates a fresh secret `ss` into ciphertext `ct`, and sends `ct` (808 bytes total) back in `M4`.
3. The watch decapsulates `ct` using `sk` to recover `ss`, and **immediately zeroes `sk` out of RAM**.

In **Phase 3**, both sides feed `ss`, `n_KPA`, `T_EG`, and `Q_MSN` into HKDF-SHA3-256 to derive the final 256-bit session key (`σ`).

Why is wiping `sk` immediately so important? Because it gives us **Perfect Forward Secrecy**. Even if an attacker recorded the entire wireless exchange today, and then stole the watch five years later and extracted `K_psk` and `Q_MSN`, they *still* cannot recover `ss` or compute past session keys `σ`. The Harvest Now, Decrypt Later (HNDL) window is slammed shut.

### 4. One Heavy Handshake, Then Cheap Tamper-Evident Streaming
Once `σ` is ready, post-quantum crypto is completely finished for the rest of the session.

In **Phase 4**, every sensor reading (`M5`) is encrypted with fast symmetric **AES-256-GCM**. Each packet carries its per-reading timestamp and a strictly increasing sequence counter (`seq`) inside the **AAD (Additional Authenticated Data)** field.

That means the gateway can verify ordering and freshness without even decrypting the payload first, and if a man-in-the-middle alters a single bit of a heart-rate value, replays an old healthy reading to hide an arrhythmia, or messes with a timestamp, the 16-byte authentication tag fails immediately and the packet is dropped. When the BLE connection closes, `σ` is discarded. Reconnecting means a fresh handshake.

---

## The PQ-LiteKEM Protocol Flow

Here is the full end-to-end message flow across all phases, from offline clinic provisioning (Phase 0) through lightweight mutual auth (Phase 1), ML-KEM-512 encapsulation (Phase 2), session key derivation (Phase 3), and encrypted telemetry (Phase 4):

![PQ-LiteKEM Protocol Flow Diagram](/assets/images/PQCResearch/PQLite-detailed.png)

*Figure: PQ-LiteKEM end-to-end message flow in detail between the Medical Sensor Node (MSN) and Edge Gateway (EG).*

## Formal Verification

There is an old rule in security: **anyone can invent a protocol they themselves cannot break.** Subtle bugs (like message splicing across two concurrent sessions, or accidentally leaking a key after a future compromise) are notoriously easy to miss on a whiteboard.

So before trusting PQ-LiteKEM, we threw two formal verification tools at it. Think of them as automated adversaries that have total control over the wireless channel (they can sniff, drop, reorder, replay, and forge any packet under the Dolev-Yao threat model) and mathematically search for any trace that breaks your security claims.

Why two tools instead of one? Because they catch different things:

- **Scyther** checked live-session security across all 14 claims (liveness, mutual authentication, agreement on every protocol value, exact message order from `M1` to `M5`, and session key secrecy). All 14 claims returned **Ok** with no attacks found.
- **ProVerif** handled the one thing Scyther cannot express: **time-phased compromise** (the exact HNDL scenario). Using ProVerif's `phase` feature, we literally handed the attacker the watch's long-term secrets (`K_psk` and `Q_MSN`) *after* sessions completed and asked whether it could ever derive `ss` (and therefore past session keys `σ`). ProVerif proved `false` across an unbounded number of sessions.

Both models (`.spdl` and `.pv`) are open source in the [PQ-LiteKEM GitHub repo](https://github.com/barrryblock/pqlite-kem) if you want to run them yourself.

---

## Up Next:

On paper (and in formal verifiers), PQ-LiteKEM looked clean.

Then we actually flashed it onto a **LilyGo T-Watch S3 (ESP32-S3)** and a **Raspberry Pi 4** over real Bluetooth Low Energy, and immediately ran into a 25-second handshake nightmare, a missing HKDF function in Arduino's wolfSSL build, an 8 kB stack overflow trap, and a USB power meter that refused to show our energy spike.

In **Part 3**, we proceed with the real C++ and Python implementation, the bugs we hit along the way, and energy numbers.

<div class="card" style="margin-top: 2rem;">
  <h3>PQ-LiteKEM Series</h3>
  <ul style="margin-bottom: 0;">
    <li><a href="/security/research/pqc/iomt/quantum-proofing-medical-wearables-part-1/">Part 1: Why All the 'Obvious' Solutions Break</a></li>
    <li><strong>Part 2: Designing PQ-LiteKEM Around Real Hardware</strong> (You are here)</li>
    <li><a href="/security/research/pqc/iomt/quantum-proofing-medical-wearables-part-3/">Part 3: Maths and Radio</a></li>
  </ul>
</div>
