---
layout: page
title: "Publications"
description: "Publications by Chun Huang in neutron-star physics, pulsar magnetospheres, X-ray modeling, and dense-matter inference."
permalink: /publications/
slug: publications
---

<header class="page-head">
  <div class="shell">
    <p class="eyebrow">Publications</p>
    <h1>Research papers</h1>
    <p class="lede">Work on pulsar magnetospheres, X-ray pulse-profile modeling, dense matter, Bayesian inference, and scientific software.</p>
    <p><a href="https://scholar.google.com/citations?user=oNADiKYAAAAJ&hl=en">Google Scholar</a> · <a href="https://inspirehep.net/authors/2831773?ui-citation-summary=true">INSPIRE-HEP</a></p>
  </div>
</header>

<section class="shell" data-publications>
  <div class="publication-tools">
    <label>Search
      <input type="search" data-publication-search placeholder="Title, author, DOI or arXiv ID" autocomplete="off">
    </label>
    <label>Year
      <select data-publication-year>
        <option value="">All years</option>
        {% assign years = site.data.publications | map: 'year' | uniq | sort | reverse %}
        {% for year in years %}<option value="{{ year }}">{{ year }}</option>{% endfor %}
      </select>
    </label>
    <fieldset class="publication-roles">
      <legend>Role</legend>
      <label><input type="radio" name="publication-role" value="" checked> All roles</label>
      <label><input type="radio" name="publication-role" value="first author"> First author</label>
      <label><input type="radio" name="publication-role" value="mentored"> Mentored student-led</label>
      <label><input type="radio" name="publication-role" value="collaborative"> Collaborative</label>
    </fieldset>
  </div>
  <p class="publication-count" data-publication-count aria-live="polite">{{ site.data.publications | size }} publications</p>

  <div class="publication-list">
    {% for year in years %}
    {% assign papers = site.data.publications | where: 'year', year %}
    {% for paper in papers %}
    <article class="publication-item" data-year="{{ paper.year }}" data-role="{{ paper.role | downcase }}" data-search="{{ paper.title | append: ' ' | append: paper.authors | append: ' ' | append: paper.url | escape }}">
      <span class="publication-year">{{ paper.year }}</span>
      <div>
        <h2><a href="{{ paper.url }}">{{ paper.title }}</a></h2>
      </div>
    </article>
    {% endfor %}
    {% endfor %}
  </div>
</section>
