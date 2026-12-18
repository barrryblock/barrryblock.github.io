---
title: Dev → Sec
layout: default
hide_title: true
---

<section class="hero">
  <img src="/assets/images/profile.JPG" alt="John Prasad" class="profile-avatar hero-avatar">
  <div class="hero-text">
    <h1 class="page-title">Dev → Sec</h1>
    <p class="hero-subtitle">Hey, I'm <strong>John Prasad</strong>, a cyber security researcher &amp; engineer by day, homelab tinkerer and music nerd off the clock.</p>
  </div>
</section>

<div class="content-container">
  <div class="content-box">
    <h2>About Me</h2>
    <p>
      I started out building software as a Senior Software Engineer at CGI (Shell UK) before getting hooked on security and moving into research at the <strong>University of Warwick</strong>. Today I work across <strong>Threat Intelligence</strong>, <strong>Detection Engineering</strong>, <strong>Cloud Security</strong>, and <strong>Post-Quantum Cryptography</strong>.
    </p>
    <p>
      Whether I'm wiring up OpenCTI pipelines, hardening Kubernetes clusters, or exploring Zero Trust architectures, I like turning messy security problems into practical, automated defenses.
    </p>
    <p><a class="btn-link" href="/about">Read More About Me →</a></p>
  </div>

  <div class="content-box">
    <h2>Blog</h2>
    <p>
      This is where I write about <strong>Threat Intelligence, Security Automation, Post-Quantum Crypto</strong>, and the occasional rabbit hole from my <strong>Kubernetes homelab</strong>. You'll also find notes and projects from my <strong>MSc in Cyber Security Engineering</strong>.
    </p>
    <p><a class="btn-link" href="/blog">Read My Blog →</a></p>
  </div>
</div>

<h2>Latest Posts</h2>
<ul class="post-list">
  {% for post in site.posts limit:5 %}
    <li>
      <a href="{{ post.url }}">{{ post.title }}</a>
      <span class="post-date">{{ post.date | date: "%b %d, %Y" }}</span>
    </li>
  {% endfor %}
</ul>

<section class="currently-strip" aria-label="Currently">
  <div class="currently-item">
    <span class="currently-label">Researching</span>
    <p>Post-quantum cryptography for medical wearables &amp; threat intelligence pipelines.</p>
  </div>
  <div class="currently-item">
    <span class="currently-label">Tinkering</span>
    <p>Running an overly complicated Kubernetes homelab &amp; automating DevSecOps workflows.</p>
  </div>
  <div class="currently-item">
    <span class="currently-label">Off the Clock</span>
    <p>Making music somewhere on the internet, if you know where to look.</p>
  </div>
</section>
