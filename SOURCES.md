# Image & Asset Sources

All relative image paths in `index.html` and `data.js` point to the source-organized folders below. Externally hosted fonts, emoji, thumbnails, and the Tenor email GIF load straight from their live host URLs instead of being bundled as local blobs.

## Externally Hosted (Not Stored Here)

| Asset | External Host | Notes |
| --- | --- | --- |
| DynaPuff, Noto Color Emoji, Noto Emoji fonts | `fonts.googleapis.com` / `fonts.gstatic.com` | Unused `Material Symbols Outlined` omitted |
| Noto Emoji (16 animated, 8 3D, 39 signature, 1,838 color charms) | `fonts.gstatic.com` | Charm codepoints normalized (`-fe0f` stripped, `-` → `_`) so all 1,838 resolve |
| Emoji Kitchen 250-mashup gallery | `www.gstatic.com/android/keyboard/emojikitchen/` | — |
| 15 YouTube talk thumbnails | `i.ytimg.com` | Clicking a video over `file://` opens YouTube directly (avoids iframe embed error) |
| Retro email GIF | `media.tenor.com/PYdKVgVJzJEAAAAi/geocities-cute.gif` | — |

## Local Folders Included (261 images/videos)

| Folder | Files | Size (MB) | Source |
| --- | ---: | ---: | --- |
| `images/internet-sourced/wayback-squarespace/` | 43 | 16.49 | Wayback Machine archive of `jennifer-daniel.squarespace.com` (42 NYT works + 1 gradient study) — kept locally because `web.archive.org` throttles hotlinking |
| `images/internet-sourced/wayback-wwjd-blog/` | 7 | 2.37 | Wayback Machine / Flickr archive of WWJD blog (3 business card photos © Cranky Pressman + 4 Art Crank / coaster photos) — kept locally to avoid broken/throttled archive links |
| `images/internet-sourced/jenniferdanielalloneword/` | 1 | 3.99 | Fetched from `jenniferdanielalloneword.com/images/hi2.jpg` — kept locally so it won't break when moving the domain to this site |
| `images/internet-sourced/emoji-kitchen-samples/` | 8 | 0.07 | 8 Emoji Kitchen mashup sample PNGs from the earlier site build (no saved `gstatic` URL) |
| `images/my-google-drive/` | 19 | 3.29 | Your Google Drive (`archive-drive/`: 18 letterpress + `kiss-my-lips.jpg`) |
| `images/my-google-photos/` | 49 | 23.83 | Your Google Photos albums & direct URLs (incl. orientation-normalized `uc-sushi.jpg` & `uc-taco.jpg`) |
| `images/my-chat-uploads/` | 6 | 2.72 | Uploaded directly in chat (incl. trimmed `with-apologies-to-duchamp.jpg`) |
| `images/earlier-build/plates-ai/` | 23 | 14.01 | AI-generated light switch renders from the earlier capsule build |
| `images/earlier-build/mobiles/` | 8 | 51.78 | Kinetic mobile studio renders & spin videos from the earlier capsule build |
| `images/earlier-build/charms/` | 3 | 1.16 | Charm studio photos from the earlier capsule build |
| `images/earlier-build/fine-art/` | 94 | 139.46 | Pre-existing artwork/photos from the earlier capsule build (Dec 25, 2026 12:48–18:11 UTC; pre-session origin not individually logged) |

## File-by-File Manifest (Local Files)

*(Externally hosted assets listed above are loaded from their live URLs and are not stored in this folder.)*

### Internet-Sourced — Wayback Machine (`jennifer-daniel.squarespace.com`) (43)

