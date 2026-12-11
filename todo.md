---
layout: page
title: To Watch / Read
permalink: /todo/
description: "Videos, articles and books I want to get to. Finished ones move to the done list."
---

{%- assign todo = site.data.watchlist | where: "status", "todo" | sort: "added" | reverse -%}

<p><a href="{{ '/done/' | relative_url }}">See what I've finished →</a></p>

<ul>
{%- for item in todo -%}
  {% include watchlist-item.html item=item date=item.added %}
{%- endfor -%}
</ul>
