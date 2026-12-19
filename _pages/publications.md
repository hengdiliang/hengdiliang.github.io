---
permalink: /publications/
title: "Publications"
layout: ocean
view: publications
excerpt: "Publications by Hengdi Liang on ocean biogeochemistry, marine particles, and trace metals."
redirect_from:
  - /paper/
  - /publications.html

# Add a new paper at the top. The page groups papers by year.
papers:
  - year: 2026
    title: "Beyond the Martin curve: A mechanistic yet simple model for dynamic ocean particulate organic carbon fluxes"
    authors: "Liang, H., Zakem, E. J., Lauderdale, J. M., & Ferrari, R."
    journal: "Global Biogeochemical Cycles"
    details: "40(8), e2026GB009184"
    url: "https://doi.org/10.1029/2026GB009184"

  - year: 2025
    title: "The dominant sink of oceanic calcium carbonate occurs in undersaturated seawater"
    authors: "Wu, Y., Huang, Y., DeVries, T., Liang, H., Wang, G., & Zhang, S."
    journal: "Proceedings of the National Academy of Sciences of the United States of America"
    details: "122(43), e2507771122"
    url: "https://www.pnas.org/doi/10.1073/pnas.2507771122"

  - year: 2025
    title: "Modeling the global oceanic barium cycle and implications for paleoceanographic proxies"
    authors: "Liang, H., Horner, T. J., & John, S. G."
    journal: "Earth and Planetary Science Letters"
    details: "658, 119295"
    url: "https://www.sciencedirect.com/science/article/pii/S0012821X25000949"

  - year: 2024
    title: "Biogeochemical Fluxes of Nickel in the Global Oceans Inferred From a Diagnostic Model"
    authors: "John, S. G., Liang, H., Pasquier, B., Holzer, M., & Silva, S."
    journal: "Global Biogeochemical Cycles"
    details: "38(5), e2023GB008018"
    url: "https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2023GB008018"

  - year: 2023
    title: "Toward a better understanding of the global ocean copper distribution and speciation through a data-constrained model"
    authors: "Liang, H., Moffett, J. W., & John, S. G."
    journal: "Global Biogeochemical Cycles"
    details: "37(9), e2023GB007769"
    url: "https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2023GB007769"

  - year: 2023
    title: "Constraining CaCO3 export and dissolution with an ocean alkalinity inverse model"
    authors: "Liang, H., Lunstrum, A. M., Dong, S., Berelson, W. M., & John, S. G."
    journal: "Global Biogeochemical Cycles"
    details: "37(2), e2022GB007535"
    url: "https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2022GB007535"

  - year: 2022
    title: "The biogeochemical balance of oceanic nickel cycling"
    authors: "John, S. G., Kelly, R. L., Bian, X., Fu, F., Smith, M. I., Lanning, N. T., Liang, H., … & Yang, S. C."
    journal: "Nature Geoscience"
    details: "15(11), 906-912"
    url: "https://www.nature.com/articles/s41561-022-01045-7"

  - year: 2022
    title: "GNOM v1.0: an optimized steady-state model of the modern marine neodymium cycle"
    authors: "Pasquier, B., Hines, S. K., Liang, H., Wu, Y., Goldstein, S. L., & John, S. G."
    journal: "Geoscientific Model Development"
    details: "15(11), 4625-4656"
    url: "https://gmd.copernicus.org/articles/15/4625/2022/"

  - year: 2021
    title: "Delivery of metals and dissolved black carbon to the southern California coastal ocean via aerosols and floodwaters following the 2017 Thomas fire"
    authors: "Kelly, R. L., Bian, X., Feakins, S. J., Fornace, K. L., Gunderson, T., Hawco, N. J., Liang, H., … & John, S. G."
    journal: "Journal of Geophysical Research: Biogeosciences"
    details: "126(3), e2020JG006117"
    url: "https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2020JG006117"

  - year: 2020
    title: "AWESOME OCIM: A simple, flexible, and powerful tool for modeling elemental cycling in the oceans"
    authors: "John, S. G., Liang, H., Weber, T., DeVries, T., Primeau, F., Moore, K., … & Taburet, G."
    journal: "Chemical Geology"
    details: "533, 119403"
    url: "https://www.sciencedirect.com/science/article/pii/S0009254119305327"

  - year: 2020
    title: "Sn isotope fractionation during volatilization of Sn (IV) chloride: Laboratory experiments and quantum mechanical calculations"
    authors: "She, J. X., Wang, T., Liang, H., Muhtar, M. N., Li, W., & Liu, X."
    journal: "Geochimica et Cosmochimica Acta"
    details: "269, 184-202"
    url: "https://www.sciencedirect.com/science/article/pii/S0016703719306878"
---
{% assign groups = page.papers | group_by: 'year' | sort: 'name' | reverse %}
{% capture link_icon %}<svg width="15" height="15" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><path d="M2 14 13.5 2.5M3.5 2.5h10v10"/></svg>{% endcapture %}
<div class="publication-index">
  <div class="publication-heading">
    <h2 id="journal-articles">Journal articles</h2>
    <a class="pub-link scholar-profile" href="{{ site.author.googlescholar | escape }}"><i class="scholar" aria-hidden="true"></i>Google Scholar{{ link_icon }}</a>
  </div>
  <div class="timeline">
  {% for group in groups %}
    <section class="publication-year" aria-labelledby="year-{{ group.name }}">
      <h3 id="year-{{ group.name }}"><time datetime="{{ group.name }}">{{ group.name }}</time></h3>
      <div class="year-papers">
      {% for paper in group.items %}
        {% capture key %}paper-{{ group.name }}-{{ forloop.index }}{% endcapture %}
        <article class="paper" aria-labelledby="{{ key }}">
          <h4 id="{{ key }}">{{ paper.title | escape }}</h4>
          <p class="authors">{{ paper.authors | escape | replace: 'Liang, H.', '<strong>Liang, H.</strong>' }}</p>
          <p class="journal"><cite>{{ paper.journal | escape }}</cite>, <span>{{ paper.details | escape }}.</span></p>
          <a class="pub-link" href="{{ paper.url | escape }}" id="{{ key }}-link" aria-labelledby="{{ key }}-link {{ key }}">View article{{ link_icon }}</a>
        </article>
      {% endfor %}
      </div>
    </section>
  {% endfor %}
  </div>
</div>
