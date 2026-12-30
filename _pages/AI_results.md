---
layout: single
title: "AI Results"
permalink: /AI_Results/
author_profile: true
last_modified_at: 2026-12-29
---


<p>As in so many mathematical fields, AI has led to many new combinatorial theorems.
This page lists recent results relevant to LJCR databases.
If you have a new result you want included here send me an email, preferably with a
link to a paper or github repository.</p>

<p>To keep my AI-results page from getting ridiculously long, I'm limiting it to
one entry per person.  Sorry about that, but I'm getting multiple emails per
day.  I encourage everyone getting new results to set up one site that points
to all of your results; if you already have a line with a link to a single repo or paper, let me
know and I'll update the link.<p>


<p>I am not currently able to provide arXiv endorsements.  If you can't get your paper onto the arXiv, I suggest
<a href="https://hexagonmath.org">Hexagon</a>.</p>

<table>
  <thead>
    <tr>
      <th style="width: 110px; white-space: nowrap;">Date</th>
      <th style="width: 18%;">Author</th>
      <th style="width: 90px; white-space: nowrap;">Link</th>
      <th>Result</th>
    </tr>
  </thead>
  <tbody>
    {% for item in site.data.ai_results %}
    <tr>
      <td style="white-space: nowrap;">{{ item.date }}</td>
      <td>{{ item.author }}</td>
      <td style="white-space: nowrap;">
        {% if item.url and item.url != "" %}
          <a href="{{ item.url }}">{{ item.link_text | default: "link" }}</a>
        {% endif %}
      </td>
      <td>{{ item.result }}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>
