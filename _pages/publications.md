---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 3
---
<style>
.publications h2.bibliography {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 20px;
    text-align: center;
    font-size: 1.8rem;
    font-weight: 600;
    color: var(--global-text-color);
    margin-top: 2.5rem;
    margin-bottom: 1.5rem;
    border: none;
}

.publications h2.bibliography::before,
.publications h2.bibliography::after {
    content: "";
    flex: 1;
    height: 1px;
    background: var(--global-divider-color);
}
</style>

[Google Scholar](https://scholar.google.co.in/citations?user=ndIGyi0AAAAJ&hl=en) · [arXiv](https://arxiv.org/search/?query=Agarwalla%2C+Bijay+Kumar&searchtype=author)

<style>
.publications ol.bibliography > li {
    position: relative;
    padding-left: 2.7rem;
}

.publications ol.bibliography > li[data-pub-number]::before {
    content: attr(data-pub-number) ".";
    position: absolute;
    left: 0;
    top: 0;
    font-size: 1rem;
    font-weight: 600;
    color: var(--global-text-color);
}
</style>

<div class="publications">
{% bibliography %}
</div>

<script>
document.addEventListener("DOMContentLoaded", function () {
    const papers = document.querySelectorAll(
        ".publications ol.bibliography > li"
    );

    papers.forEach(function (paper, index) {
        paper.setAttribute(
            "data-pub-number", papers.length - index
        );
    });
});
</script>

---

## Theses

**PhD Thesis (2013)** — National University of Singapore

*Study of full counting statistics in heat transport in transient and steady state and quantum fluctuation theorem.*

Materials Research Society of Singapore Medal for the most outstanding thesis in the Department of Physics.

[Thesis PDF](http://staff.science.nus.edu.sg/~phywjs/NEGF/bijay-thesis.pdf)

**Master's Thesis (2008)** — IIT Bombay

*Hard core lattice models in low dimension.*

Nominated for the Best Project Award.

[Thesis PDF](https://drive.google.com/file/d/0BztFIs_mkKDPRWFZX1lLbVhPN2M/edit?usp=sharing)
