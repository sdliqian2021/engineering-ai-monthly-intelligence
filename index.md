---
layout: default
title: Home
description: Monthly public-source literature review of AI in engineering work, modeling, simulation, and Digital Twins.
lang: en
translation_key: engineering-ai-home
translation_url: /zh/
nav: engineering_ai
---

{% assign monthly_reports = site.pages | where: "content_type", "monthly_report" | sort: "period_end" | reverse %}
{% assign english_reports = monthly_reports | where: "lang", "en" %}

<header class="blog-intro">
  <h1>Engineering AI Intelligence</h1>
  <div class="intro-notes">
    <p>This page first gathers all Industrial-AI-related technical thoughts — my own analysis and judgment, the most important part of this site — followed by the monthly public-source literature review of AI in engineering software, modeling and simulation, Digital Twins, industrial applications, research, standards, and technical projects. The collection stays open at this stage without a fixed taxonomy, with sustained attention to modeling, simulation, and validation work for physical systems. See the <a href="{{ '/about.html' | relative_url }}">About page</a> for scope and source methods.</p>
    <p lang="zh-CN">所有内容先以中文写作，再同步发布 English 版本。中文读者可以通过页面顶部的语言切换进入<a href="{{ '/zh/' | relative_url }}">中文首页</a>。</p>
  </div>
</header>

<section class="post-section" aria-labelledby="essays-title">
  <h2 id="essays-title">Technical thoughts</h2>
  <p>All technical thoughts related to Industrial AI, engineering simulation, and digital twins, published on the <a href="{{ site.primary_site_url }}/">main blog</a>.</p>
  <div class="post-list">
    {% for essay in site.data.related_essays %}
      <article class="post-preview">
        {% if essay.url_en %}
          <h3><a href="{{ site.primary_site_url }}{{ essay.url_en }}">{{ essay.title_en }}</a></h3>
          {% if essay.url_zh %}
            <p class="report-languages"><a lang="en" href="{{ site.primary_site_url }}{{ essay.url_en }}">English</a><span aria-hidden="true">|</span><a lang="zh-CN" href="{{ site.primary_site_url }}{{ essay.url_zh }}">中文</a></p>
          {% else %}
            <p class="report-languages"><a lang="en" href="{{ site.primary_site_url }}{{ essay.url_en }}">English</a></p>
          {% endif %}
          {% if essay.description_en %}<p>{{ essay.description_en }}</p>{% endif %}
        {% else %}
          <h3 lang="zh-CN"><a href="{{ site.primary_site_url }}{{ essay.url_zh }}">{{ essay.title_zh }}</a></h3>
          <p class="report-languages"><a lang="zh-CN" href="{{ site.primary_site_url }}{{ essay.url_zh }}">中文</a></p>
          {% if essay.description_zh %}<p lang="zh-CN">{{ essay.description_zh }}</p>{% endif %}
        {% endif %}
        <p class="post-meta">{{ essay.date }}</p>
      </article>
    {% endfor %}
  </div>
</section>

<section class="post-section" aria-labelledby="monthly-title">
  <h2 id="monthly-title">Monthly intelligence</h2>
  <div class="post-list">
    {% for report in english_reports %}
      <article class="post-preview">
        <h3><a href="{{ report.url | relative_url }}">{{ report.title }}</a></h3>
        {% if report.translation_url %}
          <p class="report-languages"><a lang="en" href="{{ report.url | relative_url }}">English</a><span aria-hidden="true">|</span><a lang="zh-CN" href="{{ report.translation_url | relative_url }}">中文</a></p>
        {% else %}
          <p class="report-languages"><a lang="en" href="{{ report.url | relative_url }}">English</a></p>
        {% endif %}
        <p class="post-meta">{{ report.period_start | date: "%Y-%m-%d" }}–{{ report.period_end | date: "%Y-%m-%d" }} · {{ report.story_count }} stories</p>
      </article>
    {% endfor %}
    {% for report in monthly_reports %}
      {% unless report.translation_key or report.lang == "en" %}
        <article class="post-preview" lang="{{ report.lang | default: 'en' }}">
          <h3><a href="{{ report.url | relative_url }}">{{ report.title }}</a></h3>
          <p class="report-languages"><a href="{{ report.url | relative_url }}">{% if report.lang == "zh-CN" %}中文{% else %}English{% endif %}</a></p>
          <p class="post-meta">{{ report.period_start | date: "%Y-%m-%d" }}–{{ report.period_end | date: "%Y-%m-%d" }} · {{ report.story_count }} {% if report.lang == "zh-CN" %}篇资料{% else %}stories{% endif %}</p>
        </article>
      {% endunless %}
    {% endfor %}
  </div>
</section>
