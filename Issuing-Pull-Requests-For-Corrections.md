[Corrections to the ACL Anthology](https://aclanthology.org/info/corrections/) are accumulated in batches and then merged and made live at the beginning of each month.

If you want your correction to go live faster, and the correction relates only to the paper's metadata (authors, title, abstract, etc), and does not require changes to the PDF, you can expedite the process by fixing it yourself and [creating a pull request (PR)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request). These we can quickly merge and approve, and your fix can be made live as quickly as 20 minutes, if we see it right away.

To do this, follow these instructions.

1. Locate the Anthology ID for your paper. It is in the paper's URL, and will have either the pre-2020 format (e.g., P19-1001) or the new format (e.g., 2024.acl-long.1).

2. Find the XML file that contains the entry for your paper. For all IDs, this is the portion before the hyphen (e.g., P19 or 2024.acl), followed by the `.xml` extension (e.g., `P19.xml` or `2024.acl.xml`). All XML files are stored under [data/xml](https://github.com/acl-org/acl-anthology/tree/master/data/xml).

3. Find your paper's entry in that file by searching for the Anthology ID from step 1. Make the appropriate edits, save and commit them, and then initiate a pull request. For smaller XML files, you may be able to issue your correction [by directly editing the XML file in your browser](https://help.github.com/en/github/managing-files-in-a-repository/editing-files-in-another-users-repository).

   - If editing the contents of a field containing formatted text, TeX math, or (in the title) a proper name that should always be capitalized, refer to the [XML format docs](https://github.com/acl-org/acl-anthology/wiki/XML-Format#text-fields).

That's it! Anthology staff will notice the PR and will approve it or provide feedback, if necessary.