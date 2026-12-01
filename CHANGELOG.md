## 2026-12-02.1 - Roadside not on the list

- The roadside chooser has a new "Road not on the list? Type its name" section: road name, optional suburb, and an optional "Copy the values table from a listed roadside".
- A confirm step shows the exact name before the survey starts, because it can't be changed afterwards. If a listed roadside has a similar name, it offers to use that one instead so its RVMP, VBA and ALA data loads.
- With no copy chosen, the Values and Threats table starts empty and the zone box is a plain text box. The species list, photos, Team Sync, OneDrive, Excel and PDF export all work as for a listed roadside.

## 2026-11-26.1 - iPhone saving error and old survey reappearing

- Fixed the red "This survey stopped saving on this device ... database connection is closing" banner on iPhone Safari. Safari closes the phone's storage when the page is in the background. The app now reopens it and retries the save, for both survey data and photos.
- Fixed a finished survey reappearing in the next one. If the clear-up at Finish failed (the same Safari storage problem), the old survey was restored on reload and then shared with the team. Finish now marks a clean start, stops pending saves, and the next load ignores any leftover draft.

## 2026-11-24.4 - Landscape reminder on every photo option

- Tapping any Add photo, Take photo or Choose photos button now shows a "Use landscape mode" prompt first, in all survey types (flora, roadside, significant tree, polygon and site-note photos).
- The prompt must be answered before the camera or gallery opens: "Phone is sideways, continue" opens it, "Cancel" does not.
- If the phone is already sideways the prompt says so.

## 2026-11-24.3 - Roadside: choose the roadside from your location
- Starting a Casey Roadside survey no longer asks you to type a name. The app finds your location and lists the six nearest RVMP roadsides with their distance; the nearest is selected. Tap another, or pick from the full list, then Confirm and start.
- The survey name is the RVMP roadside name (for example "Edwards Lane - Blind Bight"), so everyone on the same roadside and day uses the same name and shares one OneDrive folder. The name box is read-only in roadside surveys.
- Starting also loads the RVMP values straight away (no second confirm step), and by default starts Team Sync so others can join with the code.
- If a Team Sync survey for the same roadside and day already exists, the app offers to join it (showing who started it and the code) instead of starting a second one.
- Joining with a code takes the roadside name, date and form from the shared survey and starts it, with nothing to type.
- Changing the roadside later from the RVMP card also updates the survey name (not while Team Sync is on).

## 2026-11-24.2 - Roadside: species list is manual only
- Confirming a roadside no longer adds any species to Significant Species Observed. RVMP flora and fauna (and VBA/ALA fauna) go only into the Values and Threats table; the species list holds only what the surveyor records.
- Species rows that earlier builds pre-filled from the RVMP, VBA or ALA data are removed when the survey is opened (a message says how many), unless someone added a photo or map point to them.
- The roadside help text and the PDF Methods text now say the species list is not pre-filled.

## 2026-11-24.1 - Roadside: fauna list, report-style PDF, shared site photos
- Significant Species Observed now lists flora only. Fauna from the RVMP, VBA and ALA data stays in the Values and Threats table. Fauna rows that earlier builds added automatically are removed when the survey is opened, unless someone added a photo or map point to them.
- The roadside PDF now follows the Casey Conservation Roadsides batch report: cover photo with the charcoal title box, contents page, Methods, then the site section (Site Details, Values and Threats, Commentary, Significant Species Observed) and Images. Gold headings, charcoal table headers with gold text, banded rows, numbered tables with captions and table notes, the logo header and page numbers.
- Priority colours: High red, Moderate yellow, Low green, on the priority and the first item of the threat and mitigation cells.
- Scientific names in brackets are set in italics; short lines in the commentary become bold subheadings; a sentence pointing to the roadside photos is added to the commentary.
- Images use the full-size photo where the device has it: landscape photos full width, portrait photos two to a row, each with a numbered caption giving the month and Photo ID.
- Roadside photos (including the site conditions photo) are now shared through Team Sync with their thumbnail, so teammates see them straight away. Deleting one removes it for everyone.
- OneDrive: photos added on another device now appear in a survey that is open on this device (add-only), instead of waiting until the survey is closed.

## 2026-11-18.7 - VicKey botanical review
- Measurements in Flora of Victoria form are now read properly: "(2–)3–5(–7) mm" (usual range plus occasional extremes, which were previously missed entirely), "3–5 × 1–2 mm" (length and width), "to c. 2 mm", "10 mm or more", "c. 10 mm across", "3·5 mm".
- "Lower glume 8–10 mm, upper 7–9 mm" now gives 7–10 mm instead of only the first figure.
- Counts with extremes ("ray florets (0–)5–8", "(5–)6–9-flowered") and "rarely" values ("5–6 (rarely 0)") count towards the whole spread. Counts written before the label ("with 3–6 calycular bracts") are read.
- Austrostipa and Rytidosperma now have their own character sets. Austrostipa: coma length, coma present or absent, lemma colour at maturity; awn column length now read in cm too. Rytidosperma: lemma hair rows (two rows, upper row continuous or tufted, hairs reaching the lobe bases).
- New grass characters: leaf sheath surface, hairs at the sheath orifice, glumes equal or unequal. Sheath words no longer leak into the leaf blade surface.
- Senecio: number of calyculus bracts; disc floret count in rayless heads ("florets 20–40").
- Glumes "purplish with pale margins" are no longer also counted as pale. Awn column "pubescent" counts as hairy.
- Comparison table: "Leaf sheaths" and "Sheaths" now land in the same row.
- With a tolerance set, millimetre measurements also get 0.2 mm of slack, so tiny parts such as a 0.3 mm ligule are not ruled out by hand-lens rounding.

## 2026-11-18.6 - VicKey review fixes
- Figures like "less than 15 cm" or "at least 2 cm wide" are now read as ranges (0 to 15, 2 or more), not as exact values.
- Auricle lobes of the leaf sheath are no longer counted as lemma lobes.
- "Spikelets somewhat spreading" no longer makes a tussock grass count as spreading or rhizomatous.
- Words like decumbent and margins no longer pull clauses into the flowering-time row; "Flowers Sep.-Dec." now fills that row.
- Senecio: "non-rayed" and "discoid" are read as rayless.
- Key lookup tolerates authors, "ssp." and brackets in KeyBase item names.

## VicKey comparison: fewer false "Not described" rows (2026-11-18, v.2026-11-18.5)
- Each VicFlora clause is now filed under the part it is about, with separate rows for Inflorescence, Spikelets and glumes, Lemma, palea and lobes, and Awn. Before, a clause could land under "Hairs and surface" just because it mentioned hairs, so the same facts sat in different rows for different species.
- Clauses that run on ("..., lateral lobes erect, ...") are split where a new part starts.

