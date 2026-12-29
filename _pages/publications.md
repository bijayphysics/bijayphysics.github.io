---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 3
---

<style>

/* Publication entries and numbering */
.publications ol.bibliography > li {
    position: relative;
    padding-left: 2.5rem;
    margin-bottom: 0.9rem !important;
    padding-bottom: 0.3rem;
    line-height: 1.4;
}

.publications ol.bibliography > li[data-pub-number]::before {
    content: attr(data-pub-number) ".";
    position: absolute;
    left: 0;
    top: 0;
    font-size: 0.95rem;
    font-weight: 600;
    color: var(--global-text-color);
}

/* Remove journal abbreviation boxes */
.publications .bibliography .abbr {
    display: none !important;
}

.publications .bibliography .row > div[id] {
    flex: 1;
    max-width: 100%;
    min-width: 0;
}

/* Publication titles */
.publications .title {
    font-size: 0.98rem;
    font-weight: 600;
    line-height: 1.4;
    margin-bottom: 2px;
}

/* Author names */
.publications .author {
    font-size: 0.88rem;
    line-height: 1.35;
    margin-top: 2px;
    margin-bottom: 2px;
}

/* Journal details */
.publications .citation-line,
.publications .periodical {
    font-size: 0.88rem;
    line-height: 1.4;
    margin-top: 2px;
    margin-bottom: 2px;
    font-weight: 500;
    display: inline;
}

.publications .publication-citation,
.publications .periodical em {
    color: var(--global-theme-color);
    font-weight: 500;
    text-decoration: none;
}

.publications .publication-citation:hover {
    text-decoration: underline;
}

/* DOI and arXiv text links */
.publications .links {
    display: inline !important;
    margin: 0;
    padding: 0;
}

.publications .links a,
.publications .inline-paper-links a {
    display: inline !important;
    font-size: 0.8rem;
    font-weight: 400;
    color: var(--global-theme-color) !important;
    background: transparent !important;
    border: none !important;
    box-shadow: none !important;
    text-transform: none;
    text-decoration: none;
    padding: 0 3px !important;
    margin: 0;
}

.publications .links a:hover,
.publications .inline-paper-links a:hover {
    text-decoration: underline;
}

/* Hide BibTeX buttons */
.publications a.bibtex,
.publications .links a.bibtex {
    display: none !important;
}

/* Publication notes */
.publications .publication-note {
    font-size: 0.8rem;
    font-style: italic;
    margin-top: 2px;
    opacity: 0.8;
}

/* Centred year headings */
.publications h2.bibliography {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 16px;
    text-align: center;
    font-size: 1.45rem;
    font-weight: 600;
    color: var(--global-text-color);
    margin-top: 1.8rem;
    margin-bottom: 1rem;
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

<div class="publications">
{% bibliography --template publication-citation %}
</div>

<script>
document.addEventListener("DOMContentLoaded", function () {

    const papers = document.querySelectorAll(
        ".publications ol.bibliography > li"
    );

    papers.forEach(function (paper, index) {

        // Reverse chronological numbering
        paper.setAttribute(
            "data-pub-number", papers.length - index
        );

        // Find journal details
        const citation =
            paper.querySelector(".citation-line") ||
            paper.querySelector(".periodical");

        if (!citation) return;

        // Hide separate DOI and BibTeX buttons
        paper.querySelectorAll("a").forEach(function (link) {

            const label = link.textContent.trim();

            if (/^(bib|bibtex)$/i.test(label) ||
                /^doi$/i.test(label)) {

                link.style.setProperty(
                    "display", "none", "important"
                );
            }
        });

        // Find the existing arXiv link
        const arxiv = paper.querySelector(
            'a[href*="arxiv.org/"]'
        );

        if (arxiv) {

            // Avoid duplicating an existing inline arXiv link
            if (citation.contains(arxiv) &&
                /^arxiv$/i.test(arxiv.textContent.trim())) {
                return;
            }

            const span = document.createElement("span");
            span.className = "inline-paper-links";

            const newLink = document.createElement("a");
            newLink.href = arxiv.href;
            newLink.textContent = "arXiv";
            newLink.target = "_blank";
            newLink.rel = "noopener noreferrer";

            span.appendChild(
                document.createTextNode(" · ")
            );

            span.appendChild(newLink);
            citation.appendChild(span);

            // Hide the original standalone arXiv button
            if (!citation.contains(arxiv) &&
                !arxiv.closest(".title")) {

                arxiv.style.setProperty(
                    "display", "none", "important"
                );
            }
        }
    });
});
</script>
