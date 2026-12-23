---
# C:\Users\user1\Projects\website\Discover_Writers_Beyond_the_Algorithm_Website\content\screen_filters\index.md
title: "Screen: Filters"
description: "Create, edit, and manage custom writer filters used to narrow down writers on the Writers screen."
weight: 40
draft: false
---

# Writer Filters

On this screen, you can create custom filters based on writer activity data.
Once created, these custom filters become available for selection on the Writers screen.

![Launch application](image/page_filters.png)

## Toolbar

![Launch application](image/toolbar.png)

### Keyword Search
Search by filter name.

### ADD

![Launch application](image/button_add.png)
Opens the filter creation dialog.

### Filter Creation Dialog

![Launch application](image/dialog_create_writer_filter.png)

- **Filter Name:** Any name for the filter.
mum percentage of fetched paid (publication) articles.
- **Minimum Article Count:** Only includes writers with at least the specified number of fetched articles.
- **Minimum Publishing Interval:** Only includes writers whose publishing interval falls within the specified value.- **Publication Ratio Min:** Sets the minimum percentage of fetched paid (publication) articles.
- **Publication Ratio Max:** Sets the maxi

### Filter Creation Examples

#### Example 1: Finding writers who only publish free articles

- **Publication Ratio Min:** `0.0%`
- **Publication Ratio Max:** `0.0%`

Extracts writers who have no paid (publication) articles at all.

#### Example 2: Finding writers with an even mix of free and paid articles

- **Publication Ratio Min:** `40.0%`
- **Publication Ratio Max:** `60.0%`

Extracts writers whose paid article ratio falls between 40% and 60%.

#### Example 3: Casting a wide net for free-only writers and those who also publish paid articles

- **Publication Ratio Min:** `0.0%`
- **Publication Ratio Max:** `70.0%`

Extracts writers whose paid article ratio falls between 0% and 70%.

#### Example 4: Finding experienced writers with a long history on Medium

- **Minimum Article Count:** `30`

Extracts writers with more than 30 fetched articles already published.
Because this is calculated from collected RSS data, sufficient data must be accumulated through RSS fetching first.
During the initial stage when little data has been collected, it is recommended to leave this value at `1`.

#### Example 5: Excluding writers with extremely short publishing intervals

- **Minimum Publishing Interval:** `1`

Example 5 extracts writers whose publishing interval is 1 day or longer. An interval of less than 1 day indicates that multiple articles are being published within a single day. This parameter is designed to filter out AI-generated bot posts and low-substance articles.

*Note: Because RSS data is collected only within the scope of your configured tags, this cannot determine whether a writer publishes multiple times a day under other tags.*

### Delete

![Launch application](image/button_delete.png)

Deletes the selected filter.
