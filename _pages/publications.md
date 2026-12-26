---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 3
---
<style>
.publication-entry .title {
    font-size: 1.08rem;
    font-weight: 600;
    line-height: 1.5;
}

.publication-entry .author {
    font-size: 0.95rem;
    margin-top: 4px;
}

.citation-line {
    margin-top: 7px;
    margin-bottom: 4px;
    font-size: 1.05rem;
    line-height: 1.5;
}

.publication-citation {
    color: var(--global-theme-color);
    font-weight: 500;
    text-decoration: none;
}

.publication-citation:hover {
    text-decoration: underline;
    text-underline-offset: 3px;
}

.publication-note {
    font-size: 0.85rem;
    font-style: italic;
    margin-top: 4px;
    opacity: 0.8;
}

.publications ol.bibliography > li {
    margin-bottom: 1.8rem;
}
</style>

<style>
/* Remove journal abbreviation boxes */
.publications .bibliography .abbr {
    display: none !important;
}

/* Use the space previously occupied by abbreviations */
.publications .bibliography .row > div[id] {
    flex: 1;
    max-width: 100%;
    min-width: 0;
}

/* Paper title */
.publications .bibliography .title {
    font-size: 1.05rem;
    font-weight: 600;
    line-height: 1.5;
}

/* Author names */
.publications .bibliography .author {
    font-size: 0.95rem;
    margin-top: 4px;
}

/* Highlight journal information */
.publications .bibliography .periodical {
    font-size: 1rem;
    font-weight: 500;
    color: var(--global-text-color);
    margin-top: 5px;
    margin-bottom: 6px;
}

.publications .bibliography .periodical em {
    color: var(--global-theme-color);
    font-weight: 600;
    font-style: normal;
}

/* Spacing between publications */
.publications ol.bibliography > li {
    margin-bottom: 1.8rem;
}
</style>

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
{% bibliography --template publication-citation %}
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
