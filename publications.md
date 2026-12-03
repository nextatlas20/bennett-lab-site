---
layout: default
title: Publications
---

# Publications

{% for paper in site.data.publications %}
## {{ paper.title }}

**Venue:** {{ paper.venue }} ({{ paper.year }})

**Status:** {{ paper.status }}

{% if paper.camera_ready_due %}**Camera-ready due:** {{ paper.camera_ready_due }}{% endif %}

{% if paper.code_url %}**Code:** [{{ paper.code_url }}]({{ paper.code_url }}){% else %}**Code:** not yet available{% endif %}

{% endfor %}
