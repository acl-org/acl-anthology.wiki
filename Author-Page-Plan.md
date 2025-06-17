# v3 (2025-06-05)

Based on https://github.com/acl-org/acl-anthology/issues/623#issuecomment-2940518999 via [@mbollmann](https://github.com/mbollmann).



We want to keep the current name-centric ID system to uniquely identify a _person_. However, in the current state of the Anthology, _names_ are not completely disambiguated with regard to which _person_ they refer to, leading to hundreds of requests from authors to disambiguate or merge their author pages.

We currently have partial disambiguation in the form of explicitly assigned IDs and our `name_variants.yaml`; we want to keep this information, but move towards ORCIDs as the main factor for disambiguation. In the following, I will use the term **"verified"** to refer to all persons whose identity has been established (e.g. through an ORCID), in contrast to **"unverified"** persons who we instantiate based solely on their name.

## Name and person logic

In the XML, **we assign IDs only to verified authors,** i.e. when we are certain of the identity of this person. This is similar to what we do now, except that (i) so far we don't always assign an explicit ID when we merge 2+ names onto a single person, and (ii) the ID assignment will be primarily based on ORCID data in the future. We will store all _verified_ authors in a file like `data/yaml/people.yaml`, which records them in the format suggested in v2, including ORCIDs if we have them.

This approach means that we will always be able to infer from the XML if an author identity has been verified or not. It also means that we still need to _implicitly_ map authors without IDs to a person. To do this, we take the author's name on the paper, let's say "Yang Liu", and check if there are any matching persons in `data/yaml/people.yaml`. "Matching" could mean that the slugified version of their name already exists in our data _(this is closest to what we currently do, and will e.g. conflate names like "Muller" and "Müller")_; alternatively, that their name already exists as a canonical name in our data _(this does not rely on heuristics and makes it easier to infer what is happening)_.

### Three scenarios
We distinguish three scenarios:

1. If there is no match, we create a new person instance. Internally, we give this an ID that makes it clear that it is an unverified person, such as `unverified/yang-liu`. _(The slash would prevent this from being confused with an explicitly defined ID, since slashes are disallowed there. See below for what this means for the URLs.)_

2. If there is exactly one, then by default, we assign the paper to that existing person. **_This will prevent breaking things for people whose name is currently not ambiguous, a.k.a. most people._** However, as this has the potential to introduce mistakes:

   - We can indicate that this particular paper has not been verified to belong to that person, e.g. through some icon on the website.
   - We can add a flag to that person's YAML entry, currently called `disable_name_matching: true`, that will disable this name-based assignment of unverified instances.  **_This will prevent mistakenly assigning papers to this person if we already know that there is at least one other person with their name_** (e.g., they have opened a Github issue about this, but we do not yet know the identity of the other person(s) with this name). In this case, unverified instances of the name would be handled as in 1., i.e., an `unverified/yang-liu` person would be created.

3. If there is more than one, we _do not_ assign the paper to any of them, but to a `unverified/yang-liu`. This will prevent mistakenly assigning a paper to someone **_who is known to have an ambiguous name_**.

This approach is a compromise between not breaking things for most people, but still making _verified_ author identities clear in the XML through an explicit ID attribute.

## Ingestion

We have a set of new papers. One of the following situations will apply.

1. _ORCID match._ Easy. Assign the paper to the matched ID.
2. _No match, with ORCID._ We create a new entry in `people.yaml`, generating a new ID. This could default to the name slug, if it doesn't exist as an explicit ID yet. If it does, we could decide on it manually, or add a number to the name slug.
3. _No match, without ORCID._ Easy. Simply record the name without an ID; the algorithm described above will decide which person this will be assigned to.

## Disambiguation

1. _Merging pages:_ Easy. We add an entry in `people.yaml` if it doesn't exist yet, and set the `id=` attribute to that person's ID on each of their papers.
2. _Separating pages:_ Easy. This means that the person doesn't have an explicit ID yet, and all their papers will be under `unverified/yang-liu`, potentially together with other Yang Liu's papers. We create a new ID for them and assign that to their papers the same way as suggested in v2.

Since in both cases, we ask the author to confirm _all_ the Anthology papers belonging to them, we can also set the `all_verified: true` flag at this point. **(TODO @mbollmann: update)**

## Transition and URLs

