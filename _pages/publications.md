---
layout: page
permalink: /publications/
title: publications
description: publications by category, in reverse chronological order.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

<h1>Selected Publications</h1>
{% bibliography --group_by none --query @*[selected=true]* %}

<h1>Peer-Reviewed Archival Conference Papers</h1>
{% bibliography --query @*[category=conference] %}

<h1>Peer-Reviewed Journal Articles</h1>
{% bibliography --query @*[category=journal] %}

<h1>Workshop Papers and Extended Abstracts</h1>
{% bibliography --query @*[category=workshop] %}

<h1>Preprints</h1>
{% bibliography --query @*[category=preprint] %}

<h1>Thesis</h1>
{% bibliography --query @*[category=thesis] %}

</div>
