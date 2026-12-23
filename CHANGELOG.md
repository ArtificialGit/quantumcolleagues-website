## 2026-12-23 [C] New Thought: "AI needs more than a good character." (dev only)
- Jonathan, 22 Dec 22:51 UK, asked for a Thought on Anthropic's new constitution for Claude that links it to Bracton and the Human-AI operating model, and at 23:27 UK for an editorial magazine voice. On 23 Dec at 16:18 UK he chose the photograph ("The first image is better"). The page is thoughts/more-than-a-good-character.html, AI Thoughts for SMEs, 23 December 2026.
- It says that Anthropic revised the constitution, because this is version 2 and a January 2026 version came first. The one quotation ("Claude is also not the only safeguard against misuse") and each paraphrase were checked against anthropic.com/constitution on 23 Dec. The page claims no endorsement, says that QuantumColleagues uses Claude in development, and gives no count of Bracton's protections.
- Images (make_thought_character_images.py, made on the Spark from Pexels 6690489 by cottonbro studio): hero 1200 x 675, link preview 1200 x 630, card 540 x 540.
- build_thought_character.py uses the steps of build_thought_care.py with this page's values. The card is first on the Thoughts list, the sitemap has the page, and the home page advert follows it (the one ruled change to index.html). build_thought_hub.py added the feed item, the llms.txt line and the Article block.
- verify_thought_character.py written first: RED 19/71 on the untouched tree at c77996f, then GREEN 71/71. Its overclaim pattern had doubled backslashes on that first run and could not match a word boundary; that was corrected before the build. Five planted faults each turned it RED (an endorsement claim, a changed quotation, the Bracton link moved, an em dash, a certification claim).
- Upkeep: the slug is added to LATER in verify_latest_thought_airr.py and to THUMB in verify_carousel_refresh.py (old copies .2026-12-23_pre_character).
- regress_all.py, a clean clone at c77996f against this tree: 43/65 before, 44/65 after, none from pass to fail. verify_thought_count.py fails one more check (26 to 27), because no Thought page has the visit counter and there is now one more page.
- Checked in headless Chromium at 1280 and 390 wide: no console error, no failed request, no sideways scroll.
- The live site does not have the Thought until Jonathan says Promote. Promote will also publish the 15 December press release headline below, which is still on dev only.
- Live: Jonathan was told that promotion publishes this Thought and the 15 December press release headline together, and he said "Go" at 20:55 UK on 23 December. main moved from 172516a to e02b6ab by fast forward at 20:56 UK, and the page answered 200 at 20:57 UK. Live checks: verify_thought_character.py GREEN 70/70, verify_thought_hub.py 324/324, verify_press_hub.py 191/191 and verify_thought_eight_laws.py 79/79. The hourly ping job tells the search engines at 23 minutes past the hour.

## 2026-12-15 [C] Press release of 15 December: headline changed to "...can take on care's admin" (dev only)
- Jonathan, 15 Dec 18:46 UK, gave a new headline for "Press release and thought and pressat". Asked at 18:51 UK whether it scanned, Claude said it did not and that at 136 characters it broke the 110 character limit of the markup checks, and offered three. At 18:58 UK he chose: "3 for the press release. I agree on the Thought". The headline is now "As the Casey Commission reports, QuantumColleagues shows how AI colleagues can take on care's admin" (99 characters). The Thought keeps its title, "Every hour of paperwork is an hour away from people.", and no Thought file changes in this commit.
- Only the headline changes: the card on press.html, the release page, the press feed item and the llms.txt line. The standfirst, the body, the quote and the notes are as approved at 13:46 UK. The release source was approved again at 19:01 UK against the new text (sha256 e4249d234b40).
- The press channel has no step that amends a published release, so the card's headline was replaced in place and build_press_hub.py and build_thought_hub.py rebuilt the page, the feed and llms.txt.
- verify_care_release_headline.py (scripts/press) written first: RED 1/13 on the tree with the first headline, then GREEN 13/13. It checks that press.html differs from 172516a in that headline only. verify_press_hub.py GREEN 197/197, verify_thought_hub.py GREEN 292/292, verify_thought_care.py GREEN 92/92, home_guard clean.
- regress_all.py, a clean clone at 172516a against this tree (regress_headline_before and regress_headline_after): no verifier fails more checks than before; verify_advisory_consultancy.py went from pass to fail, as it does on any tree ahead of main, and returns at promotion.
- The live site keeps the first headline until Jonathan says Promote.

## 2026-12-15 [C] Press release: As the Casey Commission reports, QuantumColleagues shows how AI colleagues can take on care’s paperwork
- Jonathan approved the text at 2026-12-15 13:46 UK ("13:45 UK: to the press release and the emails to journos. Yes, please proceed.") and gave the release command at 13:46 UK.
- release.py built the card from the approved source (sha256 e0c0f3c52999), and build_press_hub.py and build_thought_hub.py made its page, its feed item, its sitemap line and its llms.txt line. verify_press_hub.py GREEN 197/197.

## 2026-12-15 [C] The green care film on the Thought "Every hour of paperwork is an hour away from people." (dev only)
- Jonathan, 15 Dec 13:07 UK: "Add a video. The green one." thoughts/an-hour-away-from-people.html gains a block between the article and the contact line: the 58 second film (controls, plays inline, loads metadata only, no autoplay because it has a voice, poster, aria-label) and a note with the film's own credits: "The film runs for 58 seconds. Its photograph comes from Pexels, and its screens show a demonstration."
- The note does not say that the voice is synthetic. The eight laws page says so for its film, but at 11:41 UK today Jonathan had the words "Synthetic voiceover" taken off this film, so the page follows that ruling. This difference between the two pages was put to him for his ruling.
- thoughts/an-hour-away-from-people.mp4 is version B (bold green) of the national care film, a web copy of the 1920 x 1080 master he approved at 11:43 UK: 1280 x 720, H.264 High yuv420p, 30 frames a second, AAC, 58.4 s, 14,094,399 bytes, index first, sha256 c36f2eca6a766de0... The video tag sets preload to metadata, which asks the browser to fetch the film itself only when the visitor presses play.
- Route: the film was encoded in the cloud session from the approved master and came up through the GitHub upload page in Jonathan's Chrome, the route this repo uses for .mp4 (19 Oct). One upload there takes under 4 MB from that session, so it came as four parts on a temporary branch (upload/care-film-parts, e1eacae). build_thought_care_film.py joined the parts on the Spark and refused any result without the sha256 of the copy that was built, so nothing was added to the file on the way. The parts are not on dev, and the temporary branch was deleted at 13:18 UK, once the film on dev was read back with the same sha256.
- thoughts/an-hour-away-from-people-video.jpg, the poster, is made on the Spark from the film itself at 5 seconds (the first figure), 1280 x 720.
- verify_thought_care.py extended first (old copy .2026-12-15_pre_film) with 14 checks for the film, the poster and the note: RED 79/92 before the build (13:11 UK), then GREEN 92/92. Five planted faults each turned it RED (autoplay, the synthetic voice wording, no poster, the film above the article, a film 5,875 bytes larger).
- Checked in headless Chromium at 1280 and 390 wide: no console error, no failed request, no sideways scroll, and the video element reports 58.4 s at 1280 x 720. The sound was not checked by ear on the Spark.
- regress_all.py, a clean clone at f80519d against this tree (regress_film_before and regress_film_after): no verifier fails more checks than before. Three scope checks that compare the tree with main went from pass to fail, as they do on any tree that is ahead of main on a page outside their own (verify_advisory_consultancy.py, verify_how_we_grow_briefing.py, verify_how_we_grow_partners.py); they return to GREEN at promotion.
- The live Thought keeps the photograph alone until Jonathan says Promote.
- Live: Jonathan said "Promote" at 13:21 UK on 15 December. main moved from de382c5 to 8f769b6 by fast forward at 13:21 UK, and the film answered on the live site at 13:22 UK with the sha256 of the copy that was built. verify_thought_care.py --live was RED 90/91 on its first run at 13:22 UK (one fetch of the hero photograph failed while the site was publishing) and GREEN 91/91 on the second run at 13:23 UK; verify_thought_hub.py --live GREEN 308/308 and verify_thought_eight_laws.py --live GREEN 79/79. The hourly ping job sent the changed page to IndexNow at 13:23 UK, which accepted it (200).

## 2026-12-15 [C] New Thought: "Every hour of paperwork is an hour away from people." (dev only)
- Jonathan, 15 Dec 11:57 UK: "we should have a new thought on the website related to this care campaign". He read the draft text in the chat, and at 12:01 UK he said "Deploy on Thoughts". The page is thoughts/an-hour-away-from-people.html, filed under Social care, 15 December 2026. Its words are the words of the 15 December care film: the England figures (31.6 billion pounds, 19,000 organisations, 96,000 empty posts), the QuantumColleagues view on secure, local and distributed AI, Admin Core and Bracton, and the Isambard-AI study with the full AIRR acknowledgement and [ST/AIRR/I-A-I/1023]. It links to /admincore.html, the Bracton Thought and the AIRR Thought, and it gives information@quantumcolleagues.org for a briefing.
- The page says "already at work in regulated care" and gives no client name and no client count. It gives no study result. It carries the photograph only. The film is not on the page, because no film file is in this repo yet (no binary crosses from a cloud session).
- verify_thought_care.py written first: RED 20/78 on the untouched tree at 0beaba6 (12:08 UK), then GREEN 78/78 after the build. Six planted faults each turned it RED (an em dash, the Admin Core link removed, "made up" for synthetic, a study result, the acknowledgement reference removed, a client count).
- Images (make_thought_care_images.py, made on the Spark from Pexels 339620, the photograph of the 28 September National Care Service card): hero 1200 x 675, link preview 1200 x 630, card 540 x 540.
- build_thought_care.py: the card is first on the Thoughts list, the sitemap has the page, the home page advert follows it (the one ruled change to index.html), and build_thought_hub.py added its feed item, its llms.txt line and its Article block.
- build_thought_hub.py changed (old copy .2026-12-15_pre_ld_in_place): an Article block already in a page's head is now renewed where it stands. Before, the builder removed it and added it again before </head>, and that moved the block on our-eight-laws-of-ai.html, whose head gained a style tag on 7 Dec. Proof: the old builder changes that page on a clean copy, and the new builder writes nothing. That page is unchanged in this commit.
- Upkeep of older verifiers: the slug is added to LATER in verify_latest_thought_airr.py and to THUMB in verify_carousel_refresh.py. verify_how_we_grow_briefing.py, verify_how_we_grow_partners.py and verify_products_copy_trim.py (old copies .2026-12-15_pre_care_thought) now set a later Thought aside through thought_setaside.py, as the Bracton verifiers do. Four planted stray changes still turn all three RED (home page outside the advert, advert to an older Thought, sitemap, another Thought page).
- Checked in headless Chromium at 1280 and 390 wide: no console error, no failed request, no sideways scroll. The page and the Thoughts list were looked at as pictures.
- regress_all.py, a clean clone at 0beaba6 against this tree (regress_care_before2 and regress_care_after2): 45/64 before, 46/64 after, no verifier went from pass to fail. verify_thought_count.py fails one more check (25 to 26): the visit counter is not set for any Thought page, and the new page adds one more page without it. The other RED verifiers were RED before this change, with the same counts.
- The live site does not have the Thought until Jonathan says Promote. Promote will also publish the 10 December heading change below, which is still on dev only.
- Live: Jonathan was told that promotion publishes this Thought and the 10 December heading change together, and he said "Promote" at 12:29 UK on 15 December. main moved from f9047cb to de382c5 by fast forward at 12:29 UK. The page answered 200 at 12:30 UK, and then verify_thought_care.py --live was GREEN 77/77, verify_thought_hub.py --live 308/308, verify_products_copy_trim.py --live 17/17, verify_local_search.py --live 78/78 and verify_thought_eight_laws.py --live 79/79. ping_after_promote.py sent the 3 changed pages to IndexNow, which accepted them (200), and told the WebSub hub that the feed changed (204).

## 2026-12-10 [C] Home page heading: "from Northampton" removed, metadata kept (dev only)
- Jonathan, 10 Dec 07:04 UK: "Remove the text \"from Northampton\"", "From the homepage", "But keep the metadata". The visible heading in index.html now reads "Artificial Intelligence for UK SMEs". The search title, the description, the social descriptions and the structured data still name Northampton, and the paragraph under the heading still says the company is based in Northampton and works across the UK, so verify_local_search.py stays GREEN.
- verify_products_copy_trim.py extended first (old copy .2026-12-10_pre_h2): RED 24/28 before the edit, then GREEN. Its CHANGELOG checks now find each entry by its heading rather than reading the top entry.
- Set aside by name: make_home_h2_edits.py writes home_h2_edits.json, now the newest layer of local_search_setaside.py (old copy .2026-12-10_pre_h2), so home_guard.py and the pinned scope checks reverse exactly this heading change, all or none. It is a layer of its own because the 9 Dec layer was already on main, and a combined layer did not match main (home_guard went False until it was split).
- The live site keeps the old heading until Jonathan says Promote.
- Live from 12:29 UK on 15 December 2026, on Jonathan's "Promote", with the care campaign Thought (de382c5). The live heading reads "Artificial Intelligence for UK SMEs".

## 2026-12-09 [C] Products & Services subtitle removed, lede trimmed, home tagline cut to one line, home preview title for the UK (dev only)
- Jonathan, 9 Dec 23:13 UK: remove "Two products, one advisory service, a practitioner pack and a Bracton licence, available now. One mission. Each earns the next." That was the whole page-subtitle paragraph under the PRODUCTS & SERVICES title in products.html, so the paragraph is removed and the title now sits directly above the divider.
- Jonathan, 9 Dec 23:14 UK: delete " ignored by traditional AI providers" from the products.html lede. It now reads "Affordable, private, ready-to-use AI for SMEs and organisations." No other page carries that phrase.
- Jonathan, 9 Dec 23:15 UK: remove "Our work funds free post-AI training for every generation." from the home page. It was the second line of the index.html tagline, so the line and the <br> before it are removed and the tagline is now "Automation and agent colleagues for UK SMEs, using secure and local AI." alone.
- Jonathan, 9 Dec 23:22 UK: "AI colleagues in Northampton and the UK" becomes "AI colleagues for the UK". It appeared only in the index.html og:title and twitter:title, the headline on link preview cards, so both now read "AI colleagues for the UK | QuantumColleagues™". The search title, the descriptions and the visible Northampton sentence from the 20 Nov local search ruling are unchanged, and verify_local_search.py stays GREEN.
- verify_products_copy_trim.py written first and extended first for the home page cut: RED 4/14 on the untouched tree, RED 15/20 before the home edit, RED 18/23 before the preview title edit, then GREEN. Its scope checks allow only the cut lines to change on products.html and index.html against abd9a89.
- Set aside by name: make_copy_trim_edits.py writes copy_trim_edits.json, the newest layer of local_search_setaside.py (old copy .2026-12-09_pre_copy_trim). It checks that each pair occurs once and that the pairs applied to abd9a89 give the built pages byte for byte, and refuses otherwise. home_guard.py and the pinned scope checks therefore reverse exactly these cuts, all or none, and any other edit to the two pages still fails.
- verify_landing_simplify.py upkeep (old copy .2026-12-09_pre_tagline_cut): the tagline is now one exact line with no line break, and the cut line must be absent.
- verify_bracton_page.py upkeep (old copy .2026-12-09_pre_subtitle_cut): products.html is read through undo_copy_trim(), which reverses exactly these two cuts from copy_trim_edits.json, all or none, before the Private Office set aside. Its checks are otherwise unchanged.
- verify_how_we_grow_briefing.py and verify_how_we_grow_partners.py upkeep (old copies .2026-12-09_pre_copy_trim): their scope checks set aside products.html and index.html through local_search_changes() only when the files differ from their base by these cuts and nothing else. A stray edit to the home page still turns both RED (27/28 and FAIL).
- Live: Jonathan said "Go" at 23:33 UK and main moved a6de080 to f9047cb, which also published the eight laws film fix. About a minute later verify_products_copy_trim --live GREEN 13/13, verify_local_search --live 78/78, verify_press_hub --live 157/157, verify_thought_hub --live 292/292 and verify_thought_eight_laws --live 79/79.

## 2026-12-09 [C] "Our eight laws of AI": the film opens on the robot slide, not a white page (dev only)
- Jonathan, 9 Dec 11:13 UK: "Please update the video so the thumbnail at the start of the video is the robot not a blank white page". LinkedIn and Instagram take the first frame as the thumbnail, and the film faded in from white over 0.4 s, so frame 0 was blank.
- thoughts/our-eight-laws-of-ai.mp4 rebuilt on the Spark (R-2026-09-22-01): scene 1 in anim_spark.py (old copy .2026-12-09_pre_cover) now starts composed, with the robot photograph, logo and headline in place from frame 0 and no fade from white; the slow zoom and the fade out to scene 2 are unchanged. Scenes 2 to 6 were reused as rendered on 8 Dec, and the voiceover stream was copied unchanged (audio md5 identical before and after). 1080 square, H.264 High yuv420p (tv range), AAC, 43.00 s, 3,106,113 bytes, sha256 a444bd45b783a475... Frames from 6 s onward are identical to the 8 Dec film; at 2 s the mean difference is 1.6 of 255.
- verify_thought_eight_laws.py extended first (old copy .2026-12-09_pre_cover) with three checks: frame 0 under 40% white, frame 0 within a mean difference of 15 of the poster (the robot slide), and 43 seconds long. RED 78/80 on the 8 Dec film (frame 0 100% white, difference 141.1), then GREEN 80/80.
- regress_all.py: the scope checks in verify_how_we_grow_briefing.py and verify_how_we_grow_partners.py went RED on the changed film. They now set aside a refreshed media file of an existing Thought whose page is unchanged (thought_setaside.media_refreshes, old copies .2026-12-09_pre_media_refresh), red-proved by redproof_media_refresh_setaside.py GREEN 5/5 (the film plus a page change, a new media file, or a stray index.html change each stay RED). After that, the one verifier that went from pass to fail is verify_advisory_consultancy.py, whose scope check fails on any tree ahead of main by design and returns to GREEN at promotion. redproof_thought_setaside.py could not run, because its clone /tmp/qcweb-promise no longer exists; that is older than this change.
- The live site keeps the 8 Dec film until Jonathan says Promote.

## 2026-12-08 [C] "Our eight laws of AI": the film and the six page PDF on the Thought
- Jonathan, 8 Dec 12:16 UK: "The video and pdf should be in the Thought so we can link to it and them in first comment". Taken as his go to publish, since the links go in LinkedIn and Instagram first comments.
- thoughts/our-eight-laws-of-ai.html gains a block under the article: the 43 second square film (controls, plays inline, no autoplay because it has a voice, poster, aria-label), a note that its photographs come from Pexels and its voiceover uses a synthetic voice, and a link to the six page PDF.
- Files, all made on the Spark (R-2026-09-22-01): thoughts/our-eight-laws-of-ai.mp4 (1080 square, H.264 High yuv420p and AAC, 43 s, 3,240,542 bytes; frames by anim_spark.py in Playwright with fonts/, encoded with the imageio-ffmpeg binary in /tmp/rwvenv; voiceover is the ElevenLabs take Jonathan approved at 10:11 UK, downloaded on the Spark, sha256 28024ea63ee2df9d...), thoughts/our-eight-laws-of-ai-video.jpg (poster, slide 1) and thoughts/QC_EightLaws_LinkedIn_6pp.pdf (six pages, the carousel slides). The synthetic voice is his one-off exception to content rule 1 (8 Dec 10:10 UK).
- Live from 12:22 UK (main a6de080); verify_thought_eight_laws.py --live GREEN 76/76 at 12:22 UK.
- verify_thought_eight_laws.py extended first (old copy .2026-12-08_pre_media): RED 67/77, then GREEN 77/77. Four planted faults each turned it RED (the synthetic voice note removed, autoplay added, the PDF link broken, the film truncated). regress_all.py: no verifier went from pass to fail. Headless Chromium at 1280 and 390 px: no console error, no sideways scroll, the film loads (43 s).

## 2026-12-07 [C] "Our eight laws of AI" as a Thought (dev only, waits for Jonathan's Promote)
- Jonathan, 7 Dec 13:25 UK: "Let's get the thought out there with our logo on and frame it as you say. Make the post sound as human as possible." The framing he agreed: these are the laws we build to, with Admin Core the one product named and no claim of full compliance. The eight laws are the slide he approved on the design canvas that morning (Care, Control, Truth, Authority, each with a law for the machine and one for those who build it).
- thoughts/our-eight-laws-of-ai.html, "Our eight laws of AI", AI Thoughts for SMEs, 7 December 2026. It opens on Asimov's three laws of 1942, takes Care, Control, Truth and Authority in that order, says "These are the laws we build to", and names Admin Core as where they can be seen at work in the public Bracton wording (drafts and proposes, code checks and holds the limits, a named person decides anything with consequence, when in doubt it stops). It names nothing the Bracton ruling holds back. The text passed the QCAI Humanizer check with no tells. Its card heads the Thoughts list, the sitemap carries it at 2026-12-07, and the home page advert points at it (the one part of index.html the 19 October freeze lets change).
- Images (make_thought_eight_laws_images.py, generated on the Spark, so no binary crossed from a cloud session): the slide with the QuantumColleagues logo (qc_logo_navy.png), 1200 x 675, as the hero with all eight laws and the intro in its alt text; a 1200 x 630 link preview; a 540 x 540 card. Fonts Space Grotesk 600/700 and Inter 400/700 added to scripts/website/fonts from npm @fontsource 5.3.1 (SIL OFL, licences beside them). build_thought_hub.py ran, so the feed, llms.txt and the page's Article block carry it.
- Verifier verify_thought_eight_laws.py, written first: RED 21/66 before the build, GREEN 66/66 after. Six planted faults each turned it RED (an em dash, the Admin Core link removed, a compliance claim, the held back switch off detail, one law changed in the alt text, Care renamed). verify_latest_thought_airr.py and verify_carousel_refresh.py add the new slug, as for each Thought before (old copies .2026-12-07_pre_eight_laws). verify_thought_dhp.py stays GREEN 65/65.
- regress_all.py before (clean worktree at dev HEAD) and after: no verifier went from pass to fail on this tree. verify_thought_ribe.py shows RED 67/70 on the real checkout as it did before this work (its scope checks run only where .git is a folder, so the worktree baseline read GREEN). verify_thought_count.py stays RED as before (it waits for the second GoatCounter site) and now counts one more page without the script.
- Live from 14:10 UK on 7 December 2026, on Jonathan's "Put them both live" (14:09 UK), with the Dumfries House Principles Thought (8dd79b1): main fast forwarded from 7f33e01 to 40f4f5f. verify_thought_eight_laws.py --live GREEN 65/65 and verify_thought_dhp.py --live GREEN 64/64 at 14:11 UK; the home page advert points at the eight laws Thought.

## 2026-12-04 [C] The Dumfries House Principles as a Thought (dev only, waits for Jonathan's Promote)
- Jonathan, 4 Dec 18:28 UK: "This should be a Thought on our website", on the short informal post drafted that afternoon about the Dumfries House Principles on AI, which the King launched at Buckingham Palace that day, and the plain white image of the ten principles in Poppins.
- thoughts/dumfries-house-principles.html, "A force for good, from day one", AI Thoughts for SMEs, 4 December 2026. It opens on the King's words at Bletchley Park in 2023, puts Admin Core first (local hardware, a named person decides anything with consequence), says a CIC owns half the company and that clients buying our AI products funds free post-AI training and Career & Beyond, and backs all ten. It claims no part in drafting, signing or complying with the principles. Its card heads the Thoughts list, the sitemap carries it at 2026-12-04, and the home page advert points at it (the one part of index.html the 19 October freeze lets change).
- Images (make_thought_dhp_images.py, generated on the Spark from fonts/Poppins, so no binary crossed from a cloud session): the ten principles 1200 x 1060 as the hero, with all ten in its alt text; a 1200 x 630 link preview; a 540 x 540 card for the list and advert. build_thought_hub.py ran, so the feed, llms.txt and the page's Article block carry it.
- Verifier verify_thought_dhp.py, written first: RED 19/65 before the build, GREEN 65/65 after. Eight planted faults each turned it RED (an em dash, the Admin Core link, a signatory claim, a principle missing from the alt text, the 2023 date gone, bare "AI training", the card a day early, "local hardware" gone). verify_latest_thought_airr.py and verify_carousel_refresh.py add the new slug, as for each Thought before (old copies .2026-12-04_pre_dhp).
- regress_all.py before and after: verify_thought_hub.py GREEN 262/262, verify_thought_cta.py GREEN 109/109, verify_carousel_refresh.py GREEN 102/102, verify_latest_thought_airr.py 41/41, verify_thought_keep_rules.py GREEN 76/76 and verify_thought_promise.py GREEN 67/67. Four verifiers go from pass to fail on their scope check alone (verify_how_we_grow_briefing.py, verify_how_we_grow_partners.py, verify_private_office_links.py, verify_private_office_page.py): each allows only its own files to differ from its base, so any later work on dev fails it by construction, as with verify_advisory_consultancy.py on 17 Nov. Their page checks pass. verify_thought_count.py stays RED as before (it waits for the second GoatCounter site) and now counts one more page without the script.
- Checked in headless Chromium at 1280 and 390 px on the Spark: no console error, no failed request, no sideways scroll.
- Not live. Going live needs Jonathan's Promote.

## 2026-12-04 [C] How we grow: the partner briefing is "one briefing", not a free one (dev only, waits for Jonathan's Promote)
- Jonathan, 4 Dec 17:07 UK: "I don't give a free briefing, I give one briefing." 17:09 UK: "Yes" to correcting the website.
- how-we-grow.html, Referral partners, The first step: "We give your team a free briefing on Admin Core, at our cost." now reads "We give your team one briefing on Admin Core." The mailto and the rest of the section are unchanged.
- verify_how_we_grow_briefing.py: RED 1/5 before, GREEN 5/5 after. verify_how_we_grow_partners.py now checks for "one briefing" in place of the free briefing (old copy .2026-12-04_pre_onebriefing).

## 2026-12-02 [C] Rules outside the model, page 3: the model "Drafts as authorised", not "Drafts only" (dev only, waits for Jonathan's Promote)
- Jonathan, 2 Dec 07:57 UK: "Drafts only. *as authorised". Routine replies with their sources can go out without a person (content rules, control wording), so "Drafts only" overclaimed. Carousel page 3 and the PDF now say "Drafts as authorised" under "Any model", and the page 3 alt text says the same.
- verify_thought_keep_rules.py checks that page 3 says "drafts as authorised" and that "drafts only" appears nowhere on the page: RED 75/76 before, GREEN 76/76 after. Old copies of the verifier and both builders keep the suffix .2026-12-02_pre_authorised; the carousel builder in the cloud session matches, sha256 65b5f8cf0f9b097e.
- Not changed: the 18 November Bracton Thought's page 3 still says "Drafts only"; that waits for Jonathan.

## 2026-12-02 [C] Rules outside the model: each protection now says what it does and the worry it answers (dev only, waits for Jonathan's Promote)
- Jonathan, 2 Dec 07:50 UK: "those 7 phrases don't carry enough weight for me"; 07:52 UK: "Yes" to pairing each protection with the worry it answers (the worries are in BRACTON_NOV2026.md) in the Thought and on carousel page 3.
- thoughts/rules-outside-the-model.html: the bare list of seven names becomes a list of seven lines, each with the worry in bold and what the protection does in the approved public wording, for example "Can someone trick it? Guarded inputs: nothing reaches the model until our code has cleaned it and checked who sent it." It uses the Bracton Thought's list style (protections-css). Nothing held back is named.
- Carousel page 3 and the PDF: each label in the picture gains a short line on what it does, such as "Checked before the model sees it", and "No direct power" gains "It can't send". The page 3 alt text says the same.
- verify_thought_keep_rules.py (old copy .2026-12-02_pre_worries): checks the seven lines, their order and the list style; RED 72/74 before, GREEN 75/75 after. build_thought_keep_rules.py and make_thought_keep_rules_carousel.py keep copies with the same suffix; the carousel builder in the cloud session matches, sha256 ace857d48d8e98e8.

## 2026-12-02 [C] The rules outside the model PDF made flat, with a real title (dev only, waits for Jonathan's Promote)
- Jonathan, 2 Dec 07:48 UK: "This pdf is struggling" (it would not open properly). Chrome's PDF was valid but carried the title "about:blank" and drew the card shadows and gradients as 20 soft masks and 22 shadings. thoughts/QC_Bracton_KeepTheRulesYours_LinkedIn_3pp.pdf is now built from the three checked page images, one flat image a page, titled "Bracton: keep the rules yours" (460 KB). The pages look the same.
- make_thought_keep_rules_carousel.py (old copy .2026-12-02_pre_flatpdf; the copy in the cloud session matches, sha256 9df08f449e26569a) builds it. verify_thought_keep_rules.py (old copy .2026-12-02_pre_flatpdf) checks the title and that no soft mask or shading is left: RED 71/73 on the old PDF, GREEN 73/73 on the new.

