---
title: Projects
layout: default
---

<h2>Security &amp; Research Projects</h2>

<div class="card" style="margin-bottom: 20px;">
  <h3><a href="https://github.com/barrryblock/pqlite-kem" target="_blank" rel="noopener">PQ-LiteKEM: Post-Quantum Key Establishment for Medical Wearables</a></h3>
  <ul>
    <li>Co-authored and built <strong>PQ-LiteKEM</strong> (published at <strong>ACM CPSIoTSec '26</strong>), a lightweight post-quantum key establishment protocol using <strong>ML-KEM-512</strong> and <strong>AES-256-GCM</strong> to protect wearable-to-gateway communications.</li>
    <li>Formally verified protocol security properties using <strong>ProVerif</strong> and <strong>Scyther</strong> against active and Harvest Now, Decrypt Later threat models.</li>
    <li>Implemented and benchmarked the end-to-end Bluetooth Low Energy testbed in <strong>C++</strong> and <strong>Python</strong> (<strong>wolfSSL</strong>, <strong>liboqs</strong>) on an <strong>ESP32-S3</strong> smartwatch and <strong>Raspberry Pi 4</strong> edge gateway.</li>
  </ul>
  <p style="display:flex;flex-wrap:wrap;gap:12px;margin-bottom:0;">
    <a class="btn-link" href="https://doi.org/10.1145/3847353.3847498" target="_blank" rel="noopener">Published Paper (ACM) →</a>
    <a class="btn-link" href="https://github.com/barrryblock/pqlite-kem" target="_blank" rel="noopener">GitHub Repo →</a>
    <a class="btn-link" href="/security/research/pqc/iomt/quantum-proofing-medical-wearables-part-1/">Read the 3-Part Series →</a>
  </p>
</div>

<div class="card" style="margin-bottom: 20px;">
  <h3><a href="https://www.turing.ac.uk/TDI/Cyobs" target="_blank" rel="noopener">Cyber Threat Intelligence Observatory (Turing CyObs)</a></h3>
  <ul>
    <li>Deployed <strong>OpenCTI</strong> on the cloud using <strong>Docker</strong> and <strong>OpenStack</strong>, enabling Cyber Threat Intelligence for <strong>Digital Public Infrastructure (DPI)</strong>.</li>
    <li>Integrated RSS feeds and threat feeds to enrich intelligence with real-time insights on DPI-related cyber risks.</li>
    <li>Built a <strong>Python</strong> automation pipeline integrating <strong>OpenCTI</strong> and <strong>MISP</strong> with <strong>Microsoft Sentinel (KQL)</strong> for security monitoring, detection tuning, and threat detection.</li>
  </ul>
  <p style="margin-bottom: 0;">
    <a class="btn-link" href="https://www.turing.ac.uk/TDI/Cyobs" target="_blank" rel="noopener">Visit Turing CyObs →</a>
  </p>
</div>

<div class="card" style="margin-bottom: 20px;">
  <h3>Privacy-Enhancing Technologies in Zero Trust Network</h3>
  <ul>
    <li>Designed a Zero Trust remote onboarding proof-of-concept using <strong>Android Keystore (TEE)</strong> so sensitive biometric and cryptographic key material stays isolated in hardware.</li>
    <li>Built a <strong>Kotlin</strong> Android client implementing <strong>PKI challenge-response attestation</strong> and <strong>Google Play Integrity</strong> checks to detect device tampering and enforce signed uploads.</li>
    <li>Developed a <strong>Python (Flask)</strong> verification server to validate client attestation and securely ingest signed data into <strong>Azure Blob Storage</strong>.</li>
  </ul>
  <p style="display:flex;flex-wrap:wrap;gap:12px;margin-bottom:0;">
    <a class="btn-link" href="https://github.com/barrryblock/FileAttestation" target="_blank" rel="noopener">Android Attestation App (GitHub) →</a>
    <a class="btn-link" href="https://github.com/barrryblock/fileverification-flask" target="_blank" rel="noopener">Flask Verification Server (GitHub) →</a>
  </p>
</div>

<div class="card" style="margin-bottom: 20px;">
  <h3><a href="/msc/from-fragile-to-fortified-hardening-containers-for-real-world-security/">Cloud &amp; Virtualization Security Hardening</a></h3>
  <ul>
    <li>Evaluated and hardened a prototype containerized cloud environment, reducing attack surfaces and implementing robust security policies to protect against vulnerabilities.</li>
    <li>Refined Dockerfiles and generated hardened images to enhance the security posture of the containerized application by configuring <strong>AppArmor and SecComp profiles</strong>.</li>
    <li>Determined and implemented runtime commands for secure container deployment, ensuring proper functionality and adherence to security best practices.</li>
    <li>Conducted security audits using <strong>Docker Bench Security</strong> and <strong>Grype</strong> to ensure compliance.</li>
  </ul>
</div>

<h2>B.Tech Projects</h2>

<div class="card-grid">
  <div class="card">
    <h3>Chatbot Implementation using Deep Natural Language Processing</h3>
    <p class="post-date">April 2019</p>
    <p>Implemented a chatbot using a Seq2Seq model with an encoder-decoder RNN. The chatbot leverages NLP techniques such as tokenization, word embedding, and attention mechanisms for improved response generation. The model was trained on conversational data to facilitate more natural and context-aware interactions.</p>
    <p>
      <a class="btn-link" href="/assets/reports/8th%20Sem%20Project%20Report.pdf">Report</a>
      <a class="btn-link" href="https://github.com/ishaan0710/Reverse-Image-Search" target="_blank" rel="noopener">GitHub</a>
    </p>
  </div>

  <div class="card">
    <h3>Content &amp; Text-Based Image Retrieval and ERP Design Automation</h3>
    <p class="post-date">November 2018</p>
    <p>Designed a system that retrieves images based on text descriptions using CNN and LSTM models. It also featured an ERP system for MNNIT, including seminar hall management, guest house management, and faculty intellectual property data management. The retrieval system used BLEU scores for similarity comparison.</p>
    <p>
      <a class="btn-link" href="/assets/reports/7th%20Sem%20Project%20Report.pdf">Report</a>
      <a class="btn-link" href="https://github.com/abhinav23dixit/Text-and-Content-Based-Image-Retrieval" target="_blank" rel="noopener">GitHub</a>
    </p>
  </div>

  <div class="card">
    <h3>Waste Classification System using Convolutional Neural Networks</h3>
    <p class="post-date">April 2018</p>
    <p>Developed an automated waste segregation system using Convolutional Neural Networks (CNN). The system classifies waste into five categories: container, organic waste, metal, paper, and plastic. This project aimed to improve recycling efficiency and waste management by eliminating human intervention in waste sorting.</p>
    <p>
      <a class="btn-link" href="/assets/reports/6th%20Sem%20Project%20Report.pdf">Report</a>
      <a class="btn-link" href="https://github.com/abhinav23dixit/Waste-Classification" target="_blank" rel="noopener">GitHub</a>
    </p>
  </div>
</div>
