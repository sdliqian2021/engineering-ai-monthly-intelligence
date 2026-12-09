---
layout: default
title: 首页
description: 工程工作、建模、仿真与数字孪生中的 AI 公开来源月度文献综述。
lang: zh-CN
translation_key: engineering-ai-home
translation_url: /
permalink: /zh/
nav: engineering_ai
---

{% assign monthly_reports = site.pages | where: "content_type", "monthly_report" | sort: "period_end" | reverse %}
{% assign chinese_reports = monthly_reports | where: "lang", "zh-CN" %}

<header class="blog-intro">
  <h1>工程 AI 情报</h1>
  <div class="intro-notes">
    <p>本页首先汇集与工业 AI、工程仿真和数字孪生相关的全部技术随想——我自己的分析与判断，也是本站最重要的部分；随后是每月综述工程软件、建模与仿真、数字孪生、工业应用、科研、标准和技术项目中的公开 AI 资料。当前阶段保持开放收集，不预设固定分类体系，并持续关注与物理系统工程相关的建模、仿真和验证工作。范围与来源方法见<a href="{{ '/zh/about.html' | relative_url }}">关于页面</a>。</p>
    <p lang="en">This is the Chinese home page. All Industrial-AI-related technical thoughts come first, followed by the monthly public-source literature review; the <a href="{{ '/' | relative_url }}">English home page</a> lists the same content in English.</p>
  </div>
</header>

<section class="post-section" aria-labelledby="essays-title">
  <h2 id="essays-title">技术随想</h2>
  <p>与工业 AI、工程仿真和数字孪生相关的全部技术随想，发表于<a href="{{ site.primary_site_url }}/zh/">主博客</a>。</p>
  <div class="post-list">
    {% for essay in site.data.related_essays %}
      <article class="post-preview">
        {% if essay.url_zh %}
          <h3><a href="{{ site.primary_site_url }}{{ essay.url_zh }}">{{ essay.title_zh }}</a></h3>
          {% if essay.url_en %}
            <p class="report-languages"><a lang="en" href="{{ site.primary_site_url }}{{ essay.url_en }}">English</a><span aria-hidden="true">|</span><a lang="zh-CN" href="{{ site.primary_site_url }}{{ essay.url_zh }}">中文</a></p>
          {% else %}
            <p class="report-languages"><a lang="zh-CN" href="{{ site.primary_site_url }}{{ essay.url_zh }}">中文</a></p>
          {% endif %}
          {% if essay.description_zh %}<p>{{ essay.description_zh }}</p>{% endif %}
        {% else %}
          <h3 lang="en"><a href="{{ site.primary_site_url }}{{ essay.url_en }}">{{ essay.title_en }}</a></h3>
          <p class="report-languages"><a lang="en" href="{{ site.primary_site_url }}{{ essay.url_en }}">English</a></p>
          {% if essay.description_en %}<p lang="en">{{ essay.description_en }}</p>{% endif %}
        {% endif %}
        <p class="post-meta">{{ essay.date }}</p>
      </article>
    {% endfor %}
  </div>
</section>

<section class="post-section" aria-labelledby="monthly-title">
  <h2 id="monthly-title">月度情报</h2>
  <div class="post-list">
    {% for report in chinese_reports %}
      <article class="post-preview">
        <h3><a href="{{ report.url | relative_url }}">{{ report.title }}</a></h3>
        {% if report.translation_url %}
          <p class="report-languages"><a lang="en" href="{{ report.translation_url | relative_url }}">English</a><span aria-hidden="true">|</span><a lang="zh-CN" href="{{ report.url | relative_url }}">中文</a></p>
        {% else %}
          <p class="report-languages"><a lang="zh-CN" href="{{ report.url | relative_url }}">中文</a></p>
        {% endif %}
        <p class="post-meta">{{ report.period_start | date: "%Y-%m-%d" }}–{{ report.period_end | date: "%Y-%m-%d" }} · {{ report.story_count }} 篇资料</p>
      </article>
    {% endfor %}
    {% for report in monthly_reports %}
      {% unless report.translation_key or report.lang == "zh-CN" %}
        <article class="post-preview" lang="{{ report.lang | default: 'en' }}">
          <h3><a href="{{ report.url | relative_url }}">{{ report.title }}</a></h3>
          <p class="report-languages"><a href="{{ report.url | relative_url }}">English</a></p>
          <p class="post-meta">{{ report.period_start | date: "%Y-%m-%d" }}–{{ report.period_end | date: "%Y-%m-%d" }} · {{ report.story_count }} stories</p>
        </article>
      {% endunless %}
    {% endfor %}
  </div>
</section>
