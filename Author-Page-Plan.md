## Introduction

### Goals

We want to build a new author page format. This format should

1. Center human names rather than IDs
1. Fit within our current Github + static web page framework
1. Make it easy to
   a. Consolidate multiple names under a single author profile
   b. Allow a particular name to be used by multiple authors
1. Maximize user-serviceability
1. Minimize demands on Anthology staff time

### Current problems

First, some terminology. 
* A *name* is a surface string displayed on a PDF and recorded verbatim in a paper or talk's metadata.
* A *person* is a human being. 
* A person may have multiple names, in which case each is called a *variant*, one of which is the *canonical variant*, typically selected by that person for current use.

We have the following problems:
1. _Name resolution_. Names can be ambiguous in multiple ways: a name can be used by multiple people, and a single person can have multiple names. We therefore have an issue at ingestion time of determining which person a given name belongs to.
2. _Cumbersome disambiguation process_. Our current resolution process is cumbersome and time-consuming. The IDs are assigned haphazardly, usually using an individual's Ph.D.-granting institution (e.g., [Yang Liu/Edinburgh](https://aclanthology.org/people/y/yang-liu-edinburgh/)). The ID is largely hidden in our representation and is inconsistent in display (only some authors have a distinguisher). The process is hard to explain to users.
2. _Author pages_. We have no permanent, consistent landing page for each author that we can point to. There is increasing demand for such a page from both people and from reviewing bodies.

## Proposal

### Author URL format

Each author in the Anthology will have a page with the format `aclanthology.org/people/{name}/{identifier}`. A person is known to the Anthology when we have their [ORCID](https://orcid.org). This leaves two situations:

* If the person is known to the Anthology, `{name}` is their canonical name variant and `{identifier}` is the ORCID.
* Otherwise, `{name}` is the name found on a paper, and `{identifier}` is a [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) that is designed to be uglier than an ORCID.
* In certain situations (e.g., for prominent deceased authors), we may choose a more usable UUID (for example, we may wish to use `/people/aravind-joshi/1`).

The name page (aclanthology.org/people/{name}) will serve as a "disambiguation page. It will present a list of all known people with that name. It will not display any papers, in order to discourage people from using that page as their main author page.

### XML format

We will add a mandatory `id` attribute to every `<author>` and `<editor>` tag that identifies the person. This tag will have the form `{name}/{identifier}`, based on whether the author is known or unknown.

### Names database

We will maintain a file, `data/yaml/canonical_names.yml`, whose keys are identifiers and whose values are canonical name variants, e.g.,

```
0000-0002-1297-6794: matt-post
```

## Processes

In this section, we list how common operations will be carried out.

### Ingestion

Ideally, ingestion materials will carry ORCIDs. Here is the process for handling that:
* If the ORCID is new, create an entry for it, mapping to the name's slug.
* If the ORCID exists, find its entry in `canonical_names.yml` and use that as the identifier.
Note that this needs to be done iteratively _within_ each ingestion, because we could have a new ORCID that maps to multiple variants. In this case, the first name will be adopted arbitrarily as canonical.

### Disambiguation

There really is no disambiguation problem any more. Every paper assigned to a known person should be correct. The name ambiguity problem should be solved. The remaining problem is name grouping, e.g., when a name is assigned to an unknown person via UUID.

### Name grouping

Name grouping is when we group multiple names under a single person. This is always the result of an explicit request. In the new setting, we require an ORCID to do so. We can then update the `id` attributes on all papers and create an entry in `canonical_names.yml` to reflect the canonical variant.

We would ideally present a nice UI for this. It would be a dynamically updated text search box, similar to when you type addresses. It would allow a user to select all of their papers for grouping together under the new ID. This would take some work to work out.

### Name changes

TODO