| New path | Previous path | Origin |
| --- | --- | --- |
| `images/internet-sourced/wayback-squarespace/4th-down-bot.png` | `images/editorial/nyt/4th-down-bot.png` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/4th-down-bot.png) |
| `images/internet-sourced/wayback-squarespace/anonymous-comments.jpg` | `images/editorial/nyt/anonymous-comments.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/anonymous-comments.jpg) |
| `images/internet-sourced/wayback-squarespace/brain-games.png` | `images/editorial/nyt/brain-games.png` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/brain-games.png) |
| `images/internet-sourced/wayback-squarespace/constellations-of-directors-and-their-stars.png` | `images/editorial/nyt/constellations-of-directors-and-their-stars.png` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/constellations-of-directors-and-their-stars.png) |
| `images/internet-sourced/wayback-squarespace/disclaimer.jpg` | `images/editorial/nyt/disclaimer.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/disclaimer.jpg) |
| `images/internet-sourced/wayback-squarespace/drugs-and-comedy.jpg` | `images/editorial/nyt/drugs-and-comedy.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/drugs-and-comedy.jpg) |
| `images/internet-sourced/wayback-squarespace/facebook.jpg` | `images/editorial/nyt/facebook.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/facebook.jpg) |
| `images/internet-sourced/wayback-squarespace/faking-cultural-literacy.jpg` | `images/editorial/nyt/faking-cultural-literacy.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/faking-cultural-literacy.jpg) |
| `images/internet-sourced/wayback-squarespace/fourth.jpg` | `images/editorial/nyt/fourth.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/fourth.jpg) |
| `images/internet-sourced/wayback-squarespace/goooooooooooooals-hear-around-the-world.gif` | `images/editorial/nyt/goooooooooooooals-hear-around-the-world.gif` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/goooooooooooooals-hear-around-the-world.gif) |
| `images/internet-sourced/wayback-squarespace/goth-is-dead.jpg` | `images/editorial/nyt/goth-is-dead.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/goth-is-dead.jpg) |
| `images/internet-sourced/wayback-squarespace/holiday-movies.png` | `images/editorial/nyt/holiday-movies.png` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/holiday-movies.png) |
| `images/internet-sourced/wayback-squarespace/how-close-they-came-to-winning.jpg` | `images/editorial/nyt/how-close-they-came-to-winning.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/how-close-they-came-to-winning.jpg) |
| `images/internet-sourced/wayback-squarespace/italy-s-trash-problem.jpg` | `images/editorial/nyt/italy-s-trash-problem.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/italy-s-trash-problem.jpg) |
| `images/internet-sourced/wayback-squarespace/knock-offs.jpg` | `images/editorial/nyt/knock-offs.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/knock-offs.jpg) |
| `images/internet-sourced/wayback-squarespace/late-adopters.jpg` | `images/editorial/nyt/late-adopters.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/late-adopters.jpg) |
| `images/internet-sourced/wayback-squarespace/learning-how-to-write-in-cursive.jpg` | `images/editorial/nyt/learning-how-to-write-in-cursive.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/learning-how-to-write-in-cursive.jpg) |
| `images/internet-sourced/wayback-squarespace/leo-the-senate-model.gif` | `images/editorial/nyt/leo-the-senate-model.gif` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/leo-the-senate-model.gif) |
| `images/internet-sourced/wayback-squarespace/lir-geometric-gradient.jpg` | `images/fine-art/lir-geometric-gradient.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (squarespace_2014_2018/jenniferdaniel_-08.jpg) |
| `images/internet-sourced/wayback-squarespace/my-religion.jpg` | `images/editorial/nyt/my-religion.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/my-religion.jpg) |
| `images/internet-sourced/wayback-squarespace/nbc-wants-it-s-thursday-night-back.jpg` | `images/editorial/nyt/nbc-wants-it-s-thursday-night-back.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/nbc-wants-it-s-thursday-night-back.jpg) |
| `images/internet-sourced/wayback-squarespace/ncaa.jpg` | `images/editorial/nyt/ncaa.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/ncaa.jpg) |
| `images/internet-sourced/wayback-squarespace/optimism.jpg` | `images/editorial/nyt/optimism.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/optimism.jpg) |
| `images/internet-sourced/wayback-squarespace/parking-at-airports.jpg` | `images/editorial/nyt/parking-at-airports.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/parking-at-airports.jpg) |
| `images/internet-sourced/wayback-squarespace/partly-jewish.jpg` | `images/editorial/nyt/partly-jewish.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/partly-jewish.jpg) |
| `images/internet-sourced/wayback-squarespace/sexting.jpg` | `images/editorial/nyt/sexting.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/sexting.jpg) |
| `images/internet-sourced/wayback-squarespace/sunday-night-football.jpg` | `images/editorial/nyt/sunday-night-football.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/sunday-night-football.jpg) |
| `images/internet-sourced/wayback-squarespace/the-arsenal.gif` | `images/editorial/nyt/the-arsenal.gif` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/the-arsenal.gif) |
| `images/internet-sourced/wayback-squarespace/the-big-bang.jpg` | `images/editorial/nyt/the-big-bang.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/the-big-bang.jpg) |
| `images/internet-sourced/wayback-squarespace/the-hipster-in-the-mirror.jpg` | `images/editorial/nyt/the-hipster-in-the-mirror.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/the-hipster-in-the-mirror.jpg) |
| `images/internet-sourced/wayback-squarespace/the-history-of-money.jpg` | `images/editorial/nyt/the-history-of-money.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/the-history-of-money.jpg) |
| `images/internet-sourced/wayback-squarespace/the-many-qadaffis.jpg` | `images/editorial/nyt/the-many-qadaffis.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/the-many-qadaffis.jpg) |
| `images/internet-sourced/wayback-squarespace/the-money-issue.png` | `images/editorial/nyt/the-money-issue.png` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/the-money-issue.png) |
| `images/internet-sourced/wayback-squarespace/the-social-media-strategies-for-celebs.png` | `images/editorial/nyt/the-social-media-strategies-for-celebs.png` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/the-social-media-strategies-for-celebs.png) |
| `images/internet-sourced/wayback-squarespace/too-many-facebook-friends.jpg` | `images/editorial/nyt/too-many-facebook-friends.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/too-many-facebook-friends.jpg) |
| `images/internet-sourced/wayback-squarespace/universal-health-care.jpg` | `images/editorial/nyt/universal-health-care.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/universal-health-care.jpg) |
| `images/internet-sourced/wayback-squarespace/war-birds.jpg` | `images/editorial/nyt/war-birds.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/war-birds.jpg) |
| `images/internet-sourced/wayback-squarespace/westminster-dog-show.jpg` | `images/editorial/nyt/westminster-dog-show.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/westminster-dog-show.jpg) |
| `images/internet-sourced/wayback-squarespace/who-do-you-hate-and-love-visualizing-your-emotio.jpg` | `images/editorial/nyt/who-do-you-hate-and-love-visualizing-your-emotio.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/who-do-you-hate-and-love-visualizing-your-emotio.jpg) |
| `images/internet-sourced/wayback-squarespace/will-bard-survive-the-copyright.jpg` | `images/editorial/nyt/will-bard-survive-the-copyright.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/will-bard-survive-the-copyright.jpg) |
| `images/internet-sourced/wayback-squarespace/woody-allen-s-genome.jpg` | `images/editorial/nyt/woody-allen-s-genome.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/woody-allen-s-genome.jpg) |
| `images/internet-sourced/wayback-squarespace/woody-s-other-family-tree.png` | `images/editorial/nyt/woody-s-other-family-tree.png` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/woody-s-other-family-tree.png) |
| `images/internet-sourced/wayback-squarespace/xx-the-working-ladies-vs-the-working-women.jpg` | `images/editorial/nyt/xx-the-working-ladies-vs-the-working-women.jpg` | Wayback Machine archive of jennifer-daniel.squarespace.com (nyt_squarespace/xx-the-working-ladies-vs-the-working-women.jpg) |