## VicKey: compare 3 or more, ruled-out list, fuller ranges (2026-11-18, v.2026-11-18.4)
- Species comparison: "+ Add another species or subspecies" puts three or more side by side. The key section has a pair picker.
- Multi-access keys: a "Ruled out" list under the possible taxa gives, for each discarded taxon, the feature you entered and what VicFlora describes.
- Fixed: wording like "sometimes developing rhizomes or stolons" was thrown away, so R. pallidum was ruled out when Spreading or rhizomatous was chosen. It now counts, marked "sometimes".
- Fixed: flowering months written as "Sep.-Jan." were read as September only (affected every taxon written that way).
- Ranges now include the whole spread (rare, bracketed or form-specific figures, e.g. alpine blade width), shown as "whole spread". Each figure shows the VicFlora words it was read from.
- New measurements: panicle width, spikelet width, anther length, awn straight part, central awn beyond the lobes, palea beyond the sinus. "Flatter" counts as flat.

## Tree trial feedback: photos on polygons and notes, stand tree count, offline map (2026-11-18, v.2026-11-18.3)
- Polygons and field notes can now hold multiple photos (Take photo / Choose photos). Photos are in the photos folder of the export, listed in a "Photo IDs" column in Excel and the polygon GIS layer, and back up to OneDrive with the survey.
- Significant tree surveys: polygons are labelled "Tree species in this stand", with an "Approx. number of trees in this stand" field. It is saved, exported (Excel and the tree_count column of the polygon layer) and backed up. It is not shared by Team Sync.
- Map > Layers > "Save this area offline" saves the Vicmap/Esri tiles within 500 m, 1 km or 2 km of the screen centre to the phone, so the map shows with no signal.
- Portrait photos on polygons and notes get the same warning as elsewhere.

## Roadside: site conditions photo prompt and landscape reminder (2026-11-18, v.2026-11-18.2)
- Tapping Finish survey on a roadside survey now checks for a landscape photo of typical site conditions. If there is none, a prompt offers "Add photo now" or "Finish anyway".
- New "Site conditions photo" button in the roadside Photos card, with a note that all photos must be landscape.
- A portrait photo does not count as the site conditions photo. Any portrait photo (general or values row) gets a warning and is marked "Portrait". It is still saved, not blocked.

## OneDrive errors now say which step failed (2026-11-18, v.2026-11-18.1)
- A failed OneDrive request is retried once after 1.5 seconds.
- If it still fails, the message names the step (listing folders, checking a survey, downloading, building export files, uploading a file, survey or photo).
- Safari's "Load failed" was a generic network message; the cause is not yet confirmed.

## OneDrive sync now merges, nothing is overwritten (2026-11-16, v.2026-11-16.2)
- **Surveys from different devices are merged, not replaced.** The app compares this device, OneDrive and the last version they shared, so it knows what each side changed.
- **Everything from every user is kept:** all records, site notes, polygons, GPS points and photos from both sides; different fields of the same record both survive; a text field changed on both devices (comments, field notes, roadside commentary) keeps both texts together.
- **Same non-text field changed on both devices** (for example a species name): the newer value is kept and the other is written into the survey's site notes as "Merged from another device", so it is not lost.
- **Deletions:** a record removed on one device is removed on the other only if that device had not changed it. A changed record is always kept.
- **The survey you have open is never changed.** It merges at the next sync after you close it.
- Exports (Excel, GIS, PDF) in OneDrive are built from the merged survey. OneDrive keeps earlier versions of each file in its own version history.
- Team Sync is unchanged and is still the way to work on one survey at the same time.

## OneDrive sign-in expiry (2026-11-16, v.2026-11-16.1)
- **Microsoft ends a browser app's OneDrive sign-in after exactly 24 hours** (error AADSTS700084). It cannot be extended from the app, so the backup stopped after a day with a raw error.
- **Now handled:** when the sign-in runs out, an orange banner appears at the top: "OneDrive backup is paused. Tap here to sign in again." One tap goes to Microsoft and back, using the same account without the account picker. The OneDrive backup box shows the same "Sign in again" button. The app also asks before the 24 hours are up, and does not show the raw error.
- **Nothing is lost while signed out.** Surveys stay on the device and back up and sync after signing in again.

## OneDrive sync fix (2026-11-13, v.2026-11-13.8)
- **Fixed: surveys already backed up by earlier builds were never uploaded as surveys**, so other devices found nothing to bring in. The app now forgets those old records once and uploads the survey file for every saved survey.
- **Sync now tells you what it found**, for example "OneDrive holds 4 surveys; this device has 6", instead of only "already up to date".

## OneDrive sync: surveys on all your devices (2026-11-13, v.2026-11-13.7)
- **Surveys now follow you between devices.** Each survey folder in OneDrive also holds the survey itself (survey.json). A device that syncs adds the surveys it is missing and brings in their photos. Open them from Menu > Saved folder. "Sync now" in the OneDrive backup box does it on demand, and it runs by itself when the app opens, every few minutes and when the app is hidden.
- **Newest copy wins, without losing edits.** A copy from another device replaces the one on this device only if it is newer and this device has not changed that survey since the last sync. If both changed, the copy on this device is kept and a message says so.
- **Deleted stays deleted.** A survey you delete on a device is not put back on that device. Nothing is ever deleted in OneDrive.
- **The survey you have open is never replaced** while it is open.
- One survey is matched across devices by site name and date.

## OneDrive backup: surveys, GIS and photos (2026-11-13, v.2026-11-13.6)
- **New Menu item: OneDrive backup.** Microsoft sign-in, a private app folder in OneDrive, add and update only. Same method as KeystoneHub.
- **One folder per survey, named "Site - Date"** under Flora Survey in the app folder. It holds the same files as Export: the Excel file, the GIS layers (when the survey has points or polygons), the PDF for roadsides, and the photos in a Photos folder. Flora, roadside and tree surveys are all covered.
- **No copies per person.** Anyone on the same site and date writes to the same folder and file names, so a synced survey is one set of files, not one per user.
- **No stale overwrites.** Before replacing a file, the app checks the OneDrive copy. If it is newer than this device's copy, it leaves it alone.
- **When:** a few seconds after a survey changes, every 2 minutes, when the app is hidden, and when the device is back online. "Back up now" does it on demand.
- **Never deletes:** there is no delete call in the code.
- **Recover photos:** puts back photos that a survey on the device refers to but that are missing on it. It never overwrites anything.
- **Setup:** the KeystoneHub Entra client ID is built in and already filled into the OneDrive backup box, so each device only taps Connect OneDrive and signs in. The app's address must be listed as a Single-page application redirect URI on that registration (it is: flora-survey-1tf.pages.dev).
- Limits: a survey with no site name is not backed up. Renaming the site or changing the date starts a new folder. Photos upload from the device that holds them. Two different surveys with the same site and date would share a folder.

