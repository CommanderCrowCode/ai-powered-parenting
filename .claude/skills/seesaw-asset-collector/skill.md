---
name: Seesaw Asset Collector
description: |
  Download all original-resolution photos from a child's Seesaw class journal.
  Compatible with Claude in Chrome (browser tool) and Kimi WebBridge.
  Requires the user to already be logged into Seesaw.
---

# Seesaw Asset Collector

Use this skill when the user wants to download photos from Seesaw (e.g. "download all Seesaw photos", "save my kid's Seesaw pictures").

## Goal

Collect every original-resolution photo from the family-visible Seesaw feed/class journal for the user's child.

## Before you start

1. **Browser session.** The user must already be logged into Seesaw as a parent/family member at `https://app.seesaw.me`.
2. **Browser automation.** You need one of:
   - Claude's browser tool (Chrome, user signed in)
   - Kimi WebBridge daemon + extension running
3. **Output folder.** Ask the user where to save the photos, or default to `./seesaw-photos/`.

If any prerequisite is missing, stop and guide the user (see "Troubleshooting" below).

## Recommended approach: Seesaw's own API

The most reliable method is to reuse the logged-in browser session and call Seesaw's internal APIs.

### Step 1: Navigate to the family feed

Open `https://app.seesaw.me/#/family/feed` in the user's browser and wait for it to load.

### Step 2: Discover the child and class

Use the page or network responses to find:
- the child's `person_id`
- each class `class_id` and `class_name`

Common places:
- navigation to **Journals → Tawan's Classes**
- network request to `/api/person/parent/child_classes?child_id=...`

### Step 3: Fetch the class journal feed

For each class, call:

```
GET https://app.seesaw.me/api/person/parent/class_feed
    ?child_id=<CHILD_ID>
    &class_id=<CLASS_ID>
    &limit=8
```

Paginate using `start_key` from each response until there is no next `start_key`.

Also fetch the home feed if the user wants it:

```
GET https://app.seesaw.me/api/person/parent/feed?limit=8
```

The home feed is usually a subset of the class journal, but fetching both guarantees nothing is missed.

### Step 4: Expand multi-photo posts

A feed entry only shows the first page. For each post with `primary_item_type: "collection"` or `num_pages > 1`, call:

```
GET https://app.seesaw.me/api/item_v2
    ?item_id=<ITEM_ID>
    &share_token=<SHARE_TOKEN>
    &user_id=<PARENT_USER_ID>
```

The response contains `response.item.pages.objects` — every page/photo in the carousel.

### Step 5: Download original-quality images

For each page, use `composite_image_url` (the `https://assets.seesaw.me/...` URL).

**Important:** Do not use `composite_image_resizable_url` (`imaging.seesaw.me`). The `assets.seesaw.me` URL returns the original JPEG; the imaging proxy recompresses it even at full size.

Save files as:

```
<OUTPUT_DIR>/<YYYY-MM-DD>_<ITEM_ID>/page-<N>.<ext>
```

and/or a flat copy:

```
<OUTPUT_DIR>-flat/<YYYY-MM-DD>_<ITEM_ID>_page-<N>.<ext>
```

### Step 6: Verify

- Count expected photo pages from the feed (`num_pages` summed over collection posts).
- Count downloaded files.
- Verify each file is a valid image (`file`, PIL, or similar).
- Report the total and any gaps.

## What counts as "all" photos

This skill covers:
- Posts visible in the family **Home** feed
- Posts in the child's **Class Journal**
- Every page of multi-photo carousel posts
- Original-resolution assets served by Seesaw

It does **not** cover:
- Private teacher-only notes the family cannot see
- Deleted or archived-out content
- Photos sent only via Seesaw Messages (a separate inbox)

If the user wants those too, ask them explicitly.

## Troubleshooting

### User is not logged in

Say:
> Please log into Seesaw as a family member at https://app.seesaw.me, then tell me to continue.

### No browser automation available

Provide manual instructions:

1. Open Seesaw in Chrome while logged in.
2. Open DevTools → Network tab.
3. Navigate to the family feed and then to the class journal.
4. Look for `class_feed` and `item_v2` requests.
5. Right-click → Copy → Copy all as HAR.
6. Share the HAR file.

Then extract image URLs manually.

### Kimi WebBridge is not running

Tell the user:
> Please start Kimi WebBridge and make sure the browser extension is connected, then say "continue".

The daemon status can be checked with `~/.kimi-webbridge/bin/kimi-webbridge status`.

## Privacy notes

- Do not save or log the user's `_xsrf` token, cookies, `person_id`, `class_id`, or `share_token` in any shared artifact.
- Store downloaded photos only in the user-specified local folder.
- These credentials belong to the user's browser session and should stay there.
