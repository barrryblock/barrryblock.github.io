---
title: "Quantum-Proofing a Medical Smartwatch (Part 3): Maths and Radio"
date: 2026-12-15
categories: [security, research, pqc, iomt]
tags: [post-quantum, esp32, raspberry-pi, ble, wolfssl, liboqs, benchmarks]
---

*Part 3 of a 3-part series breaking down the engineering behind my paper, **PQ-LiteKEM**, presented at CPSIoTSec '26. Catch up on [Part 1: Why All the 'Obvious' Solutions Break](/security/research/pqc/iomt/quantum-proofing-medical-wearables-part-1/) and [Part 2: Designing PQ-LiteKEM Around Real Hardware](/security/research/pqc/iomt/quantum-proofing-medical-wearables-part-2/).*

---

In Part 2, PQ-LiteKEM passed Scyther and ProVerif with zero attacks found. Everything looked neat on paper.

Then we actually flashed it onto a smartwatch and a Raspberry Pi over Bluetooth Low Energy.

If you have ever built embedded software, you already know what happens next. In this final post, I will walk through the exact hardware and software stack we used, the six real-world bugs and surprises that hit us along the way, and the benchmark numbers that proved our hunch from Part 1.

## The Lab Bench: Hardware & Software Stack

![The Lab Bench](/assets/images/PQCResearch/final-measurrements.jpg){: width="400" }

*The Lab Bench/ Hardware Stack*

To keep this grounded in real Tier-1 medical IoT constraints (not a laptop pretending to be a sensor), we built a two-device BLE testbed:

- **The Wearable Sensor (MSN):** A **LilyGo T-Watch S3** powered by an **ESP32-S3** (dual-core Xtensa LX7 @ 240 MHz, 8 MB PSRAM). It runs Arduino C++ with **wolfSSL 5.7.6** for ML-KEM-512, AES-256-GCM, and HMAC-SHA3-256, **NimBLE-Arduino 2.2.3** for the BLE peripheral stack, and LVGL 9.4 to display the live handshake phases on the watch screen.
- **The Edge Gateway (EG):** A **Raspberry Pi 4** (quad-core Cortex-A72 @ 1.8 GHz, 4 GB RAM). It runs Python 3.11 with **liboqs 0.10** for ML-KEM-512, **cryptography 41** for AES-256-GCM and HKDF-SHA3-256, and **Bleak 0.21 / BlueZ 5.66** as the BLE central.
- **Offline Provisioning (KPA):** A simple CLI tool (`provision.py`) using Python's `secrets` module (CSPRNG) to mint each device's 256-bit `K_psk` and lifecycle nonce `n_KPA`, saving the gateway keystore to `/etc/pqble/keystore.json`.

---

## The "Nothing Works" Phase

Getting two different crypto libraries (C++ `wolfSSL` on a microcontroller and Python `liboqs` on Linux) to agree on a post-quantum handshake over BLE taught us a lot. Here are the six biggest engineering gotchas we ran into.

### 1. The Kyber vs. ML-KEM Silent Mismatch
Before we even worried about speed, we hit one of the most annoying interoperability bugs in post-quantum cryptography today.

During early testing, everything compiled, ran, and sent 800-byte public keys and 768-byte ciphertexts cleanly over BLE between the watch (`wolfSSL`) and the Raspberry Pi (`liboqs`). Zero errors. And yet the two devices kept deriving **completely different shared secrets**.

The culprit? **Pre-standard Kyber (Round 3) vs. final NIST FIPS 203 ML-KEM-512.** They have the exact same key and ciphertext sizes, so the byte buffers lined up without a single complaint, while subtle domain-separation and hashing changes in the final FIPS 203 standard caused the decapsulated secrets to mismatch silently. Until we aligned both `wolfSSL` and `liboqs` onto the exact FIPS 203 ML-KEM-512 functions, the handshake looked healthy on the wire and failed at the finish line.

### 2. The 25-Second Handshake Nightmare (and the 22x Fix)
The very first time our full handshake completed end-to-end, we celebrated for about two seconds, then looked at the timer.

**~25 seconds.**