### Internet-Sourced — Wayback Machine / Flickr (WWJD Blog) (7)

| New path | Previous path | Origin |
| --- | --- | --- |
| `images/internet-sourced/wayback-wwjd-blog/art-crank-2013.jpg` | `images/shop/art-crank-2013.jpg` | Wayback Machine / Flickr archive of WWJD blog (wwjd_archive/embeds/20140311_2013__11__art-crank-2013__flickr_11193001773.jpg) |
| `images/internet-sourced/wayback-wwjd-blog/art-crank-nyc-2012-2.jpg` | `images/shop/art-crank-nyc-2012-2.jpg` | Wayback Machine / Flickr archive of WWJD blog (wwjd_archive/embeds/20121013_20249_home__flickr_7724875278.jpg) |
| `images/internet-sourced/wayback-wwjd-blog/art-crank-nyc-2012.jpg` | `images/shop/art-crank-nyc-2012.jpg` | Wayback Machine / Flickr archive of WWJD blog (wwjd_archive/embeds/20130519_2012__08__art-crank-nyc-2012__ext_www_3e96268e.jpg) |
| `images/internet-sourced/wayback-wwjd-blog/business-card-big-fame.jpg` | `images/editorial/business-card-big-fame.jpg` | Wayback Machine / Flickr archive of WWJD blog (wwjd_archive/embeds/20110531_2010__08__unicorn-grooming-in-the-age-of-mechani__flickr_4867121497.jpg) — photo © Cranky Pressman |
| `images/internet-sourced/wayback-wwjd-blog/business-card-detail.jpg` | `images/editorial/business-card-detail.jpg` | Wayback Machine / Flickr archive of WWJD blog (wwjd_archive/embeds/20110531_2010__08__unicorn-grooming-in-the-age-of-mechani__flickr_4867120867.jpg) — photo © Cranky Pressman |
| `images/internet-sourced/wayback-wwjd-blog/business-card-unicorn.jpg` | `images/editorial/business-card-unicorn.jpg` | Wayback Machine / Flickr archive of WWJD blog (wwjd_archive/embeds/20110531_2010__08__unicorn-grooming-in-the-age-of-mechani__flickr_4867122133.jpg) — photo © Cranky Pressman |
| `images/internet-sourced/wayback-wwjd-blog/stone-bodega-coffee-coasters-2.jpg` | `images/shop/stone-bodega-coffee-coasters-2.jpg` | Wayback Machine / Flickr archive of WWJD blog (wwjd_archive/embeds/20131004_2013__09__stone-bodega-coffee-coasters__ext_cdn_fd05c253.jpg) |

### Internet-Sourced — `jenniferdanielalloneword.com` (1)

| New path | Previous path | Origin |
| --- | --- | --- |
| `images/internet-sourced/jenniferdanielalloneword/bloomberg-businessweek-covers.jpg` | `images/editorial/bloomberg-businessweek-covers.jpg` | Fetched from jenniferdanielalloneword.com/images/hi2.jpg |


### Internet-Sourced — Emoji Kitchen Samples (8)

| New path | Previous path | Origin |
| --- | --- | --- |
| `images/internet-sourced/emoji-kitchen-samples/all_seeing_cat.png` | `images/emoji-kitchen/all_seeing_cat.png` | Google Emoji Kitchen mashup sample PNG (from earlier site build) |
| `images/internet-sourced/emoji-kitchen-samples/avocado_snail.png` | `images/emoji-kitchen/avocado_snail.png` | Google Emoji Kitchen mashup sample PNG (from earlier site build) |
| `images/internet-sourced/emoji-kitchen-samples/ballet_flamingo.png` | `images/emoji-kitchen/ballet_flamingo.png` | Google Emoji Kitchen mashup sample PNG (from earlier site build) |
| `images/internet-sourced/emoji-kitchen-samples/balloon_dog.png` | `images/emoji-kitchen/balloon_dog.png` | Google Emoji Kitchen mashup sample PNG (from earlier site build) |
| `images/internet-sourced/emoji-kitchen-samples/beetroot_frog.png` | `images/emoji-kitchen/beetroot_frog.png` | Google Emoji Kitchen mashup sample PNG (from earlier site build) |
| `images/internet-sourced/emoji-kitchen-samples/cactus_hedgehog.png` | `images/emoji-kitchen/cactus_hedgehog.png` | Google Emoji Kitchen mashup sample PNG (from earlier site build) |
| `images/internet-sourced/emoji-kitchen-samples/cowboy_fish.png` | `images/emoji-kitchen/cowboy_fish.png` | Google Emoji Kitchen mashup sample PNG (from earlier site build) |
| `images/internet-sourced/emoji-kitchen-samples/pink_heart_bat.png` | `images/emoji-kitchen/pink_heart_bat.png` | Google Emoji Kitchen mashup sample PNG (from earlier site build) |

