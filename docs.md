---
layout: page
title: Docs
permalink: /docs/
prompt: "$ ls ./docs"
intro: "프로젝트별로 내가 맡은 부분의 API 문서와 프로젝트 기술서를 모았어요."
---
{%- comment -%}
  _docs/<프로젝트>/ 의 문서를 프로젝트별로 묶어 보여 준다. 프로젝트 설명과 덧붙일 파일(files)은 _config.yml 의 projects 에서 가져온다.
{%- endcomment -%}
{%- assign groups = site.docs | group_by: "project" -%}
<div class="doc-index">
{%- for g in groups -%}
  {%- assign items = g.items | sort: "order" -%}
  <section class="doc-card">
    <h2>{{ g.name | escape }}</h2>
    {%- assign pdesc = site.projects[g.name].description -%}
    {%- if pdesc %}<p class="muted">{{ pdesc | escape }}</p>{% endif %}
    <ul>
      {%- for d in items -%}
      <li><a href="{{ d.url | relative_url }}">{{ d.nav_title | default: d.title | escape }}</a>{% if d.description %}<span class="doc-card-desc">{{ d.description | escape }}</span>{% endif %}</li>
      {%- endfor -%}
      {%- for f in site.projects[g.name].files -%}
      <li><a href="{{ f.url | relative_url }}">{{ f.title | escape }}</a>{% if f.description %}<span class="doc-card-desc">{{ f.description | escape }}</span>{% endif %}</li>
      {%- endfor -%}
    </ul>
  </section>
{%- endfor -%}
</div>