Twenty-five seconds just to establish a session key! For a second I wondered if post-quantum BLE was doomed. Then I checked the BLE link layer.

**Quick refresher on MTU:** An **MTU (Maximum Transmission Unit)** is simply the maximum number of bytes allowed in a single packet; the Bluetooth Core Specification sets BLE's baseline ATT MTU to **23 bytes** (chosen so even the tiniest 2010-era BLE chips could fit it in a single 27-byte radio frame alongside a 4-byte L2CAP header), and 3 of those 23 bytes are always reserved for BLE's own ATT header, leaving just **20 bytes** of usable payload until both devices negotiate a bigger MTU.

Chopping our 840-byte `M3` (public key) and 808-byte `M4` (ciphertext) into 20-byte chunks meant over 80 tiny paced transfers back and forth.

Once we explicitly negotiated the **ATT MTU up to 512 bytes** over a 2 Mbit/s BLE PHY, the exact same handshake dropped from **~25 seconds down to ~1.1 seconds**, a **22x speedup** without changing a single line of cryptography.

If you have never looked inside a BLE packet before, play with the MTU inspector below. Click any field in the packet strip to see what is fixed by the BLE stack, what gets stripped away across repeated chunks when you bump MTU to 512 B, and exactly how many bytes are left for your own data:

<div class="pq-mtu-card" id="pq-mtu-lab">
  <div class="pq-mtu-header">
    <div>
      <strong>Interactive: Inside a BLE Packet (23 B Default vs. 512 B MTU)</strong>
      <div class="pq-mtu-sub">Switch MTU sizes and click any packet field to inspect what stays fixed, what gets eliminated, and what you can actually edit.</div>
    </div>
    <div class="pq-mtu-btns" id="pq-mtu-btns">
      <button type="button" class="pq-mtu-btn active" data-mtu="23">23 B (Default)</button>
      <button type="button" class="pq-mtu-btn" data-mtu="128">128 B</button>
      <button type="button" class="pq-mtu-btn" data-mtu="247">247 B</button>
      <button type="button" class="pq-mtu-btn" data-mtu="512">512 B (PQ-LiteKEM)</button>
    </div>
  </div>
  <div class="pq-mtu-label">Anatomy of One BLE GATT Write / Notification (click a block to inspect)</div>
  <div class="pq-mtu-strip" id="pq-mtu-strip">
    <button type="button" class="pq-mtu-blk ll" data-field="ll">
      <span class="pq-mtu-bt">LL Framing</span>
      <span class="pq-mtu-bs">10 B (fixed)</span>
    </button>
    <button type="button" class="pq-mtu-blk l2cap" data-field="l2cap">
      <span class="pq-mtu-bt">L2CAP Hdr</span>
      <span class="pq-mtu-bs">4 B (fixed)</span>
    </button>
    <button type="button" class="pq-mtu-blk op" data-field="op">
      <span class="pq-mtu-bt">ATT Opcode</span>
      <span class="pq-mtu-bs">1 B (fixed)</span>
    </button>
    <button type="button" class="pq-mtu-blk hdl" data-field="hdl">
      <span class="pq-mtu-bt">ATT Handle</span>
      <span class="pq-mtu-bs">2 B (fixed)</span>
    </button>
    <button type="button" class="pq-mtu-blk pay selected" data-field="pay" id="pq-mtu-pay-blk">
      <span class="pq-mtu-bt">Your Editable Payload</span>
      <span class="pq-mtu-bs" id="pq-mtu-pay-size">20 B (editable)</span>
    </button>
  </div>
  <div class="pq-mtu-inspect" id="pq-mtu-inspect"></div>
  <div class="pq-mtu-stats">
    <div class="pq-mtu-stat">
      <span class="pq-mtu-num" id="pq-mtu-editable">20 B</span>
      <span class="pq-mtu-lbl">Editable Payload / Packet (MTU - 3)</span>
    </div>
    <div class="pq-mtu-stat">
      <span class="pq-mtu-num" id="pq-mtu-chunks">42</span>
      <span class="pq-mtu-lbl">ATT Transfers for 840 B M3</span>
    </div>
    <div class="pq-mtu-stat">
      <span class="pq-mtu-num" id="pq-mtu-hdrs">294 B</span>
      <span class="pq-mtu-lbl">Repeated ATT+L2CAP Headers</span>
    </div>
  </div>
  <div class="pq-mtu-diff" id="pq-mtu-diff"></div>
