This document describes how to submit videos to the Anthology so that they can be displayed on the paper pages, [like this one](https://www.aclweb.org/anthology/2020.acl-main.34/).

### Submitting videos

Ingestion is simple.

1. Please create [a Github issue](https://github.com/acl-org/acl-anthology/issues/new/choose) for the ingestion.

2. Attach a TSV file with columns `anthology_id` and `presentation_url`

3. Post a link to a tarball containing all the videos, named by Anthology ID.

#### TSV file format

The TSV file should have the following format.

* `anthology_id`: [Anthology ID](https://www.aclweb.org/anthology/info/ids/), e.g., `2020.acl-main.34` (new style) or `P19-1001` (old style).
* `presentation_url`: The URL to the video (e.g., http://slideslive.com/38928867).

We currently permit linking to [Slideslive](slideslive.com), Vimeo (vimeo.com), or Youtube (YouTube.com).

Please note that at the moment (January 2026), we are not yet able to display videos for plenary talks or other recordings that are not associated with a paper.
You can submit these videos for private internal archival, and we will display them at some later point.
We have [plans in the works](https://github.com/acl-org/acl-anthology/pull/5612) to add this feature, and it is part of our roadmap for 2026.

#### Tarball

Additionally, please provide a link to a tarball, Google Drive, or Dropbox folder containing all of the video files.
We need these so that we can properly archive them, in case the linked sites are decommissioned.
Each file should be named as its Anthology ID, with the proper extension (e.g., `2020.acl-main.34.mp4`).
We support both MP4 and MOV formats for local archiving.