## 2026-12-02 [C] Thought "Keep the rules outside the model, and you can use any model you like" dated 2 December and promoted
- Jonathan, 2 Dec 07:27 UK: "Promote". As told to him at 23:43 UK, the Thought no longer says "today": the dek now says re:Invent was "on 1 December", and the Thought, its card, the sitemap and the feed are dated 2 December 2026, the day it goes live. Nothing else changed.
- verify_thought_keep_rules.py (old copy .2026-12-02_pre_date) gains a check that the body says "on 1 December" and never "today"; RED 66/71 before, GREEN 71/71 after. build_thought_keep_rules.py (old copy .2026-12-02_pre_date) carries the new date and line.

## 2026-12-01 [C] Thought renamed: Keep the rules outside the model, and you can use any model you like (dev only, waits for Jonathan's Promote)
- Jonathan, 1 Dec 23:41 to 23:43 UK, chose the title "Keep the rules outside the model, and you can use any model you like." ("1"), in place of "..., and keep them yours.". The Thought was never live, so it moves to thoughts/rules-outside-the-model.html with its images renamed to match, and the first build's page and images (thoughts/keep-the-rules-yours*) are removed. index.html, thoughts/index.html, sitemap.xml, feed.xml and llms.txt were reset to abc4acc and rebuilt, so nothing points at the old address. Body, carousel and PDF are unchanged (the PDF is re-rendered).
- verify_thought_keep_rules.py (old copy .2026-12-01_pre_rename): new slug and h1, a check that nothing points at the old address, and the list base taken from whichever address was added first. RED 24/70 before the rename, GREEN 70/70 after. build_thought_keep_rules.py (old copy .2026-12-01_pre_rename) takes the new h1. verify_latest_thought_airr.py and verify_carousel_refresh.py list the new address.

## 2026-12-01 [C] Thought: Keep the rules outside the model, and keep them yours (dev only, waits for Jonathan's Promote)
- Jonathan, 1 Dec 23:01 UK: "Let's build a post on Bracton about this, with a three page Carousel, expanding on the last one and its visuals. A thought is a great idea. Let's do that tonight"; 23:03 UK: "And one for Insta too". "This" is AWS re:Invent of 1 Dec 2026: Amazon Ergo (open weights) and AWS Greenlight (in preview), which enforces rules outside the model.
- thoughts/keep-the-rules-yours.html: dated 1 December 2026 under AI Thoughts for SMEs. It agrees with the keynote's message, then asks who owns the rules. It links Amazon's re:Invent briefing, names Admin Core before Bracton, links the Bracton Thought, names the seven protections in their public wording and says "infrastructure you control" as the licence page does. Hero, social and card images come from Pexels 39492347 (Santhosh Kanthala), the photograph of the last Bracton carousel, credited under the hero. Carousel pages 2 and 3 and the three page PDF (QC_Bracton_KeepTheRulesYours_LinkedIn_3pp.pdf) sit under the contact line, as on the Bracton Thought.
- thoughts/index.html (card first), sitemap.xml, index.html (latest thought advert only), and via build_thought_hub.py thoughts/feed.xml, llms.txt and the page's Article block.
- Builders on the Spark: make_thought_keep_rules_carousel.py (imports the Bracton carousel's look, photo, logo and page checks; the copy that rendered the files sent to Jonathan matches, sha256 7ea1431a7d6b0123) and build_thought_keep_rules.py. Verifier first: verify_thought_keep_rules.py RED 21/69 before the build, GREEN 69/69 after.
- Verifier upkeep, each old copy kept with the suffix .2026-12-01_pre_keep_rules: verify_latest_thought_airr.py and verify_carousel_refresh.py list the new Thought as the earlier Thoughts are listed; verify_private_office_links.py and verify_private_office_page.py now ignore the latest thought advert in index.html and set aside the files this Thought owns. A planted stray edit to index.html and a stray file under thoughts/ still turn both RED.
- regress_all before (abc4acc) and after: no verifier went from pass to fail except verify_advisory_consultancy.py, which compares against main by design, and verify_thought_ribe.py, whose git checks are skipped in a worktree; on a full checkout of abc4acc it is already RED 67/70 with the same three failures. verify_thought_count.py fails one more check, because the new page carries no GoatCounter script, like the 22 pages already failing that check on main.

## 2026-12-01 [C] How we grow: the philosophy paragraph names referral partners too
- Jonathan, 1 Dec 15:50 UK: "Tweak that", after he was told the philosophy paragraph still described only associates ("Our associates are self-employed and openly commission based").
- how-we-grow.html: that sentence now reads "Our associates are self-employed and openly commission based, and our referral partners are firms that introduce their own clients under a written referral agreement." Nothing else changed.
- verify_how_we_grow_partners.py gains a check for the sentence (old copy kept as .2026-12-01_pre_philosophy): RED 27/28 on e720cf7, GREEN 28/28 after.

## 2026-12-01 [C] How we grow: a referral partner section, linked from Contact
- Jonathan, 1 Dec 11:50 UK: "Yes" to adding a referral partner section to How we grow, after he asked whether the page mentioned referral partners (it did not, and the five partner emails drafted that morning link to it).
- how-we-grow.html: a new section, id referral-partners, between The rules and Join us. It names the firms (care consultancies, accountants, business advisers, IT providers), four steps in the rule card grid (you name the client, we accept in writing, we do the work, you stay informed), a referral fee or a donation to Quantum Colleagues Training CIC with no figure shown, the written Referral Partner Agreement, and a free briefing with a mailto (subject "Referral partner briefing") and the contact page. The fourth rule card now reads "Associates and partners open doors". The description, og:description and twitter:description mention referral partners. The associate section, form and script are unchanged.
- contact.html: the Work with us box adds "or refer a client as a partner firm", linking how-we-grow.html#referral-partners.
- Built by /opt/qcai/scripts/website/add_referral_partners.py (every swap asserted once). Verifier first: verify_how_we_grow_partners.py RED 7/27 on 6a18856, then GREEN on dev.
- Verifier upkeep: verify_private_office_links.py and verify_private_office_page.py now set aside how-we-grow.html and contact.html in their scope checks, as this change's own verifier owns them (old copies kept with the suffix .2026-12-01_pre_referral); a stray edit to any other file still turns them RED. A planted 10% fee in the new section turns verify_how_we_grow_partners.py RED. regress_all before (6a18856) and after: no verifier went from pass to fail except verify_advisory_consultancy.py, which compares against main by design.

## 2026-12-01 [C] Private Office linked from the landing page and from Products and Services
- Jonathan, 1 Dec 09:49 UK: "put it on the products and services page and a link on the landing page. Reduce font size of those links to make it fit". This lifts the 19 October home page freeze for this change only.
- index.html: a Private Office pill after Products and Services, with a title as the CSR pill has (verify_landing_simplify.py counts only pills without a title, as it did for CSR). The pills are smaller so the four fit on one line on a desktop: 0.58rem (was 0.72), padding 0.48rem 0.58rem, letter spacing 0.06em, gap 0.4rem (a first try at 0.64rem left CSR on a second line). On a phone 0.58rem (was 0.68), two rows of two.
- products.html: a PRIVATE CLIENTS section between LICENSING and IN DEVELOPMENT with one card: a navy emblem tile drawn in SVG, the chip "By invitation", PRIVATE OFFICE, its line, words and tags, and "Explore Private Office". No Northampton or SMEs in the card.
- Built by add_private_office_links.py, which writes its exact edits to private_office_edits.json, now the newest layer of local_search_setaside.py, so home_guard.py and the scope checks reverse exactly this change and any other edit still fails. verify_bracton_page.py reverses the same Products edits before its LICENSING checks (an altered card or a stray edit to the Bracton card still fails it); verify_private_office_page.py compares the home page through the same layers. Old copies kept with the suffix .2026-12-01_pre_private_office or _pre_links.
- Verifier first: verify_private_office_links.py RED (16) on 0cbedac, GREEN on dev; three planted faults each turned it RED. regress_all before and after: no verifier went from pass to fail except verify_advisory_consultancy.py, which compares against main by design.

## 2026-12-01 [C] Private Office: a page for principals and family offices, made from the approved deck
- Jonathan, 1 Dec 09:30 UK: "Create a new page on QC website for Private Office using this deck and make sure there's no mention of Northampton or SMEs"; 09:33 UK: "Put it live if it matches the deck. It has to look luxurious on the website too." The deck is QC_Private_Office_Prospectus_Nov2026, approved 08:51 UK; Northampton and SME were dropped from all UHNW material at 09:08 UK.
- New private-office.html, built by build_private_office_page.py from advisory.html's header, enquiry band, footer and form script (every swap asserted; Advisory's place-name title, description, social tags and both JSON-LD blocks replaced with one Service block). Body in the deck's order and words: a hero over the faces mosaic under a navy tint (Photos: Pexels credit), the four offers on navy medallions (Admin Core first), your office with the Admin Core operating model image and six crew emblems, Bracton's seven protections in a navy band, how it begins, the written commitments, the founder quote and the mission line. Ten fine line emblems from one inline SVG sprite. The enquiry band is navy and posts to information@ with the subject "Private Office enquiry from <name>".
- sitemap.xml gains the page after Bracton. llms.txt gains a Private Office line after Bracton (build_thought_hub.py LLMS_HEAD; the old builder is kept as build_thought_hub.py.2026-12-01_pre_private_office). Products & Services is not changed, so the page is not linked from it yet.
- Verifier first: verify_private_office_page.py RED (4) on 76b036b, GREEN on dev. It checks the deck's 105 pieces of wording and their order, no Northampton, Northamptonshire, SME, small and medium, small business or small organisation anywhere in the file, the emblems, image, navy bands, house rules, enquiry, head, sitemap, llms.txt, the home page freeze and scope. Four planted faults (a Northampton, an SME in alt text, a swapped emblem, a shortened commitment) each turned it RED. regress_all compare before and after recorded in test_results.

## 2026-11-30 [C] Career & Beyond v5.28.0: the everyday digital skills check (Essential Digital Skills Framework)
- Jonathan, 30 Nov 16:48 UK, asked for Career & Beyond to align with the government's Essential Digital Skills Framework (DCMS, published 30 Nov 2026, Open Government Licence v3.0). He gave the release word at 17:11 UK ("Release the beast!").
- New screen s-digital carries all 59 "I can" statements word for word with the framework's ids, grouped Foundation 13, Life 23, Work 12, Being safe 11. Ticks stay on the device (store.edsf); a count per section; clearing needs two taps; free learning links per section; DCMS and OGL v3.0 credit with links. Reached from the Tree menu (not core; menu 19 to 20, Simple still 10), My skills and Second Start. sw cache career-beyond-v5.28.0.
- Wording: the app is "aligned with" or "built on" the framework. The framework has no compliance or accreditation scheme, so neither word is claimed.
- Verifier first: verify_v5280_edsf.js RED 6 on v5.27.0, GREEN on the master and the bundle. Regressions GREEN on the bundle; three verifiers repointed for the 20-item menu and for statement W3, which names "GOV.UK Find a Job" verbatim. Logs in OneDrive build_records/v5.28.0_staged/test_results. Bundle sha256 32380ef5f344d48c, gzip 297,241 bytes.

## 2026-11-24 [C] CHANGELOG: the AI promise Thought's checks on the live site and the new main
- Jonathan approved the text at 13:02 UK ("Approve") and gave the word at 14:38 UK ("Promote"). main moved from 91c63df to f38ea71 by fast forward at 14:39 UK; dev held that one commit and nothing else.
- On the live site: verify_thought_promise.py --live GREEN 66/66, verify_thought_hub.py --live GREEN 244/244 and verify_press_hub.py --live GREEN 157/157, all at 14:40 UK.

## 2026-11-24 [C] Thought: "If your AI makes a promise, you've made it."
- Jonathan, 24 Nov 09:28 and 09:29 UK: "I'd turn this into a thought on the website too" and "This should be a website thought along with a pexel". It follows his LinkedIn post of the same morning on WRAL News's report of 19 November (a tenant in Raleigh, North Carolina, an email from her landlord's AI assistant and an eviction notice), with the lesson for regulated care. Built on dev; it waits for his word on the text and for his Promote.
- thoughts/if-your-ai-makes-a-promise.html, dated 24 November 2026 under Social care, from the-will-is-there.html as the house template. The text stays inside what WRAL reports: it links the report, says "served with an eviction notice" and never "evicted", gives the AI explanation as the tenant's account, and names neither the tenant, the complex nor the assistant. It names three of Bracton's protections in their public wording (written limits, people decide, a full record), links Admin Core before Bracton, and makes no CQC or Regulation claim.
- Photo: Pexels 19949818 by Jaroslav Maléř (licence: Free), credited under the hero in the house figure as on rule-zero.html. Hero 1200 x 675, social card 1200 x 630, list card 540 x 540 (make_thought_promise_images.py).
- The card is first on the Thoughts list, the sitemap has the page, the home page advert follows it (the one ruled change to index.html), and build_thought_hub.py added its feed item, its llms.txt line and its Article block.
- Verifier first: verify_thought_promise.py was RED 24/67 on the untouched tree and is GREEN 67/67. plant_faults_thought_promise.py turns it RED on each of 11 planted faults. verify_thought_hub.py GREEN 232/232, verify_thought_cta.py GREEN 95/95, verify_thoughts.py 42/42.
- Verifier upkeep: a new Thought turned seven older verifiers RED on their scope and "first card" checks. thought_setaside.py now finds Thoughts added since a verifier's base itself and sets a file aside only when the new Thoughts are its whole difference from that base; verify_bracton_around.py, verify_bracton_page.py, verify_thought_bracton_pages.py and verify_thought_gfg.py call it, so the next Thought needs no new set aside there. verify_thought_gfg.py now reads "first, apart from later Thoughts" for the card, the advert and the feed, as its LIST rule already said. verify_carousel_refresh.py and verify_latest_thought_airr.py gained the new Thought by name. redproof_thought_setaside.py is GREEN 17/17 (nine planted stray changes are not set aside), and the five plant_faults scripts of the edited verifiers still catch every fault (9/9, 29/29, 10/10, 13/13, 11/11).
- regress_all.py: 43/55 before and after. verify_advisory_consultancy.py goes from pass to fail on its scope check against origin/main alone, as any work on dev does. verify_thought_count.py fails one more check (21 to 22): the new page has no visit counter, as no Thought page has on this tree.

## 2026-11-20 [C] Question and answer sections on Admin Core and Advisory, and structured data on five bare pages
- Jonathan, 20 Nov 18:56 UK, after a check of how AI assistants see the site: "Do 2 & 3 now on Dev, and promote". Item 2 is a question and answer section with matching markup on admincore.html and advisory.html. Item 3 is structured data on proust.html, mission.html, care-playbook.html, scorecard.html and resources.html.
- The rule that keeps it safe: every answer is made only of sentences that were already on the same page, and verify_ai_answers.py checks each sentence against the page at 0b41f8c. No new claim, no price and no compliance wording was written.
- admincore.html and advisory.html: one section "QUESTIONS WE ARE ASKED" (six questions each) before the end of the page, one style line, and one FAQPage block in the head. Nothing that was there is changed or removed.
- The five bare pages: one structured data line each (Service for Proust, AboutPage for the mission, WebPage for the Care Playbook and the Scorecard, CollectionPage for Resources), named for the page, pointing at the site organisation, with the page's own meta description. Resources carries no description because its meta description has an em dash.
- Builder: add_ai_answers.py, with the text in ai_answers_spec.py. Verifier first: verify_ai_answers.py was RED 53/96 on the untouched tree and is GREEN 96/96; plant_faults_ai_answers.py turns it RED on each of 13 planted faults. verify_local_search.py stays GREEN 78/78.
- Verifier upkeep: local_search_setaside.py now reverses two layers, newest first (ai_answers_edits.json, then local_search_edits.json), each all or none, and its scope helper compares the base with each stage. redproof_local_search_setaside.py is GREEN 11/11. regress_all.py: 42/54 before and after; verify_advisory_consultancy.py goes from pass to fail on its scope check against origin/main alone, as any work on dev does, and nothing fails more checks.
- Seen and not changed, for Jonathan: admincore.html still says "5-50 staff", "2026 PILOT SPACES OPEN" and a reduced founder cohort rate, and it carries em dashes.

## 2026-11-20 [C] The core pages name Northampton and the UK together (on dev, promote to follow on Jonathan's word)
- Jonathan, 20 Nov 13:26 UK, after a search audit found QuantumColleagues in none of four "AI ... Northampton" searches: "Yes, we agree 1 before but it should link to UK and Northampton" and "Yes, just get live". This relaxes the 8 November ruling (no Northampton on the site) for these pages, as the CSR page was on 16 November. The town is named, never a street or a postcode.
- index.html: title "AI colleagues for UK SMEs | Admin Core | Northampton", description, social tags, the What we do heading and its first sentence, and the Organization data (addressLocality Northampton, areaServed Northampton, Northamptonshire, United Kingdom). The landing card and the hero are untouched.
- advisory.html: title "AI consultancy, Northampton and UK | QuantumColleagues™", description, social tags, one sentence at the end of the lede, and the Service areaServed.
- admincore.html: title "Admin Core | AI back office for SMEs | Northampton and UK", a description without the em dash, social tags, one sentence at the end of the lede, and a new Service block built from sentences that are on the page, with no price.
- contact.html: title, description without the em dash, social tags, one sentence in the Call us box, and a ContactPage block.
- llms.txt: one sentence, from LLMS_HEAD in build_thought_hub.py.
- Builder: add_local_search.py, then build_thought_hub.py. Verifier first: verify_local_search.py was RED 36/78 on the untouched tree and is GREEN 78/78; plant_faults_local_search.py turns it RED on each of 17 planted faults.
- Verifier upkeep: local_search_setaside.py reverses exactly this change (all of it or none, read from local_search_edits.json, which is generated from the built tree). home_guard.py, strip_advert() in verify_thought_cbm.py, verify_latest_thought_airr.py and the scope checks of verify_bracton_page.py, verify_bracton_around.py, verify_thought_gfg.py and verify_thought_bracton_pages.py use it; redproof_local_search_setaside.py is GREEN 11/11 (the real change passes, seven stray or partial changes fail). verify_advisory.py and verify_advisory_consultancy.py now expect the new Advisory title and description. Old copies are in /opt/qcai/scripts/backups/2026-11-20_132944.

## 2026-11-20 [C] "Around", not "round": the checks on the live site and the new main
- Jonathan, 20 Nov 11:03 UK: "Promote". Main moved from 04e0d44 to e9eaf02 at 11:03 UK. It carries the change from "round" to "around" in the Bracton copy (e9eaf02) and the two CHANGELOG-only commits before it (003a0b1, 1fa9e1a).
- On the live site at 11:04 UK, verify_bracton_around.py --live is GREEN 21/21, verify_bracton_page.py --live GREEN 79/79, verify_thought_bracton.py --live GREEN 62/62, verify_thought_bracton_pages.py --live GREEN 22/22, verify_thought_gfg.py --live GREEN 32/32 and verify_thought_hub.py --live GREEN 228/228. ping_after_promote.py sent the 5 changed pages to IndexNow, which accepted them (200), told the WebSub hub that the Thoughts feed changed (204), and recorded e9eaf02.
- On a clone of the new main, verify_advisory_consultancy.py is GREEN 15/15 again, and regress_all.py shows 41/52 against 36/52 on the untouched tree (1fa9e1a), with nothing that went from pass to fail and nothing that failed more checks.

