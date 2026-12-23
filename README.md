# hitpay-seo

This repo holds one script, `hitpay-breadcrumb.js`. It adds breadcrumb structured data to pages on hitpayapp.com, so search engines can read where a page sits in the site.

## Status

December 2026: in use. Keep the repo name and its history as they are, because the script is included by an exact commit.

## What it adds

The script puts one JSON-LD block of the schema.org type `BreadcrumbList` in the `<head>` of the page. Visitors do not see any change.

- It builds the trail from the page address and a list of page names inside the script.
- A page that is not in the list gets its name from the page title or the address.
- Pages under `/sg`, `/my` and `/ph` get the country name as the second step.
- It adds nothing on the 404 page, on single blog posts, or on a page that already has a breadcrumb block.
- It updates the block when the address changes without a full page load.

It is plain JavaScript with no libraries and no build step. The site address and page names are fixed in the file, so it does not fit other websites as it is.

## How it is included

The file is served by jsDelivr and pinned to a full commit hash:

```html
<script defer src="https://cdn.jsdelivr.net/gh/syauqi/hitpay-seo@84292e89f9961118f07535966b5d84451348d992/hitpay-breadcrumb.js"></script>
```

A new commit here does not change the website. To release a new version, push the commit first, then put its full hash in the script tag.

To check a page, open the browser console and run:

```js
document.getElementById("hp-breadcrumb-jsonld")?.textContent
```

## Known limits

- Most new pages have to be added to the list by hand to get the right name and parent.
- It only notices an existing breadcrumb block at the top level of a JSON-LD script. It does not look inside an `@graph` list, so such a page would get two blocks.
- There are no automated tests. Check a few pages in the browser after each release.