## Roadside survey: Southern Brown Bandicoot and Koala records (2026-11-13, v.2026-11-13.1)
- **Two ALA downloads added** (Koala, 26,273 Victoria-wide records; Southern Brown Bandicoot, 9,061). They were cut to the Casey roadsides, cross-posted duplicates were removed, and each record was measured to the roadside's patches.
- **Same rule as the other species:** a record within 1 km, accurate to 1 km or better, and no more than 20 years old on the day of the survey. Records with no date are dropped. Records with no stated accuracy are counted (this adds 3 bandicoot roadsides).
- **Result:** Koala qualifies on 26 roadsides and Southern Brown Bandicoot on 23 (20 if records with no stated accuracy were left out). 7 more roadsides have older Koala records only, and 9 have older bandicoot records only.
- **Rows and panel:** both species appear in the Pre-load panel and the Values table. Rows from ALA say "Source: ALA (includes VBA)". The bandicoot row merges into the RVMP bandicoot row where one exists.
- **Status:** Southern Brown Bandicoot is shown as EPBC Endangered. Koala has no status text, because I could not confirm a Victorian listing.
- Caveat: ALA mixes sources (VBA, iNaturalist, museums), so it is not a direct VBA extract. Sensitive records can be generalised.

# Flora Survey — change log

Changes made to this copy of the app (started from your `Flora_Survey`). Plain-English summary, newest work first.

