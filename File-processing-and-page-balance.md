Beaver uploads and processes all your PDF attachments (50MB and 500 page limit during beta) to prepare them for full-document search. During the preview, full-document search is free for up to 125,000 pages (~4,000 articles). If your library exceeds the limit, additional files will not be processed.

#### How page balance works
- All files are uploaded roughly by modification date (more recent files first). The sorting by modification date was only implemented around Oct 20. Previously there was no particular order.
- For each file, the system checks whether there is sufficient page balance. If there is, the number of pages is deducted from the balance and the file is processed (if processing fails, you get the page credits back). You can view your current page balance under settings in Beaver.
- When your page balance is 0, no additional files will be processed for free during the beta.
- Deleting files does not restore your page balance because at least initially, the main cost is the processing itself.

<b>Recent changes</b>
- Sorting by modification date so that (roughly) more recent files should be processed first (about Oct 20)
- We increased the free page balance during the beta from 75k pages to 125k pages or over 4,000 articles. Once Beaver leaves beta, processing that many files will not and can not be free. If you signed up before this change, files that were not processed because of insufficient balance should be processed automatically when you sent a chat message (sending any message should trigger the process). Email contact@beaverapp.ai if you are having problems with that.
- You can restrict which attachments are synced and processed by selecting specific libraries. You can select libraries during the onboarding process or at any time in Beaver under settings. Currently, there are no plans to support syncing specific collections because it complicates the plugin and degrades the user experience. Instead, the goal is support extremely large libraries so that the user does not have to think about what is synced and processed and what is not.

#### Support for very large libraries
During the beta support for very large libraries that exceed 125,000 pages is limited! You can list files that were not processed but it is hard to get a good overview when there are a lot. Better support for very large libraries will be added over time.
