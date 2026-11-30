---
layout: default
title: Resources
---
{% include nav.html %}
Sources, readings, and tools that helped with this project.
<div role="group" aria-label="Filter resources by category">
<button type="button" data-filter="all" aria-pressed="true">All</button>
{% assign cats = site.data.resources | map: "category" | uniq | sort %}
{% for c in cats %}
<button type="button" data-filter="{{ c | slugify }}" aria-
pressed="false">{{ c }}</button>
{% endfor %}
</div>
<ul style="list-style:none; padding-left:0;">
{% for r in site.data.resources %}
<li class="resource" data-category="{{ r.category | slugify }}">
<a href="{{ r.url }}">{{ r.title }}</a>
<p>Category: {{ r.category }}. Place: {{ r.place }}.</p>
<p>{{ r.note }}</p>
<small>Added by {{ r.added_by }}</small>
</li>
{% endfor %}
</ul>
<script>
document.addEventListener("DOMContentLoaded", function () {
var buttons = document.querySelectorAll("[data-filter]");
var items = document.querySelectorAll(".resource");
buttons.forEach(function (btn) {
btn.addEventListener("click", function () {
var wanted = btn.getAttribute("data-filter");
buttons.forEach(function (b) {
b.setAttribute("aria-pressed", b === btn ? "true" : "false");
});
items.forEach(function (item) {
var show = wanted === "all" || item.getAttribute("data-category") ===
wanted;
item.hidden = !show;
});
});
});
});
</script>


Bibliography:

Grunow, Tristan. “A Reexamination of the ‘Shock of Hiroshima’: The Japanese Bomb Projects and the Surrender Decision.” The Journal of American-East Asian Relations 12, no. 3/4 (2003): 155–89. http://www.jstor.org/stable/23613228.

Pant, G. S. “Hiroshima: The Lingering Effects.” India International Centre Quarterly 14, no. 2 (1987): 59–68. http://www.jstor.org/stable/23001419.

Sodei, Rinjiro. “Hiroshima/Nagasaki as History and Politics.” The Journal of American History 82, no. 3 (1995): 1118–23. https://doi.org/10.2307/2945118.

U.S. Department of State. "Proclamation by the Heads of Governments, United States, China and the United Kingdom [Potsdam Declaration]." July 26, 1945. In Foreign Relations of the United States: Diplomatic Papers, The Conference of Berlin (The Potsdam Conference), 1945, vol. 2, 1474–76. Washington, DC: U.S. Government Printing Office, 1960. https://history.state.gov/historicaldocuments/frus1945Berlinv02/d1382.

Hibakusha Stories. “Who Are The Hibakusha?” November 18, 2022. https://hibakushastories.org/who-are-the-hibakusha/.

Nihon Hidankyo (Japan Confederation of A- and H-Bomb Sufferers Organizations), "Home," https://www.nihon-hidankyo.org/english/.

UNESCO World Heritage Centre. "Hiroshima Peace Memorial (Genbaku Dome)." Accessed November 15, 2026. https://whc.unesco.org/en/list/775/.

Hiroshima Peace Memorial Museum. "A People's Record of Hiroshima." Special Exhibit: A-bomb Drawings—A People's Record of Hiroshima. Accessed November 15, 2026. https://hpmmuseum.jp/virtual/VirtualMuseum_e/exhibit_e/exh0303_e/exh03034_e.html.

https://seamoose682.github.io/The-Hiroshima-Project/
