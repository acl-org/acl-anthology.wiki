This page describes how to respond to issues that request changes to (a) metadata for a paper/volume or (b) one or more author pages. Processes for ingesting new data, updating PDFs/attachments, and creating DOIs are described elsewhere.

Metadata corrections
--------------------

A metadata correction is requested by opening an issue—one issue per paper—using the "Fix data" button to launch the dialog that fills in an issue template with JSON data.

...

Author page corrections
-----------------------

An author page correction is requested via [this issue template](https://github.com/acl-org/acl-anthology/blob/master/.github/ISSUE_TEMPLATE/02-name-correction.yml).

When processing these issues, we divide them into two main categories: _simple verifications_, which are easily automated, and other issues, which require more manual specification.

### Simple verifications

These are issues where all of the following hold:

- An author page presents as unverified (URL ends in /unverified/).
- All papers listed on this page belong to the same individual.
- This individual does not correspond to any verified person in the database.
- The request provides an ORCID/other info to associate with a new verified author page.
- There is no request for another action, such as a name change or moving papers from another page.

These issues should be manually reviewed by checking/editing to ensure that:

- The issue title conforms to the template "Author Page: name-slug/unverified"
- The URL of the unverified page is listed under Author Pages in the Anthology (OK if "/unverified" is missing from the URL as long as the provided URL redirects to the unverified page)
- An ORCID URL like <https://orcid.org/0009-0003-2921-829X> is provided.
   * NOT a URL with "myorcid" in it.
   * Check the URL to make sure it is the right person.
- The highest degree institution is provided and looks consistent with information available from OpenReview/ORCID profiles.
   * The institution should be a simple university name, omitting institute or department names.
   * Note that we are looking for the PhD institution (or highest degree below that if the author is not yet in a PhD program). Some authors (e.g., faculty) provide their _current_ institution by mistake.
- Correction type checkboxes: Only "Verification" is checked.
- OpenReview profile URL is provided unless the author really doesn't have such a profile. Check a few URLs based on the name (<https://openreview.net/profile?id=~Joe_Schmoe1>, <https://openreview.net/profile?id=~Joe_Schmoe2>, ...) to confirm that the profile really does not exist.
   * Check that the ORCID URL is linked from the OpenReview profile. If this is missing, leave a comment in the issue asking for it (but don't wait to approve the request).

In addition, click through to the author page and perform sanity checks on the papers:

- Do they really all belong to the same author?
   * Usually institutions are a good cue; sometimes coauthors as well.
   * If it is a very prolific author I wouldn't necessarily look at every single paper, but look at some newer and older papers.
   * Sometimes the issue creator assumes you can disambiguate them from others by affiliations. Ask for clarification if the name looks ambiguous and they haven't specified which papers are theirs.
- Do the papers have a correct author list? Opening up the Fix data dialog is a good way to preview and check that the author list matches the PDF.
   * Open a metadata issue if there are any errors with a paper.
   * If a metadata issue corrects something about the author in question, link it as a child of the author page issue. (Right sidebar > Relationships > Add parent)

If the author page issue is complete, label it as __approved__.

The script [bulk_process_simple_verifications.py](https://github.com/acl-org/acl-anthology/blob/master/bin/correct/bulk_process_simple_verifications.py) will loop over the approved simple verification issues and create a commit for each.
   * If an issue title does not end in "/unverified", the ORCID URL is not in the correct format, or the checkboxes do not identify it as a simple issue, it will be skipped.

Push the branch with commits (not master) to GitHub and open a PR for it. You can combine metadata and author commits in the same PR.

In the PR, request a review from @nschneid or @mjpost.


### Other author page issues

Non-simple issues should be assigned to @nschneid, who will subsequently assign one or more of the labels:

- `meta:dnm` (disable name matching for a verified author: only keep explicitly linked papers on their page and move others to an unverified page)
- `meta:move` (move specific papers to a currently verified author page)
- `meta:merge` (multiple author pages have papers that should all be consolidated under a single author, who is already verified)
- `meta:vermove` (verify the author and assign specific papers to their page)
- `meta:vermerge` (verify the author and combine with another author page)
- `meta:canonical` (change something about names listed on the author page)