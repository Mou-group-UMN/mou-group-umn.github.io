---
layout: default
title: Photos
description: Photos of the Mou Group at the University of Minnesota.
permalink: /photos/
photos:   # newest first; image files go in assets/img/photos/ (about 1600 px wide, no location data) (Sean, 2026-12-19)
  - {file: mou-group-2026-12.jpg, caption: "Mou Group, December 2026", alt: "Mou Group members standing in front of a screen that shows the group website"}
  - {file: mou-group-2025-03.jpg, caption: "Mou Group & friends dinner, March 2025", alt: "Mou Group members and friends around a dinner table at a restaurant"}   # diners at the next table blurred
---
{% for p in page.photos %}<figure class="fig"><img src="{{ '/assets/img/photos/' | append: p.file | relative_url }}" alt="{{ p.alt }}" loading="lazy"><figcaption>{{ p.caption }}</figcaption></figure>
{% endfor %}
