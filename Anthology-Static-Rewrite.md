**Project status is tracked [here](https://github.com/acl-org/acl-anthology/projects/3).**

The ACL Anthology, hosted at [aclanthology.info](http://aclanthology.info/), is built and deployed within a Ruby on Rails framework.
This implementation has served us well for the past few years, but the current pipeline presents two main issues: (1) [the site is slow](https://github.com/acl-org/acl-anthology/issues/66), mainly due to the dynamic generation of pages.
Caching has helped, but there are still noticeable delays generating many pages for the first time. Beyond this, the Rails setup involves many aging dependencies that are proving difficult to keep up to date with.
(2) the pipeline for BibTeX files and other key outputs of the Anthology is lossy; for example, there are issues [retaining proper BibTeX title case](https://github.com/acl-org/acl-anthology/issues/90) and in [properly exporting the month field](https://github.com/acl-org/acl-anthology/issues/94) that are consequences of our current approach.

In consultation with the previous volunteers, we therefore propose a new simplified ingest process and static build for the Anthology.
We plan to:

* Replace the Ruby on Rails infrastructure with a deployment that generates all the conference, author, and paper pages statically.
* Move the entire operational Anthology underneath [aclweb.org/anthology](http://aclweb.org/anthology).
* Replace the current custom search system with a Google Scholar site search box.
* Retain [aclanthology.info](http://aclanthology.info/) and for experimental and research purposes down the road.

The goal is basically to strip everything down to build a functional static site.
We will then have the ability to build from there as we like.
This document will describe the basic contours of our thinking and what we expect the effects to be.

## Current Setup

This paper ([PDF](http://www.aclweb.org/anthology/W18-2504)) describes the current architecture of the Anthology, based on Ruby on Rails.
The Anthology ingestion procedure—which is the process by which new conferences and workshops are validated and incorporated into the Anthology, and then used to generate the BibTeX and other citations formats—works according to the following steps.

1. Data is ingested into the Anthology by receiving from book chairs an ACLPUB proceedings tarball.
   This is converted into XML files, which serve as the authoritative format for the Anthology.
2. The XML is converted into a SQL database, which drives the Rails engine.
3. The database is used to generate [MODS formatted](http://www.loc.gov/standards/mods/) XML (a standard published by the Library of Congress).
4. `xml2bib` and related utilities are used to generate the official BibTeX and other official citations from this MODS format XML.

## Problems

This process introduces some problems for publishing authoritative BibTeX (the Anthology publishes other citation formats, but we will concern ourselves here with the BibTeX alone).

* MODS+`xml2bib` format does not perfectly preserve the information in the authoritative XML. For example, it has reduced flexibility in representing months ([Issue #94](https://github.com/acl-org/acl-anthology/issues/94)), and it doesn't allow the preservation of title case ([Issue #90](https://github.com/acl-org/acl-anthology/issues/90)).
* In addition, preserving all relevant information through the steps above can tricky.
  For example, the XML in Step 1 contains the abstracts, but it is not present in the BibTeX because it has not been pushed through yet ([Issue #44](https://github.com/acl-org/acl-anthology/issues/44)).

## Proposed Setup

Our proposal is to generate static pages directly from the authoritative XML.
This should nicely address both Problems 1 and 2: the static site will not have to dynamically render pages, and the simplified pipeline will have direct access to all the information it needs to generate correct BibTeX files.

Our initial goal is produce a page-by-page replica of the existing [aclanthology.info](http://aclanthology.info/).
This can be broken into a number of steps which we hope lends itself to volunteering.
Some of these steps are:

* Write a Python script to read the XML into a representation that we can manipulate and iterate through.
* Generate the conference, author, and individual paper page templates.
* Instantiate these templates for every conference, author, and paper in the Anthology.

These steps and others are tracked in [Project 3](https://github.com/acl-org/acl-anthology/projects/3).

## A Sketch of a Jekyll Project

We have not yet determined which set of tools to use to generate the site, but our initial thinking is Python + Jekyll.
Python is a modern programming language with libraries for every conceivable purpose and support for regression testing.
[Jekyll](https://jekyllrb.com/) is the site-building tool used by Github to build pages.
One can define HTML or Markdown template files that make use of the [Liquid](https://github.com/Shopify/liquid/wiki) templating system.
Another similar option is [Netlify](https://www.netlify.com/).

This is a sketch of how we could generate the complete site using Python + Jekyll.
The top level idea is to use Python scripts to generate the Jekyll data structures and HTML template pages.
We then run Jekyll to build the site.

### Generate Jekyll data structures

The Python script would convert from the Anthology XML to Jekyll's YAML format.
We would have at least a [data file](https://jekyllrb.com/docs/datafiles/) containing a list of all publications, all authors, and all conferences.
Each conference would have a list of papers IDs associated with it, and the same for authors.
For example, in `_data/papers.yaml`, we might have:

```
- id: post:2018:WMT
  abstract: The field of machine translation faces an under-recognized problem because...
  address: Belgium, Brussels
  authors: Post, Matt
  booktitle: Proceedings of the Third Conference on Machine Translation
  link: http://www.statmt.org/wmt18/pdf/WMT019.pdf
  month: October
  pages: 186--191
  publisher: Association for Computational Linguistics
  title: A Call for Clarity in Reporting BLEU Scores
  venue: Proceedings of the Third Conference on Machine Translation
  year: '2018'
```

and in `_data/authors.yaml`:

```
- Post, Matt
   variants:
   - Post, Mätt
   - Pôst, Matt
   - Post, Matthew J.
  papers:
  - post:2018:WMT
  - [etc.]
```

A nice feature of this step is that it could [incorporate our list of name variations](https://github.com/acl-org/acl-anthology/projects/4) so as to merge papers of the same names.

### Generate Jekyll templates

The script would additionally generate all the Jekyll template files.
We would need to generate via Python a template `/people/NAME.html` for every NAME in the Anthology (e.g., https://aclanthology.info/people/marcin-junczys-dowmunt).
We could use the existing HTML pages, substituting instantiated names and papers for [Liquid](https://jekyllrb.com/docs/liquid/) variables

```
{{ author.name }}
```

and

templating code that would loop through all the authors papers to display each one.
For example:

```
<div>
  <h1>NAME</h1>
  {% assign current_year = 0 %}
  {% assign author = site.data.authors[NAME] %}
  {% for pub in author.papers %}
    {% if current_year != pub.year %}
      <h2>{{ pub.year }}</h2>
      {% assign current_year = pub.year %}
    {% endif %}

    {% include paper.html paper=pub id=forloop.index %}

  {% endfor %}
</div>
```

where `_includes/paper.html` would be the template for displaying a single paper.
For example, here is the shortened version of the code I use [to generate my website](https://mjpost.github.io/pubs.html):

```
<div class="pub">
{% if include.paper.abstract %}
<span id="paper{{ include.id }}" class="abstract" title="{{ include.paper.abstract }}">
  <i>{{ include.paper.title }}</i>.<br/>
</span>
{% else %}
<i>{{ include.paper.title }}</i>.<br/>
{% endif %}
{% assign authors = include.paper.authors | split: ',' %}
{% for author in authors %}
  {% if forloop.last %}
    {{ authorText }}.
  {% elsif forloop.first and forloop.length == 2 %}
    {{ authorText }} and
  {% elsif forloop.rindex == 2 %}
    {{ authorText }}, and
  {% else %}
    {{ authorText }},
  {% endif %}
{% endfor %}
{{ include.paper.venue }}.<br/>

{% if include.paper.poster %}
[<a class="paper" href="{{ include.paper.poster }}">POSTER</a>]
{% endif %}

{% if include.paper.note %}
&starf; <i>{{ include.paper.note }}</i>.
{% endif %}

</div>
```
The template receives the current paper object via Jekyll, and can query it for different properties and use it to selectively display them.
(This could help us avoid printing proceedings PDFs that are 404).

The same (or a different) script would generate all the individual conference paper templates (for example, https://aclanthology.info/papers/N18-2046/n18-2046).

Once all the template files were generated, we could call Jekyll to build the site.
Of course, we could also just have the Python script generate the complete site directly.
The advantage of using Jekyll is that it has some nice syntax for each inserting code inside template pages.
But it's not clear what the best option is.

## Other tools

I would like to stick with Python for the generation of the static templated pages.
But there are many alternatives to Jekyll.
One of Jekyll's main advantages is that it is built in to Github, which will actually build running websites for you each time you push via the [Github Pages mechanism](https://pages.github.com).
But we will not be hosting on Github, so we have flexibility for many alternatives.

Here are some (thanks to [Nitin Madnani](https://desilinguist.org)):

- [Pelican](http://docs.getpelican.com/en/stable/), which uses Jinja2 instead of Liquid and is Python-based.
- [Hugo](https://gohugo.io/): based on Go, no dependencies, and is super fast.