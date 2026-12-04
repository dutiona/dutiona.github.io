---
layout: page
permalink: /teaching/
title: teaching
description: Courses I teach and have taught.
nav: true
nav_order: 6
---

{% assign t = site.data.teaching %}

I have taught computer science in higher education since {{ t.since }}: {% unless t.complete %}over {% endunless %}{{ t.total_hours }} hours given so far{% if t.planned_hours > 0 %} and {% unless t.planned_complete %}at least {% endunless %}{{ t.planned_hours }} more scheduled this year{% elsif t.planned_complete == false %} and more scheduled this year{% endif %}, from first-year bachelor (L1) to master (M2), in engineering schools. I currently teach at INP-ENSEEIHT and EPITA, and I am a member of the [ANITI](https://aniti.univ-toulouse.fr/) continuing-education teaching team (AI training for companies).

{% for school in t.institutions %}

### {{ school.institution }} <small>({{ school.period }})</small>

<table class="table table-sm">
  <thead>
    <tr><th>Years</th><th>Course</th><th>Level</th><th>Hours</th></tr>
  </thead>
  <tbody>
    {% for c in school.courses %}
    <tr>
      <td>{{ c.years }}</td>
      <td>{{ c.course }}</td>
      <td>{{ c.level }}</td>
      <td>{% if c.hours %}{{ c.hours }} h{% else %}—{% endif %}{% if c.planned %} (+{% if c.planned_unknown %}at least {% endif %}{{ c.planned }} h planned){% elsif c.planned_unknown %} (+ planned, hours TBD){% endif %}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>
{% endfor %}

<small>Generated from the teaching record kept in my CV repository.</small>
