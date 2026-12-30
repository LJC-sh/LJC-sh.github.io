---
layout: default
title: 首页
---

<section class="hero">
  <p class="eyebrow">Personal Blog · Est. 2026</p>
  <h1>你好，我是 rui。</h1>
  <p class="lede">记录学习、项目，和一些深夜的想法。<br>写电机控制，也听 keshi。</p>
</section>

<section class="posts">
  <h2 class="section-title">文章</h2>
  {% for post in site.posts %}
  <a class="post-row" href="{{ post.url }}">
    <span class="post-title">{{ post.title }}</span>
    <span class="post-date">{{ post.date | date: "%Y.%m.%d" }}</span>
  </a>
  {% endfor %}
</section>