## Roadside survey: VBA fauna records (2026-11-13, v.2026-11-11.6)
- **VBA threatened fauna records are now part of the roadside pre-load.** Source: the Casey VBA export (670 usable records: Latham's Snipe, Swamp Skink, Glossy Grass Skink, Powerful Owl, Southern Toadlet). Each record was measured to the roadside's mapped patches. The radius was changed from 5 km to 1 km in this build.
- **The rule:** a species is put forward as significant fauna for a roadside when it has at least one VBA record within 1 km of the roadside, accurate to 1 km or better, and no more than 20 years old on the day of the survey. The 20 years counts back from today, so it moves on its own.
- **Values table:** each qualifying species gets a Values row (whole roadside) with its status, how many records, the nearest distance and the latest year. If the RVMP data already lists the species, the VBA sentence is added to that row. Species rows are added too.
- **Pre-load panel:** a new box under the roadside picker lists every species with its count, whether it qualifies, and an expandable list of the nearest records with date, distance and location accuracy. Species with only older or too-coarse records are shown as not qualifying.
- **Not in the file:** Southern Brown Bandicoot and Koala. They still come from the RVMP data where it lists them.
- Reloading a roadside keeps your edits and does not double the rows.

## Saved Folder: Export roadsides and Export trees (2026-11-11, v.2026-11-11.4)
- **Two new buttons in the Saved Folder window:** Export roadsides and Export trees. Each builds its own zip of every saved survey of that type (plus the one open now if it is that type). The two survey types are never mixed.
- **One folder per survey** with the Excel file, the GIS layers and, for roadsides, the PDF. You can tick Include photos.
- **An ALL SURVEYS folder in each zip.** Roadsides: every roadside value (with zone codes) in one Excel file and every species point in one GeoPackage. Trees: every tree in one Excel file and one GeoPackage. Each row carries its site and date.
- The existing Menu > Export all (all survey types) is unchanged.

## VicKey comparison: subspecies, varieties and forms (2026-11-11, v.2026-11-11.2)
- **Species comparison now offers subspecies, varieties and forms.** A box under the two search fields, "Include subspecies, varieties and forms", is ticked by default and remembers your choice. Search results show the rank under each name.
- **Keys:** the species' own key is tried first, then the genus key. If a key does not list the subspecies or variety by name, the comparison falls back to where their species part ways and says so.
- **Descriptions:** where VicFlora has no description for a subspecies or variety, the species description is shown instead, with a note saying so.

## Team Sync rebuilt for the roadside and tree forms (2026-11-11, v.2026-11-11.1)
- **Nothing is overwritten any more.** The roadside form used to be sent as one block, so whoever saved last replaced everyone else's rows and cells. Now every field is shared on its own: prepared by, time, commentary, the RVMP roadside choice, and every cell of every Values and Threats row (value, zone codes, threat, mitigation, priority, photo IDs). Only what a person changed is sent, and the newer edit to a field wins.
- **Edits to the same row from two phones both keep.** One person can fill in the threat while another fills in the mitigation on the same row.
- **Rows added and deleted on one phone reach the others.** An old copy on another phone can no longer bring a deleted row back or wipe a new one.
- **Joining no longer adds empty rows or replaces what is there.** Empty rows nobody has typed in are never shared.
- **Pre-loaded RVMP rows are the same on every phone.** Two phones that load the same roadside get the same rows, not doubled ones. Loading the same roadside again keeps your edits.
- **Significant Tree attributes are shared one attribute at a time.** Two people filling in different attributes of the same tree keep both.
- **Quick edits to different fields of one species are all sent.** Before, a second edit within a second could cancel the first.
- **No more silent failures:** if Firebase refuses the form, the app says so once and keeps trying.
- Still on each phone only: photo images (the IDs and captions are shared), and the roadside-level photos.

## New survey types: Casey Roadside and Significant Trees (2026-11-10, v.2026-11-10.1)
- **Home page:** three ways to start: Flora Survey (unchanged), Casey Roadside Survey and Significant Tree Survey. Each survey remembers its type, shows it as a tag, and appears with its type in the Open and Saved folder lists. Team Sync, the Summary card and (for roadside) Polygons are only shown for the survey types they apply to.
- **Casey Roadside (follows the report template):**
  - Title page: site conducted, date and time, and Prepared by (the staff list from the template, plus Other).
  - Values and Threats table: ecological value, threatening process(es), mitigation and priority (Very High, High, Moderate, Low). Add as many rows as needed.
  - Commentary: observations and recommendation.
  - Significant Species table: search VicFlora (the offline download works here too) and tap a species to add it. It fills the scientific and common name, and the significance is filled from FFG/EPBC status and can be edited. Tick **Mark on map** to drop a point for a high value species, with the same map, adjust, add-another-point and photo functions as the Flora Survey.
  - Photos: take or choose photos, each stamped with its own ID and with a caption.
  - Export: one zip with the Excel file (laid out like the template), a PDF of the completed form in Keystone colours (with photos), GIS (GeoPackage in GDA2020 / MGA zone 55) and the photos.
- **Significant Trees:**
  - Search a species to add a tree. Searching the same species again adds another tree (no "already added" shortcut).
  - Set the location on the map first. Once it is confirmed, the attribute form opens on the tree, like a Flora Survey species but with more detail. Easting and Northing (GDA2020 MGA zone 55), Unique_Tree_ID, GISFID, GISCreateDate, GISModDate and GISModName are filled in by the app. Tree_Owner, Address, Common_Name_2, Final_Assessment, East_West, Elb_Year, GISModNote, GISStatus, Tree/Patch Health and DBH are typed. Common_Name and Genus_and_species come from the species picked (use Edit record to change them).
  - Each tree has its own unique ID (TR-...), stamped on its photos, with the same notes and photos panel as a species.
  - Polygons work as before.
  - Export: one zip with the Excel attribute table (the template's fields as columns, header in row 1), a GeoPackage of tree points carrying every attribute, a polygons GeoPackage if any were drawn, and the photos named by tree ID. Large surveys split into several point GeoPackage files automatically.
- **VicKey** is in the Menu in all three survey types.
- **Team Sync now works for both new types (build 2026-11-10.2).** Joining a code adopts the survey type. Significant Trees: every attribute in the tree table syncs per tree, so trees added on either phone show on both (GISFID is numbered by creation order). Casey Roadside: the form (prepared by, time, Values and Threats table, Commentary) syncs through the survey record, last edit wins; species and their significance text sync like Flora Survey. Photos stay on the phone that took them, as in Flora Survey.
- **Photos on Values and Threats rows (build 2026-11-10.3).** Each row now has Take photo / Add photos and a Row ID (RV-XXXXXX). Photos are named after their row (RV-XXXXXX-1, -2 ...), stamped on the image, saved as photos/<ID>.jpg in the zip and listed in a Photo IDs column in the Excel and PDF tables. Significant species rows list their photo file names (the species Record ID, with -1, -2 if there are several) in a Photo IDs column too, and all row photos appear in the PDF Photos section. Under Team Sync the row text and photo IDs sync; the photo files stay on the phone that took them.
- **Significance criteria on trees (build 2026-11-10.4).** Each tree's attribute panel has a Significance criteria section: the ten National Trust criteria (Horticultural Value, Location or Landscape Context, Rare or Localised, Particularly Old, Outstanding Size, Aesthetic Value, Curious Growth Form, Historic Value, Aboriginal Culture, Outstanding Example of a Species) and the additional criteria (Remnant, Type 1 or Type 2, and Outstanding Habitat Value). Each shows its description under the name. All are optional. They export as extra columns in the Excel and GIS attribute table ("Yes" when ticked, Remnant as Type 1 / Type 2, blank otherwise) after DBH, and sync under Team Sync.
- **Zone codes on the roadside survey (build 2026-11-10.9).** Every mapped patch on a roadside is a management zone with a code such as BOU-04 (same codes as the new zones layer in the geopackage). When you confirm the roadside, its zones load with it. Each Values row has a Zone codes chooser (tick one or several zones, or Whole roadside), pre-filled from the RVMP data: each EVC, the high-quality vegetation row, and each fauna or flora record lists the zones where it occurs. Significant species rows have the same chooser, and also show the zone their map point falls in. Photos and field notes can be tagged to zones too. Exports: Zone codes columns in the Excel (values, species, photos, field notes) and PDF tables, and a zone_codes column on the species points in the GIS file. Zones sync under Team Sync for values and species rows. Zone codes apply to Casey Roadside surveys only. If a roadside hasn't been confirmed, the chooser is a plain text box for typing codes.
- **Pre-load by survey name (build 2026-11-10.8, now by road name).** Type the road name as the survey name (abbreviations such as Rd, Dr, Hwy are understood) and when you start the survey the app matches it against the RVMP road names and asks you to confirm. If the name doesn't match, your location suggests the nearest roadside instead. Nothing is filled until you confirm, and you can switch roadside in the prompt or choose Not now. It fills the Ecological value column only: Endangered Gippsland Plain EVCs, a high-quality vegetation row where flagged, and fauna (SBB, Latham's Snipe, Glossy Grass Skink) and threatened flora. Threats, mitigation and priority stay blank for the assessment. The fauna and flora also go in the Significant species list with their status, and Commentary is started if empty. The confirmed roadside appears on the Excel and PDF title page as RVMP roadside (confirmed). Rows you typed yourself are kept. Covers the retained roads (59 road names plus unnamed roads) and 360 zones; the data is built into the app.
- Not included for the new types yet: importing an exported survey back in. Export all includes them.
- Tested with mock data in a browser (form entry, species search, map point, photos, export contents, reload and restore, Flora Survey unchanged). Not tested on a real phone.

## Offline VicFlora: no longer stalls at the keys, keeps going in the background (2026-11-02, v.2026-11-02.1)
- **Stuck at the keys:** the key step tried four sources for every key (KeyBase directly, the app's own relay, two public relays) and waited up to 12 seconds on each blocked one, so with hundreds of keys it looked frozen. It now remembers which source works and tries that one first, skips sources that keep failing, and gives each source 9 seconds. A key that fails is tried once more at the end instead of straight away.
- **Progress shows failures:** the counter now reads "x of y, n unavailable", so it visibly moves even when some keys cannot be reached.
- **Nothing reachable:** if no key can be fetched at all, the download stops trying after a dozen attempts, finishes the names and descriptions, and tells you the key service could not be reached. Use "Retry the missing parts" later or on another connection.
- **Key relay added:** `functions/api/key/[id].js` was described in the notes but was not in the repo. It is now. It fetches keys from KeyBase on the server, which is the reliable route. Keep the `functions` folder next to `index.html` when you push.
- **Background:** the screen is kept awake while downloading. If you switch apps or lock the phone the download pauses (phones do not let web pages run in the background), and it carries on by itself from where it stopped as soon as you come back, when signal returns, or when you reopen the app. Requests that died while the phone slept are detected and restarted.
- **Pause and Remove** switch the automatic continuing off. Tapping Update data or Resume switches it on.
- When keys cannot be fetched, the message now lists what each route (direct, relay, corsproxy, allorigins) said, and a **Test the key service** button tries one key on every route and shows the result. (v.2026-11-02.2)
- A small "VicFlora download: 42% (tap)" pill shows at the bottom left while a download runs and the window is closed.
- Asks the browser to keep the saved VicFlora data from being cleared when storage is tight.
- Tested with mock VicFlora and KeyBase responses (key source working, key source blocked, app backgrounded with requests hanging, app closed and reopened mid-download). Not tested against live VicFlora.

## Search: tap an already-added species to open it (2026-10-20, v.15)
- In the main species search, a species that is already on your list (green, "Added") no longer creates a duplicate when you tap it. Tapping it scrolls to the existing record, opens it if it was collapsed, and flashes it, so you can edit it or use **+ Add another point** there.
- Each green result also has a small **+ New** button for the occasional case where you do want a second record of the same species (a different individual, say).
- If the species has more than one record, the newest is shown.

## MultiAccess Key: fixed wrongly ruled-out species (2026-10-20, v.14)
- When VicFlora writes "blade to 70 cm long and 7 mm broad", the app read the length as "up to 70 cm" but the width as exactly 7 mm, so a 6 mm blade ruled out *Austrostipa flavescens*. The "to" now covers both, so the width reads as "up to 7 mm".
- Other descriptions written the same way ("to X cm long and Y mm wide") are fixed too.
- If a species is still ruled out wrongly, open it in the candidates list to see exactly what was read from its description. Raising the measurement tolerance also helps for values VicFlora gives as a single figure.

## VicKey: LGA crop fix (2026-10-09, v.13)
- Fixed "VicFlora returned no species for <LGA>". The app was guessing how VicFlora stores LGA names. It now asks VicFlora's index for its exact filter for the chosen LGA (the one VicFlora search itself uses) and then lists the species with that.
- If it still fails, the message now says why, for example the LGA isn't in the index, the filter matched nothing, or the records weren't species. Please send me that text if you see it.
- Still not tested against live VicFlora (mock data only).

## VicKey: crop to a Local Government Area (2026-10-08, v.12)
- **Step 1** at the top of all three tabs: pick a Local Government Area (type its name, or **Use my location**). The species recorded there come from VicFlora's own LGA filter, the same one VicFlora search uses.
- **Comparison (Species):** the species search only suggests species recorded in that LGA.
- **Species Key:** leads with no species recorded in the LGA are greyed out and tagged "not in <LGA>", with a count at the top. Nothing is removed, so couplet numbering stays the same.
- **MultiAccess Key:** species outside the LGA are dropped from the candidates, and the header shows "x of y taxa recorded there".
- Tick **Include species from outside this LGA** to switch the crop off without clearing it. The choice stays when you change tabs and next time you open VicKey.
- The list for each LGA is saved on the device for 30 days, so repeat use needs no connection. If VicFlora can't be reached or refuses the query, you get a message and all species are shown.
- Not tested against live VicFlora (only mock data). Please check one LGA on site, including a name that is a prefix of another (Yarra and Yarra Ranges).

## VicKey glossary: tap a bold term (2026-10-08, v.11)
- Botanical terms in VicKey (descriptions in Comparison, key steps in Species Key) now show **bold with a dotted underline**. Tap one to open a pop-up with its definition and, where there is one, a diagram with the term highlighted (leaf shapes, apices, bases, margins, arrangement, compound leaves, inflorescences, ovary position, flower, leaf parts, daisy head, grass leaf, spikelet, eucalypt bud, wattle, orchid).
- Terms inside a definition are tappable too; the arrow goes back.
- New **Glossary** button in the VicKey header: a searchable A-Z list of about 450 terms.
- Very common words (flower, leaf, tree, seed and similar) are not bolded in text, but are in the Glossary list.
- Definitions are written for this app (VicFlora's glossary could not be fetched) and the diagrams are schematic, so check against VicFlora's glossary for anything critical.

## VicKey: View photos on iNaturalist (2026-10-08, v.10)
- A **View photos** button now sits at the bottom of every comparison result (one for each of the two species, genera or families), under each open taxon in the MultiAccess Key, and under a genus's Species Key. It opens iNaturalist's observations for that name, photos only, in your browser (needs a connection).

## VicKey simplified to three tabs (2026-10-08, v.9)
- **Comparison** replaces the separate Sp. Comp, G Comp and F Comp tabs. A **Compare** drop-down at the top switches between Species, Genera and Families (it remembers your choice when you move between tabs).
- **Species Key** (was Key) and **MultiAccess Key** (was MA Key) keep their contents.

## Team Sync: 20-minute checks, nothing downloaded on reopen (2026-10-08, v.8)
- **Checks every 20 minutes** (changed records only), replacing the 1-minute check from v.4. Tap **Sync now** to check immediately (that does a full download, so deletions by teammates come through).
- **Reopening the app costs no reads.** The app no longer checks when you switch back to it or when signal returns. After a reload it picks up where it left off using the position saved on the phone, so the only thing it asks the server for is the survey's own record (1 read). Species and polygons already on the phone are trusted as synced; anything still waiting to upload stays in the offline queue and is sent as usual.
- The look-back overlap for slow phone clocks is now 5 minutes (was 15), so each check re-reads fewer records.
- A complete download still happens on join, Rejoin, Sync now and every 2 hours of a running session.

## Sp. Comp: compare any two species (2026-10-08, v.7)
- **Second species is now typed in, and can be in any genus.** Type the first species, then type the second. Same genus: the genus key step where they separate, as before. Different genera of one family: the descriptions side by side plus the family key step where the two genera separate (columns show the genera, with the route to each). Different families: the app looks for a higher-level key and says so if VicFlora has none covering both. The note above the result says which kind of comparison it is.

## Add Point on the map, VicKey renames, Senecio MA key (2026-10-08, v.5)
- **Map: Add Point.** The Survey Map now has an **Add Point** button beside Add Polygon. Pan the crosshair onto the spot (or tap Use GPS), tap Save Point, then pick the species, or type several separated by commas. Each species is saved as a Significant record with that location. A species already on the list gains an extra point instead of a duplicate row. Every point on the survey, not only ones flagged Significant, now shows on the map.
- **VicKey tabs renamed:** Species = **Sp. Comp**, Genus = **G Comp**, Family = **F Comp**, Genus key = **Key**, Multi-key = **MA Key**.
- **MA Key: new Senecio key and a drop-down.** A "Multi-access key for" drop-down offers Senecio, Austrostipa and Rytidosperma, each as its own separate key. Senecio uses daisy terms instead of grass terms: heads (capitula) and how they are arranged, involucre shape and size, number and length of phyllaries (involucral bracts), black-tipped phyllaries, calyculus, number of ray and disc florets, ray length and colour, rayless or not, achene surface and length, pappus, leaf shape, margin, division, attachment and surface, stem surface, habit, origin and flowering months (seasons such as "spring-summer" are read too). As before, everything is read from the VicFlora species descriptions, and anything a description does not state is left blank. The free "add a genus" box was replaced by the drop-down, because each genus needs its own set of characters.

## Polygons reach teammates faster; polygon species join the species list (2026-10-08, v.4)
- **Polygons (and species) now appear on teammates' phones within about a minute.** The previous release only checked every 10 minutes, so a polygon drawn on one phone looked missing on the others. Because checks now download changed records only, checking every minute costs about 2 reads per phone per check, far less than the old 20-minute full downloads. The presence heartbeat is throttled to every 5 minutes, and returning to the app re-checks after 30 seconds away. An open overview map redraws when a teammate's polygon arrives.
- **Polygon species are added to the species list.** Any species named in a polygon (drawn on the map, edited in the polygon list, or typed in) that is not already listed is added as a normal species record. It does not trigger the GPS prompt. Names are matched on scientific or common name, so nothing is duplicated.
- **Comma-separated species.** Type several names separated by commas (for example `Poa labillardierei, Carex appressa`) in any species box and tap the "Add ..." option (or press Enter) to add each one as its own species. Names that match the reference list use its details; others are added as free text.

## Team Sync: changed records only (2026-10-08)
- **Much lighter on the Firebase free quota (fixes the "RESOURCE_EXHAUSTED" error).** Team Sync used to re-download every species and polygon in the survey on each check, so reads grew with survey size x devices x time. It now asks the server only for records changed since the last check (with a 15-minute overlap to tolerate clock differences), so a quiet survey costs about zero reads.
- A complete download still happens when you join or rejoin, when you tap **Sync now**, and every 2 hours, because deletions can only be seen in a complete list. A record deleted by a teammate can therefore take up to 2 hours (or a Sync now) to disappear on your device.
- The background check runs every 10 minutes (was 20 min listing everything), and returning to the app only re-checks if the last sync was more than 3 minutes ago.
- If your Firestore rules refuse queries, the app falls back to the full download automatically.

## Field fixes and features (2026-10-06)
- **Map crash fixed:** reshaping a polygon (dragging or adding a corner) rebuilt the corner handles in the middle of the drag, and a timer could fire after the map had closed. Both are now safe.
- **Camera:** each species now has separate **Take photo** (opens the camera) and **Choose photos** (gallery) buttons. The hidden file inputs no longer use display:none, which some Android versions ignored.
- **VicKey: new "Multi-key" tab (multi-access key with measurements).** Opens with Austrostipa and Rytidosperma keyed together; add or remove other genera. Type the measurements of your specimen (plant height, leaf blade, panicle, glume, lemma, callus, lobe, awn lengths, florets per spikelet) and tap the features you see (leaf form, panicle shape, lemma surface, awn shape, flowering months and more), in any order; the list of possible species narrows, with a tolerance setting and an option to keep taxa that have no data for a feature. VicFlora and KeyBase have no multi-access key for these genera, so the data is read from the VicFlora species descriptions organ by organ. Each taxon can be opened to show exactly what was read, and anything a description does not state is left blank rather than guessed. Works offline once VicFlora is downloaded.
- **"Storage is full" fix (Android Chrome).** Surveys, and the draft that autosaves while you work, are now kept in IndexedDB (hundreds of MB) instead of localStorage (about 5 MB, which a survey with a few dozen photo thumbnails and GPS tracks could fill). Surveys already on a phone are moved across automatically the first time the new version opens, which frees the old space. If IndexedDB is unavailable the app falls back to localStorage as before. Opening a saved survey now works on a copy, so edits cannot leak into the saved entry until it is saved.
- **Offline VicFlora: "GraphQL error" fix.** A VicFlora error on one field no longer discards the rest of the response. If VicFlora rejects the big request for a group of taxa, the app asks for less (no descriptions, then names only) and fetches the missing descriptions one at a time afterwards. The error text now includes VicFlora's own message and where it happened.
- **VicKey: new "Genus key" tab.** Search a genus and read its full VicFlora key as a bracketed key (numbered couplets with "go to" links) or an indented key. Reads the keys saved by Offline VicFlora, so it works with no signal. Keys that hand over to a sub-key have an "Open its key" button with a Back button.
- **Offline VicFlora download is more robust.** It no longer gives up after 30 failures in total. It now backs off and retries when VicFlora is slow or rate-limiting, takes a large genus in smaller pieces if the single request fails, skips a taxon that keeps failing (and offers "Retry the missing parts" afterwards), and shows the real error. It stops only after 12 failures in a row, and progress is kept so Resume continues.
- **Polygon and point GeoPackage exports are now GDA2020 / MGA zone 55 (EPSG:7855)**: projected eastings/northings in metres, not WGS 84 lat/lon. Zone 55 is used for the whole state, including areas west of 144°E that are normally zone 54 (valid, with slightly larger scale distortion). GDA2020 and WGS 84 GPS positions are treated as identical (well under a metre apart). Import reads both the new projected files and older lat/lon files.
- **Google Satellite** added to the map layers.
- **Significant** now opens the map straight away to set the location. Cancel it to set the location later.
- **GPS tracking and boundary walking are steadier:** poor or stale fixes are ignored, movement smaller than the GPS error is ignored, sudden leaps need a second fix to confirm, and the GPS restarts cleanly when you return to the app.
- **Search:** species already in the survey (or polygon) are highlighted green with an Added tag. Search now forgives a typo or two, matches common names as well as botanical names, and also uses the offline VicFlora data when downloaded.
- **Import and merge fixed:** spreadsheets saved or edited in Excel (compressed, shared strings) now import. Old .xls files give a clear message to Save As .xlsx.
- **Export all** (Menu): one zip with every saved survey (Excel + GIS layers each, photos optional) plus combined GeoPackages of all points and polygons.
- **Edit record:** each species card has Edit record to fix the name, common name, origin, FFG and EPBC, or swap in another VicFlora species, keeping photos, notes and locations. Changes sync to Team Sync.

## Works offline (new)
- **The app now opens and runs with no signal.** A service worker (`sw.js`, next to `index.html`) saves the app, its images, the map library and the map tiles you have looked at. The page is still fetched fresh first when there is signal, so updates keep arriving.
- **Syncs when signal returns:** the app says when you go offline and come back, then sends queued Team Sync changes, pulls the team's, and checks for a new version. Entries are always saved on the phone first.
- Offline VicFlora data older than a month prompts you to update it when you are back online.
- Map tiles only work offline for areas you have already viewed.

## Offline VicFlora (new)
- **Menu > Offline VicFlora** downloads VicFlora onto the device: every taxon's name, common name, status and description, plus every identification key. No photos.
- Once finished, the survey species search, VicKey descriptions and VicKey key splits all work with no signal. Without the download everything works online as before.
- The download is resumable, shows progress, and can be updated or removed from the same screen.

## VicKey (new)
- **New VicKey tool** in the Menu and as a tile on the home screen. It compares two species, two genera or two families using VicFlora.
- **Species:** search a species, then pick another from the same genus. Shows their VicFlora descriptions side by side (leaves, culms, fruit and so on) and the step in the genus key where they separate.
- **Genus:** search a genus, then pick another from the same family. Shows the step in the family's genus key where they split.
- **Family:** search two families. Shows their descriptions side by side and the step in the families key where they split.
- **VicKey key loading:** key data now tries KeyBase directly, then the app's own relay (new file `functions/api/key/[id].js`, add the `functions` folder next to index.html in the repo), then public relays. If all fail, the message says why.
- **VicKey close button fixed:** the header now sits below the phone's status bar and notch, so the X is always reachable.
- **Feature table now sorted by botanical category** (habit and size, stems and culms, bark, leaves, ligules and sheaths, hairs, inflorescence, flowers, fruit and seeds, flowering time, distribution, similar species). Each phrase is filed by the plant part it describes, not by its first word.
- **Key split fix:** VicKey now picks the right key by rank (genus key for species, family key for genera) and shows the exact step where two taxa part ways, for example Allocasuarina paludosa vs A. paradoxa at Step 4, branchlet ribs with or without a median groove. If a taxon is keyed in more than one place it shows the earliest separating step.
- Descriptions come from VicFlora. Keys come from KeyBase, the key engine behind VicFlora. Needs a connection, and nothing is saved.

## Map
- **Fixed the page squashing after finishing a polygon** — the species box no longer grabs focus and pops the keyboard.
- **Fixed the species panel getting stuck** at the bottom of the map when dismissed.
- **Fixed the Add Point / Finish buttons showing underneath** the species panel.
- **Exit is now a clear ✕** instead of the small "‹" that read like a back arrow; same in every map mode.
- **Removed the floating green tick** in point mode — the "Save Point" bar is the single, obvious action.
- **"Adjust shape on map" now looks like a proper button** (outlined gold), so it's not confused with the gold "Add Polygon".
- **Survey Map no longer repeats the same instruction twice**; the second line shows a point/polygon count.
- Confirmed tapping a point that sits on a polygon correctly selects the point.

## Recording data
- **A name is now required before anything is logged** (species, polygon or field note), so records are never anonymous. It's checked every time, so it still applies if the name is cleared partway through.
- **If there's no name yet, a prompt now pops up saying "Enter your name or initials for the record"** with its own box to type in. It no longer throws you back to the "Your name" field without saying why. Once you enter a name, whatever you tapped (species, polygon, field note, start or join) carries on by itself. Cancel just closes it.
- **New look for the top of the page**, following the mockup: icons inside the Site, Date, Name, Join code and Search boxes (one person for your name, two people for the join code), a full-width gold "Start a live survey" bar, an "Or join a survey" divider with an outlined Join button, the long Team Sync explanation tucked into a tap-to-open "How team sync works" box, and the species/polygon counts shown as a small round badge.
- **Dark mode.** Menu > Dark mode / Light mode switches it and the phone remembers the choice. It always starts in light mode until someone picks dark. Same charcoal and gold, just dark cards and fields.
- **Top bar tidied:** the Menu button is now on the left with the standard three-line icon and a gold outline (it fills gold while open), and "Flora Survey" sits on the right. The menu drops down from the left.
- **Map top bar** now uses the same darker charcoal as the main toolbar, with the ✕ button keeping the lighter charcoal inside. Map side buttons (layers, GPS) are now visible in dark mode.
- **Solid strip behind the phone's back/home bar** so the app no longer shows through it on Android.
- **Map title** ("Draw polygon", "Survey map" etc) is now plain gold text like "Flora Survey", so it no longer looks like a button.
- **Deleting a polygon now asks first:** the ✕ on each polygon is a clear red-outlined button, and tapping it pops "Delete polygon PG1?" with Cancel / Delete. Nothing is removed unless you tap Delete.
- **Species and field notes ask before deleting too:** "Delete Kangaroo Grass?" / "Delete this field note?" with Cancel / Delete.
- **A little gold dragonfly** now sits at the very bottom of the page, under Check for updates. Tap it and it flutters.
- **Menu glow-up:** each option is now its own bordered tile (bigger and easier to tap) with a gold icon on a soft square: New survey, Saved folder, Map, Export, Save, Dark/Light mode (moon/sun) and Check for updates. Gold line across the top of the menu.
- **Map from the menu works now.** It was opening and instantly closing again (the menu's own "back" step was closing it). Same fix covers every menu option.
- **Draggy is now the real logo dragonfly**, in his normal colours and kept small. Still flutters when tapped.
- **Map side buttons are clearer:** proper icons with a small label under each: **Layers** (switch between satellite and street map), **Locate** (jump to where you are) and **Track** (record the path you walk; turns into a red pulsing **Stop** while recording).
- **Map page tidy:** the ✕ is now a **Back to survey** button with an arrow; the redundant Close button at the bottom is gone; bottom buttons (Undo / Add pt / Finish / Add Polygon) have their icon beside the label instead of stacked; the instruction strip under the top bar is slimmer; zoom + / − match the app in dark mode.
- **New polygon icon** on the map's Add Polygon button: a wide, thin-lined gold boundary shape with a dot on each corner.
- **Add Polygon from the Survey Map works now.** It was closing the map and dumping you back on the survey page. Now it goes straight into drawing. If no survey is started yet (no site), it first asks "Start a survey first: which site is this for?" and then carries on.
- **Live indicator glow-up:** the Team Sync status is now a proper chip with a pulsing green dot (Live), a blinking amber dot (Connecting) or red (Offline, retrying). The share code sits in a clear card with a one-tap **Copy** button, and Sync now / Leave sync are proper buttons.
- **Update banner is harder to miss:** taller, slides up from the bottom, says "Update ready", and has draggy in a little gold circle on the left giving a wiggle every couple of seconds. Bigger Update button.
- **Species search snaps to the top:** tapping the Add species box pulls that card up under the toolbar, so the suggestions list has room and you can see what comes up while typing.
- **After adding a species** the page scrolls so the new entry is in view.
- **Collapse moved onto the species name line** when you reopen an older species, so it no longer pushes the VicFlora Key pill out of the card.
- **Recorded species cards redesigned** to match the rest of the app: bigger name with the scientific name, record ID and who recorded it underneath, plus round tags (Indigenous / Invasive, Significant, Uncertain). Origin, Significant and Uncertain sit together in a shaded strip, with Significant and Uncertain as tap-able pills that light up gold / red when on. Set location lives in that strip too.
- **One clear "Notes & photos" button** (with a down arrow that flips when open, and little counters for notes and photos) replaces the separate Field Notes and Photos pills, which both opened the same panel. VicFlora sits beside it.
- **Delete moved to its own "Delete species" button** at the bottom of the card (with a bin icon), so it no longer looks like it belongs to Uncertain. Still asks before deleting.
- **Collapse is now a small up-arrow button** at the top right of a reopened species.
- Draggy sits a little lower in his update-banner badge so the wings are centred.
- **Collapsed species rows always show the scientific name on its own line** under the common name (short names used to pull it up onto the same line).
- **Tags and Significant / Uncertain pills are square** to match the rest of the app. Significant is gold everywhere.
- **Delete confirmations pop up mid-screen** where you are working, with the question and the Cancel / Delete buttons on one line.
- **Origin is now an app-style switch** (Indigenous | Invasive side by side, green or red when picked) instead of the phone's own dropdown picker.
- **Date field opens an app calendar** when you tap anywhere on it (not just the little arrow). The calendar matches the app: charcoal header with month arrows, weeks start Monday, today outlined in gold, the chosen day filled gold, plus Today and Cancel buttons. The date shows as e.g. "Sat, 3 Oct 2026".
- **Team Sync live status chip moved to the right** of the TEAM SYNC heading.
- **Significant and Uncertain now line up exactly** under Indigenous and Invasive.
- **Every species can be collapsed**, including the newest one at the top (it still opens by default when you add it).
- **Ticking Significant no longer jumps into the map.** It shows the Set location button and a quick reminder instead, so you can pin it when ready. (Adding an FFG / EPBC listed species still opens the map straight away, as before.)
- **Sync now results pop up mid-screen with an OK button** instead of a quick toast: "All synced" (with your count vs the team's), "Partly synced", or "Sync didn't go through" with a plain-English reason. They stay until you tap OK.
- **Longer toasts stay on screen longer** so there's time to read them.
- **Leave sync asks first:** "Leave live sync? Your species stay on this phone." with Cancel / Leave. If some changes haven't reached the team yet, it says how many.
- **Adjust shape is a one-job trip:** Finish saves the new shape and takes you straight back to the survey ("Polygon shape updated"). A **Cancel** button sits beside Undo / Add pt / Finish and leaves the polygon exactly as it was ("No changes made").
- **More app-style confirmations:** deleting a polygon from the Survey Map, deleting a saved survey, and starting a new survey now use the app's own pop-up instead of the phone's.
- **Prompts you type into now sit near the top of the screen** ("Start a survey first" and "Enter your name or initials"), so the phone keyboard can't cover them.
- **Small toasts lift above the keyboard** when it's open.
- **"Origin" label dropped** from the species card; the Indigenous | Invasive switch and the Significant / Uncertain pills now use the full width (still lined up).
- **Indigenous / Invasive tag moved to the collapsed species rows** (where it's useful at a glance) and off the open card, where the switch already shows it.
- **Surveys are now an intentional thing.** With nothing open, the page shows Site + Date and a big **Start survey** button; Add species, Recorded species, Polygons, Summary and Field notes stay hidden until you start (a note explains why). Joining a teammate's live survey starts one automatically, and so does opening a saved survey.
- **In progress badge and Finish survey.** While a survey is running, Survey details shows an IN PROGRESS badge and a **Finish survey** button. Finish offers Cancel / Export first / Finish; Finish files it in the Saved folder, clears the page for the next survey and confirms "Survey filed".
- **Menu > New survey** now means "finish this one first" when a survey is open.
- **Polygon species use the same search picker as Add species** (no more comma-separated typing): pick species into tidy chips, tap × on a chip to remove it. Same picker in the map after drawing a polygon and when you tap a polygon on the Survey Map.
- **Polygon and field-note cards redesigned** to match species cards: name and details at the top, an "Adjust shape on map" button with a map icon, and **Delete polygon / Delete note** at the bottom (still asks first). Field notes now record who wrote them.
- **Saved folder (and Import / Merge / Export pop-ups) restyled** with tiles and bigger buttons. The survey you have open is marked **Open now**.
- **New home page (the first thing you see when no survey is open).** Big tiles: **Start a new survey** (gold), **Open a saved survey** (drops down your saved surveys, newest first, with date and species / polygon / note counts, plus Import), **Join a team survey**, and **How it works** (four steps: start, record, survey together, finish). Start and Join take you to Survey details and Team Sync, with a Home button to go back.
- **Adjusting shows you the original.** Adjust shape now opens zoomed to fit the whole polygon (it used to open so close in that big polygons were off-screen) and keeps a dashed white outline of the original shape underneath while you move corners. Adjusting a species point shows an orange dot labelled **Original** where it was, so you can see how far you've moved it.
- **Your other polygons and points show while you draw or place.** Drawing a new polygon, adjusting one, or setting / adjusting a species point now shows everything else already in the survey: other polygons as faint dashed gold shapes (no labels, to keep the map clear), and points as blue dots. They can't be tapped by accident, so they never get in the way. With no GPS fix yet, a new drawing opens framed on the survey's existing shapes instead of all of Victoria.
- **Picking species for a polygon on the map no longer disappears under the keyboard.** While you type, the species sheet moves to the top of the screen with the suggestions underneath.
- **Saved point coordinates use a gold map-pin icon** instead of the pin emoji. The point's **Remove** button is red and now asks "Remove this point?" first.
- **More map layers** (Layers button): **Vicmap Aerial** is now the default (the Victorian Government's own imagery: sharper and more recent close up; zoomed out it switches to Esri underneath because Vicmap's zoomed-out tiles are grainy), plus Esri Imagery, **Esri Topographic** (terrain, tracks, contours) and OpenStreetMap. An optional **Road & place names** layer sits on top (VIC), which also names the reserves. All free. If you pick a different layer, the app remembers it. Small credit lines show in the corner, as the imagery licences require.
- **Add a corner between two corners:** while drawing or adjusting a polygon, each edge has a small **+** in the middle. Tap it to add a corner there, or drag it to pull a new corner straight into place.
- **Save and Export on the home page** no longer pretend: with no survey open they're greyed out in the menu and say "No survey open" instead of "Saved".
- **Import fixed up.** Importing from the home page worked but the list didn't refresh, so it looked like nothing happened. Now the list updates and you're asked "Imported ... Open it now?". The file picker also accepts the GIS file on phones that didn't recognise it, and import problems show in a card with OK instead of a quick toast. (Tested: export, then import of the same files brings back every species, point, note and polygon.)

## Look and feel
- **Field boxes, empty states, summary tiles and polygon inputs are pure white** now, so they stand out as things to fill in.
- **"Start a live survey" and "Join" darkened** so they're easy to read on the light card.
- **Squared the corners up** across the app for a crisper look.
- Header logo and icons moved out to real image files, so the page is a bit lighter.

## Wording and layout
- **"Checklist" renamed to "Recorded species"** — it lists what you've recorded, not a to-do list.
- **Search box and help text shortened** so nothing is cut off on a phone.
- **"Enter code" and "Join" now share one line** on mobile (were stacked).
- Dropped the "e.g. Mike" / "e.g. Reserve" placeholder hints.

## Updates
- **The "new version available" notice is now a bar along the bottom in the app's colours** (was a blue bar up top).
- **"Check for updates" added to the Menu**, in case the notice is dismissed.

## Under the hood
- The trial **offline mode (service worker) was removed** — the app already keeps data locally and syncs when it can. It self-clears from any phone that cached it.
- File renamed to `index.html` so it serves at the site root on Cloudflare.

## Not done yet / worth a look
- The date field is styled to match, but the **calendar pop-up itself is the phone's native one** (making it fully app-styled needs a custom picker).
- Some help text still uses long dashes.