### My Google Drive (19)

| New path | Previous path | Origin |
| --- | --- | --- |
| `images/my-google-drive/concentric-squares.png` | `images/fine-art/letterpress/concentric-squares.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-07.png) |
| `images/my-google-drive/crosshatch.png` | `images/fine-art/letterpress/crosshatch.png` | Google Drive (archive-drive/ascii_printer/jdaniel-15.png) |
| `images/my-google-drive/dollar-bill.png` | `images/fine-art/letterpress/dollar-bill.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-12.png) |
| `images/my-google-drive/grid-study.png` | `images/fine-art/letterpress/grid-study.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-08.png) |
| `images/my-google-drive/isometric-column.png` | `images/fine-art/letterpress/isometric-column.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-06.png) |
| `images/my-google-drive/keyboard-horizontal.png` | `images/fine-art/letterpress/keyboard-horizontal.png` | Google Drive (archive-drive/ascii_printer/jdaniel-07.png) |
| `images/my-google-drive/keyboard-vertical.png` | `images/fine-art/letterpress/keyboard-vertical.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-14.png) |
| `images/my-google-drive/kiss-my-lips.jpg` | `images/editorial/nyt/kiss-my-lips.jpg` | Google Drive (archive-drive/ascii_show/jenniferdaniel_kiss.jpg) |
| `images/my-google-drive/middle-finger.png` | `images/fine-art/letterpress/middle-finger.png` | Google Drive (archive-drive/ascii_printer/jdaniel-12.png) |
| `images/my-google-drive/no.png` | `images/fine-art/letterpress/no.png` | Google Drive (archive-drive/ascii_show/jenniferdaniel_no.png) |
| `images/my-google-drive/overlapping-squares.png` | `images/fine-art/letterpress/overlapping-squares.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-10.png) |
| `images/my-google-drive/polyhedra.png` | `images/fine-art/letterpress/polyhedra.png` | Google Drive (archive-drive/ascii_printer/jdaniel-47.png) |
| `images/my-google-drive/quilt-study-1.png` | `images/fine-art/letterpress/quilt-study-1.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-01.png) |
| `images/my-google-drive/quilt-study-2.png` | `images/fine-art/letterpress/quilt-study-2.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-02.png) |
| `images/my-google-drive/quilt-study-3.png` | `images/fine-art/letterpress/quilt-study-3.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-04.png) |
| `images/my-google-drive/triangles-vertical.png` | `images/fine-art/letterpress/triangles-vertical.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-09.png) |
| `images/my-google-drive/typewriter.png` | `images/fine-art/letterpress/typewriter.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-13.png) |
| `images/my-google-drive/we.png` | `images/fine-art/letterpress/we.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-05.png) |
| `images/my-google-drive/yes.png` | `images/fine-art/letterpress/yes.png` | Google Drive (archive-drive/untitled_deep/jdaniel_mulegallery-03.png) |

### My Google Photos (49)

