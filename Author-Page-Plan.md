## Goals

A forward-looking, future-proof author management scheme that also fits in with our current Github + static web page framework and also incorporates our push lately in the direction of user serviceability. Disambiguating names needs to be less work for Anthology staff.

## Proposal

First, terminology. We distinguish between a name, which is a surface string printed on a PDF, and a person, which is a human being. A person may have one or more names, and a name may belong to one or more persons.

### Author URL format

We need to decide on an external format. I suggest aclanthology.org/people/{name}/{identifier}, where {name} lists all the papers with that name on the PDF, and {identifier} is some canonical identifier that belongs to a person, ideally ORCID.

A person's main page will nested underneath the canonical variant of their name.

The name page (aclanthology.org/people/{name}) will contain a list of known people with that name, similar to what it does now. It will also group together all people who have not yet been identified, and who may never be identified. I think this is key to make the work tractable: we need to be able to have a page for past authors who have passed, who those who don't have or won't get ORCIDs, etc.

For the vast majority of names, then, the id tag will just be the surface form's slug.

For names that have been disambiguated under our current system, where we somewhat informally make use of the Ph.D.-granting institution (e.g., matt-post-rochester), I am not quite sure what to do. I think we would want to retain this work, which is the result of a lot of manual effort, but I fear that if we move to something like aclanthology.org/people/matt-post/rochester, it will look a lot nicer than ORCIDs and people will want them.

Maybe we should just make that possible? If people could choose their own monicker, subject to staff approval, that could be desirable. They could redirect to each other, with one listed as canonical, e.g.,

/people/matt-post/rochester <> /people/matt-post/0000-0002-1297-6794

XML format

I suggest we add a mandatory id attribute to every <author> tag that identifies the person. The <first> and <last> tags will continue to reflect what's on the PDF.

The id tag format will be {canonical name}/{identifier}. Here are some example entries:

<author id="matt-post/0000-0002-1297-6794"><first>Matthew J.</first><last>Post</last><author>
<author id="matt-post"><first>Matt</first><last>Post</last></author>
<author id="matthew-post"><first>Matt</first><last>Post</last></author>
In (1), we point to a disambiguated author page from a different name. In (2), we don't know which Matt Post this is, so just point to the default page (the name's slug). (3) is illegal: the identifier is not a disambiguated one, and it doesn't match the slug of the name.

The nice thing about having a file for each canonical name is you have via a directory listing the complete list of names, and they also match the IDs in the XML files, so it's easy to link things together.

Names database

We revamp name_variants.yml to data/yaml/people/{name}.yml. There will be be one such file for every PDF name variant among the Anthology XML files. Each file will contain a list of all the people who have the file name's name variant as their canonical, along with disambiguating information. Here's one way it might look:

data/yaml/people/matt-post.yml

- orcid: 0000-0002-1297-6794
  vanity-id: rochester
  softconf-id: post
  comment: sacre bleu!
There is no need to explicitly list the name variants because they can be inferred from the <author> tag attributes. We could do that for completeness but it might create issues with consistency.

Process

To disambiguate, we would create a new entry for a person under the file corresponding to their canonical name variant. If vanity-id is present, we would use that for the vanity URL. If not, we'd use ORCID. One or the other needs to be present.

Changing the canonical variant would just involve moving their name from one file to another.

Name changes would update the PDF, which would update the surface string, and the author tag attribute.

Other issues

There is another issue: names often do not first first/last, which is largely a western convention. I don't share the view that this is bad or evil (every system develops along some set of assumptions, and this one is reasonable), but if its possible and not too complicated, we may want to think about how to support a more general name format, i.e., just a single name, with a separate record of the first/last split for BibTeX purposes. We might also update the field names from "first/last" to "given/family", which might be more general? I don't know.