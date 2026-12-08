{% assign publication_years = site.data.publications.main | group_by: "year" | sort: "name" | reverse %}
<div class="publication-archive">
  {% for publication_year in publication_years %}
  <h3 id="publications-{{ publication_year.name }}">{{ publication_year.name }}</h3>
  <ul class="publication-list">
    {% for work in publication_year.items %}
    <li>
      <h4><a href="{{ work.paper | escape }}">{{ work.title | escape }}</a></h4>
      <div class="work-authors">{{ work.authors | escape | replace: "Xuerui Qiu", "<strong>Xuerui Qiu</strong>" }}</div>
      <div class="work-meta">{{ work.venue | escape }}{% if work.role %} · {{ work.role | escape }}{% endif %}</div>
      {% include publication-links.html work=work %}
    </li>
    {% endfor %}
  </ul>
  {% endfor %}
</div>