## 2026-11-20 [C] Bracton copy says "seven protections around the model", not "round", on the site and on carousel page 2 (on dev, not live)
- Jonathan, 20 Nov 10:43 UK, on seeing the Instagram video of the carousel: "It should be seven protections around the model". The same copy also said "run Bracton round your own AI", "fit Bracton round it" and "fit it round your AI", and those now read "around" too, so the copy is consistent.
- What changed: the Bracton page (what it does, what you get, and the tile's alt text), the Bracton card's alt text on Products and Services, the Bracton Thought (its third paragraph, its licence line, its card line in the head and the alt text of carousel page 2), carousel page 2 and the three page PDF on the Thought, the Thought's card on the Thoughts list, the feed, llms.txt and the forward of the retired Guardrails for growth Thought. Carousel pages 1 and 3 render byte for byte as before. The home page is untouched.
- Builders: make_thought_bracton_carousel.py for page 2 (the copy in the cloud session and the one on the Spark match, sha256 d9a038c3854aa328), build_thought_bracton_v2.py, retire_thought_gfg.py, build_bracton_page.py (which now remakes the LICENSING card when its words change) and build_thought_hub.py.
- Verifier first: verify_bracton_around.py sweeps every page, feed and text file and all three pages of the PDF for "round" where it means "around", checks "seven protections around the model" where "round" stood, and checks the scope against 1fa9e1a. It was RED 4/20 on the untouched tree and is GREEN 20/20 here, and plant_faults_bracton_around.py caught 9 of 9. Upkeep: verify_bracton_page.py, verify_thought_bracton.py and verify_thought_bracton_pages.py expect the new words (the last now also reads page 2 of the PDF), verify_thought_gfg.py maps the new card line back when it compares the list with b48f125, and the older scope checks set the change aside by import. Their planters caught 29 of 29, 11 of 11, 10 of 10 and 13 of 13.
- regress_all.py: 40/52 here against 36/52 on the untouched tree (1fa9e1a). Five verifiers go from fail to pass. verify_advisory_consultancy.py goes from pass to fail on its scope check against origin/main alone, as any work on dev does, and the compare shows no verifier failing more checks than before.

## 2026-11-20 [C] The press release channel, and the press verifiers accept a new release
- Jonathan, 20 Nov 08:47 UK: "let's just build a streamlined automated channel that sends out press releases far and wide on my command". The channel lives on the Spark in /opt/qcai/scripts/press (release.py preview, approve and go). On his command it builds an approved release on dev with publish_release.py (the card straight after the top divider of press.html, then build_press_hub.py and build_thought_hub.py, then verify_press_hub.py GREEN), promotes it by fast forward, checks the live site, pings, and leaves desk drafts in his Drafts through Holly. It refuses whenever other work waits on dev. verify_release_channel.py GREEN 38/38 and redproof_release_channel.py GREEN 7/7. No page of the site changes with this entry.
- Verifier upkeep. verify_press_hub.py gains strip_added_cards() and release_changes(). Its HARM check no longer takes away the divider above a new card unless the card brought one, because the house shape (the 6 Nov release) adds a card straight after the top divider. verify_press_airr.py, verify_bracton_page.py, verify_thought_bracton_pages.py and verify_thought_gfg.py set aside, through those helpers, only what a release added since their base explains. redproof_release_setaside.py GREEN 21/21: all five pass a real new release, and each still fails on an edited old release, a backdated card, a stray divider, a stray edit outside the cards and a stray file in press-releases/. The old files are in /opt/qcai/scripts/backups (2026-11-20_090919 and 2026-11-20_091504).
- regress_all.py on a clone of dev and on the same tree carrying a test release: 40/51 against 39/51. Only verify_advisory_consultancy.py goes from pass to fail, as it does on any tree ahead of main by design, and it was GREEN 15/15 after a test promotion. No verifier fails more checks than before.

## 2026-11-20 [C] Bracton licence page live: the checks on the live site and the new main, and a correction
- Jonathan, 20 Nov 08:59 UK: "Promote". Main moved from 2aab640 to 04e0d44 at 08:59 UK. It carries the Bracton licence page and its listings (e906e02, 04e0d44) and the CHANGELOG line of 11e5955.
- On the live site at 09:00 UK, verify_bracton_page.py --live is GREEN 79/79, verify_thought_bracton.py --live GREEN 62/62, verify_thought_gfg.py --live GREEN 32/32, verify_thought_bracton_pages.py --live GREEN 21/21 and verify_thought_hub.py --live GREEN 228/228. verify_bracton_enquiry_live.py is GREEN 14/14 against the live page, with FormSubmit answered in the browser, so no email went out. ping_after_promote.py sent the 4 changed pages to IndexNow, which accepted them (200), and it recorded 04e0d44.
- On a clone of the new main, verify_advisory_consultancy.py is GREEN 15/15 again and verify_care_playbook.py GREEN 31/31.
- A correction to the entry for e906e02. Its regress line said that only verify_advisory_consultancy.py went from pass to fail. That was true of the verdicts, but verify_products_packs.py, which already failed on an older Resources check, failed one more check as well. It read the Products main row up to IN DEVELOPMENT, so it counted the new Bracton card as a fifth card in the row, and the change went live with that verifier at 39/41 instead of 40/41. The page is right, because Bracton sits in its own LICENSING section by design. Verifier upkeep: verify_products_packs.py now ends the main row at LICENSING or IN DEVELOPMENT, whichever comes first. It is back at 40/41 on a clone of the new main, failing only its older Resources check, and a fifth card planted in the row still turns it to 39/41. regress_all.py --compare now also flags a verifier that fails more checks than before, read from the count in its summary line, and it flags this case on the logs of this morning.
- regress_all.py on a clone of the new main with that upkeep: 40/51, against 39/50 on the untouched tree (11e5955). The compare shows nothing that went from pass to fail and nothing that failed more checks.

## 2026-11-20 [C] Bracton page: the Admin Core link in the house colour, and the tile's first sentence on two balanced lines (on dev, not live)
- Seen in the phone previews before they went to Jonathan. The Admin Core link in the page's last section showed in the browser's default blue, because the house service page leaves links in its columns unstyled. bracton.html now gives them the deep teal #1F6B53 that the house uses for text links on light backgrounds (build_bracton_page.py). On bracton-tile.jpg the first sentence left "models." alone on its second line, and it is now balanced over its two lines (make_bracton_page_images.py). bracton-social.jpg renders byte for byte as before.
- verify_bracton_page.py gains a check for the link colour and is GREEN 87/87, and plant_faults_bracton_page.py caught 29 of 29 with the new fault included.
- Verifier upkeep: verify_care_playbook.py checked that the top CHANGELOG entry named the Playbook, which any later entry breaks (the entry for e906e02 did). It now checks that the heading of an entry names the Playbook page, and it is GREEN 31/31 here; plant_faults_care_playbook_copy.py caught 7 of 7.

## 2026-11-20 [C] Bracton gets its own page, licensed with implementation support, and is listed on Products, Admin Core, the Bracton Thought, llms.txt and the sitemap (on dev, not live)
- Jonathan, 19 Nov 10:07 UK: license Bracton with implementation support, and "The page should be all about that on the website." At 23:09 UK: "I think Bracton needs to be independent to but complementary too Admin Core. It should be stand alone". On 20 Nov at 08:07 UK he approved the page text: "Go. It's doable platform work". Promotion waits for his "Promote".
- bracton.html (new) carries the approved text word for word: the eyebrow, the headline "Keep your AI's rules when the model changes.", the lede and four sections (what it does, what you get, who it's for, on its own or with Admin Core), then the enquiry band "Talk to us about a licence." Its head, header, faces ribbon, enquiry form, footer and script come from advisory.html with every swap asserted. The form sends to information@ through FormSubmit with the subject "Bracton licence enquiry from <name>" and falls back to a mailto link. There is no price and nothing on the inner workings (option 3 of 18 Nov). Built by build_bracton_page.py.
- bracton-tile.jpg (1080 x 1080) and bracton-social.jpg (1200 x 630, the link preview) are drawn on the Spark by make_bracton_page_images.py with the Bracton logo of 18 Nov, so no binary crossed from a cloud session.
- products.html gains a LICENSING section between the Available now row and IN DEVELOPMENT, with one Bracton card, a Bracton Service in its JSON-LD and the right count in its subtitle. The Available now row is byte equal to before, with Admin Core first. admincore.html gains one line after its three blocks: "Admin Core runs inside Bracton, our deterministic safety layer around AI models, which we also license on its own." The Bracton Thought gains "We license Bracton on its own, with support to fit it round your AI. Read about a Bracton licence." before its closing email line (build_thought_bracton_v2.py). llms.txt lists Bracton after Advisory (build_thought_hub.py), and the sitemap gains the page. The home page is untouched (the 19 October freeze).
- Verifier first: verify_bracton_page.py was RED 17/86 on the untouched tree and is GREEN 86/86 here, and plant_faults_bracton_page.py caught 28 of 28. verify_bracton_enquiry_live.py (Playwright, with FormSubmit answered in the browser) is GREEN 14/14 here and RED 12/14 on a copy with the subject broken.
- Verifier upkeep: verify_thought_bracton.py expects the new line and a sixth link (its planter caught 11 of 11). verify_thought_gfg.py and verify_thought_bracton_pages.py set the licence page's files aside in their scope checks, by import from verify_bracton_page.py (their planters caught 13 of 13 and 10 of 10).
- regress_all.py: 39/51 here against 39/50 on the untouched tree (11e5955). verify_bracton_page.py is new and GREEN. verify_advisory_consultancy.py goes from pass to fail on its scope check against origin/main alone, which any work on dev does by construction, and it passes again once main carries this.

## 2026-11-18 [C] Care Playbook page live: the checks on the live site and the new main
- On the live site at 23:38 UK, care-playbook.html and the PDF answer 200, the PDF is the approved v1.1 (sha256 32582e17...3713, 457,821 bytes), and the Resources card links the page. verify_care_playbook_gate_live.py is GREEN 14/14 against the live page, with no email sent. verify_thought_gfg.py --live is GREEN 32/32, verify_thought_bracton.py --live GREEN 62/62 and verify_thought_bracton_pages.py --live GREEN 21/21.
- On a clone of the new main (2aab640), verify_care_playbook.py is GREEN 31/31 and verify_advisory_consultancy.py GREEN 15/15. Nothing is parked any more, so dev and main carry the same site.

## 2026-11-18 [C] Care Playbook page live, with its email gate checked in a browser
- Jonathan, 18 Nov 23:33 UK: "Put care up, e-mail guarded". Main moves to this commit, which puts care-playbook.html (the AI Playbook for Care Operators), its v1.1 PDF in guides/, its Resources card, its sitemap line and its llms.txt line on the live site. The page and the PDF had waited on dev since the morning (4aaa15a, then the restores 2bf07e2, 0803441, 78535e3 and 9734e6c). Against live main (65750a4) this tree differs in those five files and CHANGELOG.md, and nothing else.
- The gate is the house pattern for free guides, as on guide.html. The page asks for an email address, sends it to information@quantumcolleagues.org through FormSubmit, and only then starts the download. If FormSubmit fails, the page says so and offers the PDF by a link, so nobody is left stuck.
- New verifier verify_care_playbook_gate_live.py checks that behaviour in a browser, with FormSubmit and HubSpot answered inside the browser so that no email is sent. On this tree it is GREEN 14/14. No PDF link shows before submitting, an empty or malformed address sends and downloads nothing, a valid one sends one request to information@ with the Playbook subject and the v1.1 label and then downloads the approved PDF (sha256 pinned), and a failed send offers the link. On a copy of the page with the address check removed and the success block shown from the start, it was RED 9/14 on exactly those gate checks. Its name ends in _live, so regress_all.py leaves it out, because it needs Playwright.
- On this tree verify_care_playbook.py GREEN 31/31, and plant_faults_care_playbook_copy.py caught 7 of 7. regress_all.py: 38/50 here against 36/50 on a clone of live main (65750a4). verify_care_playbook.py, verify_thought_bracton_pages.py and verify_thought_gfg.py go from fail to pass. verify_advisory_consultancy.py goes from pass to fail on its scope check, which fails on any tree ahead of main by construction, and it is rechecked on the new main.

## 2026-11-18 [C] Care Playbook page back on dev with its PDF, after the retirement of the Guardrails for growth Thought went live
- The page, its PDF, its Resources card, its sitemap line and its llms.txt line return after the park for the promotion (the reverse of 65750a4), so main carries the retirement alone. The restored tree is byte equal to f534b64 apart from this file. The Playbook still waits for Jonathan's own Promote.
- On this tree verify_care_playbook.py GREEN 31/31, verify_thought_gfg.py GREEN 35/35, verify_thought_bracton.py GREEN 64/64, verify_thought_bracton_pages.py GREEN 24/24 and verify_resource_cta.py GREEN 45/45. verify_advisory_consultancy.py is GREEN 15/15 on a clone of the new main (65750a4).
- On the live site at 22:53 to 22:54 UK, verify_thought_gfg.py --live is GREEN 32/32 and verify_thought_bracton.py --live is GREEN 62/62. A browser that opens the retired link lands on the Bracton Thought. verify_thought_bracton_pages.py --live was RED 19/21 on its first run, because one fetch of thoughts/change-the-model-keep-the-rules-page3.jpg returned data that was not an image. That file did not change in this promotion. Three direct fetches then returned 200 with 124,319 bytes of image/jpeg, byte equal to main, and the rerun at 22:54 UK was GREEN 21/21.

## 2026-11-18 [C] Guardrails for growth Thought retired on the live site: Care Playbook page parked for the promotion
- Jonathan, 18 Nov 18:05 UK: "Kill the one that shouldn't be there", then his choice of the Guardrails one. Main moves to this commit, which carries the retirement (f534b64): the forwarding page, the card, sitemap, feed and llms.txt lines gone, the three images deleted, the home advert back on the Bracton Thought, and the Bracton Thought's Guardrails line and email line. It takes the Care Playbook page, its PDF, its Resources card, its sitemap line and its llms.txt line back off (the reverse of 78535e3), because the Playbook still waits for Jonathan's own Promote. Against live main (b48f125) this tree differs in CHANGELOG.md and the retirement's files, and nothing else.
- On this tree verify_thought_bracton.py is GREEN 64/64. verify_thought_bracton_pages.py is RED 23/24 on its scope check alone, because its base (fc0adc3) carried the Playbook page and Resources card that this park removes, and verify_thought_gfg.py is RED 34/35 on one check alone, its run of verify_thought_bracton_pages.py. Both are rechecked on dev after the restore.
- regress_all.py: 35/50 here against 33/50 on a clone of live main (b48f125). verify_thought_bracton.py, verify_carousel_refresh.py and verify_latest_thought_airr.py go from fail to pass. verify_advisory_consultancy.py goes from pass to fail on its scope check "only advisory.html and CHANGELOG.md differ from origin/main", which fails on any tree ahead of main by construction, and it is rechecked on the new main.

## 2026-11-18 [C] Guardrails for growth Thought retired: its link forwards to the Bracton Thought, which gains its Guardrails line and the email line (on dev, not live)
- Jonathan, 18 Nov 18:05 UK: "There appear to be two versions of the Bracton post on my website. Kill the one that shouldn't be there". The two were the Bracton Thought and "Guardrails for growth start where AI does the work.", whose card carried the same logo. Asked which, he chose to retire the Guardrails one, with its link forwarding to the Bracton Thought. That Thought came from Claude's reading of his 13:19 UK message as a new Thought.
- retire_thought_gfg.py writes thoughts/guardrails-for-growth-where-ai-works.html as a forwarding page (a meta refresh, a canonical and noindex, with the Bracton Thought's Open Graph tags, because GitHub Pages serves no redirects). It takes the card off the Thoughts list and the line off the sitemap, deletes the three images, and points the home page advert at the Bracton Thought, byte equal to the advert of 2bf07e2. build_thought_hub.py then dropped the feed item and the llms.txt line, and build_press_hub.py changed nothing. build_thought_gfg.py and make_thought_gfg_images.py now refuse to run.
- build_thought_bracton_v2.py gives the Bracton Thought two paragraphs. The Guardrails line, from the retired Thought's approved text and linking the committee's report, comes before the closing paragraph, and "Get in touch to find out more." closes the body as an email link to information@quantumcolleagues.org, as Jonathan asked at 14:22 UK.
- Verifier first: verify_thought_gfg.py is rewritten for the retirement, and the live Thought's version is kept beside it. It was RED 15/35 on the untouched tree and is GREEN 35/35 here, and plant_faults_thought_gfg.py, rewritten with it, caught 13 of 13. thought_forward.py recognises a forwarding page only when it carries no article and forwards to another Thought, and verify_thought_cta.py and verify_thought_hub.py now set such a page aside. verify_thought_bracton.py expects the two new paragraphs and five links, and it checks internal link targets apart from the report and email links. It went from RED 60/64 to GREEN 64/64, and plant_faults_thought_bracton.py caught 11 of 11 after upkeep; its first run showed 10 of 11, because one fault still named the old link check. verify_carousel_refresh.py and verify_latest_thought_airr.py lost their entries for the retired card.
- regress_all.py: 38/50 here against 33/50 on the untouched dev tree (78535e3), with the verifiers already updated. verify_thought_gfg.py, verify_thought_bracton.py, verify_thought_bracton_pages.py, verify_carousel_refresh.py and verify_latest_thought_airr.py go from fail to pass, and nothing goes from pass to fail.

## 2026-11-18 [C] Care Playbook page back on dev with its PDF, after the promotion of the Bracton PDF and the Guardrails email line
- The page, its PDF, its Resources card, its sitemap line and its llms.txt line return after the park for the promotion (the reverse of b48f125), so main carries the two changes alone. The restored tree is byte equal to ad4bc76 apart from this file. The Playbook still waits for Jonathan's own Promote.
- On this tree verify_care_playbook.py GREEN 31/31, verify_thought_gfg.py GREEN 66/66, verify_thought_bracton_pages.py GREEN 24/24 and verify_resource_cta.py GREEN 45/45. verify_advisory_consultancy.py is GREEN 15/15 on a clone of the new main (b48f125).
- On the live site at 14:44 UK, verify_thought_gfg.py --live is GREEN 62/62, verify_thought_bracton_pages.py --live is GREEN 21/21 with its four page 1 checks on the live PDF, and verify_thought_bracton.py --live is GREEN 61/61.

## 2026-11-18 [C] Bracton carousel PDF and the Guardrails email line live: Care Playbook page parked for the promotion
- Jonathan, 18 Nov 14:41 UK: "Make sure the website is up to date." Main moves to this commit, which carries the new page 1 of the Bracton carousel PDF (4b81e7e) and the closing "Get in touch to find out more" email link on the Guardrails for growth Thought (ad4bc76). It takes the Care Playbook page, its PDF, its Resources card, its sitemap line and its llms.txt line back off (the reverse of 0803441), because the Playbook still waits for Jonathan's own Promote. Against live main (92506db) this tree differs in CHANGELOG.md, the PDF and one line of the Thought, and nothing else.
- On this tree verify_thought_bracton_pages.py is RED 23/24 on its scope check alone, because its base (fc0adc3) carried the Playbook page and Resources card that this park removes, and its four page 1 checks pass. verify_thought_gfg.py is RED 65/66 on one check alone, its run of verify_thought_bracton_pages.py. The same happened at 12:44 and 13:44 UK, and both are rechecked on dev after the restore.
- regress_all.py: 35/50 here against 36/50 on a clone of live main (92506db). The one change is verify_advisory_consultancy.py, from pass to fail, on its scope check "only advisory.html and CHANGELOG.md differ from origin/main", which fails on any tree ahead of main by construction. It is rechecked on the new main.

## 2026-11-18 [C] Guardrails for growth Thought closes with a "Get in touch to find out more" email link (on dev, not live)
- Jonathan, 18 Nov 14:22 UK: "Make sure the Thought on the website is completed with a "Get in touch to find out more" email link etc." The live Thought already ended with the house contact line, which links the contact page and information@quantumcolleagues.org. The body now closes with one more paragraph above that line, "Get in touch to find out more.", as an email link to information@quantumcolleagues.org in the house link style.
- build_thought_gfg.py carries the new paragraph. The page was rebuilt from it, and build_thought_hub.py then put its Article block back. The rebuilt page differs from the live one by that one line, and build_press_hub.py changed nothing.
- Verifier first: verify_thought_gfg.py now expects eight paragraphs and six links, and it checks that the one email link in the body goes to the house address. It was RED 62/66 on the untouched tree and is GREEN 66/66 here. plant_faults_thought_gfg.py caught 15 of 15, including two new faults: the email link sent to another address, and the email link dropped.
- regress_all.py, with this change and the PDF change below: 38/50 here against 36/50 on the untouched dev tree (0803441), with the verifiers already updated. verify_thought_bracton_pages.py and verify_thought_gfg.py go from fail to pass, and nothing goes from pass to fail.
- Both changes wait for Jonathan's Promote. The Care Playbook page still waits for its own, so the promotion parks it again.

## 2026-11-18 [C] Bracton carousel PDF: page 1 on the 3D model photograph, with the Guardrails for growth line (on dev, not live)
- Jonathan ruled out the photograph of a single person on page 1 at 13:55 UK ("To many pitfalls and social traps"), asked at 14:07 UK for "A 3D model, like an LLM", and chose "C" at 14:14 UK: Pexels photo 39492347 by Santhosh Kanthala, a 3D model as a stack of layers. make_thought_bracton_carousel.py --site rebuilt thoughts/QC_Bracton_LinkedIn_3pp.pdf on the Spark. Page 1 now also carries the line he asked for at 12:58 UK: Bracton complements Guardrails for growth, the AI safety report from the Commons Business, Innovation, Science and Trade Committee. The page 2 and page 3 JPEGs came out byte equal, and no other file changes.
- The builder now asks Pexels for a JPEG of this PNG original (fm=jpg) and refuses anything that is not a JPEG, so its data URL can't mislabel the picture. The guard was seen to refuse the PNG.
- Verifier first: verify_thought_bracton_pages.py gains four page 1 checks: the Guardrails line, one colour picture, the photograph arriving from Pexels, and the picture matching Pexels photo 39492347 by its pixels, against a lossless PNG that the verifier fetches apart from the builder. It was RED 22/24 on the untouched tree, failing on the line and the picture alone, and it is GREEN 24/24 here.
- plant_faults_thought_bracton_pages.py caught 10 of 10, including three new faults that the real builder generates: the PDF of 5560c5b, page 1 on the railway photograph (30832094), and page 1 on the chosen photograph mirrored. Its first run caught 9 of 10, because its "another file changed" fault planted the change in sitemap.xml, which the scope check has set aside since the Guardrails for growth upkeep earlier today. That fault now plants in contact.html and is caught.

## 2026-11-18 [C] Care Playbook page back on dev with its PDF, after the Guardrails for growth promotion
- The page, its PDF, its Resources card, its sitemap line and its llms.txt line return after the park for the promotion (the reverse of 92506db), so main carries the Guardrails for growth Thought alone. The restored tree is byte equal to 50a108f apart from this file. build_press_hub.py and build_thought_hub.py ran and changed nothing. The Playbook still waits for Jonathan's own Promote.
- On this tree verify_care_playbook.py GREEN 31/31, verify_thought_gfg.py GREEN 65/65, verify_thought_bracton_pages.py GREEN 20/20 and verify_resource_cta.py GREEN 45/45.
- On the live site at 13:44 to 13:45 UK, verify_thought_gfg.py --live is GREEN 61/61 and verify_thought_bracton.py --live is GREEN 61/61. verify_thought_bracton_pages.py --live was RED 15/17 on its first run, because one fetch of thoughts/change-the-model-keep-the-rules-page2.jpg returned no image data. Three direct fetches then returned 200 with 126,133 bytes of image/jpeg, a 1080 x 1080 JPEG byte equal to main's copy, and the rerun at 13:45 UK is GREEN 17/17. verify_advisory_consultancy.py is GREEN 15/15 on a clone of the new main.

## 2026-11-18 [C] Guardrails for growth Thought live: Care Playbook page parked for the promotion
- Jonathan, 18 Nov 13:41 UK: "Go on the Thought." Main moves to this commit, which carries the Thought "Guardrails for growth start where AI does the work." (50a108f). It takes the Care Playbook page, its PDF, its Resources card, its sitemap line and its llms.txt line back off (the reverse of 2bf07e2), because the Playbook still waits for Jonathan's own Promote. build_press_hub.py and build_thought_hub.py ran on the parked tree and changed nothing. Against live main (25b539b) only the new Thought's three images and page, and its entries in the Thoughts list, the feed, the sitemap, llms.txt and the home advert, differ.
- On this tree verify_thought_gfg.py is RED 64/65 on one check alone, its run of verify_thought_bracton_pages.py. That verifier fails only its scope check, because its base (fc0adc3) carried the Playbook page and Resources card that this park removes; the same happened at 12:44 UK. The other 64 checks pass, and both are rechecked on dev after the restore.
- regress_all.py: 35/50 here against 36/50 on a clone of live main (25b539b). The one change is verify_advisory_consultancy.py, from pass to fail, on its scope check "only advisory.html and CHANGELOG.md differ from origin/main", which fails on any tree ahead of main by construction; it is rechecked on the new main.

## 2026-11-18 [C] New Thought on dev: "Guardrails for growth start where AI does the work." It waits for Jonathan's Promote
- Jonathan asked at 12:58 UK to make clear that Bracton complements Guardrails for growth, the AI safety report that the Commons Business, Innovation, Science and Trade Committee published that day (Eleventh Report of Session 2026-27, "Guardrails for growth: AI safety and security", HC 689). At 13:19 UK he wrote: "This should be now, if it's not already, a thought on our websit." Claude read that as a new Thought and sent him its text in chat at about 13:21 UK.
- thoughts/guardrails-for-growth-where-ai-works.html is built in the house format from the-will-is-there.html, as the Bracton Thought was, and dated 18 November 2026 under AI Thoughts for SMEs. It has seven paragraphs and five links: the report on publications.parliament.uk (twice), Admin Core, the threshold model Thought and the Bracton Thought. The page says that Bracton complements the report and claims nothing more, and it keeps to option 3 (nothing on freedom levels or the drop back).
- make_thought_gfg_images.py made its hero, social and card images on the Spark with the Bracton logo. Its card is first on the Thoughts list, the home page advert points at it (the one part of index.html that the 19 October freeze lets change), and the sitemap lists it. build_thought_hub.py added its Article block, its feed item and its llms.txt line, and build_press_hub.py changed nothing.
- Verifier first: verify_thought_gfg.py was RED 24/65 on the untouched tree and is GREEN 65/65 on this one, and plant_faults_thought_gfg.py caught 13 of 13 planted faults. Four verifiers assumed that the Bracton Thought was the newest and needed upkeep: verify_latest_thought_airr.py (one more later Thought), verify_thought_bracton.py (its card and feed item now sit above every earlier Thought, rather than first), verify_thought_bracton_pages.py (the new Thought's files, the advert and the sitemap are set aside by name in its scope check) and verify_carousel_refresh.py (the new card's thumbnail). All four are GREEN on this tree and on dev 2bf07e2.
- regress_all.py: 38/50 here against 37/50 on dev 2bf07e2. Only verify_thought_gfg.py changed verdict, from fail to pass.
- The Care Playbook page is still on dev and still waits for its own Promote, so promoting this Thought alone means parking the Playbook again, as at 12:44 UK.

## 2026-11-18 [C] Care Playbook page back on dev with its PDF, after the Bracton promotion
- The page, its PDF, its Resources card, its sitemap line and its llms.txt line return after the park for the Bracton promotion (the reverse of 25b539b), so main carries the Bracton rewrite alone. The restored tree is byte equal to 6a7e594 apart from this file. build_press_hub.py and build_thought_hub.py ran and changed nothing. The Playbook still waits for Jonathan's own Promote.
- On this tree verify_care_playbook.py GREEN 31/31, verify_thought_bracton.py GREEN 63/63, verify_thought_bracton_pages.py GREEN 20/20, verify_press_hub.py GREEN 162/162, verify_thought_hub.py GREEN 217/217 and verify_resource_cta.py GREEN 45/45.
- On the live site at 12:45 UK, verify_thought_bracton.py --live is GREEN 61/61 and verify_thought_bracton_pages.py --live is GREEN 17/17. verify_advisory_consultancy.py is GREEN 15/15 on a clone of the new main.

## 2026-11-18 [C] Bracton rewrite and carousel live: Care Playbook page parked for the promotion
- Jonathan, 18 Nov 12:40 UK: "Go", in answer to "Say Promote and it goes live", on the Bracton rewrite on the seven protections and its carousel pages (5560c5b). Main moves to this commit. It takes the Care Playbook page, its PDF, its Resources card, its sitemap line and its llms.txt line back off (the reverse of 4aaa15a), because the Playbook is complete but still waits for Jonathan's own Promote. build_press_hub.py and build_thought_hub.py ran on the parked tree and changed nothing. Against live main (b5aa68e) only the seven files of the Bracton rewrite differ.
- On this tree verify_thought_bracton.py GREEN 63/63, verify_thought_hub.py GREEN 216/216, verify_press_hub.py GREEN 162/162, verify_resource_cta.py GREEN 38/38, verify_thought_wact.py GREEN 54/54, verify_thoughts.py GREEN, verify_latest_thought_airr.py GREEN 41/41 and verify_carousel_refresh.py GREEN 96/96. verify_thought_bracton_pages.py is RED 19/20 on its scope check alone, because its base (fc0adc3) carried the Playbook page that this park removes. Its other 19 checks pass, and it is rechecked on dev after the restore.
- regress_all.py: 35/49 here against 35/49 on a clone of live main (b5aa68e). verify_thought_bracton.py goes from fail to pass. verify_advisory_consultancy.py goes from pass to fail on its scope check "only advisory.html and CHANGELOG.md differ from origin/main", which fails on any tree ahead of main by construction, and it is rechecked on the new main.

## 2026-11-18 [C] Correction to the Care Playbook PDF entry, and verifier upkeep for the Bracton pages
- The restore entry below first said that regress_all.py showed nothing going from pass to fail. That was wrong. The comparison listed verify_thought_bracton_pages.py, and the commit was pushed before the result was read. Its scope check allows only the Bracton rewrite's files to differ from its base, and the Playbook PDF differs too. Its other 19 checks passed, including verify_thought_bracton.py. The line below now says so.
- Verifier upkeep, as the Bracton work did for verify_press_hub.py this morning: verify_thought_bracton_pages.py now sets aside guides/QC_AI_Playbook_for_Care_Operators_v1.1.pdf by name in its scope check. It is GREEN 20/20 on 5560c5b and on 4aaa15a, and a stray file added to the tree still turns it RED 19/20.
- regress_all.py, rerun: 37/49 here and 36/49 on 5560c5b, and nothing goes from pass to fail (verify_care_playbook.py goes from fail to pass).

## 2026-11-18 [C] Care Playbook page back on dev with its PDF; complete, and waiting for Jonathan's Promote
- guides/QC_AI_Playbook_for_Care_Operators_v1.1.pdf is in, taken from the temporary branch playbook-pdf-v1-1 (4a007e5): 457,821 bytes, sha256 32582e17...3713, the file approved on 18 November. The page, its Resources card, its sitemap line and its llms.txt line return with it (the reverse of 306b67c).
- Built by add_care_playbook.py, add_resource_cta.py, build_press_hub.py and build_thought_hub.py. Against 5560c5b the only change apart from this file is the PDF.
- verify_care_playbook.py GREEN 31/31, the first time this page has been complete. plant_faults_care_playbook_copy.py caught 7/7 planted faults against a clean baseline, including a wrong PDF at the v1.1 path. Served locally from this tree, the page, the PDF (the same sha256) and resources.html all answer 200.
- regress_all.py at first showed verify_thought_bracton_pages.py going from pass to fail, and this commit was pushed before that result was read. See the correction above.
- One revert of this commit parks the whole page, PDF included, if a promotion before Jonathan's Promote for the Playbook needs it parked.

## 2026-11-18 [C] Care Playbook page parked on dev so its PDF rides in one restore commit (no promotion)
- Jonathan signed in to GitHub in Chrome at 12:30 UK, and v1.1 of the Playbook PDF went up through the GitHub upload page into the temporary branch playbook-pdf-v1-1 (4a007e5, 457,821 bytes, sha256 32582e17...3713, the approved file).
- This commit takes the page, its Resources card, its sitemap line and its llms.txt line off dev (the reverse of fc0adc3). The next commit restores all of it with the PDF inside, so a promotion that is not for the Playbook still parks the whole page, PDF included, with one revert. build_press_hub.py and build_thought_hub.py changed nothing on the parked tree.

## 2026-11-18 [C] Bracton Thought rewritten on the seven protections, with a new carousel (on dev, not live)
- Jonathan, 18 Nov 10:34 UK: "This is Bracton. Rewrite everything on this basis", on the seven protections drawn for him at 10:09 UK: guarded inputs, no direct power, checked outputs, written limits, people decide, a full record and safe by default. All seven sit outside the model, so any model fits in the middle. At 09:16 UK he chose option 3 for public copy: the checks in plain words, and nothing on freedom levels or the automatic drop back.
- thoughts/change-the-model-keep-the-rules.html calls Bracton "our deterministic safety layer around AI models", and its body carries the seven protections as a list after the third paragraph. The title, hero, date, links, contact line and carousel block stay. The meta, Open Graph and Twitter descriptions and the card on the Thoughts list carry the new card line, and build_thought_hub.py carried it into the feed, the Article block and llms.txt. build_thought_bracton_v2.py made the edits.
- Carousel pages 2 and 3 are redrawn on the seven protections, with page 2 listing them and page 3 showing them round the model, and they have new alt text. The three page PDF is rebuilt. make_thought_bracton_carousel.py made them on the Spark from the same source as the copies sent to Jonathan.
- verify_thought_bracton.py was rewritten first for the new text and was RED 55/63 on the old page. It is GREEN 63/63 after the build, and plant_faults_thought_bracton.py caught 10/10, including a word changed in the list. verify_thought_bracton_pages.py was RED 17/20 on the old alt text and is GREEN 20/20. Its scope check now also allows the card line, the feed and llms.txt, which the rewrite changes, and its planted faults caught 7/7.
- regress_all.py: 36/49 here against 34/49 on a clone of dev (5e97a16), and nothing goes from pass to fail.
- This waits for Jonathan's Promote. A promotion of other work from dev would carry it too, so park it first unless he has said Promote for it.

## 2026-11-18 [C] Bracton Thought carousel on dev: pages 2 and 3 and the three page PDF (not live)
- Jonathan, 18 Nov 08:39 UK: "I'll then do LinkedIn and Insta posts and I think Carousels work best here, three page. Agree?" At 08:40 UK he added "The Thought too". The carousel follows the house shape of 21 September and the look of "A day with the team". make_thought_bracton_carousel.py made it on the Spark, with the page 1 photograph fetched from Pexels (photo 14596539).
- thoughts/change-the-model-keep-the-rules.html keeps its hero. After the contact line it now carries pages 2 and 3 in the house .pages grid, with alt text that carries each page's words, and a link to the three page PDF, as First steps and People decide do. The head gains the house .pages and .pdf-link rules. The new files are change-the-model-keep-the-rules-page2.jpg and -page3.jpg (1080 x 1080) and QC_Bracton_LinkedIn_3pp.pdf (three pages, 440 KB).
- verify_thought_bracton_pages.py was written first. It was RED 3/16 on the clean tree and is GREEN 20/20 after the build. plant_faults_thought_bracton_pages.py caught 7/7 planted faults. verify_thought_bracton.py stays GREEN 60/60.
- regress_all.py: 36/49 here against 35/49 on a clone of dev (fc0adc3). verify_thought_bracton_pages.py goes from fail to pass, and nothing goes from pass to fail.
- This waits for Jonathan's Promote. A promotion of other work from dev would carry it too, so park it first unless he has said Promote for it.

## 2026-11-18 [C] Care Playbook page back on dev with copy that matches the v1.1 PDF; it still waits for its PDF
- Jonathan, 18 Nov 08:36 UK: "Go". The page no longer says the first thirty days needs no supplier, which the PDF never says (its step 4 has the colleague drafting in shadow). The one rule is now the PDF's own: "People decide. The AI fetches, drafts, collates and reminds. It decides nothing about a resident, a member of staff, a complaint or a pound." The thirty days follows the PDF's five steps, and each sentence of the lede now has a finite verb.
- The download, the fallback link and the FormSubmit asset label name v1.1 (guides/QC_AI_Playbook_for_Care_Operators_v1.1.pdf). v1.1 differs from v1.0 in two places only: step 4 reads "Run in shadow" (it said "for two weeks", which disagreed with ten working days from signed order to live), and the cover says v1.1. The file is not in this commit, because a push from the cloud chat is refused and GitHub is not signed in on Jonathan's Chrome. verify_care_playbook.py pins it by sha256 (32582e17...3713).
- Built by add_care_playbook.py (updated for this copy; it no longer re-adds its 12 Nov CHANGELOG entry when that entry exists), then add_resource_cta.py for the contact line, then build_press_hub.py and build_thought_hub.py. Against c5989e5 only six lines of care-playbook.html and the page's sitemap lastmod change; the Resources card and llms.txt are byte equal.
- verify_care_playbook.py gained seven checks: the "no supplier" claim, the one rule, the lede, the thirty days, other PDF versions, the FormSubmit asset label and the v1.1 sha256. Before any change it was RED 21/30 on 727222b, and here it is RED 29/31 on the two PDF checks alone. plant_faults_care_playbook_copy.py caught 7/7 planted faults.
- regress_all.py: 35/48 here and 35/48 on c5989e5, and nothing goes from pass to fail.
- One revert of this commit parks the whole page, as before.

## 2026-11-18 [C] Care Playbook page parked on dev so its copy fixes ride in one restore commit (no promotion)
- Jonathan, 18 Nov 08:36 UK: "Go", on matching the page to the PDF (no "no supplier" claim, the PDF's one rule, the PDF's thirty days) and on a v1.1 of the PDF that drops "for two weeks" from step 4, so it agrees with ten working days from signed order to live.
- This commit takes the page, its Resources card, its sitemap line and its llms.txt line off dev (the reverse of c5989e5). The next commit restores all of it with the fixes, so a promotion still parks the page by reverting the latest restore commit. The parked tree is byte equal to main (b5aa68e) apart from this file, and build_press_hub.py and build_thought_hub.py changed nothing.

## 2026-11-18 [C] Care Playbook page back on dev, twelfth time
- The page, its Resources card, its sitemap line and its llms.txt line return after the twelfth park (the reverse of b5aa68e), so main carries the Bracton Thought alone. The restored tree is byte equal to 727222b apart from this file. build_press_hub.py and build_thought_hub.py ran and changed nothing. The page still waits for its PDF: verify_care_playbook.py is RED 23/24 on this tree on that one check, as before. verify_thought_bracton.py GREEN 60/60, verify_press_hub.py GREEN 162/162, verify_thought_hub.py GREEN 217/217, verify_resource_cta.py GREEN 45/45.
- On the live site at 08:46 UK, verify_thought_bracton.py --live is GREEN 58/58.

## 2026-11-18 [C] Bracton Thought live: Care Playbook page parked for the promotion
- Jonathan, 18 Nov 08:39 UK: "Promote", on the Bracton Thought (727222b). Main moves to this commit, which takes the Care Playbook page, its Resources card, its sitemap line and its llms.txt line back off (the reverse of 42e6733), so the Thought goes live without the Playbook page, which still waits for its PDF. build_press_hub.py and build_thought_hub.py ran on the parked tree and changed nothing.
- On this tree verify_thought_bracton.py GREEN 60/60, verify_thought_hub.py GREEN 216/216, verify_press_hub.py GREEN 162/162, verify_press_airr.py GREEN 29/29, verify_resource_cta.py GREEN 38/38, verify_social_value.py GREEN 59/59, verify_thought_wact.py GREEN 54/54, verify_thoughts.py GREEN, verify_seo_batch1.py GREEN 103/103, verify_scorecard.py GREEN 47/47, verify_latest_thought_airr.py GREEN 41/41 and verify_carousel_refresh.py GREEN 96/96.
- regress_all.py: 35/48 here against 35/48 on a clone of live main (13631b8). verify_thought_bracton.py goes from fail to pass. One verifier goes from pass to fail: verify_advisory_consultancy.py, on its scope check "only advisory.html and CHANGELOG.md differ from origin/main". That check fails on any tree ahead of main by construction, and its 14 page checks pass. It is rechecked on the new main after the promotion.

## 2026-11-18 [C] Bracton Thought on dev: "Change the model. Keep the rules." (not live)
- Jonathan, 18 Nov 07:55 UK: "Bracton." names the deterministic framework that Admin Core runs inside. At 08:04 UK he said "Go. Let's get this out there" on the draft in the Claude doc "Bracton: the name and a draft Thought" (rev 13). Nothing goes live until he says Promote.
- thoughts/change-the-model-keep-the-rules.html carries the doc's seven paragraphs word for word under AI Thoughts for SMEs, dated 18 November 2026, with links to Rules it cannot bend, the Gated Autonomy page and People decide. It stays at principle level under the open 3 September rule. The card leads the Thoughts list, the home advert follows it, the sitemap carries the page at 2026-11-18, and build_thought_hub.py added the feed item, the Article block and the llms.txt line.
- The images carry the Bracton logo that Jonathan chose on 18 Nov (the solid crown under the bar, as first drawn). make_thought_bracton_images.py made them on the Spark: a 1200 x 675 hero, a 1200 x 630 social card and a 540 x 540 card.
- verify_thought_bracton.py was written first. It was RED 23/60 on the clean tree and is GREEN 60/60 after the build. plant_faults_thought_bracton.py caught 9/9 planted faults, each on its own named check. The first fault run missed one, because the link target check read the expected list and not the page, so that check now reads the page's own links.
- Verifier upkeep for a new Thought: verify_latest_thought_airr.py lists it as a later Thought. verify_press_hub.py compares the home page with the latest thought advert taken out on both sides, since the 6 Nov ruling lets the advert change. verify_carousel_refresh.py has thumbnails for the three newest Thoughts, which also clears its old RED for the 15 and 17 Nov Thoughts. Both edited verifiers are GREEN on a clone of live main too.
- regress_all.py: 35/48 here against 33/47 on the base (42e6733), and nothing goes from pass to fail. verify_thought_count.py stays RED as before, because the visit counting that it checks is not on dev.

## 2026-11-17 [C] Care Playbook page back on dev, eleventh time
- The page, its Resources card, its sitemap line and its llms.txt line return after the eleventh park (the reverse of 13631b8), so main carries the press hub alone. The restored tree is byte equal to a6d75d6 apart from this file. build_press_hub.py and build_thought_hub.py ran and changed nothing. The page still waits for its PDF: verify_care_playbook.py is RED 23/24 on this tree on that one check, as before. verify_press_hub.py GREEN 162/162, verify_thought_hub.py GREEN 202/202, verify_resource_cta.py GREEN 45/45.

## 2026-11-17 [C] Press releases and the feed hub live: Care Playbook page parked for the promotion
- Jonathan, 17 Nov 22:39 UK: "Promote", on the press hub (a6d75d6). Main moves to this commit, which takes the Care Playbook page, its Resources card, its sitemap line and its llms.txt line back off (the reverse of 5900afe), so the press hub goes live without the Playbook page, which still waits for its PDF. build_press_hub.py and build_thought_hub.py ran on the parked tree and changed nothing.
- On this tree verify_press_hub.py GREEN 162/162, verify_thought_hub.py GREEN 201/201, verify_press_airr.py GREEN 29/29, verify_resource_cta.py GREEN 38/38, verify_social_value.py GREEN 59/59, verify_thought_wact.py GREEN 54/54, verify_thoughts.py GREEN, verify_seo_batch1.py GREEN 103/103, verify_scorecard.py GREEN 47/47.
- regress_all.py: 33/47 here against 29/47 on a clone of live main (9092f69). One verifier goes from pass to fail: verify_advisory_consultancy.py, on its scope check "only advisory.html and CHANGELOG.md differ from origin/main". That check fails on any tree ahead of main by construction (it failed on dev at 20:55 UK too), and its 14 page checks pass. It is rechecked on the new main after the promotion.
- A first comparison against a git worktree of 9092f69 also showed verify_thought_ribe.py going from pass to fail. The worktree caused that, not the change: at_base() in that verifier treats a .git file as no repository, so on a worktree it skips its do-no-harm checks and passes vacuously. On a real clone of 9092f69 it is RED 67/70 on the same three checks as here. Logged as a follow-up (PD22, vacuous pass) and not fixed in this promotion.

## 2026-11-17 [C] Press releases join the feed hub: a page and a feed for every release, and a WebSub hub in both feeds (on dev, not live)
- Jonathan, 17 Nov 20:47 UK: "Go", on the plan he was given at 17:16 UK: a page and NewsArticle markup for each press release, a press feed, a WebSub hub line in both feeds and a ping step after each promote, built on dev, with nothing live until he says Promote.
- press-releases/: one page per release card on press.html, four today: airr-isambard-ai, career-beyond-week-one, career-and-beyond and new-uk-ai-company-is-built-to-give-back (the 4 June card has no anchor id, so its page takes its name from its headline). Each page carries the release word for word with the headline as its only h1, the media contact card and the note for journalists, the press page's own style, header and footer, a back link to press.html, its canonical address, Open Graph and Twitter tags (og-image.jpg), a feed link and one NewsArticle block (JSON-LD, id press-ld). Titles, descriptions, tags, feed text and markup turn each spaced dash into a comma; the release text itself is unchanged.
- press-releases/feed.xml: RSS 2.0, one item per release, newest first, naming its own address and the WebSub hub (pubsubhubbub.appspot.com).
- press.html: one feed link straight after the canonical link, and a "Link to this release" line under each card's meta line. Nothing else on the page changes.
- thoughts/feed.xml names the same WebSub hub. llms.txt gains a Press releases section, with headline and date only because the 4 June standfirst still calls Proust the first product, and lists the press feed under Optional. sitemap.xml lists the four pages with their release dates as lastmod.
- Builders: build_press_hub.py, then build_thought_hub.py, which now writes the llms.txt section and the hub line. Run both, in that order, whenever a release is added to press.html.
- Verifier verify_press_hub.py, written first: RED 16/29 before the build, GREEN 162/162 after. Twenty-seven planted faults each turned it RED on the check aimed at them (redproof_press_hub.py, restored by copy and compared byte for byte). verify_thought_hub.py gains "channel names its WebSub hub": RED 201/202 before, GREEN 202/202 after. verify_press_airr.py now takes exactly the hub additions out (strip_press_hub) before its byte comparison with de7e1bc, so any other change to press.html still turns it RED: GREEN 29/29.
- Ping step: ping_after_promote.py on the Spark (scripts/website, not in this repo) sends IndexNow the pages that changed or went since the last ping it recorded, and tells the WebSub hub named inside each changed feed, but only once every changed page and feed is live byte for byte and the key file is served. It records the new main commit only when every leg succeeds, and it refuses with no baseline, with two key files or with a rewritten history. verify_ping_after_promote.py runs it against a throwaway repository and a local capture server: RED 1/20 with no script, GREEN 20/20 with it, and thirteen mutations each turned it RED (redproof_ping_after_promote.py, through the platform mutation harness). The script was drafted in the same sitting as its verifier, so the RED run took the script away rather than coming before it. It is not scheduled yet: its clone, state and cron line go in with the promotion.
- On this tree regress_all.py (new: every non-live verifier, before and after) shows nothing going from pass to fail: 31 of 45 passed before, and the same 31 plus the two new verifiers pass after. verify_care_playbook.py stays RED 23/24 on the missing PDF alone, as before.
- Checked in headless Chromium at 1280 and 390 px on the Spark's server: press.html and three release pages load with no console error, no failed request and no sideways scroll.
- Not live. Going live needs Jonathan's Go, and main must take this work with the Care Playbook page parked, as for every promotion since 7a8a6c3.

## 2026-11-17 [C] Care Playbook page back on dev, tenth time
- The page, its Resources card and its sitemap line return after the tenth park (the diff of b08db06 applied again), so main carries the AIRR public summary Thought alone. build_thought_hub.py ran and changed nothing; llms.txt lists the Playbook on dev. The page still waits for its PDF: verify_care_playbook.py is RED 23/24 on this tree on that one check, as before. verify_thought_wact.py GREEN 54/54, verify_thought_hub.py GREEN 201/201, verify_thoughts.py GREEN and verify_resource_cta.py GREEN 45/45.

## 2026-11-17 [C] AIRR public summary Thought live: Care Playbook page parked for the promotion
- Jonathan, 17 Nov 20:25 UK: "Go", on the AIRR public summary Thought (11e7a95, 5e4b055). Main moves to this commit, which takes the Care Playbook page, its Resources card and its sitemap line back off (the reverse of b08db06), so the Thought goes live without the Playbook page, which still waits for its PDF. build_thought_hub.py ran on the parked tree and changed nothing.
- On this tree verify_thought_wact.py GREEN 54/54, verify_thought_hub.py GREEN 200/200, verify_thought_cta.py GREEN 81/81, verify_thoughts.py GREEN, verify_thought_cbm.py GREEN 54/54, verify_latest_thought_airr.py GREEN 41/41, verify_social_value.py GREEN 59/59, verify_resource_cta.py GREEN 38/38, verify_hero_sovereign.py 18/18, verify_team_compact.py and verify_proust_tenant.py GREEN 10/10, verify_seo_batch1.py 103/103, verify_seo_products.py GREEN 37/37 and verify_scorecard.py GREEN 47/47.

## 2026-11-17 [C] AIRR Thought: the hero keeps its shape (on dev, not live)
- A preview of 11e7a95 showed the public summary squashed sideways on the page: the hero carried width and height attributes, and the house rule .hero-card{width:100%} has no height:auto, so the image kept its 1350px height at about 656px wide. The attributes are gone, as on every other Thought. verify_thought_wact.py gains the check "hero keeps its shape: no fixed height on the image", written first: RED 53/54 on 11e7a95, GREEN 54/54 after the rebuild. verify_thought_hub.py GREEN 201/201, verify_thought_cta.py GREEN 81/81, verify_thoughts.py GREEN, verify_thought_cbm.py GREEN 54/54, verify_latest_thought_airr.py GREEN 41/41, verify_social_value.py GREEN 59/59 and verify_resource_cta.py GREEN 45/45 on this tree.

## 2026-11-17 [C] The AIRR public summary as a Thought (on dev, not live)
- Jonathan, 17 Nov 17:05 UK: "This should probably be a Thought on our website if not already". The 6 November Thought (airr-isambard-ai.html) covers the award only, so this is a new Thought: thoughts/which-ai-can-care-providers-trust.html, "Which AI can care providers trust?", Social care, 17 November 2026. Its card heads the Thoughts list, the sitemap carries it at 2026-11-17, and the home page advert now points at it (the one part of index.html the 19 October freeze lets change). Under the 15 November ruling the website comes first, so the page does not claim LinkedIn came first.
- The body is the short LinkedIn post Jonathan asked for that afternoon, in his voice: the study is up and running on Isambard-AI, the first model ran this week, it runs until February, every person in the data is invented, and the findings will be published here for the whole care sector. It links the 6 November award Thought and carries the AIRR credit word for word as on the graphic. It keeps the public summary's rules: no award value, no model names, no project reference and no node hours.
- The hero is the public summary itself (1080 x 1350), with alt text that carries its content; a 1200 x 630 card of its header and figures is the link preview image, and a 540 x 540 card of the question is the list thumbnail and advert image. make_thought_wact_images.py generated all three on the Spark from the canvas source (AIRR public summary, project/Main.dc.html), with the site's own white logo, so no binary crossed from a cloud session (R-2026-09-22-01 untouched). The hero matches the original PNG to a mean grey difference of 0.93 in 255 on a 27 x 34 signature.
- build_thought_hub.py ran, so thoughts/feed.xml, llms.txt and the page's own Article block carry the new Thought.
- Verifier verify_thought_wact.py, written first: RED 19/53 before the build, GREEN 53/53 after. Seventeen planted faults each turned it or the hub check RED (credit removed, h1 changed, a model name in the body, another hero, award link removed, a figure missing from the alt text, the card a day early, the advert left on the old Thought, an em dash, a wrong card size, a wrong sitemap date, a home page change elsewhere, a LinkedIn claim, the portrait as og:image, and three list faults).
- Verifier maintenance: verify_thought_hub.py's "list body unchanged" check compared the whole list with its base, so any new Thought read as harm. It now sets aside only cards that are new since the base and dated on or after it; an edited, removed or swapped older card, or a new card dated before the base, still turns it RED (four targeted proofs). verify_latest_thought_airr.py adds the new slug to its LATER list, as the two Thoughts before it did.
- On this tree verify_thought_wact.py GREEN 53/53, verify_thought_hub.py GREEN 201/201, verify_thought_cta.py GREEN 81/81, verify_thoughts.py GREEN, verify_thought_cbm.py GREEN 54/54, verify_latest_thought_airr.py GREEN 41/41, verify_social_value.py GREEN 59/59, verify_resource_cta.py GREEN 45/45, verify_hero_sovereign.py 18/18, verify_team_compact.py and verify_proust_tenant.py GREEN 10/10, verify_seo_batch1.py 103/103, verify_seo_products.py GREEN 37/37 and verify_scorecard.py GREEN 47/47.
- Not live. Going live needs Jonathan's Go, and main must take this commit with the Care Playbook page parked, as for every promotion since 7a8a6c3.

## 2026-11-16 [C] Care Playbook page back on dev, ninth time
- The page, its Resources card and its sitemap line return after the ninth park, so main carries the CSR page search setup alone. build_thought_hub.py ran again, so llms.txt lists the Playbook on dev. The page still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf before promotion.

## 2026-11-16 [C] CSR page search setup live: Care Playbook page parked for the promotion
- Jonathan, 16 Nov 16:57 UK: "Go", on the CSR page search setup (a48ec65). Main moves to this commit, which takes the Care Playbook page, its Resources card and its sitemap line back off (the reverse of 7a8a6c3), so the search setup goes live without the Playbook. build_thought_hub.py ran again after the park, so llms.txt does not list the Playbook. The page still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf.
- On this tree verify_social_value.py is GREEN 59/59, verify_resource_cta.py GREEN 38/38, verify_thought_hub.py GREEN 185/185, verify_hero_sovereign.py 18/18, verify_thought_cbm.py GREEN 54/54, verify_latest_thought_airr.py GREEN 41/41, verify_team_compact.py and verify_proust_tenant.py GREEN 10/10, verify_seo_batch1.py 103/103, verify_seo_products.py GREEN 37/37 and verify_scorecard.py GREEN 47/47.

## 2026-11-16 [C] CSR page search setup for "CSR AI UK" and "CSR AI Northampton" (on dev, not live)
- Jonathan, 16 Nov 16:36 UK: "Are all the right seo links and da stuff in the website for CSR AI UK and CSR AI Northampon?"
- social-value.html: the title becomes "CSR and social value through AI | Northampton and UK | QuantumColleagues". The meta description is rewritten to 150 characters, so it fits a search snippet, and names CSR, AI and Northampton. The subtitle adds "Based in Northampton, working across the UK."
- Open Graph and Twitter tags added (og-image.jpg, as on the other pages), so a shared link shows a proper card.
- One JSON-LD graph added: a WebPage, a Service ("CSR and social value through AI") whose provider is the site organisation (#org on the home page), serving Northampton, Northamptonshire and the United Kingdom, with no price; and a breadcrumb Home > CSR and social value. No postal address.
- Builder seo_social_value.py. verify_social_value.py gains seventeen V10 checks, written first: RED 43/59 on 7a8a6c3, GREEN 59/59 on this build. verify_seo_batch1.py 103/103 and verify_seo_products.py GREEN 37/37 unchanged.

## 2026-11-16 [C] Care Playbook page back on dev, eighth time
- The page, its Resources card and its sitemap line return after the eighth park, so main carries the CSR pack email gate alone. build_thought_hub.py ran again, so llms.txt lists the Playbook on dev. The page still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf before promotion.

## 2026-11-16 [C] CSR pack email gate live: Care Playbook page parked for the promotion
- Jonathan, 16 Nov 16:28 UK: "Go", on the CSR pack email gate (9111751, b53eb25). Main moves to this commit, which takes the Care Playbook page, its Resources card and its sitemap line back off (the reverse of f41e1fa), so the gate goes live without the Playbook. build_thought_hub.py ran again after the park, so llms.txt does not list the Playbook. The page still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf.
- On this tree verify_social_value.py is GREEN 42/42, verify_resource_cta.py GREEN 38/38, verify_thought_hub.py GREEN 185/185, verify_hero_sovereign.py 18/18, verify_thought_cbm.py GREEN 54/54, verify_latest_thought_airr.py GREEN 41/41, verify_team_compact.py and verify_proust_tenant.py GREEN 10/10, verify_landing_simplify.py 13/13 and verify_scorecard.py GREEN 47/47.

## 2026-11-16 [C] CSR and social value pack behind an email gate (on dev, not live)
- Jonathan, 16 Nov 16:21 UK: "I think the CSR website download should demand an email address".
- social-value.html: the direct download button becomes the same gate as guide.html. It asks for a first name and a work email (required). On submit the details go to information@quantumcolleagues.org through FormSubmit, the system of record, with a best-effort copy to HubSpot form 4f765d73 carrying pageUri social-value.html, and then the PDF downloads. If the send fails, the page asks the reader to try again or email information@ for the pack, so it offers no direct link that bypasses the gate. The privacy policy is linked from the form.
- The PDF still has a public address in guides/, as the Adopting AI guide does, so the gate is a soft one. The page text stays fully readable for search.
- The home guards in home_guard.py and verify_hero_sovereign.py now also strip the CSR pill from origin/main, which has carried it since f0f5584, so they compare like with like. One extra byte in index.html still turns all six RED.
- Builder gate_social_value.py. verify_social_value.py gains eight V9 gate checks, written first: RED 34/42 on f41e1fa, GREEN 42/42 on this build. Backup of the earlier verifier in test_results.

## 2026-11-16 [C] Care Playbook page back on dev, seventh time
- The page, its Resources card and its sitemap line return after the seventh park, so main carries the CSR and social value page alone. build_thought_hub.py ran again, so llms.txt lists the Playbook on dev. The page still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf before promotion.

## 2026-11-16 [C] CSR and social value page live: Care Playbook page parked for the promotion
- Jonathan, 16 Nov 12:03 UK: "Go", on the CSR and social value page and the CSR pill on the home menu (3a73c20). Main moves to this commit, which takes the Care Playbook page, its Resources card and its sitemap line back off (the reverse of 134bed1), so the CSR page goes live without the Playbook. build_thought_hub.py ran again after the park, so llms.txt does not list the Playbook. The page still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf.
- On this tree verify_social_value.py is GREEN 35/35, verify_thought_hub.py GREEN 185/185, verify_resource_cta.py GREEN 38/38, verify_hero_sovereign.py 18/18, and the other home guards are GREEN. verify_care_playbook.py is RED, as at every park. verify_resources_pics.py is 44/47, against 39/41 on main 6ba4ae2: its fixed card count and its list of agreed photos predate the Scorecard and now this card, so the CSR card's photo (Pexels 3184465) is not yet on the agreed list.

## 2026-11-16 [C] CSR and social value page (Deck C) with a CSR pill on the home menu (on dev, not live)
- Jonathan, 16 Nov 10:08 UK: "I think we need an AI CSR pack discoverable as CSR AI UK or similar on Google searches, with the prices removed, on our QC website." 10:31: "Both is good. Let's have that on the front menu if we can make it fit."
- New page social-value.html, titled "CSR and social value through AI | UK", for partners, providers and organisations. It links the six slide pack guides/QuantumColleagues_CSR_Social_Value_Pack.pdf, which is CSR Deck C: Deck B with the costs slide removed, the wording widened to partners and providers, and a closing slide on the three ways in. No prices, no margin, and no promise of a score.
- The home menu gains a third pill, CSR, beside Products and Services and Free Resources & Apps. Measured in Chromium, the three pills sit on one row at 1280 and 1440 pixels wide; on a phone they wrap as before.
- Impact, Products and Resources link the page, and the sitemap lists it. The page ends with the resource contact line. build_thought_hub.py gains a RESOURCE_LINES entry for the page and ran again, so llms.txt lists it.
- The CSR pill is the third change the home page freeze of 19 Oct allows, on Jonathan's 10:31 instruction. The freeze guards now reverse this exact pill and still require byte equality otherwise: home_guard.py (strip_csr_pill), strip_advert in verify_thought_cbm.py (also used by verify_thought_hub.py) verify_latest_thought_airr.py and verify_hero_sovereign.py. Backups of the four files are in test_results. With one extra byte added to index.html, all seven home guards go RED (hero_sovereign, thought_hub, thought_cbm, latest_thought_airr, carousel_refresh, team_compact, proust_tenant).
- Every other website verifier gives the same verdict as on 134bed1, except verify_cb_logo_pages.py. It was already RED on 134bed1 (22/24) and drops to 20/24 on the same stale diff checks for its own November release (only the expected files change, and the resources.html line and div counts).
- Builder add_social_value.py. Verifier verify_social_value.py written first: RED 14/34 on 134bed1, GREEN 35/35 on this build.

## 2026-11-16 [C] Career & Beyond v5.27.0: every role covers Skills England's six AI foundation skills
- Jonathan, 16 Nov: "Yes please on both and asap" (09:04 UK), "Continue and complete" and "Make it one release" (09:22), "Release" (09:49).
- Every one of the 87 roles now carries tree skills that cover the six skills of Skills England's AI foundation skills for work benchmark (gov.uk, 28 Jan 2026). Before, 47 roles carried none and no role covered all six.
- 34 plainly worded skills added where a branch had nothing (Using AI for everyday tasks, Writing clear instructions for AI, Using simple automation tools, Adjusting AI tool settings, Knowing AI risks and limits, Checking and analysing AI output); 7 existing skills that already covered a benchmark skill widened to their whole branch. Each carries an aib tag with its benchmark ids. Learning packs added for the new skills in the three learning branches. Skills 315 -> 349. sw.js cache career-beyond-v5.27.0.
- Built on the live v5.26.4 master. Verifier verify_v5270.js written first: RED 3 on v5.26.4, GREEN 10/10 on master and bundle; no learning focus option lost. Regressions GREEN (shared, simplemenu, findajob, prod, v5260, fold, standalone, v5253, menu19 legs, verify_cb 30/30, the v5.26.4 logo checks 90/91 with the one release-specific "undo to v5.26.2" check expected to differ).

## 2026-11-15 [C] Care Playbook page back on dev, sixth time
- The page, its Resources card and its sitemap line return after the sixth park, so main carries the Thought hub alone. build_thought_hub.py ran again, so llms.txt lists the Playbook on dev. The page still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf before promotion.

## 2026-11-15 [C] Thought hub live (feed, Article markup, llms.txt, "here first"): Care Playbook page parked for the promotion
- Jonathan, 15 Nov 21:54 UK: "Put live what you can". Main moves to this commit, which takes the Care Playbook page, its Resources card and its sitemap line back off (the reverse of 004b6f1), so changes 2 to 4 of the Thought hub go live without the Playbook. build_thought_hub.py ran again after the park, so llms.txt does not list the Playbook. The page still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf.
- Change 1, counting visits to the Thoughts, is not in this promotion. It waits for the second GoatCounter site.
- Against main f3827af this commit changes only llms.txt, thoughts/feed.xml, the heads of the ten Thoughts, the Thoughts list and this file. On this tree verify_thought_hub.py is GREEN 184/184, verify_thoughts.py is GREEN, verify_thought_cta.py GREEN 74/74, verify_resource_cta.py GREEN 31/31, verify_thought_cbm.py GREEN 54/54 and verify_latest_thought_airr.py GREEN 41/41.

## 2026-11-15 [C] The Thought becomes the hub: feed, Article markup, llms.txt and "here first" (on dev, not live)
- Jonathan, 15 Nov 21:32 UK: "1 is fine. They're all fine. Go for it", on four site changes that make the Thought on quantumcolleagues.org the master copy for every channel. This commit carries changes 2 to 4. Change 1, counting visits to the Thoughts, waits for a second GoatCounter site, because the impact page shows the whole total of the Career & Beyond site as its user count.
- thoughts/feed.xml is an RSS 2.0 feed of every Thought, newest first, built from the Thoughts list. Every Thought page and the list point to it.
- Every Thought page carries one Article block (JSON-LD) in its head, with the headline, date, description, address, image, author (Jonathan Clark) and publisher (QuantumColleagues). Only the page heads change, so readers see no difference.
- /llms.txt describes the site for AI assistants, Admin Core first, with every free resource, every Thought, the About pages and the feed. Its lines follow the pages' own wording, without dashes.
- The Thoughts list now says: "We share one thought about AI most weeks, here first and then on LinkedIn and Instagram." The older Thoughts keep "First published on LinkedIn", because that is true for them.
- build_thought_hub.py makes all of this. It must run again whenever a Thought or a free resource is added, or the Care Playbook page is parked or restored. Verifier verify_thought_hub.py written first: RED 14/62 on 004b6f1, GREEN 185/185 on this build. 16 planted faults each went RED, among them a new Thought or a new resource card that misses the feed, the markup or llms.txt. verify_thoughts.py now calls it.
- Two list checks compared the whole Thoughts page with an older copy, so the new head and intro read as changes to the list: "rest of the list unchanged" in verify_thought_cbm.py and verify_latest_thought_airr.py. Both now compare the cards only, and both still go RED when a card is edited or two cards are swapped. Every other website verifier gives the same verdict as on 004b6f1.
- Checked by eye in Chrome against the Spark's dev server.

## 2026-11-15 [C] Care Playbook page back on dev, fifth time
- The page, its Resources card and its sitemap line return after the fifth park, so main carries the resource contact line and the new Thought alone. The page now carries the contact line too. It still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf before promotion.

## 2026-11-15 [C] Resource contact line and the new Thought live: Care Playbook page parked for the promotion
- Jonathan, 15 Nov 19:35 UK: promote both when ready (approved in advance). Main moves to this commit, which takes the Care Playbook page, its Resources card and its sitemap line back off (the reverse of 2173411), so the contact line on the free resources and the new Thought go live without the Playbook. The page still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf, and it keeps its contact line for when it returns.
- Against main a52a8ce this commit changes only the four live resource pages, the new Thought, the Thoughts list, the sitemap, the home advert and this file. On this tree verify_resource_cta.py is GREEN 31/31 (RED 11/31 on a52a8ce), verify_thought_cbm.py GREEN 54/54, verify_thought_cta.py GREEN 74/74, and verify_thoughts.py and verify_latest_thought_airr.py are GREEN. Every other website verifier gives the same verdict as on a52a8ce.

## 2026-11-15 [C] New Thought: "The will is there. What's often missing is a map." (on dev, not live)
- Jonathan, 15 Nov 19:35 UK: a Thought based on the Career & Beyond and Alan Milburn LinkedIn post, for 16 November, linked to the app. He approved the promotion in advance.
- thoughts/the-will-is-there.html follows the post (drafts_v4) under Careers, dated 16 November 2026. It adds only two facts checked today: the 84% figure comes from the survey in Milburn's review, and his final report is due on Tuesday 17 November. It links the GOV.UK interim report, the app on Google Play and the app in the browser, and the hero card links to the app. The privacy line matches the app's own words. The meta line does not say "First published on LinkedIn", because the post is not out yet.
- The hero is the Career & Beyond social card (cb-social-1200x630-v2.png) and the list thumbnail is the app icon (cb-icon-512.png). Both are used where they are, so no image is copied.
- The card leads the Thoughts list, the sitemap carries the page at lastmod 2026-11-16 (the Thoughts index moves to 2026-11-16 too), and the home page "latest thought" advert points at it. The advert is the one part of index.html that the 19 October freeze lets change. Its sync script would show the new Thought anyway, and the static copy now matches for readers without JavaScript.
- build_thought_cbm.py makes the edits (all or none, and a second run changes nothing). Verifier verify_thought_cbm.py written first: RED 21/54 on ddd3fd5, GREEN 54/54 on this build. 22 planted faults each went RED, and an untouched copy stayed GREEN. verify_thought_cta.py is GREEN 74/74 with the new page, and verify_thoughts.py is GREEN.
- verify_latest_thought_airr.py pinned "AIRR is the first Thought" and the advert's title and thumbnail to AIRR. Those checks now say what they meant: AIRR keeps its place in date order, and the advert follows the first card. The new slug joins its LATER list, as rules-it-cannot-bend did on 8 Nov. It is GREEN 41/41 again, and five planted faults each went RED (backup in scripts/backups).
- verify_care_playbook.py checks that the top entry of this file names the Playbook, so it reads RED 22/24 until the Playbook restore entry is back on top. Its other failure is the missing PDF, as before.
- Checked by eye in Chrome against the Spark's dev server: the Thought, the Thoughts list, the home advert and the five resource pages.

## 2026-11-15 [C] Contact line on every free resource (on dev, not live)
- Jonathan, 15 Nov 19:35 UK: the free resources get the same contact line as the Thoughts, and he approved the promotion in advance.
- The five pages that the Resources cards link (scorecard, guide, care-playbook, gated-autonomy and human-ai-operating-model) now end with the line, just before the footer. add_resource_cta.py makes the edit and takes the line and its style from add_thought_cta.py, so the resources and the Thoughts always match.
- Career & Beyond (career-beyond.html and careers/) is left out. The app stands alone (6 Nov ruling), and its readers look for work, so the line is not for them.
- Each page keeps its own closing line (for example "Questions about your result? Get in touch."), as the Thoughts did, so the new line sits under it.
- Verifier verify_resource_cta.py written first. It discovers the pages from the Resources cards, so a new free resource without the line fails it, and --live checks the live site. RED 13/38 on 2173411, GREEN 38/38 on this build. Eleven planted faults each went RED: the line removed, the line in a comment, other wording, a broken contact link, no mailto, an em dash, a tag after the line, no style, two lines, a new card to a page without the line, and no contact page.
- The other website verifiers match the baseline on 2173411. verify_care_playbook stays RED 23/24 (its PDF), verify_resources_pics RED 44/47, verify_products_packs RED 40/41 and verify_cb_logo_pages RED 31/32, each on the same checks as before. verify_cb_logo_pages pins its list of changed files to 0bb3920, so that list now also names the five pages.

## 2026-11-15 [C] Care Playbook page back on dev, fourth time
- The page, its Resources card and its sitemap line return unchanged after the fourth park, so main carries the Thought contact line alone. It still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf before promotion.

## 2026-11-15 [C] Thought contact line live: Care Playbook page parked for the promotion
- Jonathan, 15 Nov 19:24 UK: "Promote". Main moves to this commit, which takes the Care Playbook page, its Resources card and its sitemap line back off (reverting 422fc4f), so the contact line on every Thought goes live alone. The page still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf.
- Against main 573fe16 this commit changes only the nine Thoughts and this file. verify_thought_cta.py and verify_thoughts.py are GREEN on this tree.

## 2026-11-15 [C] Contact line on every Thought (on dev, not live)
- Jonathan, 15 Nov 18:11 UK: every Thought must give the reader a way to connect with us, worded "If you'd like to talk to us about this, then please contact us here or email us directly at information@quantumcolleagues.org", with "here" linking /contact.html and the address a mailto link.
- All nine Thoughts now carry the line straight after the article body, in a light box with a teal top rule (p.talk-cta, plus one small style block per page). The post text is unchanged, so the five Thoughts that already end with their own invitation keep it.
- Verifier verify_thought_cta.py written first. It discovers the Thoughts from thoughts/ and from the Thoughts index, so a new Thought without the line fails it, and --live checks the live site after promotion. RED 22/67 on d8e4e35 and on 422fc4f, GREEN 67/67 on this build. Six planted faults each went RED, among them a new Thought without the line and the line hidden in a comment. Builder: add_thought_cta.py (all pages or none, idempotent).
- The other Thought verifiers match the baseline, except verify_thought_ribe.py. Its build time checks are pinned to dc2e324: it was already RED 69/70 on the sitemap check, and it is now RED 68/70 because it also asserts that no other Thought has changed since then.
- Checked by eye in Chrome against the Spark's dev server (rule-zero.html and rules-it-cannot-bend.html); the server was stopped afterwards.
- Promotion waits for Jonathan's go. Dev also holds the Care Playbook page, which still waits for its PDF, so it is parked again for the promotion unless the PDF is up by then.

## 2026-11-15 [C] Care Playbook page back on dev, third time
- The page returns unchanged after the third park, so main carries v5.26.4 alone. It still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf before promotion.

## 2026-11-15 [C] Career & Beyond v5.26.4: the branching & logo inside the app
- Jonathan, 15 Nov 17:04 UK: "Agreed", that the app header shows the Career & Beyond logo on its own, with "from QuantumColleagues" small at the foot.
- career-beyond.html: the top bar shows the Career & Beyond logo (inline SVG, white with a light teal branch) in place of qc_logo_topbar.png, and the link keeps its target. Every foot reads "from QuantumColleagues.". The page names cb-icon-192.png as its tab icon and home screen icon. og:image and twitter:image move to cb-social-1200x630-v2.png, a copy of the card, so LinkedIn fetches the new image.
- Built from the OneDrive master: master_v5.26.4.html sha256 8e6051af, and the bundle 7cdd3280 is minify(master) on Mother and the same splice here, byte for byte. gzip -9 is 288,035 (v5.26.2 285,347). sw.js is career-beyond-v5.26.4.
- Verifier verify_cb_v5264.js written first: RED on v5.26.2, GREEN 91/91 on the master and 92/92 on the bundle, mutation RED. A7 gates on the bundle: privacy (verify_v5260 JOBS CV) 38/38 with both PRIVACY checks, LAYOUT 24/24, menu19 legs no fails (SIMPLE repointed, because an SVG logo has no naturalWidth), simplemenu 28/28, v5253_settle 45/45, fold 26/26 in both halves, standalone 9/9 (repointed for the foot label), findajob 6/6, prod 11/11, verify_cb_v5264.py 30/30. Records: OneDrive build_records/v5.26.4_staged.
- Jonathan, 15 Nov 18:12 UK: "1", so the logo keeps its size in the top bar (90 px wide on a 320 px phone, the space the old logo had) and the logo rules get an exception for the app's top bar. Then he chose "Release v5.26.4 now". The Care Playbook page is parked again so it stays off main until its PDF is in guides/, and it goes back on dev in the next commit.

## 2026-11-15 [C] Care Playbook page back on dev again
- The page returns unchanged after the second park, so main carries the logo pages alone. It still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf before promotion.

## 2026-11-15 [C] Career & Beyond logo on the Resources and Mission pages
- Jonathan, 15 Nov 12:05 UK: "Is it on the website?" No page showed the branching & yet. Only the app icons and the link preview card carried it.
- New cb-logo-light.svg at the site root: the light logo with the lettering in outlines, 5.4 KB.
- resources.html: the Career & Beyond card's heading is now the logo, and its copy says 87 real UK jobs instead of 75. The em dash in that line went with the change.
- mission.html: the logo now sits above "Career & Beyond is the first of these".
- Verifier verify_cb_logo_pages.py written first: RED 16/28 on 0bb3920. It includes a headless Chromium check at 390 and 1280 px (cbtools/logo_layout.js).
- The app page header (career-beyond.html) still shows the QuantumColleagues logo. That change goes through the OneDrive master.
- Jonathan, 15 Nov 14:14 UK: "Promote". The Care Playbook page is parked again so it stays off main until its PDF is in guides/, and it goes back on dev in the next commit.

## 2026-11-15 [C] Care Playbook page back on dev
- The page from 0c8970e returns unchanged after the park, so main carries the Career & Beyond logo alone. It still waits for guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf before promotion.

## 2026-11-15 [C] Career & Beyond v5.26.3: the branching & logo on the site
- Jonathan, 15 Nov 11:10 UK: "I like the branching Ampersand", which picks the recommended direction on the Career & Beyond logo board. At 11:16 UK he said: "Let's activate this everywhere".
- cb-icon-192.png and cb-icon-512.png, the app's manifest icons ("any maskable"), now carry the branching & on full bleed navy. Before, they held the QuantumColleagues wordmark on white. The artwork stays inside the maskable safe zone (0.35 of the width, against 0.40).
- cb-social-1200x630.png, the og:image of career-beyond.html, now shows the new logo and the app icon. Its job count moves from 75 to 87, the count the app holds since 8 Nov.
- sw.js CACHE moves to career-beyond-v5.26.3, so installed copies fetch the new files. career-beyond.html and manifest.json do not change.
- The three PNGs were rendered on the Spark from the SVG masters with Playwright Chromium, with Poppins loaded (/tmp/cb_logo_render). The masters are in project doc claude/CB_LOGO_NOV2026.md and in the logo pack career-beyond-logo-2026-11-15.zip.
- Verifier verify_cb_icons_v5263.py written first: RED 19/34 on 0c8970e, GREEN 34/34 after. Mutation (the old 512 icon put back) RED.
- Still to do for "everywhere": the Google Play listing icon (Play Console needs the QuantumColleagues developer account signed in), Android 1.0.3 so the phone icon changes (needs the upload key), and the app's own header, which still shows the QuantumColleagues logo (needs the OneDrive master).
- Jonathan, 15 Nov 11:38 UK, chose to promote the logo only. The Care Playbook page (0c8970e) is parked by a revert so it does not go live before its PDF is in guides/, and it goes back on dev in the next commit.

## 2026-11-12 [C] Resources: the AI Playbook for Care Operators, gated download page (Lane 1 Stage 4)
- Jonathan, 12 Nov 21:46 UK: "Go on all", which covered the Playbook download page offered at 20:02. The 9 November ruling made the Playbook the Stage 4 follow up and the gated download that feeds HubSpot.
- New page care-playbook.html, built by add_care_playbook.py from guide.html's chrome and form pattern: the ten plays listed, the one rule, the vendor questions and the first thirty days, then the same gate as Adopting AI (FormSubmit to information@ as the system of record, subject "Playbook download", best effort HubSpot capture of email and first name on the guide form), then the PDF download. No price, hedged Regulation wording, exact ISO 42001 wording, no em dashes.
- resources.html: a card after the scorecard. sitemap.xml: the page with today's lastmod. The page also points at the scorecard.
- guides/QC_AI_Playbook_for_Care_Operators_v1.0.pdf (444 KB) is NOT in this commit. It goes up by the GitHub upload page when Jonathan is signed in to GitHub in Chrome; the file is in OneDrive Sales\Business Acquisition 2026. Until then the page's download would 404, so this entry must not be promoted to main.
- Verifier verify_care_playbook.py written first: RED 7/24 on 689fa9a; after the build every check passes except "the Playbook PDF is present in guides/", which goes GREEN when the PDF lands.

## 2026-11-12 [C] Products & Services: the Advisory box links to the Safe AI Readiness Scorecard
- Jonathan, 12 Nov 19:38 UK: "I think it leads to a product so it might be on both?" The scorecard stays on Resources (it is free) and now also sits on Products & Services, as a second line under Explore Advisory in the Advisory box, because it leads to the Review. No new tile, no price, no "diagnostic".
- verify_scorecard.py gained two checks for the Products & Services link: RED 46/47 before, GREEN 47/47 after.

## 2026-11-12 [C] Resources: the Safe AI Readiness Scorecard (Lane 2 of the acquisition funnel)
- Jonathan, 12 Nov 14:39 UK: "Don't wait for me on anything you have to build or enhance." Spec: project doc claude/LANE2_SCORECARD_SPEC_NOV2026.md.
- New page scorecard.html, built by add_scorecard.py from guide.html's chrome. Ten questions in three pillars (Data, Control, People), four answers each scored 0 to 3, pillars scaled to ten, three tiers (Exposed 0 to 10, Managed 11 to 20, Ready 21 to 30), a weakest pillar flag at 3 or below, and three next steps from a fixed list of nine. The result renders in the page before any email is asked for; the only network calls sit inside the gate's submit handler. The gate sends the result to information@ by FormSubmit (subject carries tier, total and weakest pillar) with best effort HubSpot capture of email and first name on the existing guide form, then downloads the care or general edition of the two page briefing by organisation type.
- No price, no Review by name, no "diagnostic", no "compliant" or "certified"; the ISO 42001 wording is exact and Cyber Essentials is stated for the whole organisation.
- resources.html: a card after Adopting AI. sitemap.xml: the page with today's lastmod.
- guides/: the two briefing PDFs (care edition 12 Nov, general edition with the price removed 12 Nov), byte for byte the OneDrive copies (md5 51c208cd and 6cfcb241). Jonathan's Chrome was not signed in to GitHub, so they came over the MCP as base64 in md5 checked chunks, not by the upload page.
- Verifier verify_scorecard.py written first: RED 6/25 on d880faa, GREEN 45/45 on 7261674. Scoring is checked by running the page's own qc-score script under node against five fixtures. One fixture expectation was wrong as first written (1,2,1,2,1,2,1,2,1,2 gives pillars 5, 4, 6 and 15 Managed, because 4/9 of ten rounds to 4); corrected in the verifier and noted in the spec.
- Checked by hand in Chrome against the dev clone served from the Spark: the result renders, the bars and three steps show, the gate rejects a bad email, and the download link follows the organisation type. The live FormSubmit and HubSpot calls were not fired from the test page.
- Follow ups for Jonathan: a HubSpot form with tier, total and weakest pillar as fields (the guide form carries email and first name only); the day seven email to the Ready tier by hand or by workflow.

## 2026-11-08 [C] Career & Beyond: the nine Engineers career guides; buy-side footer on all guides
- Jonathan, 8 Nov 22:42 UK: "Yes" to writing the nine missing guides, then "Publish" at 23:02 UK.
- careers/: nine new guides (mechanical engineering technician, engineering maintenance technician, mechanical engineer, electrical engineering technician, electrical engineer, electronics engineer, quality control officer, manufacturing systems engineer, metrologist), in the same layout as the other 78. Entry routes and tasks from the National Careers Service job profiles; pay from ONS ASHE 2022 via LMI for All (SOC 2020 3113, 5223, 2122, 3112, 2123, 2124, 3115, 2125, 5224). Every one of the 87 jobs now has a guide.
- All 78 older guides: the footer said "We sell AI services to businesses"; it now says "Businesses buy AI products from us, and that funds free post-AI training and tools like this." 17 titles now use "an" before a vowel.
- careers/index.html gains an Engineers group and says 87 jobs. sitemap.xml lists the nine pages. resources.html says "every one of the 87 jobs".
- Verifier verify_cb_guides87.py written first: RED 18 on 264a0b0, GREEN 165/165 after. verify_eng_deeplinks.js: each new guide's app link opens its role in v5.26.2, 9/9.

## 2026-11-08 [C] Thoughts: "Rules it cannot bend" (AI Thoughts for SMEs No. 6) with its 10s loop
- Jonathan, 8 Nov: "Let's make our Carousel about LLMS being probabilistic a Thought on our website", then "It's already a post on Linkedin. I want it to be a Thought on our website". Asked about the video, he chose "Yes, add the video".
- New page thoughts/rules-it-cannot-bend.html, built by add_thought_ribe.py from the capacity-that-gives-back video page. The body is the QuantumColleagues company page post of 2 November 2026, word for word, without the hashtags. The heading is the card's headline. The meta line reads AI Thoughts for SMEs, 2 November 2026, First published on LinkedIn. Admin Core links to /admincore.html and "talk to us" links to /contact.html. og:title and twitter:title use a bar, not a dash.
- Video: the card's 10s silent loop (H.264, 1080 square, already faststart), unchanged, 1,636,989 bytes, sha256 2b32eab7...8a02f7. Poster and og:image: its final frame as a 1080 JPEG, 124,328 bytes, sha256 db39ec56...2058ec. The video plays muted on a loop with playsinline, a poster, an image fallback and an aria-label that carries the opening lines. A script pauses it under prefers-reduced-motion. There is no Pexels credit, because the card has no photographs.
- The poster came in by the standing binary route (R-2026-09-22-01). The video went up on dev through the GitHub upload page (f2b040d), on Jonathan's go, because the standing route does not take .mp4.
- thoughts/index.html: a new card in date order, after the AIRR thought (6 Nov) and before A day with the team (28 Oct), with the poster as its thumbnail. The home page advert still shows the AIRR thought, because it shows the first card. sitemap.xml: the page at 2026-11-08, and the Thoughts index lastmod moves from 2026-11-06 to 2026-11-08.
- Verifier verify_thought_ribe.py written first: RED 17/69 on dc2e324, GREEN 70/70 after. One check was wrong as first written: it banned any Pexels mention, but the site footer credits Pexels on every page, so it now checks the hero figure only, and a new check keeps the footer credit.
- verify_latest_thought_airr.py pinned its list and sitemap checks to 6 Nov. It now strips later thought cards before it compares the list, and it accepts a later Thoughts lastmod, as verify_thought_dwtt.py did on 6 Nov: GREEN 41/41. verify_carousel_refresh.py gains the new thumbnail: GREEN 90/90. Backups of all three verifiers sit in test_results.
- Twelve mutations all go RED: a changed word in the body, the card above AIRR, an em dash in the heading, one byte added to the video, the reduced motion script removed, a stray file, a dash in og:title, a photo credit in the hero, a wrong LinkedIn date, a changed word in an older card, the Thoughts lastmod set back, and a missing thumbnail.
- No regression: verify_advisory 44/44, verify_hai_operating_model 43/43, verify_landing_simplify, verify_seo_batch1 103/103, and the thought verifiers ctgb 60/60, dwtt 64/64, fs 28/28, ncs 34/34, pd 23/23, rz 45/45 and verify_thoughts, all GREEN.

## 2026-11-08 [C] Advisory: AI First Steps promises advice, not a working tool
- Jonathan, 8 Nov: "For advisory it's clearly not a working tool so align the website with Payhip and make it compelling wording."
- advisory.html #first-steps: the lede ends "find the jobs AI can safely take on, and show you exactly where to start. You leave knowing what to do on Monday morning." (was "and set up the first one with you"). The walk-away list swaps "one tool set up and working" for "straight answers on cost, data and safety for each one". Price, button and charity line are unchanged.
- verify_first_steps.py gains three checks written first (no promise to set up a tool; the three jobs; cost, data and safety): RED 17/19 before, GREEN 19/19 after. verify_advisory.py 44/44 and verify_advisory_offers.py 20/20. verify_advisory_consultancy.py is 14/15 only because its own scope check compares the whole tree with main, and dev also carries 4c85cc6 (Career & Beyond v5.26.2) from another session; its page checks all pass.

## 2026-11-08 [C] Career & Beyond v5.26.1 and v5.26.2, and the privacy page (DPIA actions A1 and A2)
- Jonathan, 8 Nov 15:05 UK: "release v5.26.2" - "Yes", and "publish the privacy page" - "yes". He also ruled that QuantumColleagues Ltd is the controller.
- v5.26.1: My CV and My jobs join Simple mode's short menu, which rises from 8 to 10 items. verify_v5261_simplemenu RED 4 on v5.26.0, GREEN 28/28.
- v5.26.2 (DPIA A1): My CV and My jobs show "Where to keep it". "Keep it on this device until I delete it" is the default. "This visit only" keeps the CV and the jobs in sessionStorage, so the browser wipes them when it closes, and never writes them to localStorage. Notes on a shared or public computer and on locking a phone. About you says a full home address is not needed. sw.js cache career-beyond-v5.26.2.
- Verifier verify_v5262_shared.js written first: real taps and typing, served on 127.0.0.1 so that a closed browser can be tested. RED 6 on v5.26.1, GREEN 18/18 on master and bundle. Regressions GREEN: menu19 109, simplemenu, findajob, prod, v5260 38 and 24, fold both halves, verify_cb_v5262 30/30, standalone and v5253 (each RED once on timing, GREEN on rerun, shown in the build note).
- privacy.html (DPIA A2): a Career & Beyond section (device storage, My CV, My jobs, "This visit only", shared computers, job-site searches, GoatCounter hosting and legal basis, under 18s, raising a concern), GoatCounter added to suppliers, effective date 8 November 2026. verify_privacy_cb.py RED 19 on live, GREEN 36/36.
- Bundle sha256 bb07d838..., privacy.html e0576e24..., both applied as patches with base and result hashes checked.

## 2026-11-08 [C] Advisory: AI First Steps is bookable and paid on Payhip, at £249
- Jonathan, 8 Nov: "I want to have a monetizable link to Advisory on our website", then "Price AI First Steps at £249" (was £149).
- Payhip: a coaching product, AI First Steps (https://payhip.com/b/MzpvE), one-time £249 through QC's Stripe account, with a short intake form (name and business, jobs to help with) before payment. The £149 plan was deleted before any sale.
- advisory.html #first-steps: the price reads £249. "Book your session" now links to the Payhip page, with an aria-label naming the price. The charity line gains "Ask us here", which goes to the enquiry form, so learning and training charities still get the session free without paying. Nothing else on the page changes.
- Verifier verify_first_steps.py updated first: RED 12/16 on e1b479f, GREEN 16/16 after. A mutation that restores the old #enquire button goes RED 15/16. No regression: verify_advisory.py 44/44, verify_advisory_offers.py 20/20, verify_advisory_consultancy.py 15/15.

## 2026-11-08 [C] Advisory: the page says AI consultancy
- Jonathan, 8 Nov: use the word consultancy on the Advisory page. No key page used it before. He chose this at 14:47 UK.
- advisory.html: the title, og:title and twitter:title change from "AI Advisory for SMEs and regulated businesses | QuantumColleagues™" to "AI consultancy for UK SMEs | QuantumColleagues™" (47 characters). The lede's third sentence now reads "We offer both, as an AI consultancy that works inside your back office with your own people." The meta description, the H1, the structured data and the rest of the page are unchanged.
- Verifier verify_advisory_consultancy.py written first: RED 9/15 on 8361b09, GREEN 15/15 after. Mutations RED: a place name in the lede, a second "consultancy", a 72 character title, an em dash in the lede, and a stray file in the checkout.
- verify_advisory.py now expects the new title. Its Proust tile check looked for an image file that was replaced on 20 Oct (4374d48), so it had been RED 43/44 on main for a reason unrelated to this change. It now finds the Proust tile by its class and file prefix: GREEN 44/44 after, and a mutation that puts Proust before Admin Core goes RED. The old copy is kept in test_results. verify_advisory_offers.py is GREEN 20/20.

## 2026-11-07 [C] Career & Beyond v5.26.0: My CV and My jobs
- Jonathan, 7 Nov: take the app to the next level. "Allow people to add jobs", meaning their own jobs kept on their phone, and build the CV builder that turns real lived experience into skills. No job feed ("I'm not writing to Adzuna"), no server, no AI. He said "release v5.26.0" at 12:08 UK.
- My jobs: add a job found anywhere (title, employer, where, link, closing date, advert text, status). The list is searchable, filters by status, sorts by closing date and shows "Closes in N days" or "Closed". Each job has a status, Check my CV, Open the advert (http or https only, new tab), Change, and Delete (second tap). Delete all needs a second tap.
- My CV: About you, What I want next (a role from the tree or a saved job) with "Help me start", Skills, Life experience (22 picks from My skills plus a career break, each adding its "You could say" sentence), Work, Learning, Interests. Check my CV works against a role's skills from the skills map, or the skills named in a saved job's advert, falling back to the closest role and saying honestly when there is none. It adds simple checks. Exports: a Word file made on the phone, Print or save as PDF, Copy as text. Delete my CV needs a second tap. My skills gains "Add these to my CV".
- Everything stays in the app's own store on the device. The About page says so. Simple mode keeps its limit of 8 menu items, so the two new menu items sit behind More in Simple. sw.js cache career-beyond-v5.26.0.
- Verifier verify_v5260.js written first: real taps and typing, every request counted (only the GoatCounter visit counter allowed, and no request may carry typed text). RED on v5.25.4. GREEN 38 plus 24 on master and bundle. Mutations RED (escaping removed, delete on one tap, bad zip checksum). The Word file opens in python-docx and converts in LibreOffice. No regression: menu19 109/109, verify_v5253 45/45, fold GREEN, standalone 9/9, findajob GREEN, prod 11/11, verify_cb_v5260 30/30 (the v5.25.0-only 8 KB growth cap gives way to the 350,000 budget). Gzip 284,716 bytes at level 9. Records on OneDrive in build_records/v5.26.0_staged. Not yet checked on a phone: the Word download and Print inside the Android app.

## 2026-11-07 [C] Career & Beyond v5.25.4: the installed app stands alone
- Jonathan, 6 Nov: "I don't want this. The app is standalone or should be". Asked how, he chose "Remove them in the app". He said "Release v5.25.4" at 08:52 UK on 7 Nov.
- Defect: in the Android app (a Trusted Web Activity) seven things led to other quantumcolleagues.org pages, which then opened full screen with no way back. They are the top logo, the footer brand, the front-door "QuantumColleagues" link, the Tree menu's "QuantumColleagues website", Ask's "Browse the career guides", "See our training mission" and the mentor note's "register your interest".
- Change: the page counts as the installed app when Chrome gives it the referrer android-app://org.quantumcolleagues.careerbeyond (Chrome does this for a TWA's first page), when the display mode is standalone, or when iOS reports standalone. sessionStorage remembers it across reloads. In the installed app, the logo and brand names stay as plain text without a link; the other links and buttons are hidden, along with the whole mentor note. A MutationObserver covers content drawn later. On the website nothing changes. sw.js cache career-beyond-v5.25.4. The Android app needs no rebuild.
- Verifier verify_v5254_standalone.js, written first, walks every screen, a cluster with its bridge and path, a branch, a role, the Ask answer on guides and the open Tree menu, and collects every visible way to another website page. BROWSER: the same 7 as v5.25.3. APP: none, none after a reload without the referrer, and a real tap on the logo stays on the page. DISPLAY: display-mode standalone through a narrow stand-in, because Chromium here ignores display-mode emulation. RED 4 on aed3aa6, GREEN 9/9. Mutations RED (Ask guard removed; referrer string changed). No regression: menu17 109/109, verify_v5253 45/45, verify_cb_v5254 30/30, fold GREEN both halves, findajob GREEN, prod 11/11. Not yet checked on a real phone. Records on OneDrive in build_records/v5.25.4_staged.

## 2026-11-06 [C] Career & Beyond v5.25.3: Work Hub label, start tile titles below the face; resources.html guide count
- Jonathan's rulings, 6 Nov 16:35: "Rename" (the Find a Job label), titles below the face, and the resources wording "as you recommend". He said "Release v5.25.3 now" at about 17:50.
- The job link label is now "Work Hub (DWP)", the name DWP uses for the service since Find a Job moved. Second Start's link is "Part time jobs on Work Hub (DWP)". The URLs are unchanged from v5.25.1.
- Start tiles: the space kept for the face is a full row, not a float, so every title sits below the face instead of splitting round it with a gap (left open at v5.24.0). Branch and job cards are unchanged.
- resources.html: "A free, honest guide to each of the 78 jobs in Career & Beyond" becomes "a guide to 78 of the 87 jobs". The app has 87 roles and careers/ holds 78 guides. The nine missing guides are for later.
- sw.js cache career-beyond-v5.25.3.
- Verifiers written first. verify_v5253.js: RED 10 on v5.25.2, GREEN 45/45 on master and bundle. Its first draft passed on v5.25.2 (it only counted title lines that overlapped the face sideways) and was fixed before any GREEN run. verify_resources_count.js: RED 2 on main, GREEN after (78 guides and 87 roles counted at run time). No regression: verify_cb_v5253 30/30, menu17 109/109, verify_v5252_fold GREEN with Simple off and on, verify_v5251_findajob GREEN, verify_v5232_prod 11/11. Records on OneDrive in build_records/v5.25.3_staged.

## 2026-11-06 [C] Career & Beyond v5.25.2: the front door's main button stays on the first screen of a phone
- Jonathan, 6 Nov 16:35: "Fix and promote". Measured on live: "Not sure? Find my next job" sat below the first screen at 390x844 (bottom 880), 360x740 and 375x667, and in Simple mode at all four phone sizes tested (up to 412x915).
- Fix: on screens up to 600px wide, if the button would fall below the first screen, it moves above the tree (fitHero, re-run when the tree redraws, on resize, when Simple mode changes and when the fonts load). The tree keeps its full size. Wide screens are unchanged. sw.js cache career-beyond-v5.25.2.
- Shrinking the tree was tried first and rejected: it halved the branch name pills from about 36px to 19px tall, too small to tap. The verifier now guards pill size against the live file.
- Verifier verify_v5252_fold.js written first, with real taps: RED 6 on live (button off screen and its tap missing at three sizes), GREEN on master and bundle with Simple off and on (button on screen, a tap opens the guide, a tap on a branch works, pills full size, desktop tree and button unchanged at 1280x800). Mutation (move removed) RED 6. verify_cb_v5252.py 30/30, verify_v5250_menu17.js 109/109 on master and bundle, verify_v5251_findajob GREEN, verify_v5232_prod.js 11/11. Gzip 273,682 bytes at level 9. Records on OneDrive in build_records/v5.25.2_staged.

## 2026-11-06 [C] Home: latest thought advert level with the trust box
- index.html: Jonathan asked at 16:49 UK for the advert to align vertically with the Certified Social Enterprise box. It now sits at bottom 1.4rem, the same as the trust box, so the two boxes share top and bottom edges (render check at 1440, 1280 and 1120 wide: identical top and bottom, no overlap with the domain or copyright lines, title on one line).
- verify_latest_thought_airr.py requires the advert's bottom to equal the trust box's, RED 40/41 before, GREEN 41/41 after, and a 1.6rem mutation goes RED. Its do-no-harm baseline is pinned to de7e1bc, the main before the AIRR release went live. verify_press_airr is pinned the same way. home_guard.py and verify_hero_sovereign.py strip the advert from main as well, because main has carried it since d18573d.

## 2026-11-06 [C] Press: AIRR pull quote approved by Jonathan, and promotion
- press.html: Jonathan approved the pull quote at 16:43 UK and added a closing sentence: "If firms want to be part of that at an early stage to take advantage of the insight it will bring, now is the time to get involved." verify_press_airr gains the check, RED 28/29 before, GREEN 29/29 after.
- Jonathan's rulings, 6 Nov 16:43: the 3 Sep opening line ("A Northamptonshire community interest company has launched a free careers app") stays, because Career & Beyond belongs to the CIC; the 6 November dates stand; "Promote".
- Verifier sweep before promotion: 31 suites. All AIRR, Thoughts and home suites are GREEN. verify_advisory (Admin Core tile order), verify_assetlinks (needs a live URL) and verify_impact (users figure) fail identically on main, so they are not regressions. verify_cb_v5250 is superseded by v5.25.1 (verify_cb_v5251, run by its own session, 30/30). verify_resources_paid is superseded.
- The promotion carries 846bf91 (Career & Beyond v5.25.1), which Jonathan released at 16:35 in another session.

## 2026-11-06 [C] Career & Beyond v5.25.1: Find a Job links go to DWP Work Hub search
- Found by hand in Chrome on 6 Nov: findajob.dwp.gov.uk/search now redirects to the DWP Work Hub home page (www.jobs.service.gov.uk/) and drops the search words. So the Find a Job link on all 87 roles and the Second Start part time link landed on a home page. Reed, Adzuna, Indeed and the Midlife MOT all worked in the same check.
- Both links now use Work Hub's own search, www.jobs.service.gov.uk/jobs/search with keywords and location. By hand that returned "36 IT support jobs in Northampton" and "3,852 part time jobs in UK". The label still reads "Find a Job (DWP)". sw.js cache career-beyond-v5.25.1.
- This bundle is built from the unminified master for the first time since v5.24.0 (the v5.25.0 master was rebuilt on 6 Nov). The minifier canonicalises six hand-spliced regions from 30 Oct: four CSS selector lists sorted, two JS strings requoted. No behaviour change.
- Verifier verify_v5251_findajob.js written first: RED 3 on live de7e1bc, GREEN on master and bundle (87 roles discovered, 174 cases). Mutation RED. verify_cb_v5251.py (verify_cb_v5250 with the new host and sw version) 30/30. verify_v5250_menu17.js 109/109 (verify_v5240 with the menu at 17 since Second Start). verify_v5232_prod.js 11/11. Gzip 273,393 bytes at level 9. Records on OneDrive in build_records/v5.25.1_staged.
- Jonathan, 6 Nov 16:35: "release v5.25.1".

## 2026-11-06 [C] Home: latest thought advert; Thoughts: AIRR; Press: 3 Sep note fixed
- New Thought /thoughts/airr-isambard-ai.html ("We've been awarded 10,000 GPU hours on Isambard-AI"), first card on /thoughts/, sitemap entry, hero and card images through the upload route.
- index.html: a "Latest thought" micro advert, fixed at the right above the copyright line on wide screens and in flow under the trust box on narrow or short screens. A small script keeps it in step with the first card on /thoughts/, so later Thoughts need no edit to the home page. Jonathan ruled this change on 6 Nov.
- press.html: the 3 Sep "About QuantumColleagues" note no longer calls QuantumColleagues Ltd a community interest company. It now says the CIC owns half of it.
- Verifier: scripts/website/verify_latest_thought_airr.py, 41/41 GREEN, mutations caught. home_guard.py now strips the ruled advert and accepts byte equality with main (the hero is on main). verify_carousel_refresh, verify_hero_sovereign, verify_thought_dwtt and verify_press_airr updated to match; backups in test_results.
- Render check: test_results/latest_thought_render_*.log.

## 2026-11-06 [C] Press: AIRR award release (Isambard-AI, 10,000 GPU hours)
- Jonathan, 6 Nov: "Let's put the AIRR post on our website?" The 3 Nov AIRR announcement becomes the newest release on press.html, id airr-isambard-ai, in the existing release format, dated 6 November 2026. Source: project doc claude/HANDOVER_AIRR_NOV2026.md.
- Content: 10,000 GPU hours on Isambard-AI through the AIRR Rapid Access route; synthetic care data only; the National Care Service context; compute only, valued at £23,500, no cash. Notes to editors carry Isambard-AI's required acknowledgement statement word for word and the McIntosh-Smith, Alam and Woods (2024) citation with its DOI, both from docs.isambard.ac.uk/acknowledge/ as read on 3 Nov. No client named. No em dashes, so the attribution line has no leading dash, unlike older releases.
- The pull quote is drafted in Jonathan's name and needs his approval before promotion.
- JSON-LD: one NewsArticle added for the release; the rest of the graph unchanged. No image added.
- Made by add_press_airr.py (exact single matches or it writes nothing). Verifier verify_press_airr.py written first: RED 9/27 on dev de7e1bc, GREEN 28/28 after (a date check on the NewsArticle runs once the article exists). Mutations RED: an em dash in the standfirst (27/28); the grant reference changed by one digit (27/28); one word changed in an older release (27/28).
- home_guard.py is stale: the hero change it reverses is now on main, so verifiers that call it alone fail on clean dev. verify_press_airr.py accepts byte equality with origin/main or home_guard. The other verifiers that use home_guard need the same fix.
- About QuantumColleagues: the new note describes the Ltd accurately (a company half owned by an asset locked CIC). Older releases still call the company "a community interest company", which is not accurate for the Ltd; left untouched for Jonathan to rule on.

## 2026-10-30 [C] Career & Beyond v5.25.0: job links, course finder, Second Start
- Jonathan, 30 Oct: "I think deep links, course finder and second start", then "Go for it". Spec and verifiers in the project doc claude/CB_NEXT_SERVICES_OCT2026.md.
- Job links: every role's "Live right now" block gains four job searches (Find a Job from DWP, Reed, Adzuna, Indeed), using the role's existing LIVE_Q search term. An optional town or postcode field saves to the app's own store on the device and fills each site's location parameter. New tab, rel noopener noreferrer, and a line saying the search goes to that site and not to us. No API, no key, no server. The apprenticeship link is kept.
- Course finder: each of the seven work branches shows "Free courses for this branch" (four links from the R resource map, National Careers Service course search first). R.boot pointed at gov.uk/guidance/find-a-skills-bootcamp, which now redirects to the DfE organisation page; it now points at the National Careers Service course search, which is where Skills Bootcamps are listed. R.ncsCourse and R.sfl (Skills for Life, skillsforcareers.education.gov.uk) added.
- Second Start: a new screen for people aged 55 and over, one tap from the front door ("Aged 55 or over? Try Second Start.") and a core Tree menu item, so it shows in Simple mode. Six cards and twelve links: Midlife MOT (DWP), part time work, flexible working, Age UK work and learning, working after State Pension age, State Pension forecast, Learn My Way, Skills for Life, course search, Reach Volunteering, gov.uk volunteering, a National Careers Service adviser. Signposting only, with a line saying nothing here is financial advice.
- About: one sentence added on links leaving the app. sw.js cache career-beyond-v5.25.0.
- Made by add_cb_v5250.py (exact single matches or it writes nothing). Verifier verify_cb_v5250.py written first: RED 13/26 on dev 3009213, GREEN 30/30 after (four layout checks added in the build, Simple mode tap height RED 29/30 at 27px, then GREEN at 44px). Mutations RED: job links call removed (24/26); front door line commented out (24/26). Roles and branches are discovered from the app at run time (87 roles, 7 work branches). verify_landing_simplify.py 13/13 and verify_resources_pics.py 35/35 unchanged.
- Gzip 270,510 to 272,632 bytes (Python gzip level 9). The 256 KB budget was already passed at v5.23.2 (embedded fonts), so the verifier caps growth instead.
- For a hand check before promotion: Find a Job, Adzuna, Indeed and the Midlife MOT refuse scripted checks from the Spark (503 or 403), so their search links need one tap each in a real browser. Reed, gov.uk, National Careers Service, Age UK and Reach Volunteering returned 200.
- The OneDrive master QC_Career_Tree.html was not reachable from this session. It must take this change before the next build from OneDrive, or that build will undo it.

## 2026-10-28 [C] Thoughts: "A day with the team" (carousel 25)
- Jonathan, 28 Oct: "Please make the last Carousel, 25, a Thought on our website", then "Just use the carousel. No need for the video unless you can do it on your own." The square videos are not used: the standing upload route does not take .mp4.
- New page thoughts/a-day-with-the-team.html, built from people-decide.html by add_thought_dwtt.py (exact single matches or it writes nothing). Page 1 of the carousel as the hero (credited Photos: Pexels), pages 2 and 3 below the text, and the three page PDF linked. Text is the carousel 25 LinkedIn caption (Posts.txt in OneDrive folder 25) with hashtags dropped; "AI colleagues" links to products.html#meet-the-team, Admin Core to admincore.html, and "Tell us" to contact.html. Dated 28 October 2026 and not marked as first published on LinkedIn, because the post date is not recorded.
- thoughts/index.html: a new first card with the page 1 thumbnail; the carousel 21 loop stays on its own card. sitemap.xml: the article added and the Thoughts index lastmod set to 2026-10-28.
- Assets: a-day-with-the-team-card.jpg, -page2.jpg and -page3.jpg (1080px, quality 84) and QC_DayWithTheTeam_LinkedIn_3pp.pdf, carried in by the standing upload route (R-2026-09-22-01) and checked by sha256 before copying.
- Verifier verify_thought_dwtt.py written first, RED 15/64 on dev 7acf5eb, GREEN 64/64 after; mutations RED (an em dash in the text; one byte added to index.html). Home page unchanged (home_guard).
- Two older verifiers carried 19 Oct snapshot assumptions and are relaxed, with backups in test_results: verify_carousel_refresh.py now allows six or more thoughts, knows the new thumbnail and looks for the carousel 21 loop on its own card rather than the first card; verify_thought_ctgb.py accepts a Thoughts index lastmod of 19 Oct or later. Both GREEN on clean dev and on this change (84/84 and 86/86; 60/60). verify_thoughts.py, verify_thought_rz.py, verify_thought_pd.py and verify_hero_sovereign.py GREEN.

## 2026-10-21 [C] Home page: headline "Secure, Sovereign AI for SMEs."; "Do some good with AI." kept as the strapline
- Jonathan, 21 Oct: "I think this change should be reflected on our website landing page", after the new LinkedIn banner, then "Sentence case is fine. Go". This lifts the home page freeze of 19 Oct for this one change only.
- index.html: the h1 "Do some good with AI." becomes "Secure, Sovereign AI for SMEs." (Jonathan's wording and casing, teal dot kept). "Do some good with AI." stays on the card in sentence case as a new strapline line under the h1 (p.strap, Poppins 600, teal #2D8C6F). One CSS rule added. The tagline, buttons, menu, trust box, What we do section, title, meta, OG and Twitter tags and JSON-LD (slogan "Do some good with AI.") are unchanged. og:image alt is unchanged because og-image.jpg itself is unchanged.
- Made by fix_hero_sovereign.py (exact single matches or it writes nothing). Verifier verify_hero_sovereign.py written first, RED 12/18 on dev 9c5fb99, GREEN 18/18 after; mutation (one byte added to index.html) RED.
- The home page freeze guard in verify_carousel_refresh.py, verify_team_compact.py and verify_proust_tenant.py now reverses this exact change and still requires byte equality with origin/main (shared helper home_guard.py; backups in test_results). All three GREEN; the same mutation turns all three RED. verify_landing_simplify.py GREEN 13/13.
- OPEN for Jonathan before promotion: "Sovereign" is a strong claim. What we do says "We prefer local models, run on our hardware or on yours", and the house rule hedges locality to the Appliance option. Confirm every delivery model keeps client data under UK control, or the headline needs a hedge.

## 2026-10-21 [C] Products: Meet the team band shrunk to one compact row
- Jonathan, 21 Oct: "Can we shrink the Team boulevard at the top of the Products and Services page."
- The nine tiles lose their card boxes and sit in one row of nine on desktop (five columns on tablets, three on phones). Characters at 56px instead of 72px; name, role and product in smaller type. Words, links, alt text and order unchanged. Product card strips unchanged.
- Made by fix_team_compact.py (exact single matches or it writes nothing). Verifier verify_team_compact.py written first, RED 4/10 on dev 4374d48, GREEN 10/10 after. verify_carousel_refresh.py and verify_products_packs.py stay GREEN. Home page unchanged.

## 2026-10-20 [C] Products: Proust "inside your tenant", not "Microsoft 365"
- Jonathan, 20 Oct: "2 needs to be inside your tenant, and doesn't need Admin Core. Ditto 3". The pilot wording (his item 1) stays as it is; the Admin Core JSON-LD (including "rotas") is left unchanged.
- products.html JSON-LD: Proust "Runs inside your Microsoft 365 tenant." becomes "Runs inside your tenant."
- Proust tile: new file proust-tile-2026-10.png made by fix_proust_tile_tenant.py from Post2_Proust_1080x1080.png. The line "Set up in 90 seconds inside Microsoft 365." is painted out with the background gradient and redrawn as "Set up in 90 seconds inside your tenant." in Poppins Regular 34, same colour and baseline. The original file is kept, unreferenced by products.html. Made on the Spark, so no binary transfer.
- Verifier verify_proust_tenant.py written first, RED 4/10 on dev f2169be, GREEN 10/10 after. Home page unchanged.
- verify_carousel_refresh.py found the Proust card by the old tile filename; it now accepts Post2_Proust_1080x1080.png or proust-tile-*.png (backup in test_results). GREEN 84/84 before and after the change.

## 2026-10-19 [C] Products: the nine agent characters; Thoughts: thumbnails on the index
- Jonathan, 19 Oct: "I don't mind edits to products and services page, but I don't want any edits to our primary landing home page", then "As you recommend" for the products page characters and the Thoughts thumbnails. index.html is untouched, and the new verifier fails if it differs from origin/main.
- products.html: a "Meet the team" section (id meet-the-team) above the product cards. Nine tiles in a three by three grid (two columns on tablets, one on phones) from carousel 20 (characters.json names and roles): the seven Admin Core specialists first, then Founder Assistant (Proust), then Project Manager (Margo), marked In development because the Margo card stays under IN DEVELOPMENT. Tiles link to admincore.html, proust.html and #in-development. Copy: "Your people approve what matters, and every action is auditable by design." and "Most of our profit funds free career planning and post-AI training" (linked to impact.html). Character strips at 40px on the Admin Core (01 to 07), Proust (08) and Margo (09) cards, as spans so the card markup verify_products_packs.py reads is unchanged. The #in-development anchor sits on the section break, not the h2, for the same reason.
- Characters as PNG at 192px (from the 512px masters, lanczos), shown at 72px and 40px, under /agents/ (74aeea8, GitHub upload page in Jonathan's Chrome). The SVG masters were not used: through an img tag their lanyard symbol loses Poppins, and inline they carry about 10 KB of provenance metadata each.
- The handover of 3 Oct asked for the Margo tile to be replaced by character 09; the tile is kept and the character added beside it instead, because the 192px PNG would be blurred at tile size. The homepage band in that handover is dropped by Jonathan's ruling.
- thoughts/index.html: every card gets a 180px thumbnail on the left (a 200px banner on phones). The newest card plays the carousel 21 loop (muted, decorative, paused under reduced motion); the others use each thought's own image, lazy loaded with empty alt as the titles carry the meaning. New thoughts/dont-burn-cloud-tokens.jpg (640px, 66,812 bytes) from the carousel 12 card, as that thought had no image (48f2edf).
- Verifier verify_carousel_refresh.py written first, RED 13/84 on dev a833ade, GREEN 84/84 after. Mutations RED: one byte added to index.html (home page guard); Margo removed from the band. verify_products_packs.py went RED 30/41 on the first build (an id on the IN DEVELOPMENT h2 broke its section match), fixed in the build, now GREEN 41/41. Full sweep unchanged from clean dev (verify_hai_operating_model.py is RED 10/43 on clean dev too).

## 2026-10-19 [C] Thoughts: "Capacity that gives back" (LinkedIn post of 19 Oct) with the carousel 21 video
- Jonathan, 19 Oct: "the latest post - Capacity that gives back - should be our latest \"thoughts\" page on the website including the video."
- New page thoughts/capacity-that-gives-back.html, built from rule-zero.html by add_thought_ctgb.py (exact single matches or it writes nothing). Text is Jonathan's post verbatim with two edits for him to confirm: "Co-pilot" written as Copilot, and the third paragraph ended at "(obviously not forgetting Rule Zero)" because the pasted text stops mid sentence at "before in". Rule Zero links to its thought; "hybrid AI operating models" links to human-ai-operating-model.html. Dated 19 October 2026, marked "First published on LinkedIn".
- Video: the 12s silent loop from carousel 21 (QC_CapacityThatGivesBack_12s.mp4, H.264 1080 square) remuxed with faststart, no re-encode (657,400 bytes, sha256 ed562b63...4b29af). Poster and og:image: QC_CapacityThatGivesBack_1080.jpg scaled to 1080 (96,147 bytes, sha256 22289802...42393e). Web copies kept in the carousel folder under Website\. Autoplay, muted, loop, playsinline, poster, image fallback inside the video, aria-label, and a script pauses it under prefers-reduced-motion. "Photos: Pexels" under the video for the two faces.
- Binaries went up through the GitHub upload page on dev in Jonathan's Chrome (109bb8c). The Spark upload endpoint (R-2026-09-22-01) does not accept .mp4 and was not reachable from this session.
- thoughts/index.html lists it first; sitemap.xml adds it and moves the Thoughts index lastmod to 2026-10-19.
- Verifier verify_thought_ctgb.py written first, RED 11/60 on clean dev f8f3c0e, GREEN 60/60 after. Mutation (muted removed from the video tag) RED.
- verify_thought_rz.py pinned the Thoughts index lastmod to 2026-10-10, which every newer thought must move. Relaxed to "on or after 2026-10-10" (backup in test_results). GREEN on this branch; RED on a mutant dated 2026-10-01. The other thought suites and verify_thoughts.py stay GREEN.

## 2026-10-12 [C] Thoughts: "Transformation using AI: Rule Zero" (LinkedIn article of 10 Oct)
- Jonathan, 12 Oct, on the draft: "Can you replace Mr Old, with Mr Young?" Both mentions changed; the verifier now expects Mr Young and fails on any Mr Old (RED 43/45 before the edit). Then: "And put live."
- Jonathan, 12 Oct: "I put this article on Linkedin at the weekend and it would be good if it could be added to Thoughts on our website."
- New page thoughts/rule-zero.html, built from the National Care Service post by add_thought_rz.py (exact single matches or it writes nothing). Text is Jonathan's LinkedIn article verbatim, three rules as a numbered list with the rule names in bold, dated 10 October 2026, marked "First published on LinkedIn". Photo: cottonbro studio on Pexels (thoughts/rule-zero.jpg), credited under the image and in the footer. The file is the one Jonathan attached (1280x719, 128,434 bytes, sha256 633052c8...0046c), moved via the Spark upload server. The first paragraph is plain body text, because the article has no standfirst.
- thoughts/index.html lists it first; sitemap.xml adds it and moves the Thoughts index lastmod to 2026-10-10.
- Verifier verify_thought_rz.py written first, RED 9/44 on dev. One verifier phrase was wrong ("write down your constraints first"; the article says "written down"), corrected in the verifier, not the article.
- verify_thought_ncs.py: its check pinned the Thoughts index lastmod to 2026-09-29, which every newer thought must move. Relaxed to "on or after 2026-09-29" (backup in test_results). GREEN on clean dev and on the branch; RED on a mutant dated 2026-09-01.
- Website sweep: every suite GREEN or unchanged from clean dev. verify_assetlinks.py takes a file, not the site folder; verify_impact.py is RED 7/10 on clean dev too (superseded by verify_impact_counter.js).

## 2026-10-11 [C] Android: assetlinks.json for the Career & Beyond Play app
- Jonathan, 11 Oct: "Deploy." Career & Beyond is in Google Play review as a Trusted Web Activity (package org.quantumcolleagues.careerbeyond, QuantumColleagues developer account). Without this file Android shows a Chrome address bar over the app; with it the app opens full screen.
- New file /.well-known/assetlinks.json (served because .nojekyll is present). It names the package and two SHA-256 keys: Google Play app signing B6:F1:...:70:8A (read from Play Console, App signing, 11 Oct) for Play installs, and the upload key 1F:9D:...:39:DD for the test APK. No other file changes.
- Verifier /opt/qcai/scripts/website/verify_assetlinks.py written first: RED 4 fails on live (404), GREEN 5/5 on the branch. Live check after promote below.

## 2026-10-09 [C] Homepage: machine-readable AI and Northamptonshire signals for directory and portal classifiers
- Jonathan, 9 Oct: the homepage needs the exact phrases Artificial Intelligence, AI Strategy, Machine Learning and AI Deployment in headings, meta description and body, plus Schema.org that places QC in Northamptonshire. His answer to the proposed change set: "Yes, go."
- index.html: a new "What we do" section (h2 plus three h3s) sits below the fold, outside the landing card, so the 1 Oct card, tagline and buttons are untouched. It follows the trust box in the source so phones keep the badges under the card, and z-index 4 lifts it over the fixed trust box on desktop while scrolling. Copy is buy side, names Admin Core before Proust, says post-AI training, makes no CQC claim and does not name DCG. ML claim held to "we prefer local models, run on our hardware or on yours".
- Meta description rewritten to carry AI deployment, AI strategy and Northamptonshire while keeping Admin Core, Proust, Advisory and post-AI training (147 characters). og and twitter descriptions gain one sentence naming Artificial Intelligence and Northamptonshire.
- JSON-LD #org: address added as a PostalAddress with addressRegion Northamptonshire and addressCountry GB only. No street address and no postcode, because the registered office is residential. areaServed becomes Northamptonshire plus the United Kingdom. knowsAbout gains the four phrases ahead of the six earlier entries. Type stays Organization; LocalBusiness waits for a non-residential trading address.
- Verifier verify_ai_signals.py written first, RED 21/52 on dev, GREEN 52/52 after. Mutations RED: a streetAddress in the JSON-LD (51/52); an h2 inside the landing card (51/52). Edit script add_ai_signals.py (exact single matches or it writes nothing) reproduces the committed file byte for byte. Full website sweep: 19 of 20 suites GREEN; verify_resources_paid.py is RED before and after, as it is superseded by verify_products_packs.py (GREEN 41/41).

## 2026-10-01 [C] Impact: live GoatCounter count from 1,685; Privacy: GoatCounter disclosed
- Jonathan, 29 Sep: "As long as whatever recount we start starts from 1685, I'm fine." Then "Deploy." 1,685 is GoatCounter's own all time total to 27 Aug 2026; an earlier note of 685 was a misreading of GoatCounter's space separated thousands.
- impact.html reads the public GoatCounter total (counter/TOTAL.json, no cookies) on load and never shows less than the 1,685 floor, even if the fetch fails or is slow. It replaces the unlogged 2,105, labels the figure visitors, states the 28 Aug to 29 Sep 2026 gap, and links the raw count. Animation reads the live figure each frame so a late count is not overwritten.
- privacy.html names GoatCounter and what it records, drops "collects nothing at all", and explains the impact page read counts nothing. Effective date 29 September 2026.
- Rebased on c6c7bc5 (SEO title change kept). Verifiers written first: verify_impact_counter.js RED 14 on live, GREEN 32/32; verify_privacy_goatcounter.js RED 5, GREEN 6/6. Post deploy, real network: live page shows 1,701, matching GoatCounter, at 1280px and 390px; privacy disclosure live. Commit b1e49d7.

## 2026-10-01 [C] Resources: a Pexels photo on every card
- Jonathan, 1 Oct: "Can we put pexel pics next to every item on the resources page?" Design rendered and shown; his answer: "Go".
- Each of the five cards carries one photo, hotlinked from images.pexels.com in the same way as qc-faces.js: career guides 8613089 (teacher reading with children), Career & Beyond 3823488 (older man and young woman at a laptop), SME guide 6347919 (small business owner at her laptop), Gated Autonomy 277574 (padlock), Human-AI operating model 3184339 (team meeting). Alt text on each, lazy loaded. Footer already credits Pexels.
- Layout: photo fills the left third of the card on desktop; on phones (480px and under) it becomes a 160px banner with the crop raised so faces stay in frame (the SME photo uses a lower crop, r-pic-low, so her face stays in view). Card text and links unchanged, now inside .r-body.
- Verifier verify_resources_pics.py written first, RED 2/35 on dev, GREEN 35/35 after. Full website sweep GREEN (18 suites).

## 2026-10-01 [C] Landing page: simpler tagline, two main buttons above the menu
- Jonathan, 1 Oct: tagline becomes "Automation and agent colleagues for UK SMEs, using secure and local AI." then "Our work funds free post-AI training for every generation." Two main buttons only, "Products and Services" and "Free Resources & Apps" (same links as before), above Mission, Thoughts, Press and Contact.
- The Career & Beyond button leaves the landing page by his ruling; the app stays reachable from resources.html and mission.html.
- Title, meta description and og:description are unchanged, so they still name Admin Core, Proust and Advisory for search.
- Verifier verify_landing_simplify.py written first, RED 4/13 on dev, GREEN 13/13 after. Two older checks moved by this ruling (they encoded the 22 Sep homepage wording): verify_seo_products.py no longer needs the product names or "buy" in visible text (now checks UK SMEs and post-AI training; RED on the old page), and verify_advisory.py expects "Products and Services" on index.html. Backups in test_results. Full website sweep GREEN (17 suites).

## 2026-09-30 [C] Landing page: trust box bottom left (CE logo and SEUK badge), card restored
- Jonathan: "put them both in a grey overlay box bottom left away from the main logo and menu square. Design first." Two designs rendered (A: in-card row, B: trust box). His choice: "Make B happen. I like."
- The badge row leaves the card, so the card is back to its pre-30 Sep layout. A grey trust box (rgba(236,237,242,0.9), 10px radius, soft shadow) is fixed bottom left on wide screens and sits in flow under the card below 760px. It holds the Cyber Essentials Certified logo only (no text, 44px, aria-label, links to the live IASME registry record) and then the SEUK badge, unchanged.
- Verifier verify_ce_badge.py v3 written first, RED 4/17 on dev, GREEN 17/17 after. Full website sweep GREEN (15 suites).

## 2026-09-30 [C] Landing page: CE badge made compact (132px smart badge removed)
- Jonathan on the live 132px smart badge: "That has just completely ruined my landing page. Revert or find a way to shrink the CE logo. In fact just put a smaller version of it in if that won't work."
- The registry iframe cannot shrink cleanly (fixed 132px frame with its own padding and BM tick), so it is removed. In its place: a compact badge styled like the SEUK one (se-mini), the official Certified mark (ce-badge.png, taken unmodified from the registry, transparent padding trimmed, 110x132 for 3x sharpness) at 44px high, text "Cyber Essentials certified / IASME certificate. Select to verify.", linked to the live registry record.
- Verifier verify_ce_badge.py v2 written first, RED 5/15 on dev, GREEN 15/15 after. Full website sweep GREEN.

## 2026-09-30 [C] Landing page: Cyber Essentials smart badge next to the SEUK badge
- QuantumColleagues Ltd is Cyber Essentials certified (v3.3, whole organisation, certificate ca91350c-7794-435e-bffc-05f62d934634, issued 30 Sep 2026, recertification due 30 Sep 2027, Certification Body FIG Group). Jonathan, 30 Sep: "Can we get the image on our landing page now please", then "Shouldn't we use the website smart badge I gave you the URL for?"
- index.html: the SEUK badge and the IASME/Blockmark live smart badge now sit in one centred badge row (.badge-row), SEUK first. The iframe is the embed code as supplied (132x132, transparent, tooltip bottom, lazy), with a title added for screen readers. SEUK markup unchanged; its top margin moves to the row.
- The badge is live: the registry shows the certificate state, so a lapse shows there. Take the badge down if the certificate lapses. It certifies the company, not QCAI, Admin Core, Proust or client systems.
- Verifier /opt/qcai/scripts/website/verify_ce_badge.py written first, RED 2/12 on dev, GREEN 12/12 after. Mutation (theme changed) RED 11/12. Full website verifier sweep GREEN (15 suites).

## 2026-09-30 [C] Proust: project reports added to proust.html and the Proust privacy policy
- Jonathan, 30 Sep: "I also want the proust page on the website updated to reflect our new functionality."
- proust.html: a sixth job, Reports on your projects (plan from mail copied or forwarded to Proust, weekly report, slipped and undated work, monthly roadmap, PRINCE2, APM or Scrum terms, switched on by the founder). Hero, independence band, subtitle, Google card (built-in planner, no extra Google access), Microsoft card (Planner board read only, never changed) and Your data (built only from mail sent to Proust, report to you alone) updated. Meta description now names the weekly project report (134 characters).
- proust-privacy.html: new Project reports section (off until switched on; plan only from Proust's own mailbox, never the rest of the inbox; Tasks.Read read only for Planner; no extra Google access; report to the founder alone; same retention). Effective date moved to 30 September 2026.
- Claims held to what quantum QE-134 builds (master 8587ea7). Chasing, approvals, Planner writes and the status board are not built and are not claimed. "Founder Assist+" not used until the PLATFORM naming map carries it.
- Promoted to main on Jonathan's go, 30 Sep: "Yes, promote and correct the footer. I'm happy that it sells what we're about to deploy." The page now runs ahead of the QE-134 deploy by his ruling; Microsoft Planner consent still needs Tasks.Read on the Proust Azure app.
- Footer: the line "Proust technology licensed from Deliver.Change.Grow Ltd" is removed (QC is the sole commercial vehicle). The copyright line already names QuantumColleagues Ltd. Verifier gains the check, RED 32/33 before, GREEN 33/33 after.
- Full website verifier sweep GREEN before promotion (15 suites).
- Verifier /opt/qcai/scripts/website/verify_proust_pm.py written first, RED 9/32 on dev, GREEN 32/32 after. Mutations RED: a chasing claim (30/32); a Planner write claim with the old effective date (29/32). Edit script add_proust_pm.py (exact single matches or it writes nothing). verify_seo_batch1.py 103/103, verify_seo_products.py 39/39, verify_phone.py 43/43 still GREEN.

## 2026-09-29 [C] SEO batch 1: titles, descriptions and sitemap for search
- Search Console (domain property, read 29 Sep): 6 pages indexed, 86 discovered but not indexed. Sitemap read today, 100 URLs. Jonathan: "I wish to marginally compromise linguistic quality for SEO", then "build".
- Titles cut to 60 characters or fewer with no em dash, keyword first: index, mission, products, human-ai-operating-model, thoughts/first-steps, thoughts/national-care-service, impact, admincore (separator only). Titles are keyword fragments by his ruling; descriptions stay full sentences.
- Descriptions cut to 160 characters or fewer: index, mission, products, proust, human-ai-operating-model, thoughts/first-steps, thoughts/national-care-service, impact. Homepage still names Admin Core, Proust and Advisory (22 Sep rule). Proust description drops Todoist to fit.
- sitemap.xml adds gated-autonomy.html (live, getting impressions, never listed), lastmod 2026-09-07.
- Social card tags (og, twitter) left unchanged on purpose. Homepage static text (S5) held for Jonathan: it changes the one-screen landing design.
- Verifier /opt/qcai/scripts/website/verify_seo_batch1.py written first (html.parser, companion assertions), RED 80/103 on the branch base, GREEN 103/103 after. Mutations seen RED: sitemap entry removed, old title, long description, noindex, bare "AI training", Proust before Admin Core.
- verify_thought_fs.py "article title set" moved to the new First Steps title by this ruling; RED on the old title. verify_seo_products.py GREEN 39/39.
## 2026-09-29 [C] Advisory: AI First Steps offer for micro and small businesses
- Jonathan asked to link Instagram to the advisory page and carry the new pico offer there. New section id="first-steps" sits above THREE WAYS TO START, so the bio link https://quantumcolleagues.org/advisory.html#first-steps lands on it.
- Offer as ruled on 29 Sep: one two-hour session, in person or on video, £149 one off, no contract and no monthly fee. Hook leads with their problem (too much admin, not enough hours). Learning and training charities get the session free. Button goes to #enquire until the Stripe Payment Link exists (payment route ruled Stripe, 29 Sep).
- Verifier /opt/qcai/scripts/website/verify_first_steps.py written first, RED 4/13 on dev, GREEN 13/13 after. The ordering check first matched a CSS comment and was fixed to match the section heading. Mutation (£149 a month added) RED 11/13. verify_advisory_offers.py GREEN 20/20 and verify_advisory.py GREEN 44/44.

## 2026-09-29 [C] Admin Core tile: June artwork restored, wording fixed only
- Jonathan on the c80522e tile: "What's wrong with the orange glow and the dash? Now it just looks like ms clipart". The June artwork (Post9_AdminCore_Hero_1080x1080.png) is back at full 1080, orange glow kept by his ruling as an exception to the 22 Sep no-orange rule.
- Only the body and module lines change: "Run it on your own hardware so your data stays local, or let us manage it for you. Every action is auditable by design." and "Dashboards, Finance, Administration / Correspondence, HR, Recruitment". Gone: "aligned with ISO 42001", rotas, the dash, and the on-premises-only body claim. Headline "Your on-premises AI admin team." is unchanged from June.
- Method recorded in /opt/qcai/scripts/website/fix_admin_core_tile_june_art.py (inpaint and reset). File carried in by the standing upload route (R-2026-09-22-01), sha256 2c31e30c.
- verify_admin_core_tile.py: orange check withdrawn by that ruling; new checks for 1080 size and no "infrastructure" claim. GREEN 13/13; mutation (June original restored) RED.

## 2026-09-29 [C] Admin Core tile replaced: no ISO alignment claim, no rotas, no orange
- The Admin Core tile (products.html card, and the same image inline as base64 on admincore.html) said "Every action fully auditable, and aligned with ISO 42001", listed Rotas, carried an em dash and an orange glow. That breaks the 22 Sep ruling (QC says "auditable by design, built using the ISO 42001 framework", never "aligned"), the 24 Jun rotas ruling and the no-orange rule. Jonathan asked for it fixed on 29 Sep.
- New admin-core-tile.jpg, 1080x1080, House Style v2, built by /opt/qcai/scripts/website/make_admin_core_tile.py to match the ISO pack tile: "The AI back office crew", "Admin Core.", "People decide. AI colleagues do the work.", "Every action is auditable by design.", HR, Finance, Correspondence, Compliance, Dashboards. No ISO line at all, no on-premises-only claim.
- admincore.html now shows the file instead of the 19 KB inline copy; alt texts rewritten without dashes.
- Verifier /opt/qcai/scripts/website/verify_admin_core_tile.py (OCR, hash, orange check) written first, RED 6/12 on dev, GREEN 12/12 after; mutation (old tile and old page restored) RED 6/12. verify_products_packs.py still GREEN 41/41.
- dev was fast-forwarded to main first: two Career & Beyond commits (ec3acd9, 2fbc7f0) had gone straight to main.

## 2026-09-29 Career & Beyond v5.23.2 — GoatCounter, the real service worker and embedded fonts restored
- GoatCounter had recorded nothing since 27 August. The cause was the v5.9.0 deploy (commit 1655145, 27 Aug 18:04 UK): it was rebuilt straight from the master, which never held three production steps that v5.8.0 carried, and every release since shipped without them.
- Restored, exactly as v5.8.0 shipped them: the GoatCounter loader (analytics count again), the real sw.js registration (new visitors since 27 Aug had no offline support because a dev stub browsers refuse shipped instead), and five embedded Poppins weights (the app had been fetching fonts from Google on every visit, against the nothing-collected promise).
- All three now live in the master, not a deploy step, so a plain rebuild cannot drop them again. New verifier verify_v5232_prod.js checks them statically and live: GREEN on v5.8.0, RED 9 on v5.23.1, GREEN on this build. Full regression, smoke and axe clean.
- Commit ec3acd9, sw cache career-beyond-v5.23.2, 269,561 bytes gzipped (the fonts account for the rise). Verified live: GoatCounter counting again, no Google Fonts request, embedded fonts loaded, sw.js registered. GoatCounter holds no record from 28 Aug to 29 Sept; that gap cannot be recovered.

## 2026-09-29 [C] Thoughts: National Care Service post published as a thought
- New thoughts/national-care-service.html from Jonathan's LinkedIn post of 29 Sep, in the QC voice: "PM" written out as Prime Minister, "actual patient care" made "actual care" and "the people it looks after", "a care provider teams' week" made "a care provider's week", hashtags dropped, Admin Core and the mailbox linked. Photo thoughts/national-care-service.jpg (Pexels 24122399, 1200x675, no words) carried in by the standing upload route (R-2026-09-22-01).
- thoughts/index.html lists it first under Social care; sitemap.xml adds the page and bumps thoughts/ to 2026-09-29.
- Verifier /opt/qcai/scripts/website/verify_thought_ncs.py written first, RED 13/34 on dev, GREEN 34/34 after.

## 2026-09-23 [C] Impact: closing call to action leads with Admin Core
- impact.html foot: "Meet Admin Core" is the button, Proust the quiet second link; the line now says Admin Core is live with clients and every contract feeds the ledger. Jonathan: "Yes to Admin Core". verify_impact.py gains the ordering check, GREEN 10/10.

## 2026-09-23 [C] Impact: the ledger shows the one real figure, 2,105 Career & Beyond users
- impact.html: the four zero metrics (people trained, hours, partnerships, reinvested) and their Year-1 goal bars are replaced by a single metric, 2,105 people have used Career & Beyond, figure in the HTML so it reads without script; the count-up keeps working. Note rewritten (no "start at zero", no "pilots from Q3 2026"). Last updated 23 September 2026. Proust line moved to "your own email services" (9 July ruling). Jonathan: "remove the Ledger from impact.html or just replace it with 2105 users on Career & Beyond".
- Verifier /opt/qcai/scripts/website/verify_impact.py written first, RED 2/9 on dev, GREEN 9/9 after.

## 2026-09-23 [C] Products: pack joins the main row (four up), responsive grid, accessibility pass
- Asked by Jonathan 23 Sep: on desktop the pack sat in its own section about a screen and a half down (rendered at 1440px, heading at y=1338), below a row of three that read as complete. It is now the fourth card in the main row: Admin Core, Proust, Advisory, ISO 42001 Starter Pack. The separate PRACTITIONER PACKS section is removed.
- New tile iso42001-pack-tile.jpg (1080px, House Style v2), generated on the Spark by /opt/qcai/scripts/website/make_pack_tile.py so it can be rebuilt.
- Layout: four across on desktop; two by two at 1100px and below; one column at 768px and below. Cards are equal height with the call to action pinned to the foot. Decorative arrows hidden once cards wrap.
- Accessibility: arrows and decorative icons carry aria-hidden; arrow glyphs inside link text hidden from screen readers; a visually hidden h2 gives the row a heading so the outline no longer jumps h1 to h3; chips, primary and ghost buttons moved from flat teal (white on #2D8C6F is about 4.1:1, below AA for small text) to deep teal #1F6B53; visible focus ring for keyboard users; the buy link's accessible name says what it buys, the price and that checkout is on Payhip, starting with the visible text (WCAG 2.5.3).
- Verifier verify_products_packs.py v2, 41 checks across both pages: RED 25/41 before, GREEN 41/41 after; mutations (an arrow exposed to screen readers; chip back on flat teal) each seen RED. A verifier bug found and fixed on the way (it anchored on an HTML comment it strips first); the fixed verifier re-confirmed RED on the untouched page.
- Not fixed here, logged: the Admin Core tile image says "aligned with ISO 42001", which the 22 Sep ruling excludes; it needs a regenerated tile. White-on-flat-teal buttons exist on other pages; a site-wide contrast sweep is due.

## 2026-09-22 [C] Products: pack buy button moved to Payhip for instant delivery
- The ISO 42001 Starter Pack button now points at Payhip (https://payhip.com/b/pwmy3), which takes payment through QC's own Stripe account and delivers the download instantly. Product page checked: correct title, GBP 395, the final four-file zip (234 KB, matching the build).
- Delivery line changed from "delivered by email within one working day" to "instant download after payment". The direct Stripe payment link is removed from the site; it had no delivery path.
- Verifier verify_products_packs.py now expects the Payhip link and the instant-download line, and fails if the Stripe link returns: RED 24/27 before, GREEN 27/27 after; mutation (Stripe link restored) seen RED.

## 2026-09-22 [C] Paid packs moved from Resources to Products & Services
- Ruled by Jonathan 2026-09-22: Resources is free resources and apps only; anything paid lives under Products & Services.
- resources.html restored exactly to its free-only state (a5175b2): the Practitioner packs section and its CSS removed.
- products.html gains a PRACTITIONER PACKS section after the available products and before IN DEVELOPMENT: ISO 42001 Starter Pack, GBP 395, "a practical guide, and fourteen templates each with a prompt to drive it", buy button to the live Stripe link, delivery stated as by email within one working day. Built from the page's own stage-box card; deep blue #2D648C top border marks the pack shelf, buy button deep teal #1F6B53. Page subtitle now counts the pack. CASA runbook still not sold (no deliverable).
- Verifier verify_products_packs.py covers both pages: RED 11/26 before, GREEN 26/26 after; mutations (paid card back on Resources, Advisory link broken, orange button) each seen RED. verify_resources_paid.py retired as superseded.

## 2026-09-22 [C] Resources: paid pack brought to the House Style; ISO wording ruled
- Paid Practitioner packs section moved onto the QC palette: orange (#E8630A) removed; eyebrow and card top border now deep blue #2D648C, so paid packs read as a separate shelf from the teal free cards; Buy button on deep teal #1F6B53 (white on flat teal is only 4.1:1, per House Style v2).
- ISO ruling by Jonathan 2026-09-22: QC describes its own system as "auditable by design, built using the ISO 42001 framework", never "aligned", "conformant" or "built to the standard". A product that teaches ISO 42001 may name the standard factually. Card copy updated to match.
- Verifier verify_resources_paid.py extended with seven House Style and wording checks: RED 14/19 before the fix, GREEN 19/19 after; mutations (orange back on the button; old claim restored) both seen RED.

## 2026-09-22 [C] Resources: paid Practitioner packs section (ISO 42001 pack live)
- New "Practitioner packs" section on resources.html, below the free grid, kept visually distinct (orange accent) so paid packs are never mixed into the "FREE, FOR EVERYONE" grid.
- One card live: ISO 42001 Starter Pack, GBP 395, Buy button to its live Stripe payment link. Delivery stated honestly as "by email within one working day" (fulfilment is manual for now). Claim hedged: "not certification and it does not make you certified".
- CASA runbook deliberately NOT added: no sanitised customer deliverable exists yet, so no Buy button until it does (integrity, PD17). Foreshadowed in the "more on the way" line only.
- Free resource grid untouched. Additive CSS only.
- Verifier verify_resources_paid.py written first, RED 5/12 on the untouched page, GREEN 12/12 after; scoped to the paid section; mutation (ISO link swapped for CASA) seen RED. Logs in /opt/qcai/scripts/website/test_results/.

## 2026-09-22 [C] Mission: Admin Core first, live with clients
- mission.html "What we sell": Admin Core now leads with the chip "Live with clients" (was second, "2026 Pilot spaces open"); Proust second, "Available now". Two standing rulings applied on the way: the "5–50 staff" band is gone from the Admin Core line (4 August, no size limit in copy) and Proust reads "private inside your own email services" rather than Microsoft 365 alone (9 July). Jonathan: "Yes, go ahead."
- verify_seo_products.py gains three checks (order, no pilot chip or staff band, Proust wording): RED 36/39 before, GREEN 39/39 after.

## 2026-09-22 [C] Social Enterprise badge moved to the top of Mission, and onto the landing card
- mission.html: the Certified Social Enterprise block now sits at the top of the page under the faces ribbon, above the mission hero, rather than at the foot; the badge loads eagerly. index.html: a compact badge (44px roundel, "Certified Social Enterprise", member number) under the pills on the landing card, linking to our SEUK directory entry. Ruled by Jonathan 22 September ("move that badge to the top of the mission page, or even the landing page").
- Verifiers unchanged and GREEN: verify_seo_products.py 36/36, verify_thought_fs.py 28/28.

## 2026-09-22 [C] Social Enterprise UK badge links to our directory entry
- mission.html: the Certified Social Enterprise badge now links to our entry in the SEUK directory (directory.socialenterprise.org.uk/s/detail/001PK00000vVIZJYA4) rather than the SEUK homepage. index.html: the same URL added to the Organization sameAs list. Verifier verify_seo_products.py extended with two checks, RED 34/36 before, GREEN 36/36 after.

## 2026-09-22 [C] Search: the site now says what we do, products first
- Cause found on the report from Jonathan that Google and AI answer engines describe us as "AI training": the homepage carried no product names in its text, the Organization record described us as building AI "to fund free training", the CIC record said "free AI and career training" (bare phrase), and Mission and Press carried "sell AI to business" in their descriptions and copy.
- index.html: title and description now lead with AI colleagues for UK business, Admin Core, Proust and Advisory, and the buy side line. Strapline reworded to name and link the three products (supersedes the June strapline). Organization JSON-LD: products first description, slogan, knowsAbout, and hasOfferCatalog with Admin Core, Proust and Advisory linking their pages. CIC JSON-LD says post-AI training and career planning, funded by businesses buying the products.
- mission.html: title, descriptions, subtitle and the training section line moved to the buy side. press.html: descriptions moved to the buy side.
- Verifier /opt/qcai/scripts/website/verify_seo_products.py written first (PD18), RED 11/34 on the live tree, GREEN 34/34 after. verify_thought_fs.py still GREEN 28/28.

## 2026-09-22 [C] Thoughts: First steps (Carousel 15, five pages)
- New thoughts/first-steps.html on the people-decide construction: cover card as hero, the three rules as short paragraphs, pages 2 to 5 in a grid, the five page PDF link, the free guide (guide.html) as the one call to action, close band unchanged. Listed first on thoughts/index.html under "Getting started", added to sitemap.xml (thoughts/ lastmod 2026-09-22).
- Assets: first-steps-cover.jpg, first-steps-page2.jpg to page5.jpg (900px), QC_FirstSteps_LinkedIn_5pp.pdf. Cover photograph Pexels 17006770. Carousel rebuilt 21 September to the five page shape after Jonathan's feedback (one idea per page, one call to action); the same set is filed in OneDrive folder 15.
- Copy rules held: buy side, post-AI training, no sell family words, no hashtags, no em dashes, no ISO claim, QuantumColleagues spelling, Pexels credit in the footer.
- Verifier on the Spark: /opt/qcai/scripts/website/verify_thought_fs.py written first (PD18), RED 6/28 on the untouched dev checkout 22 September 08:31 BST, GREEN after the build (log in test_results/).

## 2026-09-17 [C] Human-AI Operating Model page: OECD quote lifted to a bold band under the diagram
- The OECD callout moved from its lower position (after the threshold model) to a bold navy band sitting directly under the loop and above the three layers, so the global-standard quote is high on the page and hard to miss. White quote on navy, teal eyebrow "The global standard for human-AI working", the OECD/LEGAL/0449 reference and the 47-government line beneath, closing on "people decide".
- The "human determination, a human in the loop" aside was trimmed from the band to keep it punchy at the top; it stays in the white paper. The verbatim OECD quote and the formal reference are unchanged.
- "What this makes possible" is unchanged. No copy elsewhere changed. Verifier 43/43, house rules held.

## 2026-09-17 [C] Human-AI Operating Model page: human-centred strand and OECD anchor
- Lede extended to name amplification and the organisation gaining capacity without headcount, so the page opens on people and the business, not on the control mechanism alone.
- New "Grounded in the global standard" callout quotes the OECD Recommendation on Artificial Intelligence (OECD/LEGAL/0449) verbatim on capacity for human agency and oversight, attributed with the formal reference, the 2019 adoption and 2024 update, and the 47-government adherence, and closes on "people decide".
- New "What this makes possible" three-column section: the organisation flourishes (capacity without headcount), the people are amplified (judgement over drudgery, own the capability not a contract), the wider ecosystem grows (profits fund free post-AI training).
- Copy rules held: buy side, post-AI training, no sell words, no ISO or certification claim (OECD referenced as a standard we draw on, not a certificate held), hedged regulator wording unchanged, no client names, no em dashes, company numbers only.
- Verifier verify_hai_operating_model.py extended to 43 checks (OECD citation, the human-agency quote, the new section, the ecosystem language); seen RED 39/43 on the prior head, GREEN 43/43 after (log hai_operating_model_2026-09-17_155706.log).

## 2026-09-17 [C] Human-AI Operating Model page, white paper request form, Resources card
- New page human-ai-operating-model.html: the three layer model (your people, the approval gate, AI colleagues) with the 1120x630 muted autoplay loop QC_OperatingModel_Exploded_Faces_web.mp4 and its poster, the consequence test, the threshold model, and the white paper request form. Built on the gated-autonomy-white-paper.html pattern: FormSubmit ajax to information@ with subject "White paper request: Human-AI Operating Model", best-effort HubSpot capture, personal reply with QC_HumanAI_OperatingModel_WhitePaper_Ed1.pdf. The PDF is not served from the site.
- Three web assets added on dev through the GitHub upload page (e0847df) and the page through the same route (548f60b), because the Spark MCP has no binary transfer and the anonymous upload route is an open security finding. Page metadata, ld+json and social tags point at this page, not advisory.html; og:image is the poster. Missing .ac-model and .ac-blocks CSS and the qc-faces.js script were added so the three blocks and the faces ribbon render as on admincore.html.
- resources.html: fifth resource card after Gated Autonomy, "WHITE PAPER · HOW WE RUN AI", linking the page. mission.html: one link under the products line. sitemap.xml: page added, lastmod 2026-09-17.
- Copy rules held: buy side, post-AI training, no sell family words on the new page, no ISO or certification claim, "designed to support what your sector's regulator expects", no client names, no em dashes, no mechanism detail beyond the 4 August posts, company numbers only, Pexels credit in the footer.
- Verifier on the Spark: verify_hai_operating_model.py written first (PD18), RED 10/39 on the untouched checkout 16 September, GREEN 39/39 after. Logs in /opt/qcai/scripts/website/test_results/.

## 2026-09-15 [C] Advisory: three fixed-scope offers under Advisory
- New "THREE WAYS TO START" section on advisory.html between "How an engagement runs" and "Who it is for": AI Adoption Kick-start (two days, including the Accelerate workshop), AI Implementation and Governance Review (one day), and AI Implementation and Governance Review (Care Sector) (two days). Each card links to the enquiry form. No price on the page, "Talk to us" only, per the standing rule.
- Additive CSS only: a three-up .offers grid reusing the existing .stage-box card, collapsing to one column at the phone breakpoint, and an .offer-cta link style. No existing rule changed.
- Copy rules held: no internal codename ("our proprietary methodology"), general offers say "your regulator" and "auditable by design", no ISO 42001 claim, no em dashes. The care offer names CQC in the hedged form "supports the CQC Regulation 17 conversation" only; ruled by Jonathan 2026-09-15, and the 7 September "no CQC on advisory" check in verify_advisory.py is replaced by a hedged-form-only check, seen RED against "CQC approved".
- Verifiers on the Spark: verify_advisory_offers.py written first, RED 9/20 on the untouched page, GREEN 20/20 after; verify_advisory.py GREEN 44/44. Logs in /opt/qcai/scripts/website/test_results/.

## 2026-09-13 Career & Beyond v5.23.1 — touch taps on the tree front door
- On a phone, taps only registered within ~40 units of the thin drawn branch line, so tapping a branch's name pill did nothing, and the mouse-vs-touch detection on the tap was unreliable. Fixed.
- Every branch now carries a full-width invisible tap target, and a tap is matched to the branch actually touched (label, line or leaf) rather than by distance to the line. First tap on a phone selects and names the branch, a second tap opens it, and tapping a different branch re-selects. Desktop mouse behaviour is unchanged.
- Commit 08b9d5b, sw cache career-beyond-v5.23.1, 232,946 bytes gzipped. Verified RED on v5.23.0 and GREEN on the fix in real Chromium (five touch checks added) and live on the phone-width site; smoke and axe clean.

## 2026-09-13 Career & Beyond v5.23.0 — the living tree front door
- The home screen becomes the tree. Eight named, touch-responsive branches replace the picture-plus-three-buttons front door: a draw-on entrance, a name in a pill at each tip, and until the first touch the tree lights each branch in turn to show what a touch does. Near a branch it fills with colour and says what the work is; a click opens it, and on a phone the first tap names it and the second opens it.
- The tree is now the front door. One "Not sure? Find my next job" button sits beneath it (the guided path), with the skills finder and Ask the tree as quiet links. Life beyond work is the top branch, so it is no longer a separate button.
- Keyboard: each branch is a focusable button (focus lights it, Enter opens). Reduced motion shows the finished tree at once. Dark theme unchanged. The tree breathes on the compositor and runs no per-frame JavaScript once settled; the old 6.2s hero timeline and leaf-drop loop are gone.
- Nothing else in the app changes. Bundle career-beyond.html, sw cache career-beyond-v5.23.0, 232,844 bytes gzipped, commit ed59298. Verified in real Chromium desktop and mobile (36 checks) and live in Chrome; the guided path and every earlier screen re-checked; smoke and axe clean.

## 2026-09-08 Career & Beyond v5.22.0 + v5.22.1 — the Engineers branch, the guided path, and a count fix (logged after the fact)
- v5.22.0 (commit c7cacc9) shipped two things together. The guided path (v5.21.0): "Find my next job" asks one question per screen with big buttons, the full screens kept behind quiet "More" links, and the role dossier collapsed to job, pay and next step with a "See the whole job" expander. And the eighth branch, Engineers, with Family 1 (mechanical, electrical and manufacturing): nine roles, honest technician-up ladders, pay from the National Careers Service, a readiness graph and a See-it-done video each. The whole tree was redrawn for eight branches.
- v5.22.1 (commit 692cd78) fixed home-screen counts the new branch had made stale.
- These two releases went live in September but were not recorded here at the time; logged now for the record.

## 2026-09-11 [C] Pilot copy: Q3 -> 2026 Pilot spaces open
- Replaced the stale "Q3 pilot places open" wording with "2026 Pilot spaces open" across mission.html, products.html and admincore.html: the two product chips, the Admin Core pilots section heading, the JSON-LD Service description, the descriptive lines, and the two apply buttons ("Apply for a 2026 Pilot space").
- All remaining "Q3" pilot framing removed. #pilot anchors/ids and chip CSS classes unchanged. Buy-side and post-AI wording untouched.

## 2026-09-08 [C] Thoughts blog launched
- New /thoughts/ section: index plus first article, "You don't need to burn cloud tokens on every job." (AI Thoughts for SMEs No. 1).
- Added Thoughts to the homepage About-nav between Mission and Press; appended to footer link rows site-wide for reach.
- sitemap.xml updated. House rules held: buy-side, post-AI training wording, no ISO claim, company numbers only, no residential address.

# CHANGELOG — quantumcolleagues-website

Newest first. One entry per change, written when the change is made.

This file did not exist before 29 July 2026. PD3 requires a changelog to be read
before any file is edited and updated after every individual change, so it starts
here. Everything before this date has to be read out of `git log`.

---

## 2026-09-14: Thoughts, "People decide. Agent colleagues do the work." (Carousel 14a)

Branch `feature/thought-people-decide` off dev. Jonathan's ask on 14 September: add
Carousel 14a to the weekly blog using the PDF, with his post text. Verifier written first
and seen RED 5/23 before any edit: `/opt/qcai/scripts/website/verify_thought_pd.py`, logs
in `test_results/` beside it. GREEN 23/23 after.

### thoughts/people-decide.html, new
- Built on the `dont-burn-cloud-tokens.html` construction. The navy thought card is
  replaced by the Carousel 14a group card as the hero image (nine faces, Human Strand
  scheme), then his post text in the article body, then pages 2 and 3 of the carousel
  side by side and a link to the three page PDF. Close band and footer unchanged.
- Text is his 14 September post with three touches: the brand spelt QuantumColleagues,
  "amplifying outputs" read as "amplifying the outputs", and one sentence added after the
  threshold model paragraph, "Anything with real world consequences stops with a named
  person, and their decision is logged against them." (the card's own line). The LinkedIn
  hashtags are left off, per the standing rule that hashtags are not coded into the site.
  "Get in touch" links to contact.html.
- Meta and Open Graph describe the piece; og:image is the group card.

### thoughts/ assets, new
- `people-decide-card.jpg`, `people-decide-page2.jpg`, `people-decide-page3.jpg` (900px
  web copies of the carousel pages) and `QC_PeopleDecide_LinkedIn_3pp.pdf`.

### thoughts/index.html
- New item at the top of the list, label "Safe and responsible AI", dated 14 September.

### sitemap.xml
- `thoughts/people-decide.html` added; `thoughts/` lastmod moved to 2026-09-14.

---

## 2026-09-07, evening: QC phone number on the site

Jonathan's go, 7 September, after the CircleLoop number +44 333 880 0712 went live for
QuantumColleagues. Verifier written first and seen RED 21/41 before any edit:
`/opt/qcai/scripts/website/verify_phone.py`, logs in `test_results/` beside it. GREEN
41/41 after; `verify_advisory.py` re-run GREEN so nothing regressed.

### contact.html
- New "Call us" info box under "Email us directly", tel: link to +443338800712, display
  form 0333 880 0712, note that a message is returned the same day.
- Meta, Open Graph and Twitter descriptions now mention the number.

### All 16 pages with the company small print
- The small print line carries "Tel 0333 880 0712" as a tel: link after the company
  number. Both separator forms (`&middot;` and the literal middle dot on
  proust-privacy.html) handled.

### index.html
- Organization JSON-LD (#org) carries `telephone` "+44 333 880 0712".

Promoted to main on Jonathan's go ("Promote"), 8 September 2026, 11:25 UK: dev fast-forwarded to
main at 59b237c, both verifiers green immediately before, live page checked after (tel link on
contact.html, telephone in the homepage JSON-LD). Note: this repo has no promote.sh; the
fast-forward with the verifier gate is the route this repo has always used. PD5 gap logged.

---

## 2026-09-07, later: products page shuffle, Advisory in the top row, Project Manager below

Jonathan: "Why don't we shuffle this so Services are on the top line too and PM is on
the next level down (as it's not available yet)?" Agreed, and it also brings Admin Core
to the front, which the earlier entry had flagged.

### products.html
- Top row is now Admin Core, Proust, Advisory in the three stage construction with the
  arrows kept. The Services section is gone.
- New IN DEVELOPMENT section after the row, subtitle "The next colleague is being built
  now.", carrying the Project Manager tile in the single tile row.
- Subtitle now "Two products and one advisory service, available now. One mission. Each
  earns the next."

### Verifier
- `/opt/qcai/scripts/website/verify_advisory.py` re-ruled: Admin Core first, Advisory in
  the top row before Project Manager, Project Manager under the IN DEVELOPMENT heading.
  Seen RED 41/44 against the previous dev tree, GREEN 44/44 on this one.

---

## 2026-09-07: Advisory service page, Products & Services rename

Branch `feature/advisory` off `dev` (dev first fast-forwarded to main `aaed67b`, ten
Career & Beyond commits that had gone to main through the GitHub web UI). Spec:
`claude/ADVISORY_PRODUCT_SPEC.md` in the business project. Jonathan's rulings in
session: Advisory tile last, after Project Manager; the nav item becomes "Products &
Services" site wide with `products.html` keeping its address; no price on the page,
"talk to us" only. Verifier written first and seen RED 7/40 before any edit:
`/opt/qcai/scripts/website/verify_advisory.py`, logs in `test_results/` beside it.
Mutation run (bare "AI training" inserted, nav label reverted, tile link broken) went
RED 37/42 for those reasons, so the checks are live. GREEN 42/42 on the final tree.

### advisory.html, new
- Built on the `admincore.html` construction: header with a "Products & Services"
  back link, strapline, faces ribbon, Trafalgar and teal, Poppins.
- Eyebrow "AI Advisory", headline "We build your capability, not your dependency.",
  standfirst from the spec. Sections: What you get (the four approved bullets, tile
  alongside), How an engagement runs (Map, Build together, Hand over, closing on "The
  best AI advisers work themselves out of a job."), Who it is for (SMEs, regulated
  businesses, hedged as "designed to support what your sector's regulator expects", no
  regulator named), Why we do this (buy side model, post-AI training, link to
  mission.html).
- Enquiry form: name, email, message, FormSubmit relay to
  information@quantumcolleagues.org, subject "Advisory enquiry from {name}", no
  HubSpot capture and no tracking. Same success and failure handling as the Admin Core
  form.
- Meta: title "AI Advisory for SMEs and regulated businesses", plain description,
  Service JSON-LD. No em dashes, no ISO claim, no client named.

### advisory-tile.png, new (second cut, same day)
- First cut was a flat navy tile in the Project Manager construction. Jonathan ruled
  "use one of the photos from the LinkedIn carousel, preferably from the first page
  rather than that advisory blue tile. I like the little green logo." Second cut is
  the Human Strand construction: the page 1 carousel photograph (Pexels 3184291,
  fauxels) graded into navy from the foot, wordmark top left, the teal route glyph
  kept beside "Advisory", "You own the capability, not a contract.", "Map · Build
  together · Hand over", thin orange rule, "Do some good with AI." and the URL in the
  footer, "Photo: Pexels" credit. 1080x1080 PNG, built in the session with Poppins.

### products.html
- Page title "PRODUCTS & SERVICES", subtitle "Three product categories and one
  advisory service. One mission. Each earns the next."
- New SERVICES section after the three product stages and before Partner With Us,
  carrying the Advisory tile in the stage-box construction with a teal top rule and
  "Explore Advisory" link. Two CSS rules added for the single tile row.
- Title, Open Graph and Twitter titles and the shared description reworded to cover
  products and services; Advisory Service added to the JSON-LD graph.
- The lede read "funds supporting AI training"; that is the banned phrase and it now
  reads "funds that support free post-AI training". Pre-existing, fixed in passing.
- Not changed, flagged for Jonathan: Proust still sits before Admin Core in the stage
  row, against the standing "Admin Core first" rule. Reordering the tiles was not
  asked for.

### index.html, guide.html, resources.html, admincore.html, proust.html, mission.html
- Every label on a link to `products.html` now reads "Products & Services" (nav pills
  on the home page, the Mission · Products footers on the guide and resources pages,
  the back links on the Admin Core and Proust pages, and the two mission page links).

### sitemap.xml
- `advisory.html` added after `products.html`.

---

## 2026-09-04: Career & Beyond v5.20.0, the front door

Deployed on Jonathan's explicit "Push 20.0". career-beyond.html and sw.js (career-beyond-v5.20.0).

- Step one of the simplification for people with little patience and for the over 50s. The
  home screen is now the title, one line, three big choices (Find my next job, Life beyond
  work, What skills have I got?) and a quiet Ask the tree link, with the choices above the
  tree picture so they are on the first phone screen. Ten buttons become four, 213 readable
  words become 118. Nothing is removed from the app: every old home destination is in the
  Tree menu, which gains the seven quick questions.
- Verifiers and before/after screenshots in the org OneDrive under
  Career Tree App\build_records\v5.20.0_staged. 225,720 bytes gzipped.

## 2026-09-04: Career & Beyond v5.17.0, v5.18.0 and v5.19.0 deployed together

Deployed on Jonathan's explicit "Push". Five files: career-beyond.html, sw.js
(career-beyond-v5.19.0), cb-faces.webp, cb-grain.png (new), CHANGELOG.md.

- v5.17.0: Skilled Hands learning path completed, 28 -> 50 packs, all 15 roles across five
  specialisms; the focus picker now appears on that path.
- v5.18.0: Creative & Cultural learning path, the whole branch, 47 packs, 12 roles, four
  specialisms. Three of six branches now have complete paths.
- v5.19.0: weight pass. The faces band and the paper grain texture leave the HTML as
  cb-faces.webp and cb-grain.png, both cached by the service worker. Home screen verified
  pixel-identical in Chromium. Bundle 246,173 -> 225,850 bytes gzipped.
- Every learning source fetched and confirmed on 4 Sept 2026; verifiers, logs and screenshots
  in the org OneDrive under Career Tree App\build_records\v5.17.0_staged, v5.18.0_staged and
  v5.19.0_staged.

## 2026-09-04: Career & Beyond v5.16.1, hotfix for the Ask row regression in v5.16.0

Deployed on Jonathan's explicit go. One CSS rule in career-beyond.html, sw.js to
career-beyond-v5.16.1.

- v5.16.0 let the Ask input shrink (min-width:0) but the base .btn rule is width:100%,
  so inside the flex row the button took the whole row and the input collapsed to a
  sliver at every width. Fix: `.askrow .btn{width:auto;flex:0 0 auto;...}` so the
  button sizes to its label. Verified in real Chromium at 360, 390 and 1280px: input at
  least 150px wide, button inside the viewport. 237,269 bytes gzipped.

## 2026-09-03: Career & Beyond v5.16.0, Human-Essential learning path completed, focus picker, two phone layout fixes

Deployed on Jonathan's explicit instruction ("Deploy all of this, or promote then deploy"),
committed on dev and fast-forwarded to main.

### career-beyond.html (v5.16.0) and sw.js (career-beyond-v5.16.0)
- Learning layer: LEARN_DATA.human goes from 36 to 58 packs, so every one of the 12
  Human-Essential roles has a full learn / practise / check path. 22 new packs, every
  source real, free, UK and fetched on 3 Sept 2026.
- Learn screen: "Show the skills for" focus picker, one chip per complete specialism
  plus "All of this branch". Hidden on branches with one complete specialism.
- Live bug fix: the two-column "Where are you now" grid overflowed phones, clipping the
  right-hand column of cluster cards since v5.6.1. minmax(0,1fr) tracks and 80px compact
  avatar padding.
- Live bug fix: at 360px the Ask button sat off the right edge. min-width:0 on the input.
- 237,239 bytes gzipped against the 256,000 budget. Verifiers, logs and screenshots in
  the org OneDrive under Career Tree App\build_records\v5.16.0_staged.

## 2026-08-28: Proust page refresh, independent-assistant framing and beach hero

Jonathan asked for a Proust page that is more fun, reads clearly as an independent
assistant with its own identity, uses less technical language, and stops claiming
Google Workspace. Deployed through the GitHub web UI in Chrome, because the cloud
sandbox git proxy does not authorise this repo for direct push or API.

### proust.html, rewritten
- New hero: the beach image from the June "Proust (Beach)" Instagram carousel
  (Slide 1), with the carousel dots and the URL watermark stripped, saved as
  `proust-beach-hero.webp` (760px). It carries the baked line "Switch off. It won't."
- Independence band "Not a mail app. A proper assistant." rebuilt as live text from
  carousel Slide 2, with own-name and own-mailbox wording, and Todoist added.
- New "Connects to what you already use" row: Google, Microsoft, Todoist.
- Removed the "Works with Google Workspace" section and the "runs inside your tenant"
  framing. Cut the jargon (OAuth, scopes, agent memory, "channel-ready").
- Privacy kept honest and per model: Managed is processed in QC's own private UK or
  EU environment, Appliance never leaves your site. "Auditable by design", no ISO
  conformity claim. No blanket "data never leaves your organisation".
- Founding circle form, the faces ribbon, the footer and the form script are unchanged.
- Title and meta reworded to the new positioning. No em dashes in the new copy.

### New asset
- `proust-beach-hero.webp`, cleaned from carousel Slide 1. `Post2_Proust_1080x1080.png`
  is no longer referenced, and is left in the repo.

---

## 2026-08-26, later — Preferred Source made prominent, with Google's own badge

Branch `feature/google-preferred-source-prominent` off `dev`. Jonathan's ruling on the
first cut: "hardly up there in lights", then "Prominent and with a Google element visible
... I don't want to break the design anywhere."

### The Press page strip

A `follow-google` band sits at the top of the Press page, above the first release, in the
same construction as the existing media contact card: Trafalgar ground, 4px radius, teal
on dark eyebrow reading "Preferred source", white Poppins 700 heading "Follow us on
Google." with the teal full stop, one line of copy, and Google's official
"Add as a preferred source on Google" badge on the right as the link. On phones the band
stacks and the badge drops under the copy. Hover and keyboard focus put a teal ring round
the badge.

The badge is Google's own artwork from the official asset pack
(`google_preferred_source_badge_all_languages.zip`, English, light theme, 2x), committed
as `google-preferred-source-badge@2x.png` and drawn at 169 CSS pixels wide, so it is crisp
on retina screens. It replaces the plain text line that sat at the very foot of the page
this morning, which is removed.

### Why the static badge and not Google's JavaScript button

Google offers a script (`publisher.js`) that renders a live button. It was tried and
rejected for this site: the sandbox used to build and verify pages cannot reach
news.google.com, so the button could not be rendered or screenshotted before going live,
and a band that depends on a third party script to look right is exactly the kind of
thing that breaks a design silently. The official badge is a normal image with a normal
link, it renders identically everywhere, and Google's documentation lists it as a
supported route.

### The footer line, every page

Every page carrying the company number footer line gains "Follow on Google" after
"Privacy" (after "Photos: Pexels" on `privacy.html`, which has no Privacy link), fifteen
pages, inserted by script so nothing was retyped. `career-beyond.html` has no such footer
and is untouched.

Verifier: `qcweb-preferred-source-verify.py`, now 18 checks, seen RED 9/18 before the
change.

## 2026-08-26 — Google Preferred Source link on the Press page

Branch `feature/google-preferred-source` off `dev`, after `dev` was fast-forwarded to
`main` (it had fallen six commits behind). `press.html` and this file only.

### The link

Google's Preferred Sources lets a reader pin a site so it shows more often in Top
Stories, AI Overviews and AI Mode. quantumcolleagues.org is already listed in Google's
source preferences tool, confirmed by Jonathan on 26 August, so the link works today.

Implemented as a plain text link to the Google deeplink
`https://www.google.com/preferences/source?q=quantumcolleagues.org`, in a second
`assets-note` paragraph under the media contact card. Google's own JavaScript button
(`publisher.js`) was considered and rejected: it adds a third party script to the site
for no gain over the plain link, and the plain link keeps house styling. Google's
documentation says neither route is required to appear as a preferred source, and there
is no Search Console step.

Press page only. The homepage card is deliberately left alone.

### One thing fixed that was not asked for

`.contact-card a` was `var(--trafalgar)`, navy, on a `var(--trafalgar)` navy card, so
the media contact email link had been invisible. Now `var(--teal-on-dark)`, the token
the card already uses for its label.

### June launch release wording, fixed on Jonathan's "fix"

The June launch release on this page said "AI training" three times (the headline, the
standfirst and the first paragraph; the earlier entry above miscounted it as twice, and the
verifier caught the third) and "sells AI" once, against the standing post-AI training and
buy side rules. It was flagged rather than edited because it is an issued release with a
citable address, and Jonathan ruled "fix" on 26 August. The headline now reads "funding
post-AI training for every generation", the standfirst opens "Businesses buy AI from QuantumColleagues, and the
revenue funds post-AI training", and the first body paragraph reads "Businesses buy AI
tools from QuantumColleagues, and the company channels what it earns into post-AI
training". Nothing else in either release moved.

Left alone, deliberately: the two pull quotes attributed to Jonathan ("We sell AI to
businesses precisely so we can build things like this" and "we sell genuinely useful AI
to businesses"), because they are his words in quotation marks and rewording a quotation
is his call; and the site-wide meta and Open Graph description ("We sell AI to business so
we can teach it to everyone else"), which is shared across pages and wants one sweep, not
a one-page edit.

Verifier: `qcweb-preferred-source-verify.py`, now 12 checks. Seen RED 6/9 before the
link, and RED 3/12 before the wording fix.

## 2026-08-10 — Homepage strapline and menu

Branch `feature/home-nav-strapline`. Homepage only: `index.html` is the one page
carrying the six-link row, so nothing else needed touching. Branched off `main`
rather than `dev`, because `dev` was two commits behind at the time; merging this
back through `dev` re-syncs it.

### The strapline

Was Poppins 400 at 1.1rem in `#6b6e8a`, uppercased by CSS. Now Poppins 700 at
1.8rem in charcoal `#34343C`, sentence case, with the full stop in teal exactly as
the wordmark does it.

The casing matters beyond the weight. The brand note says the strapline is
"Do some good with AI." with that exact casing. The HTML already said it that way
and the CSS then uppercased it, so the rendered page had never shown the strapline
as written. Charcoal is the colour the palette already nominates for the bold
tagline, so nothing here is invented.

### The menu

Was six links inside the tagline paragraph separated by literal `&middot;`
characters, which is why Contact orphaned onto its own line. Now two real `<nav>`
elements with `aria-label`s:

- **Quiet row:** Mission, Press, Contact. League Spartan 500, small uppercase,
  Trafalgar `#1C3E5E`.
- **Pills:** Products, Resource & Apps, Career & Beyond. League Spartan 600 in
  deep teal outlines. Hovering or tab-focusing one fills it solid deep teal with
  white text while the other two drop to 42% opacity, so only the one you are on
  is lit.

`Resources` is relabelled `Resource & Apps` in the menu. The href is unchanged and
`resources.html` itself is untouched.

League Spartan 500 and 600 added to the font request. It is named in the brand note
as the face for navigation and links and had never been loaded on any page.

### Two things fixed that were not asked for

**The card was clipped on short viewports.** `body` had `overflow: hidden` while
the card is centred in a `min-height: 100vh` stage. On a phone held sideways,
844x390, the card ran 66px past the bottom of the screen on `main` with no way to
scroll to it, so the links were unreachable. Changed to `overflow-x: hidden`. The
mosaic is `position: fixed`, so vertical scrolling costs nothing and only happens
when the card genuinely does not fit. Verified: the foot of the card is reachable
at 844x390 and nothing scrolls on any viewport that already fitted.

**A contrast regression I introduced and then caught.** The quiet links were first
set in dusk `#6F6772`. The card is `rgba(255,255,255,0.90)` over a navy body, so it
composites to `#e6e6ea`, where dusk measures 4.37:1 and fails AA. Lighthouse
accessibility dropped from 100 to 94. Moved to Trafalgar `#1C3E5E` at 8.88:1 and
the score returned to 100. Recorded because the intuition was wrong: the worst case
for dark text on a translucent card is the darkest blend, not the lightest.

### Contrast against the composited card

| | ratio | |
|---|---|---|
| Strapline, was `#6b6e8a` | 4.0 to 4.85 by tile | borderline, failed on darker tiles |
| Strapline, now charcoal `#34343C` | 9.91 | pass |
| Old link colour `#2D8C6F` | 3.57 | failed |
| Quiet links, Trafalgar `#1C3E5E` | 8.88 | pass |
| Pill ink, deep teal `#1F6B53` | 5.13 | pass |
| White on a filled pill | 6.39 | pass |

### Verifier

`home_checks.mjs`, written before the build. 24 checks, all passing: real `<nav>`
elements, no middle dots, League Spartan requested and applied, strapline case,
weight, colour and teal full stop, pill order and hrefs, hover lights one and dims
the other two, real Tab-key focus does the same and draws a focus ring, touch
fallback fills the pills where there is no hover, reduced motion drops the
transition, and the card is reachable at six viewport sizes from 1440x900 down to
844x390.

### Lighthouse, desktop

Performance 90 to 90. Accessibility 100 to 100. Best practices 96 to 96. SEO 100 to
100. Page weight 17 KiB to 26 KiB, which is the League Spartan request.

### Noted, not fixed

The tagline paragraph is `#9a9cb8`, roughly 2.3:1 against the card. axe does not
flag it and it is outside this change, but it is the weakest text on the page and
deserves a decision of its own.

---

## 2026-08-07 — Privacy Policy page, footer links and form notices

Branch `feature/privacy-policy`, off `dev`.

### Why

A LinkedIn lead gen form for Admin Core cannot pass LinkedIn review without a
privacy policy URL that resolves to a real policy document. The site had none.
`proust-privacy.html` covers Proust only and says so.

### What changed

- **`privacy.html` added.** The company-wide UK GDPR privacy policy. It reuses the
  `proust-privacy.html` template unchanged, so there is no new CSS and no new asset.
  Every processor named in it was read out of this repository rather than assumed:
  HubSpot on the EU endpoint (portal 147863903), `formsubmit.co`, Microsoft 365,
  LinkedIn, GitHub Pages and Google Fonts. The no-cookie claim was verified by
  grep: no analytics, no tag manager, no advertising pixel anywhere in the repo.
  Career & Beyond's `localStorage` use is disclosed as on-device only.
- **Footer link on 14 pages.** ` · Privacy` appended to the legal line that every
  page already carries. The main menu is deliberately untouched, per Jonathan.
- **Notice under the submit button on 6 form pages:** contact, guide, admincore,
  how-we-grow, proust, gated-autonomy-white-paper. This is the placement that
  matters, because it sits where the person actually hands data over.
- **`sitemap.xml`** now lists `privacy.html`.

### Deliberately not claimed

No ICO registration claim, because registration has been outstanding since
11 June 2026. No named security control such as multi-factor authentication,
because credential rotation is still open on the Planner. Both to be added once
true.

### Verification

All 15 changed pages rendered in headless Chromium. Every page carries the
footer link, the six form pages carry two links each, zero JavaScript errors,
`sitemap.xml` parses as valid XML.

### Open for Jonathan

`formsubmit.co` is a third-party US relay receiving name, email and message on
four forms that already post to HubSpot. It is disclosed in the policy. Removing
it is the cleaner answer.

---

## 2026-07-30 — Remove the Pexels API key from the browser

Branch `feature/pexels-key-removal`, off `dev`.

### The problem

`qc-faces.js` held a live Pexels API key in plain text. It was committed in
`ddd0168` and loaded by ten pages. Rotating it would not have fixed anything: the
script runs in the visitor's browser, the browser has to send the key to Pexels
itself, so any key in that file is readable from the network tab whether or not it
sits in the repository. A replacement key would have been public the day it shipped.

Quota at the time of the change was 25,000 requests a month with 24,955 unused, so
nothing had been abused. The exposure was the allowance and the account, not data.

### The fix

The API call is gone from the browser. The pool of 449 photographs was captured once
from the same sixteen queries the engine used to run, and is now held in the file as
a compact list. Photographs are still served from the Pexels CDN exactly as before
and the "Photos: Pexels" credit is untouched.

Encoding: a bare number means `/photos/<n>/pexels-photo-<n>.jpeg`, a string of the
form `<n>.png` means the same path with that extension, and a string containing a
slash is a literal path after `/photos/`. Reconstruction was checked against the
captured set and rebuilds all 449 URLs exactly, none missing and none extra.

`localStorage` caching went with it, because there is nothing left to cache.

### What changed for a visitor

Sixteen API calls per page became zero. The mosaic behaves identically: same tile
size, same brand colours, same fade in, same shuffle. The file grew from 4,484 to
8,162 bytes, which is a fair trade for removing sixteen network round trips on every
page load.

### Verified

All ten pages that load the script were rendered before and after in headless
Chromium. Before: 16 calls to `api.pexels.com` per page. After: none, and every tile
receives an image. The one console error present is a blocked
`fonts.googleapis.com` request, which appears identically before and after and is an
artefact of the build environment.

`images.pexels.com` is not reachable from the build container's browser, so the
faces could not be seen there. The URL list was therefore proved on a real network
instead: forty entries drawn at random from the pool, rebuilt with the same function
the shipped file uses, all forty loaded at 220x220.

### Still to do, and it is Jonathan's

The old key is still valid until he revokes it in his Pexels account. Nothing breaks
when he does, because the site no longer calls the API. The key also remains in git
history at `ddd0168`; once revoked that is a dead string and rewriting the history of
a public repository is not worth the disruption.

---

## 2026-07-29 — Admin Core page, operating model visual and three stale claims

Branch `feature/admin-core-model`, off `dev`. Not promoted. Not deployed.

### Added

- `admin-core-model.html` — the Human-AI operating model visual, copied from
  `OneDrive\Quantumcolleagues\website\_handover\admin-core-model.html` with no edit
  of any kind. 3,430,077 bytes,
  sha256 `f7c2d2e8431c6feef0d9ab0da7ff1450186abe73826532eb8ba9713c91e9c183`,
  identical to the handover file. Self-contained: Three.js, five fonts and nine
  images are all inlined as base64.
- `admin-core-model-poster.jpg` — a 1600x1000 still rendered from that file at
  1.5x and downscaled. 140 KiB. Served below 820px in place of the visual, and to
  anyone with JavaScript off.
- `admincore.html` — the visual embedded as the first section under the page
  header, with the approved eyebrow, headline, standfirst, three blocks and call
  to action.

### Changed, the three fixes required with this change

1. **"Pilots Q3 2026" removed.** It sat in two places: the page subtitle
   (`SME Assist — Pilots Q3 2026`) and the eyebrow above the sign-up form
   (`Pilots opening Q3 2026`). Both are gone. Admin Core is live with clients,
   Jonathan's ruling of 26 July 2026. The sign-up heading now reads
   "Talk to us about Admin Core."
2. **"Rotas" removed as a capability.** The `Rotas & scheduling` feature item is
   gone and `Dashboards & reporting` becomes `Dashboards & coordination`, which is
   the replacement Jonathan set on 24 June 2026. The `ROTAS` row in the sample
   dashboard is now a `CORRESPONDENCE` row. Rostering is not in the product design.
3. **The premises claim is split by delivery model.** It was stated
   unconditionally, which is true of the Appliance and false of Managed. Every
   place it appeared has been scoped:
   - the lede, replaced wholesale by the approved standfirst;
   - `On-premises by design` / `Runs on your own hardware` → `Auditable by design`
     / "Take it Managed by us, or as an Appliance on your own hardware";
   - the audit strip → "On the Appliance your data never leaves your premises. On
     Managed it is processed in our private inference environment in the UK or EU";
   - "A sample of the back-office view — real-time, on your infrastructure" →
     "in real time";
   - "Admin Core runs on your hardware. That's not a compromise — it's the point"
     → "Two delivery models... The steps below describe the Appliance";
   - the regulated-sectors column and the social image alt text, same treatment.
   The `HOW IT DEPLOYS` steps still describe the Appliance journey only. They are
   now labelled as such rather than rewritten.

### Changed on Jonathan's ruling, 29 July 2026, before promotion

The sign-up block still carried the stale pilots claim in other words. It said the
product was being piloted "before wider release" and that there was "No cost to
pilot". Both contradict Admin Core being live with clients, and the free offer
contradicts the record, which says the founder cohort rate is paid and has never
been given a figure. Replaced with copy that says the product is running with
clients, makes no price claim and makes no free claim. The button reads "Get in
touch" and the confirmation no longer refers to pilots opening.

The form's `_subject` is left as "Admin Core pilot interest" deliberately. Jonathan
triages the information@ inbox on that string and changing it would break what he
already recognises. It is internal and never seen by a visitor.

### Changed, not asked for, and why

- **A static poster below 820px.** The brief said the file switches its own layout
  under about 820px and told me to check rather than assume. It does not. Its only
  media query is `max-width: 860px` and it adjusts type, not the scene. At 390px
  the labels collide into unreadable text at every aspect ratio tried, 16:10, 1:1,
  3:4 and 9:16. Phones now get the still, which carries the same message, and
  desktop keeps the exact file. Reverting this is three blocks: the `<img>`, the
  `.ac-model-poster` CSS, and the poster file.
- **The 3.4MB fetch is deferred by IntersectionObserver, not by `loading="lazy"`.**
  Lazy alone did neither of the two things wanted: Chrome fetches a lazy iframe
  that is `display:none`, so phones downloaded 3.4MB to show a 140 KiB poster, and
  its distance threshold is wide enough that a section this high on the page always
  qualifies. The iframe now carries `data-src` and the observer sets `src` on
  first intersection, armed after `load` and two frames so a deep link such as
  `#pilot` has finished scrolling. A `<noscript>` block shows the poster instead.
- **The iframe's display moved out of its `style` attribute.** The supplied snippet
  carried `display:block` inline, which beats a stylesheet rule, so the 820px rule
  above never won and phones rendered an empty 214px navy box under the poster.
  Width, aspect ratio and border moved to `.ac-model-frame` with it.
- **The poster links to itself,** with a "tap to enlarge" label, so a phone reader
  can open and pinch-zoom it. At 342px wide the labels inside the still are small.
  A purpose-made portrait poster would read better and only the design chat can
  lay one out. The three text blocks carry the message meanwhile.
- **A pre-existing mobile overflow fixed.** At 390px the page had a horizontal
  scroll of 510px against a 390px viewport, caused by the fixed-width
  `Register interest` button in the sign-up form. This is on `main` today and is
  not caused by this change; it was found while checking the phone layout. The
  form now stacks below 768px.

### Lighthouse, measured, not estimated

Localhost, headless Chromium 1194, same machine both sides. No network latency, so
these numbers understate the real cost of 3.4MB on a mobile connection.

| | before | after | delta |
|---|---|---|---|
| Desktop performance | 90 | 90 | 0 |
| Desktop accessibility | 91 | 94 | +3 |
| Desktop page weight | 50 KiB | 3,550 KiB | 71x |
| Desktop time to interactive | 0.5 s | 3.7 s | +3.2 s |
| Mobile performance | 88 | 85 | -3 |
| Mobile accessibility | 91 | 94 | +3 |
| Mobile page weight | 50 KiB | 200 KiB | 4x |
| Mobile largest contentful paint | 2.0 s | 2.7 s | +0.7 s |

The desktop performance score does not move, but the page weight does, by 71
times. On a real 4G connection 3.4MB is several seconds of download before the
visual appears. That is the honest cost of shipping the exact file, and it was
accepted knowingly.

### Verifier

`verify.sh` plus `browser_checks.mjs`, written before the build. Every check that
this environment can run passes. Firefox and Safari were not run: there is no
Gecko or WebKit build available here, so those two need a pass on a real machine.

### Provenance of the photograph, settled

The office and the five people in the visual come from
`Gemini_Generated_Image_2s0iqw2s0iqw2s0i.png` in
`Marketing & Outreach\Instagram June 2026\Carousels`, the master behind carousel
slide `5 - Admin Core (Team)\Slide1.png`. It is Google Gemini generated, not
Pexels. The Gemini sparkle watermark sits at the bottom right of the master and is
cropped out of every derived asset, including the poster. **No new credit line is
needed on the page.** The existing footer credit stays, because it covers the
Pexels faces ribbon, which is a different asset.
