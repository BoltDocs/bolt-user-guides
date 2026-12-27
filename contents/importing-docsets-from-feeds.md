---
title: "Importing Docsets from Feeds"
description: "Importing Docsets from Feeds - User Guides - Bolt"
pubDate: 2026-02-12
inApp: true
inAppAssets:
  - dash-feed-on-documentation-sites.png
---

Docset feeds are XML files used by Dash for installing and updating docsets. You can learn more about docset feeds in the [Docset Generation Guide](https://kapeli.com/docsets#dashdocsetfeed) from Dash.

Bolt is designed to work with the exact feed format, with the following limitations:

- Multiple URLs within a single feed entry are not supported, and the first URL will be used.

Dash uses the [`dash://` URL scheme](https://kapeli.com/docsets#sharedocsetfeed) for sharing docsets. Bolt supports this scheme as well. You can directly click these links on documentation sites to import docset feeds into Bolt.

<figure class="mt-0 flex flex-col items-center">
  <Image
    src="/user-guide-assets/dash-feed-on-documentation-sites.png"
    alt="Dash Feed on Documentation Sites"
    width="480"
  />
  <figcaption>Dash Feed on Documentation Sites</figcaption>
</figure>
