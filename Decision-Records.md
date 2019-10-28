## Storing timestamps with bookmarks
- bookmarks API provides only `dateAdded` and `dateGroupModified` timestamps
- `dateGroupModified` only records reordering of children, not title etc
- therefore, we will just use server timestamp on remote to manage clashes