| New path | Previous path | Origin |
| --- | --- | --- |
| `images/my-google-photos/aaf-visitor-cigarette.jpg` | `images/fine-art/aaf-visitor-cigarette.jpg` | Google Photos (PXL_20260916_221938668.MP.jpg) |
| `images/my-google-photos/garden-wall-wide-the-blanc.jpg` | `images/fine-art/garden-wall-wide-the-blanc.jpg` | Google Photos (PXL_20260618_184318553.S_0.jpg) |
| `images/my-google-photos/gd-asparagus.jpg` | `images/fine-art/garden/gd-asparagus.jpg` | Google Photos (PXL_20241006_203241007.jpg) |
| `images/my-google-photos/gd-beet.jpg` | `images/fine-art/garden/gd-beet.jpg` | Google Photos (PXL_20230811_104447264.jpg) |
| `images/my-google-photos/gd-blueberry-basket.jpg` | `images/fine-art/garden/gd-blueberry-basket.jpg` | Google Photos (PXL_20241006_130402611.jpg) |
| `images/my-google-photos/gd-blueberry.jpg` | `images/fine-art/garden/gd-blueberry.jpg` | Google Photos (PXL_20241006_131827964.jpg) |
| `images/my-google-photos/gd-carrot-single-long.jpg` | `images/fine-art/garden/gd-carrot-single-long.jpg` | Google Photos (PXL_20261220_154819184.jpg) |
| `images/my-google-photos/gd-cherries-blue.jpg` | `images/fine-art/garden/gd-cherries-blue.jpg` | Google Photos (PXL_20261220_213539707.jpg) |
| `images/my-google-photos/gd-cherries-magenta.jpg` | `images/fine-art/garden/gd-cherries-magenta.jpg` | Google Photos (PXL_20261220_213555713.jpg) |
| `images/my-google-photos/gd-cherries-pink.jpg` | `images/fine-art/garden/gd-cherries-pink.jpg` | Google Photos (PXL_20261220_213552131.jpg) |
| `images/my-google-photos/gd-cherries-red-clean.jpg` | `images/fine-art/garden/gd-cherries-red-clean.jpg` | Google Photos (PXL_20261220_213600681.jpg) |
| `images/my-google-photos/gd-cherries-red.jpg` | `images/fine-art/garden/gd-cherries-red.jpg` | Google Photos (PXL_20230704_182120397.jpg) |
| `images/my-google-photos/gd-corn.jpg` | `images/fine-art/garden/gd-corn.jpg` | Google Photos (PXL_20230214_011827129.jpg) |
| `images/my-google-photos/gd-eggplant.jpg` | `images/fine-art/garden/gd-eggplant.jpg` | Google Photos (PXL_20250926_003940687.jpg) |
| `images/my-google-photos/gd-lemon-giant-table.jpg` | `images/fine-art/garden/gd-lemon-giant-table.jpg` | Google Photos (PXL_20260209_125007383.jpg) |
| `images/my-google-photos/gd-lemon-small.jpg` | `images/fine-art/garden/gd-lemon-small.jpg` | Google Photos (PXL_20230207_125111716.jpg) |
| `images/my-google-photos/gd-mushroom-blue.jpg` | `images/fine-art/garden/gd-mushroom-blue.jpg` | Google Photos (PXL_20231128_122914404.jpg) |
| `images/my-google-photos/gd-mushroom-multicolor.jpg` | `images/fine-art/garden/gd-mushroom-multicolor.jpg` | Google Photos (PXL_20231128_123400847.jpg) |
| `images/my-google-photos/gd-mushroom-pink-spots.jpg` | `images/fine-art/garden/gd-mushroom-pink-spots.jpg` | Google Photos (PXL_20231128_123027818.jpg) |
| `images/my-google-photos/gd-mushroom-pink.jpg` | `images/fine-art/garden/gd-mushroom-pink.jpg` | Google Photos (PXL_20231128_122751705.jpg) |
| `images/my-google-photos/gd-mushroom-sky.jpg` | `images/fine-art/garden/gd-mushroom-sky.jpg` | Google Photos (PXL_20260525_202751417.S_0.MP~2.jpg) |
| `images/my-google-photos/gd-orange-pair.jpg` | `images/fine-art/garden/gd-orange-pair.jpg` | Google Photos (PXL_20230516_103818798.jpg) |
| `images/my-google-photos/gd-orange.jpg` | `images/fine-art/garden/gd-orange.jpg` | Google Photos (PXL_20260525_202835182.S_0.jpg) |
| `images/my-google-photos/gd-papaya.jpg` | `images/fine-art/garden/gd-papaya.jpg` | Google Photos (PXL_20230818_095252493.jpg) |
| `images/my-google-photos/gd-pepper.jpg` | `images/fine-art/garden/gd-pepper.jpg` | Google Photos (PXL_20230131_121754053.jpg) |
| `images/my-google-photos/gd-poultry-leg-stove.jpg` | `images/fine-art/garden/gd-poultry-leg-stove.jpg` | Google Photos (PXL_20241128_171359205.jpg) |
| `images/my-google-photos/gd-poultry-leg.jpg` | `images/fine-art/garden/gd-poultry-leg.jpg` | Google Photos (PXL_20231021_034033794.jpg) |
| `images/my-google-photos/gd-pumpkin.jpg` | `images/fine-art/garden/gd-pumpkin.jpg` | Google Photos (PXL_20230904_135212964.jpg) |
| `images/my-google-photos/gd-tangerine-slice.jpg` | `images/fine-art/garden/gd-tangerine-slice.jpg` | Google Photos (PXL_20260625_104849043.S_0.jpg) |
| `images/my-google-photos/gd-tangerine-whole.jpg` | `images/fine-art/garden/gd-tangerine-whole.jpg` | Google Photos (PXL_20241016_021153570.jpg) |
| `images/my-google-photos/gd-tomato-sky.jpg` | `images/fine-art/garden/gd-tomato-sky.jpg` | Google Photos (PXL_20260525_193339210.S_0~2.jpg) |
| `images/my-google-photos/gd-tomato-vine.jpg` | `images/fine-art/garden/gd-tomato-vine.jpg` | Google Photos (621992230_18021089873799262_5058246064792473933_n (1).webp) |
| `images/my-google-photos/gd-tomatoes-pair.jpg` | `images/fine-art/garden/gd-tomatoes-pair.jpg` | Google Photos (PXL_20230517_103240848.jpg) |
| `images/my-google-photos/gd-watermelon-slice-small.jpg` | `images/fine-art/garden/gd-watermelon-slice-small.jpg` | Google Photos (PXL_20230622_110602372.jpg) |
| `images/my-google-photos/impossible-vase-marble.jpg` | `images/fine-art/impossible-vase-marble.jpg` | Google Photos (gphotos_direct_urls/impossible-vase-marble-table.jpg) |
| `images/my-google-photos/lamp-fruit-bouquet-dome.jpg` | `images/fine-art/lamp-fruit-bouquet-dome.jpg` | Google Photos (PXL_20241123_235654880.jpg) |
| `images/my-google-photos/lamp-multicolor-orb-pendant.jpg` | `images/fine-art/lamp-multicolor-orb-pendant.jpg` | Google Photos (PXL_20240416_225429314.MP.jpg) |
| `images/my-google-photos/lamp-pastel-star.jpg` | `images/fine-art/lamp-pastel-star.jpg` | Google Photos (beaded_lamps/lamp-pastel-star-clean.jpg) |
| `images/my-google-photos/lamp-rainbow-double-y.jpg` | `images/fine-art/lamp-rainbow-double-y.jpg` | Google Photos (PXL_20240619_223351729.jpg) |
| `images/my-google-photos/lamp-strawberry-ceiling.jpg` | `images/fine-art/lamp-strawberry-ceiling.jpg` | Google Photos (PXL_20240115_192119304.jpg) |
| `images/my-google-photos/lamp-white-spotted-orb.jpg` | `images/fine-art/lamp-white-spotted-orb.jpg` | Google Photos (PXL_20240114_204737043.jpg) |
| `images/my-google-photos/lamp-window-banner.jpg` | `images/fine-art/lamp-window-banner.jpg` | Google Photos (album_lamps.json / l_036_window_shop.jpg) |
| `images/my-google-photos/lmaoooo.jpg` | `images/earrings/lmaoooo.jpg` | Google Photos (gphotos_direct_urls/lmaooo-earring-fullres-fixed-exposure.jpg) |
| `images/my-google-photos/noooooooo-letterpress.jpg` | `images/fine-art/noooooooo-letterpress.jpg` | Google Photos (PXL_20260516_210811447.S_0.jpg) |
| `images/my-google-photos/quilt-5.jpg` | `images/fine-art/quilt-5.jpg` | Google Photos (PXL_20261017_234319632.jpg) |
| `images/my-google-photos/rhombic-pink-orange-yellow.jpg` | `images/fine-art/rhombic-pink-orange-yellow.jpg` | Google Photos (IMG_20240215_074917_725.webp) |
| `images/my-google-photos/uc-sushi.jpg` | `images/fine-art/garden/uc-sushi.jpg` | Google Photos (PXL_20251023_132851012.jpg, orientation-normalized) |
| `images/my-google-photos/uc-taco-skyline.jpg` | `images/fine-art/garden/uc-taco-skyline.jpg` | Google Photos (PXL_20251212_182248591.jpg) |
| `images/my-google-photos/uc-taco.jpg` | `images/fine-art/garden/uc-taco.jpg` | Google Photos (PXL_20251212_182222919.jpg, orientation-normalized) |

