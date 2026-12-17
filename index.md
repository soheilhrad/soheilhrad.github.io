---
layout: default
title: "dos — Design of سهی"
seo_title: "Multilingual AI apps, simulations and audio tools"
description: "Small tools for people between languages. Apps, simulations and tools in English, Español and فارسی, designed and built end to end. Commissions welcome."
ref: home
last_modified_at: 2026-11-15
---
{%- assign t = site.data.i18n[page.lang] -%}
<section class="intro">
  <h1>Small tools for people between languages.</h1>
  <p class="lede">Apps, simulations and tools in <span lang="en" dir="ltr">English</span>, <span lang="es" dir="ltr">Español</span> and <span lang="fa" dir="rtl">فارسی</span>, designed and built end to end. Commissions welcome.</p>
</section>

{% include type-a-feeling.html %}

<h2 class="works-heading">{{ t.projects }}</h2>
{% include project-list.html %}

{% include note-cards.html limit=2 %}

{%- if site.email and site.email != "" %}
<p class="contact" id="contact"><a href="mailto:{{ site.email }}">{{ t.write_to_us }}</a></p>
{%- endif %}