To transition to this new system, we can use the currently assigned IDs and the data from `name_variants.yaml` as a starting point, since nothing in this system _technically_ requires an ORCID.  We can write explicit IDs to the XML for every person currently inferred through `name_variants.yaml`, with the exception of the "catch-all" entries (the ones that normally say "May refer to multiple people").  Notably, _no new papers would be assigned to these IDs unless we also add an ORCID for them_, as the ingestion only matches by ORCID. However, if these people do provide us with an ORCID at some point, it is as easy as adding a line to `people.yaml` — their IDs will stay the same, their author URLs will continue to work, and future ingestions with their ORCID will correctly assign their papers to them.

As for URLs, I've glossed over one detail above, which is that an author without an ORCID on any of their papers would always receive an `unverified/` ID, breaking current author pages.  Here's one way to solve that:

1. An unverified Yang Liu's papers could appear under a URL like `https://aclanthology.org/people/unverified/yang-liu/`.
2. As long as there is no explicit ID `yang-liu` (in `people.yaml`), `https://aclanthology.org/people/yang-liu/` could redirect/be rewritten to `https://aclanthology.org/people/unverified/yang-liu/`.

This means that existing URLs will continue to function, but redirecting to `/unverified/` URLs could discourage authors from using such URLs in the future, and encourage them to provide us with an ORCID and verify that the papers are actually theirs. We'd have an interface on these pages that links to/creates a GitHub issue providing us with the information needed for verification.

### One concrete example

Let's say I currently do not have an explicit ID and my name is not ambiguous, which is actually true for me (`marcel-bollmann`). My author URL `https://aclanthology.org/people/marcel-bollmann/` would still work, but redirect to `https://aclanthology.org/people/unverified/marcel-bollmann/`. If I don't submit my ORCID to the Anthology, but I have it on my OpenReview profile, and a new paper of mine gets ingested with my ORCID, the following would happen:

- An explicit ID `marcel-bollmann` would be created in `people.yaml` and assigned to my new paper.
- The URL `https://aclanthology.org/people/marcel-bollmann/` would no longer redirect, since there now is a `marcel-bollmann` with an explicit entry in `people.yaml`.
- Per the "Name and person logic" above, my old papers would still appear on that page, but marked as unverified somehow. I can fix this through an interface on that page that allows me to check all the papers that belong to me on that page (which would be all of them) and submit a Github issue.

Only if a _second_ Marcel Bollmann with a different ORCID comes along, my old papers would be removed from my page (since there is now a _known_ ambiguity) and only appear on `https://aclanthology.org/people/unverified/marcel-bollmann/`, until I submit the information that they all belong to me.

### Why the `disable_name_matching: true` flag?

Let's say I am a first-time author named Zhao Xinping. I have my ORCID linked to OpenReview and now get my first Anthology paper ingested. Since the ID `zhao-xinping` didn't exist yet in `people.yaml`, the ingestion will have created it and put my name and ORCID under it.

I now go to `https://aclanthology.org/people/zhao-xinping/` and notice that there other papers by people named Zhao Xinping. These were in the Anthology without an explicit ID, since we have not verified their identities yet. **They are listed on my page due to the automatic name-matching in Scenario 2, which was desirable for "Marcel Bollmann" above, but here results in a mistake.** I open an issue to clarify that these other papers are not mine. How do we fix this?

1. We could add an explicit ID to the other Zhao Xinping instances. However, this means we either need to find out the correct identities for all of them (and they’re not the ones who got in contact with us, so we can’t easily ask them), or we will start assigning "placeholder" IDs, like we do now. I think that’s not great, because it conflates verified persons with "catch-all persons" that just exist for technical purposes, i.e. to distinguish them from persons whose identities we _do_ know.

2. We add a flag to the new Zhao Xinping's entry in `people.yaml` that expresses that all of their papers have an ID, so any remaining papers with the same name are not theirs. **This would prevent the automatic name-matching from Scenario 2 from triggering, thereby fixing this mistake.** This is the `disable_name_matching: true` flag.


# v2 (2025-05-26)