### My Chat Uploads (6)

| New path | Previous path | Origin |
| --- | --- | --- |
| `images/my-chat-uploads/donut.jpg` | `images/fine-art/donut.jpg` | Direct chat upload (media_1798236425356_d5a61f9a.jpg) |
| `images/my-chat-uploads/fried-egg-double.jpg` | `images/fine-art/fried-egg-double.jpg` | Direct chat upload (media_1798236425194_9a29edaf.jpg) |
| `images/my-chat-uploads/pizza-anchovy.jpg` | `images/fine-art/pizza-anchovy.jpg` | Direct chat upload (media_1798236355781_980aa342.jpg) |
| `images/my-chat-uploads/pizza-hawaiian.jpg` | `images/fine-art/pizza-hawaiian.jpg` | Direct chat upload (media_1798236355822_aa207f9f.jpg) |
| `images/my-chat-uploads/stone-bodega-coffee-coasters.jpg` | `images/shop/stone-bodega-coffee-coasters.jpg` | Direct chat upload (media_1798238631893_d18d7a00.jpg) |
| `images/my-chat-uploads/with-apologies-to-duchamp.jpg` | `images/shop/with-apologies-to-duchamp.jpg` | Direct chat upload (media_1798238625695_a0bfab81.jpg, trimmed) |

### Earlier Build — AI Light Switch Renders (23)

