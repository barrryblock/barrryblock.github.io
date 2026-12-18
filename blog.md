---
layout: default
title: Blog Posts
permalink: /blog/
---

<p class="hero-subtitle">Insights on Cyber Threat Intelligence, Security Automation, Risk Mitigation, Post-Quantum Research, Homelabbing, and my MSc in Cyber Security Engineering. For more on my background, visit <a href="/about">About Me</a>.</p>

<h2>Research Blogs</h2>
<ul class="post-list">
  {% for post in site.posts %}
    {% if post.categories contains "research" %}
      <li>
        <a href="{{ post.url }}">{{ post.title }}</a>
        <span class="post-date">{{ post.date | date: "%B %d, %Y" }}</span>
      </li>
    {% endif %}
  {% endfor %}
</ul>

<h2>Opinion Pieces</h2>
<ul class="post-list">
  {% for post in site.posts %}
    {% if post.categories contains "Opinion" %}
      <li>
        <a href="{{ post.url }}">{{ post.title }}</a>
        <span class="post-date">{{ post.date | date: "%B %d, %Y" }}</span>
      </li>
    {% endif %}
  {% endfor %}
</ul>

<h2>Homelab Blogs</h2>
<ul class="post-list">
  {% for post in site.posts %}
    {% if post.categories contains "homelab" %}
      <li>
        <a href="{{ post.url }}">{{ post.title }}</a>
        <span class="post-date">{{ post.date | date: "%B %d, %Y" }}</span>
      </li>
    {% endif %}
  {% endfor %}
</ul>

<h2>MSc Blogs</h2>
<ul class="post-list">
  {% for post in site.posts %}
    {% if post.categories contains "MSc" %}
      <li>
        <a href="{{ post.url }}">{{ post.title }}</a>
        <span class="post-date">{{ post.date | date: "%B %d, %Y" }}</span>
      </li>
    {% endif %}
  {% endfor %}
</ul>