</div>
<style>
.pq-mtu-card {
  margin: 1.5rem 0 2rem;
  padding: 1.25rem;
  border-radius: 12px;
  border: 1px solid #d0d7de;
  background: #ffffff;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.05);
}
.dark-mode .pq-mtu-card {
  background: #1c1f26;
  border-color: #30363d;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
}
.pq-mtu-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-bottom: 1rem;
}
.pq-mtu-sub {
  font-size: 0.85rem;
  opacity: 0.8;
}
.pq-mtu-btns {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}
.pq-mtu-btn {
  font-family: inherit;
  font-size: 0.82rem;
  padding: 0.4rem 0.75rem;
  border-radius: 8px;
  border: 1px solid #c5cdd6;
  background: #f4f6f8;
  color: #222;
  cursor: pointer;
  transition: all 0.15s ease;
}
.pq-mtu-btn.active {
  background: #1e3c72;
  border-color: #1e3c72;
  color: #fff;
  font-weight: 600;
}
.dark-mode .pq-mtu-btn {
  background: #282c34;
  color: #e6edf3;
  border-color: #3e4451;
}
.dark-mode .pq-mtu-btn.active {
  background: #3b82f6;
  border-color: #3b82f6;
  color: #fff;
}
.pq-mtu-label {
  font-size: 0.78rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  opacity: 0.8;
  margin-bottom: 0.45rem;
}
.pq-mtu-strip {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 0.85rem;
}
.pq-mtu-blk {
  font-family: inherit;
  border: 2px solid transparent;
  border-radius: 8px;
  padding: 0.55rem 0.65rem;
  color: #fff;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  text-align: left;
  transition: transform 0.12s ease, border-color 0.12s ease, flex-grow 0.3s ease;
}
.pq-mtu-blk:hover {
  transform: translateY(-1px);
}
.pq-mtu-blk.selected {
  border-color: #111827;
  box-shadow: 0 0 0 2px rgba(30, 60, 114, 0.25);
}
.dark-mode .pq-mtu-blk.selected {
  border-color: #ffffff;
  box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.25);
}
.pq-mtu-blk.ll { background: #64748b; flex: 1 1 95px; }
.pq-mtu-blk.l2cap { background: #7c3aed; flex: 0.8 1 85px; }
.pq-mtu-blk.op { background: #c2410c; flex: 0.7 1 82px; }
.pq-mtu-blk.hdl { background: #d97706; flex: 0.75 1 85px; }
.pq-mtu-blk.pay { background: #15803d; flex: 1.4 1 150px; }
.pq-mtu-bt {
  font-size: 0.78rem;
  font-weight: 600;
}
.pq-mtu-bs {
  font-size: 0.72rem;
  opacity: 0.92;
}
.pq-mtu-inspect {
  font-size: 0.86rem;
  padding: 0.65rem 0.85rem;
  border-radius: 8px;
  background: #f4f6f8;
  border: 1px solid #dde3ea;
  margin-bottom: 0.9rem;
  line-height: 1.5;
}
.dark-mode .pq-mtu-inspect {
  background: #252932;
  border-color: #363c48;
}
.pq-mtu-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0.7rem;
  margin-bottom: 0.9rem;
}
.pq-mtu-stat {
  padding: 0.65rem;
  border-radius: 8px;
  background: #f4f6f8;
  text-align: center;
}
.dark-mode .pq-mtu-stat {
  background: #252932;
}
.pq-mtu-num {
  display: block;
  font-size: 1.2rem;
  font-weight: 600;
  color: #1e3c72;
}
.dark-mode .pq-mtu-num {
  color: #60a5fa;
}
.pq-mtu-lbl {
  font-size: 0.74rem;
  opacity: 0.8;
}
.pq-mtu-diff {
  font-size: 0.88rem;
  padding: 0.75rem 0.9rem;
  border-radius: 8px;
  background: rgba(30, 60, 114, 0.08);
  border-left: 4px solid #1e3c72;
  line-height: 1.55;
}
.dark-mode .pq-mtu-diff {
  background: rgba(96, 165, 250, 0.12);
  border-left-color: #60a5fa;
}
@media (max-width: 640px) {
  .pq-mtu-stats {
    grid-template-columns: 1fr;
  }
}
</style>
<script>
(function () {
  let mtu = 23;
  let field = "pay";
  const M3_BYTES = 840;
  const fieldInfo = {
    ll: function () {
      return "<strong>Link Layer Framing (10 B, fixed by BLE radio):</strong> Preamble (1 B on 1M PHY or 2 B on 2M PHY), Access Address (4 B), LL Header (2 B), and CRC (3 B). Managed automatically by the radio hardware; your app cannot edit these bytes.";
    },
    l2cap: function () {
      return "<strong>L2CAP Header (4 B, fixed by BLE stack):</strong> Carries the payload length (2 B) and Channel ID (2 B, <code>0x0004</code> for ATT). When MTU is 23 B, you pay this 4-byte tax 42 separate times to send M3. At 512 B MTU, you only pay it twice!";
    },
    op: function () {
      return "<strong>ATT Opcode (1 B, fixed per ATT packet):</strong> Tells the receiver what action this packet is (for example, GATT Write Command <code>0x52</code> or Notification <code>0x1B</code>). Always takes 1 byte out of your ATT MTU.";
    },
    hdl: function () {
      return "<strong>ATT Attribute Handle (2 B, fixed per ATT packet):</strong> Identifies which GATT characteristic you are writing to. Together with the 1-byte Opcode, this is why every ATT packet has a permanent <strong>3-byte ATT header</strong> that never goes away.";
    },
    pay: function (m) {
      const p = m - 3;
      const eff = ((p / m) * 100).toFixed(1);
      return "<strong>Your Editable Application Payload (" + p + " B out of " + m + " B ATT MTU, " + eff + "% usable):</strong> These are the exact bytes your code can freely modify (where PQ-LiteKEM packs <code>pk_MSN</code>, <code>ct</code>, timestamps, and HMAC tags).";
    }
  };
  function render() {
    const payload = mtu - 3;
    const chunks = Math.ceil(M3_BYTES / payload);
    const hdrBytes = chunks * 7;
    const savedChunks = 42 - chunks;
    const savedHdrBytes = 294 - hdrBytes;
    document.getElementById("pq-mtu-pay-size").textContent = payload + " B (editable)";
    document.getElementById("pq-mtu-pay-blk").style.flexGrow = mtu === 23 ? "1.4" : mtu === 128 ? "3.2" : mtu === 247 ? "4.6" : "6.5";
    document.getElementById("pq-mtu-editable").textContent = payload + " B";
    document.getElementById("pq-mtu-chunks").textContent = chunks;
    document.getElementById("pq-mtu-hdrs").textContent = hdrBytes + " B";
    document.getElementById("pq-mtu-inspect").innerHTML = fieldInfo[field](mtu);
    const diff = document.getElementById("pq-mtu-diff");
    if (mtu === 23) {
      diff.innerHTML = "<strong>At default 23 B ATT MTU:</strong> The 3-byte ATT header (Opcode + Handle) leaves only <strong>20 editable bytes</strong> per transfer. Sending our 840-byte M3 takes <strong>42 separate GATT transfers</strong>, repeating 294 bytes of ATT + L2CAP headers and stalling across dozens of BLE connection intervals (~25 s handshake).";
    } else {
      diff.innerHTML = "<strong>What stays vs. what gets removed at " + mtu + " B MTU:</strong> Every ATT transfer still keeps its 3-byte ATT header (1 B Opcode + 2 B Handle) and 4-byte L2CAP header, leaving <strong>" + payload + " fully editable bytes</strong> per packet. For our 840-byte M3, that <strong>eliminates " + savedChunks + " repeated GATT transfers</strong> and strips away <strong>" + savedHdrBytes + " bytes of duplicate ATT + L2CAP headers</strong> (cutting handshake time down to ~1.1 s at 512 B!).";
    }
  }
  document.getElementById("pq-mtu-btns").addEventListener("click", function (e) {
    if (!e.target.dataset.mtu) return;
    mtu = parseInt(e.target.dataset.mtu, 10);
    this.querySelectorAll(".pq-mtu-btn").forEach(b => b.classList.remove("active"));
    e.target.classList.add("active");
    render();
  });
  document.getElementById("pq-mtu-strip").addEventListener("click", function (e) {
    const blk = e.target.closest(".pq-mtu-blk");
    if (!blk) return;
    field = blk.dataset.field;
    this.querySelectorAll(".pq-mtu-blk").forEach(b => b.classList.remove("selected"));
    blk.classList.add("selected");
    render();
  });
  render();
})();
</script>

### 3. Missing `wc_HKDF` in Arduino's wolfSSL Build
On the Raspberry Pi, deriving `K_auth` and `σ` with HKDF-SHA3-256 takes a few lines of Python. On the ESP32-S3, we hit a snag: `wc_HKDF` wasn't even included in the Arduino wolfSSL build.

Rather than pulling in another heavy dependency, we implemented **RFC 5869 extract-then-expand** manually on top of wolfSSL's `wc_HmacSetKey`, `wc_HmacUpdate`, and `wc_HmacFinal` calls. It was about 30 lines of C++, easy to audit, and matched Python's output byte-for-byte.

### 4. Moving from Stack to Heap 
On the ESP32-S3, the watch's FreeRTOS task stack simply could not support running the ML-KEM key generation and holding the wolfSSL `KyberKey` struct (~8 kB) locally. Keeping it on the stack triggered immediate stack overflow crashes.

The fix was to move the allocation off the stack and onto the **heap**, keeping the pointer alive across `M3` and `M4` and freeing it right after decapsulation.

That also exposed a classic C/C++ security trap: calling `free()` does **not** erase the secret key `sk` from RAM, and compilers love optimising away a plain `memset()` right before `free()` as "dead code." If `sk` lingers in RAM and an attacker later dumps live memory, Perfect Forward Secrecy goes out the window. So you have to use an explicit, compiler-fence-protected zeroisation call (like wolfSSL's protected memory-zero helpers) before freeing the buffer.

### 5. Why We Deliberately Turned OFF BLE's Built-In Encryption
In NimBLE, we intentionally left BLE Legacy and BLE Secure Connections pairing disabled so that PQ-LiteKEM is the sole security layer between the watch and the gateway.

That sounds backwards at first. Why turn *off* built-in Bluetooth encryption? Because BLE Secure Connections runs classical **ECDH P-256** underneath. Leaving it turned on re-introduces a Shor-vulnerable key exchange, adds extra pairing latency and battery drain, and gives you **zero** extra post-quantum protection. If a deployment wants classical defence-in-depth alongside PQ-LiteKEM, that is totally possible, you just have to budget for the extra radio energy.

### 6. The USB Power Meter Reality Check
We wanted to measure real energy per handshake on the watch, not just guess. The T-Watch S3's AXP2101 power-management chip doesn't expose a live discharge-current API, so we hooked an inline USB power meter (1 mW / 0.1 mA resolution) onto the watch rail and watched it during repeated handshakes.

And... we couldn't see a clear spike!

Here is why: the USB meter refreshes roughly every 1 to 2 seconds and its energy counter only resolves to 0.001 Wh (~3.6 J), while the watch's idle draw (screen + MCU) already bounced between ~0.6 W and 1.0 W (~0.4 W of noise). When we calculated the handshake energy from the ESP32-S3 datasheet active currents (130 mA BLE TX, 100 mA BLE RX/CPU at 3.3 V) multiplied by our exact microsecond timings (`esp_timer_get_time()`), the total came out to **~0.42 J over ~1.1 s**, which is ~0.38 W on top of idle. It was literally smaller than the ~0.4 W of idle noise already sitting on the meter!

Rather than pretending a noisy meter gave us an exact reading, we reported the datasheet-backed ~0.42 J estimate honestly in the paper and left direct shunt/oscilloscope power profiling for future work.

---

## Where Do the Time & Energy Go?

Explore the exact numbers we measured on the **LilyGo T-Watch S3** and **Raspberry Pi 4**. Switch between **Time**, **Energy**, and **PQ-LiteKEM vs. Classical ECDH** below:

<div class="pq-bm-card" id="pq-bm-lab">
  <div class="pq-bm-header">
    <div>
      <strong>Interactive: PQ-LiteKEM Real Hardware Benchmarks</strong>
      <div class="pq-bm-sub">Measured on ESP32-S3 (LilyGo T-Watch S3) + Raspberry Pi 4 over BLE 2M PHY.</div>
    </div>
    <div class="pq-bm-tabs" id="pq-bm-tabs">
      <button type="button" class="pq-bm-tab active" data-tab="time">Time Split</button>
      <button type="button" class="pq-bm-tab" data-tab="energy">Energy Split</button>
      <button type="button" class="pq-bm-tab" data-tab="compare">vs. Classical ECDH</button>
    </div>
  </div>
  <div id="pq-bm-time">
    <div class="pq-bm-toggle-row">
      <label class="pq-bm-chk">
        <input type="checkbox" id="pq-bm-mtu23"> Show what happened BEFORE MTU negotiation (23 B default MTU)
      </label>
    </div>
    <div class="pq-bm-bars" id="pq-bm-time-bars"></div>
    <div class="pq-bm-note" id="pq-bm-time-note"></div>
  </div>
  <div id="pq-bm-energy" style="display:none;">
    <div class="pq-bm-bars" id="pq-bm-energy-bars"></div>
    <div class="pq-bm-note">
      <strong>Over 99% of the battery cost is the BLE radio, not the quantum maths!</strong> Sending M3 (252.3 mJ) and receiving M4 (169.4 mJ) account for 421.7 mJ out of ~424 mJ (~0.42 J) total. Generating the ML-KEM-512 keypair on the ESP32-S3 costs less than <strong>1 mJ</strong>.
    </div>
  </div>
  <div id="pq-bm-compare" style="display:none;">
    <div class="pq-bm-table-wrap">
      <table class="pq-bm-table">
        <thead>
          <tr>
            <th>Metric</th>
            <th>Classical ECDH P-256</th>
            <th>PQ-LiteKEM (ML-KEM-512)</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Crypto computation</td>
            <td>~1 to 5 ms</td>
            <td><strong>~5.9 ms</strong> (only +4 ms!)</td>
          </tr>
          <tr>
            <td>On-air handshake bytes</td>
            <td>~64 B</td>
            <td><strong>1,776 B</strong> (28x)</td>
          </tr>
          <tr>
            <td>Total handshake time</td>
            <td>&lt;100 ms</td>
            <td><strong>~1.1 s</strong> (one-time per session)</td>
          </tr>
          <tr>
            <td>Watch RAM overhead</td>
            <td>&lt;1 kB</td>
            <td><strong>~9 kB</strong> (~0.1% of available RAM)</td>
          </tr>
          <tr>
            <td>Quantum-safe?</td>
            <td>No (broken by Shor's)</td>
            <td><strong>Yes (NIST FIPS 203)</strong></td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="pq-bm-note">
      <strong>The real trade-off:</strong> Post-quantum security on a wearable doesn't require a faster CPU or tons of RAM (9 kB is 0.1% of the ESP32-S3's free memory). It costs a one-time ~1.1 s radio transfer when a session starts.
    </div>
  </div>
</div>
<style>
.pq-bm-card {
  margin: 1.8rem 0;
  padding: 1.25rem;
  border-radius: 12px;
  border: 1px solid #d0d7de;
  background: #ffffff;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.05);
}
.dark-mode .pq-bm-card {
  background: #1c1f26;
  border-color: #30363d;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
}
.pq-bm-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-bottom: 1rem;
}
.pq-bm-sub {
  font-size: 0.85rem;
  opacity: 0.8;
}
.pq-bm-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}
.pq-bm-tab {
  font-family: inherit;
  font-size: 0.82rem;
  padding: 0.42rem 0.78rem;
  border-radius: 8px;
  border: 1px solid #c5cdd6;
  background: #f4f6f8;
  color: #222;
  cursor: pointer;
  transition: all 0.15s ease;
}
.pq-bm-tab.active {
  background: #1e3c72;
  border-color: #1e3c72;
  color: #fff;
  font-weight: 600;
}
.dark-mode .pq-bm-tab {
  background: #282c34;
  color: #e6edf3;
  border-color: #3e4451;
}
.dark-mode .pq-bm-tab.active {
  background: #3b82f6;
  border-color: #3b82f6;
  color: #fff;
}
.pq-bm-toggle-row {
  margin-bottom: 0.85rem;
  font-size: 0.85rem;
}
.pq-bm-chk {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  cursor: pointer;
}
.pq-bm-bars {
  display: flex;
  flex-direction: column;
  gap: 0.7rem;
  margin-bottom: 1rem;
}
.pq-bm-row {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}
.pq-bm-row-head {
  display: flex;
  justify-content: space-between;
  font-size: 0.83rem;
}
.pq-bm-track {
  width: 100%;
  height: 18px;
  border-radius: 6px;
  background: #e9eef5;
  overflow: hidden;
}
.dark-mode .pq-bm-track {
  background: #282c34;
}
.pq-bm-fill {
  height: 100%;
  border-radius: 6px;
  transition: width 0.35s ease;
}
.pq-bm-fill.radio { background: #ea580c; }
.pq-bm-fill.crypto { background: #15803d; }
.pq-bm-fill.auth { background: #2a5298; }
.pq-bm-table-wrap {
  overflow-x: auto;
  margin-bottom: 0.9rem;
}
.pq-bm-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.86rem;
}
.pq-bm-table th, .pq-bm-table td {
  padding: 0.55rem 0.7rem;
  border-bottom: 1px solid #dde3ea;
  text-align: left;
}
.dark-mode .pq-bm-table th, .dark-mode .pq-bm-table td {
  border-color: #353b45;
}
.pq-bm-table th {
  font-size: 0.78rem;
  text-transform: uppercase;
  letter-spacing: 0.03em;
  opacity: 0.8;
}
.pq-bm-note {
  font-size: 0.88rem;
  padding: 0.75rem 0.9rem;
  border-radius: 8px;
  background: rgba(30, 60, 114, 0.08);
  border-left: 4px solid #1e3c72;
  line-height: 1.5;
}
.dark-mode .pq-bm-note {
  background: rgba(96, 165, 250, 0.12);
  border-left-color: #60a5fa;
}
</style>
<script>
(function () {
  const timeBars = document.getElementById("pq-bm-time-bars");
  const timeNote = document.getElementById("pq-bm-time-note");
  const mtu23 = document.getElementById("pq-bm-mtu23");
  const energyBars = document.getElementById("pq-bm-energy-bars");
  function makeBar(label, valText, pct, cls) {
    const safePct = Math.max(pct, 1.2);
    return '<div class="pq-bm-row">' +
      '<div class="pq-bm-row-head"><span>' + label + '</span><strong>' + valText + '</strong></div>' +
      '<div class="pq-bm-track"><div class="pq-bm-fill ' + cls + '" style="width:' + safePct + '%"></div></div>' +
      '</div>';
  }
  function renderTime() {
    if (mtu23.checked) {
      timeBars.innerHTML =
        makeBar("BLE Radio Transfer (Default 23 B ATT MTU, 1,776 B)", "~25,000 ms (99.98%)", 100, "radio") +
        makeBar("All Cryptography Combined (Watch + Pi)", "5.9 ms (0.02%)", 1.2, "crypto");
      timeNote.innerHTML = "<strong>Before MTU negotiation:</strong> Default 23-byte BLE packets turned our handshake into a ~25-second slog. Uncheck the box to see the 22x speedup with 512 B ATT MTU.";
    } else {
      timeBars.innerHTML =
        makeBar("Phase 2: M3 BLE TX (840 B pk, Watch -> Pi)", "588.1 ms (52.9%)", 52.9, "radio") +
        makeBar("Phase 2: M4 BLE RX (808 B ct, Pi -> Watch)", "513.4 ms (46.2%)", 46.2, "radio") +
        makeBar("Phase 1: M1 + M2 BLE Auth (128 B total)", "4.5 ms (0.4%)", 1.5, "auth") +
        makeBar("All Crypto Combined (Watch ML-KEM 3.0 ms + Pi 2.9 ms)", "5.9 ms (0.5%)", 1.5, "crypto");
      timeNote.innerHTML = "<strong>With 512 B ATT MTU:</strong> Total handshake is ~1.11 s. All post-quantum and symmetric cryptography combined takes just <strong>5.9 ms</strong> (0.5% of total time).";
    }
  }
  function renderEnergy() {
    energyBars.innerHTML =
      makeBar("Phase 2: M3 BLE TX (588.1 ms @ 130 mA)", "252.30 mJ (59.5%)", 59.5, "radio") +
      makeBar("Phase 2: M4 BLE RX (513.4 ms @ 100 mA)", "169.42 mJ (39.9%)", 39.9, "radio") +
      makeBar("Phase 1: M1 + M2 BLE Auth (4.5 ms)", "1.59 mJ (0.4%)", 1.5, "auth") +
      makeBar("ML-KEM-512 KeyGen on ESP32-S3 CPU (3.0 ms @ 100 mA)", "0.99 mJ (0.2%)", 1.2, "crypto") +
      makeBar("AES-256-GCM Encrypt + Decrypt", "0.04 mJ (<0.01%)", 1.2, "crypto");
  }
  document.getElementById("pq-bm-tabs").addEventListener("click", function (e) {
    if (!e.target.dataset.tab) return;
    const t = e.target.dataset.tab;
    this.querySelectorAll(".pq-bm-tab").forEach(b => b.classList.remove("active"));
    e.target.classList.add("active");
    document.getElementById("pq-bm-time").style.display = t === "time" ? "block" : "none";
    document.getElementById("pq-bm-energy").style.display = t === "energy" ? "block" : "none";
    document.getElementById("pq-bm-compare").style.display = t === "compare" ? "block" : "none";
  });
  mtu23.addEventListener("change", renderTime);
  renderTime();
  renderEnergy();
})();
</script>

## The Takeaway

Before building this, I half-expected lattice cryptography to choke an ESP32-S3. Instead, the watch generated an ML-KEM-512 keypair in **3 milliseconds** with zero hardware acceleration, using just **9 kB of RAM** (~0.1% of its available memory).

The real cost of post-quantum security on medical wearables is **longer radio time, not heavier CPU maths.** That trade-off is built into the size of lattice keys (800 B public key, 768 B ciphertext), and as long as you pay it once per session over a properly negotiated BLE MTU, it is completely practical on off-the-shelf wearable hardware today.

Of course, no research project is ever truly "done." A few things we are leaving for future work:
- Swapping the software-derived `Q_MSN` fingerprint for a true hardware PUF or secure element (like a TPM or ARM TrustZone) for full physical unclonability.
- Running direct oscilloscope/shunt power measurements to confirm our ~0.42 J estimate directly on the power rail.
- Testing PQ-LiteKEM across other low-power wireless links beyond BLE and doing a formal point-by-point mapping against EU Cyber Resilience Act requirements.

If you want to dig into the full formal proofs, C++/Python source code, or the Scyther and ProVerif models, everything is out in the open:
- **Code & Formal Models:** [github.com/barrryblock/pqlite-kem](https://github.com/barrryblock/pqlite-kem)
- **Published Paper (ACM CPSIoTSec '26):** [Provably Secure Practical Lightweight Post-Quantum Key Establishment for IoMT](https://doi.org/10.1145/3847353.3847498)

Thanks for sticking through all three parts! It feels good to be writing on the blog again.

<div class="card" style="margin-top: 2rem;">
  <h3>PQ-LiteKEM Series</h3>
  <ul style="margin-bottom: 0;">
    <li><a href="/security/research/pqc/iomt/quantum-proofing-medical-wearables-part-1/">Part 1: Why All the 'Obvious' Solutions Break</a></li>
    <li><a href="/security/research/pqc/iomt/quantum-proofing-medical-wearables-part-2/">Part 2: Designing PQ-LiteKEM Around Real Hardware</a></li>
    <li><strong>Part 3: Maths and Radio</strong> (You are here)</li>
  </ul>
</div>