| New path | Previous path | Origin |
| --- | --- | --- |
| `images/earlier-build/plates-ai/AppleCore_1Gang_Decora.jpg` | `images/plates_ai/AppleCore_1Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/BreadLoaf_1Gang_Decora.jpg` | `images/plates_ai/BreadLoaf_1Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/ChocoVanillaSoftServe_1Gang_Decora.jpg` | `images/plates_ai/ChocoVanillaSoftServe_1Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/DoubleCherry_2Gang_Decora.jpg` | `images/plates_ai/DoubleCherry_2Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/Drumstick_1Gang_Decora.jpg` | `images/plates_ai/Drumstick_1Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/EmperorPenguin_1Gang_Rocker.jpg` | `images/plates_ai/EmperorPenguin_1Gang_Rocker.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/FluffyWhiteSheep_2Gang_DecoraCombo.jpg` | `images/plates_ai/FluffyWhiteSheep_2Gang_DecoraCombo.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/HalfPeeledBanana_1Gang_Rocker.jpg` | `images/plates_ai/HalfPeeledBanana_1Gang_Rocker.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/HatchingChick_1Gang_Decora.jpg` | `images/plates_ai/HatchingChick_1Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/Pear_1Gang_Duplex.jpg` | `images/plates_ai/Pear_1Gang_Duplex.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/Pencil_1Gang_Decora.jpg` | `images/plates_ai/Pencil_1Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/PinkHeart_1Gang_Decora.jpg` | `images/plates_ai/PinkHeart_1Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/PopChicken_1Gang_Decora.jpg` | `images/plates_ai/PopChicken_1Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/PurpleGrapes_1Gang_Duplex.jpg` | `images/plates_ai/PurpleGrapes_1Gang_Duplex.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/Shark_1Gang_Decora.jpg` | `images/plates_ai/Shark_1Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/SittingPig_1Gang_Decora.jpg` | `images/plates_ai/SittingPig_1Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/Snail_1Gang_Decora.jpg` | `images/plates_ai/Snail_1Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/SweetCorn_1Gang_Duplex.jpg` | `images/plates_ai/SweetCorn_1Gang_Duplex.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/Toadstool_1Gang_Duplex.jpg` | `images/plates_ai/Toadstool_1Gang_Duplex.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/TripleCherries_3Gang_Decora.jpg` | `images/plates_ai/TripleCherries_3Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/Watermelon_3Gang_Decora.jpg` | `images/plates_ai/Watermelon_3Gang_Decora.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/switches-lede-apple.jpg` | `images/plates_ai/switches-lede-apple.jpg` | AI-generated light switch render (from earlier capsule build) |
| `images/earlier-build/plates-ai/switches-lede-apple.png` | `images/plates_ai/switches-lede-apple.png` | AI-generated light switch render (from earlier capsule build) |

### Earlier Build — Mobile Renders & Videos (8)

| New path | Previous path | Origin |
| --- | --- | --- |
| `images/earlier-build/mobiles/concentric-fox.mp4` | `images/mobiles/concentric-fox.mp4` | Studio render / spin video (from earlier capsule build) |
| `images/earlier-build/mobiles/concentric-heart.jpg` | `images/mobiles/concentric-heart.jpg` | Studio render / spin video (from earlier capsule build) |
| `images/earlier-build/mobiles/concentric-quartet-spin.mp4` | `images/mobiles/concentric-quartet-spin.mp4` | Studio render / spin video (from earlier capsule build) |
| `images/earlier-build/mobiles/concentric-quartet-still.jpg` | `images/mobiles/concentric-quartet-still.jpg` | Studio render / spin video (from earlier capsule build) |
| `images/earlier-build/mobiles/heart-fire.jpg` | `images/mobiles/heart-fire.jpg` | Studio render / spin video (from earlier capsule build) |
| `images/earlier-build/mobiles/heart-in-flames.jpg` | `images/mobiles/heart-in-flames.jpg` | Studio render / spin video (from earlier capsule build) |
| `images/earlier-build/mobiles/heart-phoenix.mp4` | `images/mobiles/heart-phoenix.mp4` | Studio render / spin video (from earlier capsule build) |
| `images/earlier-build/mobiles/spider-web.mp4` | `images/mobiles/spider-web.mp4` | Studio render / spin video (from earlier capsule build) |

### Earlier Build — Charm Photos (3)

| New path | Previous path | Origin |
| --- | --- | --- |
| `images/earlier-build/charms/mono-studio.jpg` | `images/charms/mono-studio.jpg` | Charm studio photo (from earlier capsule build) |
| `images/earlier-build/charms/ornament-cracking.jpg` | `images/charms/ornament-cracking.jpg` | Charm studio photo (from earlier capsule build) |
| `images/earlier-build/charms/ornament-dolphin.jpg` | `images/charms/ornament-dolphin.jpg` | Charm studio photo (from earlier capsule build) |

### Earlier Build — Fine Art (94)

