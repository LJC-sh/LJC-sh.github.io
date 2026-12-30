---
layout: default
title: 首页
---

# 你好，我是 rui

这里记录我的学习、项目和生活。

## 最新文章

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url }}) · {{ post.date | date: "%Y-%m-%d" }}
{% endfor %}