From the continued discussion on [#623](https://github.com/acl-org/acl-anthology/issues/623):

The basic new idea is that we keep the current ID system. We pretend the current state of the Anthology is completely disambiguated. Every page currently under `/people/` is a person who we assume is known and correct. There is no UUID for unknown people. There are people for whom we do and don't have ORCIDs, but that is just a tool to facilitate ingestions. It is not a first-order concept.

As [Marcel noted](https://github.com/acl-org/acl-anthology/issues/623#issuecomment-2906967666), every paper currently points to a **person**, either explicitly (e.g., `id=yang-liu-edinburgh`) or implicitly (every `<author>` tag without an ID, where the ID is the name slug). We will make all of these explicit; every paper will look like

```xml
<paper>
  <author id="matt-post">...
  <author id="david-chiang">...
  <author id="nathan-schneider-cuboulder">...
```

Essentially, the baked-in assumption is that in most situations, `name == person`. This is actually a pretty safe assumption. Of the 371,280 `<author>` tags in the Anthology, only 1,958 currently have an `id` attribute: 0.5%. People actually seem to have pretty distinct names.

I think things get a lot simpler with this approach. Goals (1) and (2) below are met trivially: we are keeping the current system, which is name-centric, and uses no numeric IDs. We will not use numeric IDs in the future. What we are doing is updating the structures to support it.

We have two core tasks:
1. _Assigning papers to people_. This is easy for any unambiguous name, and hard for ambiguous names. We want to fix that.
2. _Disambiguating people when we find a mistake_. This is possible in our system, but it is cumbersome.

I think it will be helpful to work through every scenario from a workflow perspective. Here, I am careful to use our established terminology, distinguishing a name ("Yang Liu"), its slug (`yang-liu`), and all the people who use that name (`yang-liu`, `yang-liu-edinburgh`, `yang-liu-hk`, etc). Every person has an ID, comprising their canonical name slug and optionally some distinguishing decorator (`yang-liu`, `yang-liu-edinburgh`, etc). For the vast majority of Anthology entries, the name slug _is_ the ID.

## Ingestion

We have a set of new papers. One of the following situations will apply. A "name match" means the slugged name on the ingesting paper matches one in the Anthology.

1. _ORCID match_. Easy. Assign the paper to the matched ID.
2. _Name match, unambiguous_. Easy, since `name==person`. If the ingested paper has an ORCID, the person is now known, and we add that info to the DB.
3. _Name match, ambiguous_. Hard. We default to the matching name slug (as we mostly currently do), resolve manually (as we theoretically currently do), or employ some ML. If the ingested paper has an ORCID, we assign it to the chosen name (in this situation, we could also filter out matching names that have ORCIDs).
4. _No match_. Easy. We create a new person. If the ingested paper has an ORCID, that person is known.

Every situation here is straightforward except (3). However, we also expect it to be rare. (1) should be our most common situation. Anything exported from Open Review should no longer require manual disambiguation.

To support the above, we need a database of every name ID. I suggest a file, `data/yaml/people.yaml`, which records them in [the format Marcel suggested](https://github.com/acl-org/acl-anthology/issues/623#issuecomment-2901445717):

```yaml
person-id:
- orcid: ...
- canonical-name: ...
  first: ...
  last: ...
- variants:
  - first: ...
    last: ...
- other info: ...
```

There is no need to split into "known" and "unknown" because this isn't the primary organizational principle. Every ID is a real person; ORCIDs are nice for ingestion, but they are secondary. We might also want to split other ways, e.g., `data/yaml/people/{a.yaml,b.yaml,...}`, etc, which could help with handling merge requests. We might also record all known name variants for readability and quick loading purposes.

There is an issue with (3): we risk over-assigning papers without an ORCID to the person with the base name slug if we use that default assignment approach. I don't see how this is avoidable. To resolve this, we should push submitters to obtain ORCIDs, and we should build a small ML model that can help with this. It should not be difficult, from paper metadata alone (e.g., coauthors, titles, abstracts). I bet a customized but off-the-shelf LLM query could resolve this for us.

Note that, by the process above, the first person to ingest a paper with an ORCID under a name will "lock in" that ID to themselves. We can also backfill many of the papers in the Anthology with ORCIDs that were submitted with ingestion materials for the last several *ACL conferences.

## Disambiguation

We have the following kinds of disambiguation:
1. One person, many names (handled by merging pages)
2. One name, many persons (handled by creating a new ID)

### Merging pages

Easy. We require the person to obtain an ORCID, for our own purposes. We then update the relevant paper IDs, set the canonical name, and extend the person's list of variant names.

### Creating a new ID

Easy. This is still a manual process, but not that it's not _that_ common. We require the person to obtain an ORCID, and get their canonical name variant (basically, we fill out the missing info). We then ask them for the institution of their highest degree, and use that to create a custom ID, e.g., (the nonexistent) `matt-post-slu`. We then update the person IDs on all relevant papers.

### Interface

I think both of these could be handled by a text search-box, similar to our "fix data" button:

- A popup would ask for the name, ORCID, terminal degree institution, and then a list of all Anthology IDs for their papers
- This would get used to create a Github issue via a PR template

### Issues

There is an editorial decision related to a newly-created person ID (e.g., full or abbreviated name of the university). This can just be worked out based on aesthetics. I don't think it matters.

There can still be a conflict if two people with the same name have the same university. I would say we just deal with this if we come across it. We could have one of them choose a different institution.

# v1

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