| New path | Previous path | Origin |
| --- | --- | --- |
| `images/earlier-build/fine-art/aaf-apple.jpg` | `images/fine-art/aaf-apple.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/aaf-booth.jpg` | `images/fine-art/aaf-booth.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/aaf-corner.jpg` | `images/fine-art/aaf-corner.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/aaf-shelf.jpg` | `images/fine-art/aaf-shelf.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/apple-core-sky.jpg` | `images/fine-art/apple-core-sky.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/apple-core-studio.jpg` | `images/fine-art/apple-core-studio.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/apple-core.jpg` | `images/fine-art/apple-core.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/ascii-city.png` | `images/fine-art/ascii-city.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/ascii-framed.jpg` | `images/fine-art/ascii-framed.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/ascii-hands-lp.png` | `images/fine-art/ascii-hands-lp.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/ascii-landscapes.png` | `images/fine-art/ascii-landscapes.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/ascii-starry.png` | `images/fine-art/ascii-starry.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/avocado-black.jpg` | `images/fine-art/avocado-black.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/avocado.png` | `images/fine-art/avocado.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/bag-wireframe.png` | `images/fine-art/bag-wireframe.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/beaded-quilt-wall.jpg` | `images/fine-art/beaded-quilt-wall.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/champagne.jpg` | `images/fine-art/champagne.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cheeseburger.jpg` | `images/fine-art/cheeseburger.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-01.png` | `images/fine-art/cig-01.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-02.png` | `images/fine-art/cig-02.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-03.png` | `images/fine-art/cig-03.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-04.png` | `images/fine-art/cig-04.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-05.png` | `images/fine-art/cig-05.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-06.png` | `images/fine-art/cig-06.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-07.png` | `images/fine-art/cig-07.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-08.png` | `images/fine-art/cig-08.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-09.png` | `images/fine-art/cig-09.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-10.png` | `images/fine-art/cig-10.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-11.png` | `images/fine-art/cig-11.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-12.jpg` | `images/fine-art/cig-12.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-13.jpg` | `images/fine-art/cig-13.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-14.jpg` | `images/fine-art/cig-14.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/cig-15.jpg` | `images/fine-art/cig-15.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/corndog-sky.jpg` | `images/fine-art/corndog-sky.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/corndog-studio.png` | `images/fine-art/corndog-studio.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/french-fries.jpg` | `images/fine-art/french-fries.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/fried-egg-shelf.jpg` | `images/fine-art/fried-egg-shelf.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/fried-egg.png` | `images/fine-art/fried-egg.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/garden-bar-detail.jpg` | `images/fine-art/garden-bar-detail.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/garden-clean.jpg` | `images/fine-art/garden-clean.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/garden-event-action.jpg` | `images/fine-art/garden-event-action.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/garden-install.jpg` | `images/fine-art/garden-install.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/grapes.jpg` | `images/fine-art/grapes.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/hanging-rainbow-column.png` | `images/fine-art/hanging-rainbow-column.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/hot-sauce.jpg` | `images/fine-art/hot-sauce.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/ice-cream-cone.jpg` | `images/fine-art/ice-cream-cone.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/impossible-vase.jpg` | `images/fine-art/impossible-vase.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/k-noid.jpg` | `images/fine-art/k-noid.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/lamp-amber-pink-rosette.jpg` | `images/fine-art/lamp-amber-pink-rosette.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/lamp-patchwork-ceiling.jpg` | `images/fine-art/lamp-patchwork-ceiling.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/lamp-patchwork-pendant.jpg` | `images/fine-art/lamp-patchwork-pendant.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/lamp-teal-table.jpg` | `images/fine-art/lamp-teal-table.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/let-it-run-1.png` | `images/fine-art/let-it-run-1.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/let-it-run-2.png` | `images/fine-art/let-it-run-2.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/let-it-run-3.png` | `images/fine-art/let-it-run-3.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/lir-circles.jpg` | `images/fine-art/lir-circles.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/margarita-detail.jpg` | `images/fine-art/margarita-detail.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/margarita-purple.jpg` | `images/fine-art/margarita-purple.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/margarita.jpg` | `images/fine-art/margarita.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/math-green-ring.jpg` | `images/fine-art/math-green-ring.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/math-orange-knot.jpg` | `images/fine-art/math-orange-knot.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/mimosa.jpg` | `images/fine-art/mimosa.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/mocha-circles-wip.jpg` | `images/fine-art/mocha-circles-wip.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/mocha-graph-pens.jpg` | `images/fine-art/mocha-graph-pens.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/mocha-install-wall.png` | `images/fine-art/mocha-install-wall.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/mocha-quilt-framed-2.png` | `images/fine-art/mocha-quilt-framed-2.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/mocha-sketchbook-spiral.jpg` | `images/fine-art/mocha-sketchbook-spiral.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/mule-gallery-hero.png` | `images/fine-art/mule-gallery-hero.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/orange-soda.jpg` | `images/fine-art/orange-soda.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/pill-green.png` | `images/fine-art/pill-green.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/pill-orange.png` | `images/fine-art/pill-orange.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/pills-sink.jpg` | `images/fine-art/pills-sink.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/pills-trio.jpg` | `images/fine-art/pills-trio.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/pineapple.jpg` | `images/fine-art/pineapple.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/pizza-margherita.jpg` | `images/fine-art/pizza-margherita.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/pizza-pepperoni.jpg` | `images/fine-art/pizza-pepperoni.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/pizza-supreme-detail.jpg` | `images/fine-art/pizza-supreme-detail.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/pizza-supreme.png` | `images/fine-art/pizza-supreme.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/quilt-1.jpg` | `images/fine-art/quilt-1.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/quilt-2-full.png` | `images/fine-art/quilt-2-full.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/quilt-2.jpg` | `images/fine-art/quilt-2.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/quilt-3-full.png` | `images/fine-art/quilt-3-full.png` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/quilt-3-graph.jpg` | `images/fine-art/quilt-3-graph.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/radish.jpg` | `images/fine-art/radish.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/rhombic-bw.jpg` | `images/fine-art/rhombic-bw.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/rhombic-clear.jpg` | `images/fine-art/rhombic-clear.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/show-bodega.jpg` | `images/fine-art/show-bodega.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/strawberry-wee.jpg` | `images/fine-art/strawberry-wee.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/strawberry.jpg` | `images/fine-art/strawberry.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/union-channel-overview.jpg` | `images/fine-art/union-channel-overview.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/wearable-beaded-hat.jpg` | `images/fine-art/wearable-beaded-hat.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/wearable-beaded-tie.jpg` | `images/fine-art/wearable-beaded-tie.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/wine-bottle-green.jpg` | `images/fine-art/wine-bottle-green.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
| `images/earlier-build/fine-art/wine-bottle.jpg` | `images/fine-art/wine-bottle.jpg` | Pre-existing artwork/photo from earlier capsule build (Dec 25 12:48–18:11 UTC; original pre-session source not individually logged) |
