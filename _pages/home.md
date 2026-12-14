---
layout: single
permalink: /
title: "Dan Gordon"
author_profile: true
last_modified_at: 2026-12-13
---

I am an emeritus researcher at the Center for Communications Research--La
Jolla. My research interests include combinatorial design theory and
computational number theory.  See my [publications](/publications/) for more information.

From 1996 until 2026 I maintained the [La Jolla Combinatorics
Repository](/ljcr/), a collection of combinatorial databases that started with
covering designs, and over the years added difference sets, circulant weighing
matrices, and recently relative and signed difference sets.  These were
presented first as HTML pages, then as a MySQL database, and finally as json files
with python scripts to access the data.  This website has details about each
combinatorial object, and a link to the permanent data repository.

I had planned to freeze the databases, but in late 2026 I started getting
emails with new AI-aided results, especially on circulant weighing matrices and
signed difference sets.  By December they were coming almost daily.  I'll 
keep track of the improvements here, and update the repos once in a while
(except for covering designs; that will not be updated).

Most of the results may not be widely known, but at the start of December there
was a bombshell: two papers came out within days of each other, disproving
the Multiplier Conjecture!  The smallest example is a $(765,192,48)$ difference
set in $C_3 \times C_{255}$, for which $2$ is not a multiplier.  This and other
examples have been put in the database.

NOTE: The datasets released after December 1, 2026 have not been fully vetted.
All the difference sets, signed difference sets, and circulant weighing
matrices provided have been tested, but I have received thousands of new "No" or
"All" results, many of them with Lean proofs, and I am not in a position to
check them all.


## Recent results impacting the datasets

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
    {% for item in site.data.ai_results limit:5 %}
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

<p><a href="/AI_Results/">View all results &rarr;</a></p>
