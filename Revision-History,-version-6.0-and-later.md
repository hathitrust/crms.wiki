Release notes for CRMS starting with **Version 6.0 - January 25, 2017**. For prior release notes see archived "Updates to CRMS."

**Version 8.4.18 - Oct 17, 2022**

Document how to get what bib rights would be for an item currently. ([DEV-432](https://hathitrust.atlassian.net/browse/DEV-432))

Prevent empty page name strings from being added to `user_pages`.

**Version 8.4.17 - Jul 27, 2022**

Export licensing notes for Rights Database as UTF-8. ([DEV-332](https://hathitrust.atlassian.net/browse/DEV-332))

**Version 8.4.16 - Jul 20, 2022**

Licensing module uses new General Support project in hathitrust.atlassian.net ([DEV-348](https://hathitrust.atlassian.net/browse/DEV-348))

**Version 8.4.15 - Jun 29, 2022**

Fix SQL failure with empty string for `crms.mail.wait` column. (Hotfix)

**Version 8.4.14 - May 17, 2022**

Change column order on Add to Queue page. ([DEV-273](https://hathitrust.atlassian.net/browse/DEV-273))

**Version 8.4.13 - March 30, 2022**

Change sort order on Add to Queue page to use title + pub date. ([DEV-215](https://hathitrust.atlassian.net/browse/DEV-215))

More intelligent handling of metadata errors when queueing volume for review. ([HT-3343](https://hathitrust.atlassian.net/browse/HT-3343))

Prevent re-adding to queue from outside the scope of candidates based on entire catalog record.

**Version 8.4.11, 8.4.12 - March 7, 2022**

Export both ticket and rightsholder as Rights DB note from Licensing facility. ([HT-3346](https://tools.lib.umich.edu/jira/browse/HT-3346))

Fix `institutions.pl` failure to emit UTF-8 for Keio name entry. 

**Version 8.4.10 - February 24, 2022**

Fix bug causing silent failure to load qualified candidates. ([HT-3356](https://tools.lib.umich.edu/jira/browse/HT-3356))

Remove Crown Copyright project author clustering that prevents some old single reviews from getting a second one. ([HT-3343](https://tools.lib.umich.edu/jira/browse/HT-3343))

**Version 8.4.9 - February 8, 2022**

Add `ic/man` to licensing interface. ([HT-3334](https://tools.lib.umich.edu/jira/browse/HT-3334))

Remove reference to `ht_users.entityID`. ([HT-3304](https://tools.lib.umich.edu/jira/browse/HT-3304))

Remove hardcoded 1923 from Commonwealth rights prediction. ([HT-2880](https://tools.lib.umich.edu/jira/browse/HT-2880))

**Version 8.4.8 - January 11, 2022**

Dynamically generate Publication Date date cheat sheet. ([HT-3274](https://tools.lib.umich.edu/jira/browse/HT-3274))

Roll over Crown Copyright project determinations as part of New Year processes. ([HT-2884](https://tools.lib.umich.edu/jira/browse/HT-2884))

Use `post_zephir_processing` submodule rather than a local copy for New Year processes.

Scheduled reports cleanup. ([HT-3087](https://tools.lib.umich.edu/jira/browse/HT-3087))

**Version 8.4.7 - August 9, 2021**

Clean up Core review data with oddball `renDate` values. ([HT-2747](https://tools.lib.umich.edu/jira/browse/HT-2747))

**Version 8.4.6 - August 2, 2021**

Fix missing volume title from Track Volumes.

**Version 8.4.5 - July 27, 2021**

Remove Mirlyn links ([HT-2730](https://tools.lib.umich.edu/jira/browse/HT-2730))

Remove unused `catalog` table and update script. ([HT-3070](https://tools.lib.umich.edu/jira/browse/HT-3070))

**Version 8.4.4 - May 28, 2021**

Generate list of institution names + entity IDs ([HT-2958](https://tools.lib.umich.edu/jira/browse/HT-2958))

**Version 8.4.3 - May 24, 2021**

Licensing page form submission switched to POST ([HT-2980](https://tools.lib.umich.edu/jira/browse/HT-2980))

**Version 8.4.2 - May 17, 2021**

Fix issue with Licensing report not adding Jira comments ([HT-2973](https://tools.lib.umich.edu/jira/browse/HT-2973))

**Version 8.4.1 - May 11, 2021**

Fix Add to Queue Jira link display in Special project queue list ([HT-2967](https://tools.lib.umich.edu/jira/browse/HT-2967))

**Version 8.4 - May 6, 2021**

Add `pd-pvt` attr and `pvt` reason to Licensing interface

Licensing can put a comment on JIRA HTS-* ticket ([HT-2949](https://tools.lib.umich.edu/jira/browse/HT-2949))

Allow non-admin access to list of admin-only pages ([HT-2942](https://tools.lib.umich.edu/jira/browse/HT-2942))

Licensing daily export report ([HT-2943](https://tools.lib.umich.edu/jira/browse/HT-2943))

**Version 8.3.8 - April 27, 2021**

Add Licensing interface for adding CC and `man` rights for immediate export ([HT-2872](https://tools.lib.umich.edu/jira/browse/HT-2872))

**Version 8.3.7 - March 1, 2021**

Correct `p=adminUserRateInst` links from Institutions page ([HT-2849](https://tools.lib.umich.edu/jira/browse/HT-2849))

**Version 8.3.6 - February 24, 2021**

Remove `ht_institutions.template` from auth logic ([HT-2830](https://tools.lib.umich.edu/jira/browse/HT-2830))

**Version 8.3.5 - January 25, 2021**

Change dates on Publicaiton Date project due to Y-125 change. ([HT-2808](https://tools.lib.umich.edu/jira/browse/HT-2808))

**Version 8.3.4 - January 25, 2021**

Locally host LoC MARC country codes authority to get around `X-Frame-Options` blocking. ([HT-2798](https://tools.lib.umich.edu/jira/browse/HT-2798))

**Version 8.3.3 - January 5, 2021**

Update Publication Date project dates. ([HT-2790](https://tools.lib.umich.edu/jira/browse/HT-2790))

**Version 8.3.2 - December 14, 2020**

Replace instances of CRMS-Admin with CRMS-Experts mailing list. ([HT-2751](https://tools.lib.umich.edu/jira/browse/HT-2751))

Expose inactivity reminder as a flag that admins can view enable/disable.  ([HT-2755](https://tools.lib.umich.edu/jira/browse/HT-2755))

Updates for 2021 rollover.

Remove unused PDFs as part of documentation link review and update. ([HT-2651](https://tools.lib.umich.edu/jira/browse/HT-2651))

**Version 8.3.1 - September 22, 2020**

Fix issue with "jump to" disabling further paging on search pages. ([HT-2637](https://tools.lib.umich.edu/jira/browse/HT-2637))

**Version 8.3 - September 17, 2020**

Alert for new ingest on CC license. ([HT-2604](https://tools.lib.umich.edu/jira/browse/HT-2604))

Add interface for viewing filtered volumes.

**Version 8.2.22 - September 2, 2020**

Edit text and turn on CRMS inactivity reminder (bump 1 week to 2 weeks). ([HT-2602](https://tools.lib.umich.edu/jira/browse/HT-2602))

**Version 8.2.21 - August 20, 2020**

Warm `imgsrv` cache with first 20 pages of volumes in queue to speed up PageTurner. ([HT-2250](https://tools.lib.umich.edu/jira/browse/HT-2250))

**Version 8.2.20 - July 15, 2020**

Only enumerate institutions with `enabled!=0` in nightly list. ([HT-2469](https://tools.lib.umich.edu/jira/browse/HT-2469))

**Version 8.2.19 - July 14, 2020**

Only enumerate institutions with `enabled=1` in nightly list. ([HT-2469](https://tools.lib.umich.edu/jira/browse/HT-2469))

**Version 8.2.18 - July 14, 2020**

Generate a nightly institution id list and upload to public webpage. ([HT-2469](https://tools.lib.umich.edu/jira/browse/HT-2469))

**Version 8.2.17 - July 14, 2020**

Initial version of `imgsrv` command to warm page image cache for volumes in queue. ([HT-2250](https://tools.lib.umich.edu/jira/browse/HT-2250))

**Version 8.2.16 - May 12, 2020**

Do not invalidate reviews cross-project. ([HT-2360](https://tools.lib.umich.edu/jira/browse/HT-2360))

**Version 8.2.15 - May 12, 2020**

Fix `pdus/gfv` volumes sneaking into Publication Date project.

**Version 8.2.14 - May 12, 2020**

My Unprocessed Reviews page sorts by review date descending by default.

**Version 8.2.13 - May 8, 2020**

Approximate date checkbox for Publication Date project. ([HT-2359](https://tools.lib.umich.edu/jira/browse/HT-2359))

**Version 8.2.12 - April 21, 2020**

Publication Date project setup. ([HT-2328](https://tools.lib.umich.edu/jira/browse/HT-2328))

**Version 8.2.11 - April 13, 2020**

Use US cities list for undetermined place of publication in Core and State Gov Docs projects. ([HT-1390](https://tools.lib.umich.edu/jira/browse/HT-1390))

**Version 8.2.10 - April 10, 2020**

Create `catalog` table with `leader` and `008` fields for scoping queries. ([HT-2325](https://tools.lib.umich.edu/jira/browse/HT-2325))

**Version 8.2.9 - April 9, 2020**

Downcase login credentials. ([HT-2324](https://tools.lib.umich.edu/jira/browse/HT-2324))

Get rid of log pollution from undef warnings. ([HT-2317](https://tools.lib.umich.edu/jira/browse/HT-2317))

Review should not submit if reviewer hits Enter after typing pub date. ([HT-2256](https://tools.lib.umich.edu/jira/browse/HT-2256))

**Version 8.2.8 - March 11, 2020**

Turn off hold limit for Crown Copyright project. ([HT-2301](https://tools.lib.umich.edu/jira/browse/HT-2301))

**Version 8.2.7 - March 2, 2020**

Fix<span style="color: rgb(23,43,77);text-decoration: none;"> location for exporting .rights files in Production</span>. ([HT-2283](https://tools.lib.umich.edu/jira/browse/HT-2283))

**Version 8.2.6 - February 27, 2020**

Add README.md and LICENSE.txt for GitHub hosting. ([HT-1846](https://tools.lib.umich.edu/jira/browse/HT-1846))

**Version 8.2.5 - February 27, 2020**

Fix SQL error in Active Reviews search by Volumes.

Migrate `queueSize`, `swissByDefault`, and `outlierSeconds` from `bin/crms.cfg` to project variables.

Fix incorrect e-mail link in messages sent to experts.

Clean up e-mail addresses in `bin/crms.cfg` configuration file.

Merge e-mail with `.rights` attachment with output of `bin/overnight.pl`. 

<span><span class="s1">**Version 8.2.4 - February 20, 2020**</span></span>

<span>E-mails sent by experts link to `editReviews.tt` rather than `adminReviews.tt`.</span>

<span><span class="s1">**Version 8.2.3 - February 19, 2020**</span></span>

<span>Respond to changes in Stanford API JSON structure and naming.</span>

<span><span class="s1">**Version 8.2.2 - February 18, 2020**</span></span>

<span>Fix display of All Reviewer Stats, project=crown. ([HT-2249](https://tools.lib.umich.edu/jira/browse/HT-2249))</span>

<span><span style="color: rgb(23,43,77);text-decoration: none;">Mailing lists updated in `bin/crms.cfg` configuration file for Wednesday reports</span>. ([HT-2246](https://tools.lib.umich.edu/jira/browse/HT-2246))</span>

<span><span class="s1">**Version 8.2.1 - February 13, 2020**</span></span>

<span><span style="color: rgb(23,43,77);text-decoration: none;">Commonwealth project no longer appropriates Crown Copyright candidates</span>. ([HT-2241](https://tools.lib.umich.edu/jira/browse/HT-2241))</span>

<span><span class="s1">**Version 8.2 - February 12, 2020**</span></span>

<span>Experts can e-mail users from within interface.  ([HT-1176](https://tools.lib.umich.edu/jira/browse/HT-1176))</span>

<span><span class="s1">**Version 8.1.9 - January 27, 2020**</span></span>

<span>Require a rights combination to be selected for Crown Copyright project review submission.</span>

<span>Require `und/NFI` if "Not Government" category is selected in Crown Copyright review.  ([HT-2178](https://tools.lib.umich.edu/jira/browse/HT-2178))</span>

<span>Increase hold limit on Crown Copyright project from 5 to 50. ([HT-2179](https://tools.lib.umich.edu/jira/browse/HT-2179))</span>

<span><span class="s1">**Version 8.1.8 - January 22, 2020**</span></span>

<span>Configurable auth logging for Shib issues with Canadian institutions</span>.

<span><span class="s1">**Version 8.1.7 - January 20, 2020**</span></span>

<span>Exclude VIAF foreign language results that stand for USA</span>. ([HT-1573](https://tools.lib.umich.edu/jira/browse/HT-1573))

<span>Fix Verdict historical review search option not showing for non-Expert accounts. ([HT-2102](https://tools.lib.umich.edu/jira/browse/HT-2102))</span>

<span><span class="s1">**Version 8.1.6 - January 9, 2020**</span></span>

<span style="text-decoration: none;">Select pdus if renewal date has expired (1923-1924)</span>. ([HT-1986](https://tools.lib.umich.edu/jira/browse/HT-1986))

<span style="color: rgb(0,0,0);"><span style="text-decoration: none;">Fix date calculation for Australia Crown Copyright post 1955</span>. ([HT-1830](https://tools.lib.umich.edu/jira/browse/HT-1830))</span>

<span><span class="s1">**Version 8.1.5 - January 7, 2020**</span></span>

<span>Crown Copyright project no longer requires not text for category Record-Scan Mismatch. ([HT-2047](https://tools.lib.umich.edu/jira/browse/HT-2047))</span>

<span><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(0,0,0);">Turn off State Gov Docs progress thermometer on home page.</span> ([HT-2041](https://tools.lib.umich.edu/jira/browse/HT-2041))</span></span>

<span><span style="color: rgb(23,43,77);text-decoration: none;"><span style="color: rgb(0,0,0);">Add country to search interfaces: Historical Reviews, Final Determinations, Candidates, and Queue. </span>([HT-2039](https://tools.lib.umich.edu/jira/browse/HT-2039))</span></span>

<span>Crown Copyright project no longer does rights prediction on page load. ([HT-2038](https://tools.lib.umich.edu/jira/browse/HT-2038))</span>

<span>Set status 5 on `autocrms` reviews for New Year project submissions.</span>

<span><span class="s1">**Version 8.1.4 - December 23, 2019**</span></span>

<span>Update `newyear.pl` script to handle `reviewdata` format for Commonwealth project.</span>

<span>Add `ValidateReview()` logging for sporadic undefined warnings.</span>

<span class="s1">**Version 8.1.2, 8.1.3 - November 7, 2019**</span>

Add all volumes on record to queue at the same time. <span>([HT-1631](https://tools.lib.umich.edu/jira/browse/HT-1631))</span>

<span style="color: rgb(0,0,0);"><span style="text-decoration: none;">Force data entry for Actual Publication Date in Crown Copyright project interface. ([HT-1833](https://tools.lib.umich.edu/jira/browse/HT-1833))</span></span>

<span style="color: rgb(0,0,0);"><span style="text-decoration: none;">Fix rights deselection bug in Crown Copyright project interface. ([HT-1828](https://tools.lib.umich.edu/jira/browse/HT-1828))</span></span>

<span class="s1">**Version 8.1.1 - September 24, 2019**</span>

Add replication delay report to System Administration page.

Add support for Crown Copyright project. <span>([HT-1488](https://tools.lib.umich.edu/jira/browse/HT-1488), </span><span>[HT-1571](https://tools.lib.umich.edu/jira/browse/HT-1571))</span>

<span class="s1">**Version 8.1 - September 10, 2019**</span>

Add search and display page for Candidates.

Relax submission requirements on "Special" project to allow date-less renewal numbers for serials. <span>([HT-1565](https://tools.lib.umich.edu/jira/browse/HT-1565))</span>

<span>Use `ht_institutions.template` instead of hardcoded value for step-up auth.</span>

<span class="s1">**Version 8.0.21 - September 9, 2019**</span>

Fix regex error leading to double assignment to Core project in User Accounts page. <span>([HT-1379](https://tools.lib.umich.edu/jira/browse/HT-1379))</span>

<span>Correctly extract max copyright date from enumchron values like "1973/74-1977/78".</span>

<span>Commonwealth project formats ADD/PD data on Historical Reviews page.</span>

<span class="s1">**Version 8.0.20 - September 5, 2019**</span>

<span>Fix further warnings uncovered by `use warnings;` directive in `[CRMS.pm](http://CRMS.pm)`.</span>

<span class="s1">**Version 8.0.19 - August 29, 2019**</span>

<span>Fix further warnings uncovered by `use warnings;` directive in `[CRMS.pm](http://CRMS.pm)`.</span>

<span class="s1">**Version 8.0.18 - August 28, 2019**</span>

<span>Fix numerous warnings uncovered by `use warnings;` directive in `CRMS.pm`.</span>

<span class="s1">**Version 8.0.17 - August 27, 2019**</span>

`bin/renewals.pl` automatically moves TSV file to `/htapps/www/sites/[www.hathitrust.org/files](http://www.hathitrust.org/files)/`.  <span>([HT-1449](https://tools.lib.umich.edu/jira/browse/HT-1449))</span>

<span>Uncomment `use warnings;` directive in `CRMS.pm`.</span>

<span>Add `bin/criticize.pl` for Perl linting.</span>

<span>Remove obsolete `Validator_*.pm` and `Candidates_*.pm` Perl modules.</span>

<span class="s1">**Version 8.0.16 - August 8, 2019**</span>

My Review Stats has link to Historical Reviews query for neutral reviews in addition to invalidated reviews.  <span>([HT-1486](https://tools.lib.umich.edu/jira/browse/HT-1486))</span>

<span class="s1">**Version 8.0.15 - July 17, 2019**</span>

<span>Fix another JSON decode ("</span><span>Has © Notice" note category with UTF-8) </span><span>for review data loaded by expert.</span>

<span class="s1">**Version 8.0.11, 8.0.12, 8.0.13, 8.0.14 - June 4, 2019**</span>

<span>Revert Shib changes possibly causing login problems.</span>

<span>Fix double JSON decode for review data loaded by expert.</span>

<span class="s1">**Version 8.0.11 - June 3, 2019**</span>

<span>`gov.pl` government document reports no longer uses obsolete `CRMS::ShouldVolumeBeFiltered()`.</span>

<span>Fix problem with review page not being populated with JSON-encoded renewal data upon editing.</span>

<span>Revert to using Shib URL template in `ht_institutions.template`</span><span>. ([AE-5863](https://tools.lib.umich.edu/jira/browse/AE-5863))</span>

<span>Add page to display Keio research data converted from Access database. ([HT-1243](https://tools.lib.umich.edu/jira/browse/HT-1243))</span>

<span class="s1">**Version 8.0.10 - May 30, 2019**</span>

<span>Fix review swiss value not being stored in the database due to lack of transformation from CGI into Boolean value.  ([HT-1363](https://tools.lib.umich.edu/jira/browse/HT-1363))</span>

<span class="s1">**Version 8.0.9 - May 13, 2019**</span>

<span>System Administration page `ExportReport()` reports on all projects.</span>

<span>Add ability for project modules to indicate they do not participate in inheritance</span>.  ([HT-1256](https://tools.lib.umich.edu/jira/browse/HT-1256))

<span class="s1">**Version 8.0.8 - May 7, 2019**</span>

Add State Gov Docs progress gauge to home page.  ([HT-1127](https://tools.lib.umich.edu/jira/browse/HT-1127))

Treat `pdus/ren` and `pdus/ncn` as conflict.

Remove CRMS-World stats from `bin/htreport.pl`.

Historical Reviews page uses thousands separators for number of reviews/volumes/pages.

<span class="s1">**Version 8.0.7 - May 3, 2019**</span>

Revised categories for Frontmatter project. ([HT-1254](https://tools.lib.umich.edu/jira/browse/HT-1254))

Back out changes derived from CRMS-World treating `und` vs `ic` reviews as a match.

Restore ability to Import user renewal data from JSON when doing expert review of conflicts and provisionals.

<span class="s1">**Version 8.0.5, 8.0.6 - May 2, 2019**</span>

Store `ReviewData()` JSON as a global object instead of a table data attribute, to work around issues with string quoting and escaping.

<span class="s1">**Version 8.0.3, 8.04 - May 1, 2019**</span>

Fix Review page Home link with empty destination.

Fix possible misinterpretation of system status during overnight processing.

<span class="s1">**Version 8.0.2 - May 1, 2019**</span>

Fix `CloneReview()` error handling preventing approval of provisional matches.

Replace obsolete `GetProjectName()` causing mailer to fail, with `GetProjectRef()`.

Fix parsing of `ReviewData()` struct preventing review data load when editing.

<span class="s1">**Version 8.0.1 - April 30, 2019**</span>

Fix changes to `GetSystemStatus()` interfering with review submission.

Fix column contents in Historical Reviews page.

<span class="s1">**Version 8.0 - April 30, 2019**</span>

Migrate from `renNum`/`renDate` fields to JSON data in new `reviewdata` table (to support Frontmatter project).

Projects are Perl OO modules.

Review page broken up into `<div>`-size chunks in `cgi/partial` directory.

CRMS-World no longer a separate system in a separate database.

<span class="s1">**Version 7.1.27 - April 23, 2019**</span>

Additional logging to try to pin down nature of recent increase in VIAF errors.

<span class="s1">**Version 7.1.26 - April 17, 2019**</span>

Change `viaf.add` and `viaf.abd` fields to `viaf.birth_year` and `viaf.death_year` for MariaDB compatibility. ([HT-1231](https://tools.lib.umich.edu/jira/browse/HT-1231))

<span class="s1">**Version 7.1.25 - April 15, 2019**</span>

Fix User Accounts bug causing a user's projects to be cleared when editing. ([HT-1227](https://tools.lib.umich.edu/jira/browse/HT-1227))

<span class="s1">**Version 7.1.24 - April 9, 2019**</span>

Track changes to Shibboleth redirect URL. ([HT-1222](https://tools.lib.umich.edu/jira/browse/HT-1222))

<span class="s1">**Version 7.1.23 - April 4, 2019**</span>

Add reviewer submission logging for testing OO project rewrite and restoring data if necessary. ([HT-1210](https://tools.lib.umich.edu/jira/browse/HT-1210))

<span class="s1">**Version 7.1.22 - March 6, 2019**</span>

Fix JavaScript type comparison errors and cruft interfering with Projects page checkbox selection. ([HT-1150](https://tools.lib.umich.edu/jira/browse/HT-1150))

<span>Fix progress graph issues and make it project-specific.</span>

<span>Move responsibility for `pdb` and `tdb` (production and training database) CGI parameters into the CRMS module.</span>

<span class="s1">**Version 7.1.21 - February 14, 2019**</span>

Prevent expert reviewer's note and other data from being clobbered by reviewer data when there is a submission error.

<span class="s1">**Version 7.1.20 - February 13, 2019**</span>

Expand `-y` flag to `htreport.pl` to take a year parameter.

Expand scope of eligible candidates in `newyear.pl`.

Adopt `use lib $FindBin::Bin` technique to avoid security issue of relying on `.` being in `@INC`.

<span class="s1">**Version 7.1.19 - January 2, 2019**</span>

Fix `newyear.pl` error on production servers due to overly-strict `use Excel::Writer::XLSX` statement.

<span class="s1">**Version 7.1.18 - December 18, 2018**</span>

Fix Reviewer Activity page not displaying review count.

`bin/htreport.pl` can be run over past year instead of last two weeks.

<span class="s1">**Version 7.1.17 - November 5, 2018**</span>

Show in-copyright expiration and warning in Users page. ([HT-892](https://tools.lib.umich.edu/jira/browse/HT-892))

<span class="s1">**Version 7.1.16 - October 30, 2018**</span>

Fix missing initial authority in Review Page View 1.

Move unused scripts to `bin/legacy`.

Update `bin/newyear.pl` to better handle US 1923 rolling wall.

<span class="s1">**Version 7.1.15 - October 22, 2018**</span>

Update `reminder.pl` seven-day reminder for use in CRMS-US training. ([HT-893](https://tools.lib.umich.edu/jira/browse/HT-893))

<span class="s1">**Version 7.1.14 - October 22, 2018**</span>

Process `und/nfi` and `und/ren` reviews as matches instead of conflicts. ([HT-890](https://tools.lib.umich.edu/jira/browse/HT-890))

<span class="s1">**Version 7.1.13 - October 22, 2018**</span>

Move JSON review data from HTML attribute to global variable to avoid (quote) escaping error that disabled import when adjudicating conflicts and provisionals.

Display System Summary breakdowns initially by project instead of priority.

Provide missing `single_review` flag an Projects page.

<span class="s1">**Version 7.1.12 - October 17, 2018**</span>

Migrate PDF help files for All Review Stats and My Review Stats to Wiki. ([HT-821](https://tools.lib.umich.edu/jira/browse/HT-821))

<span class="s1">**Version 7.1.11 - October 11, 2018**</span>

Deprecate `pageauthorities` table by adding fields `authorities.accesskey`, `projects.primary_authority`, and `projects.secondary_authoritiy`.

Restore access key functionality within Review interface.

Add Export Report to System Administration page.

<span class="s1">**Version 7.1.10 - October 8, 2018**</span>

Fix Inheritance Page deletion returning to page 1 of results.

<span class="s1">**Version 7.1.9 - September 26, 2018**</span>

Speed up Review page load and user data import by consolidating SQL queries in `ReviewData()` routine and moving away from AJAX. ([HT-820](https://tools.lib.umich.edu/jira/browse/HT-820))

<span class="s1">**Version 7.1.8 - September 25, 2018**</span>

Fix `bin/gov.pl` script by replacing `Spreadsheet::WriteExcel` Perl module with <span style="font-family: Arial , sans-serif;text-transform: none;text-align: left;text-indent: 0.0px;white-space: normal;word-spacing: 0.0px;font-weight: normal;font-size: 14.0px;letter-spacing: normal;font-style: normal;color: rgb(51,51,51);">`Excel::Writer``::``XLSX`</span>. ([HT-837](https://tools.lib.umich.edu/jira/browse/HT-837))

<span class="s1">**Version 7.1.7 - September 18, 2018**</span>

Fix Historical Reviews, Queue, and Determinations pages not honoring offsets in download links. ([HT-823](https://tools.lib.umich.edu/jira/browse/HT-823))

<span class="s1">**Version 7.1.6 - September 17, 2018**</span>

Fix Projects page AJAX error in CRMS-World due to malformed URL from appending onto `sys=crmsworld`. ([HT-817](https://tools.lib.umich.edu/jira/browse/HT-817))

<span class="s1">**Version 7.1.5 - August 30, 2018**</span>

Show active reviews for current year on User Stats pages. ([HT-750](https://tools.lib.umich.edu/jira/browse/HT-750))

Restore some missing project/year/institution combinations in All User Stats page results.

<span class="s1">**Version 7.1.3, 7.1.4 - August 27, 2018**</span>

Fix download historical reviews not respecting current result page number (displays first 20 only). ([HT-741](https://tools.lib.umich.edu/jira/browse/HT-741))

<span class="s1">**Version 7.1.2 - August 16, 2018**</span>

Fix displaced menus when user stats recalculation notice is displayed. ([HT-659](https://tools.lib.umich.edu/jira/browse/HT-659))

<span class="s1">**Version 7.1.1 - August 16, 2018**</span>

Add database column `queue.unavailable` instead of overloading priority when metadata is unavailable. ([HT-657](https://tools.lib.umich.edu/jira/projects/HT/issues/HT-657))

<span class="s1">**Version 7.1.0 - August 1, 2018**</span>

Modify All Reviewer Stats display ([HT-602](https://tools.lib.umich.edu/jira/browse/HT-602)).

<span class="s1">**Version 7.0.12 - July 24, 2018**</span>

VIAF warning searches personal name records only to exclude corporate and government entities.

`Version()` routine uses `git describe` to automatically pick up latest tag.

<span class="s1">**Version 7.0.11 - July 19, 2018**</span>

Report VIAF communication errors as part of foreign author warning instead of using the `SetError()` routine.

<span class="s1">**Version 7.0.10 - July 19, 2018**</span>

Fix in-copyright access expiration warning not showing up for Duo MFA users.

<span class="s1">**Version 7.0.9 - July 9, 2018**</span>

Fix 500 error with volume tracking download.

<span class="s1">**Version 7.0.8 - July 5, 2018**</span>

Miscellaneous stats report rewrite with a great deal of fat cut out and more relevant information added.

<span class="s1">**Version 7.0.7 - June 25, 2018**</span>

VIAF foreign author warning links to VIAF search results in new tab.

<span class="s1">**Version 7.0.6 - June 25, 2018**</span>

Update `host` system variable so that reports with CRMS URLs point to the correct (quod vs HathiTrust) system.

<span class="s1">**Version 7.0.5 - June 25, 2018**</span>

Add Institutions page.

Fix `WebPath()` link to historical reviews in Review Page.

Remove "[HT]" from system name display.

Fix interpolation issue in `reminder.pl` usage string.

<span class="s1">**Version 7.0.4 - June 20, 2018**</span>

Fix template error in Volumes in Queue page.

Restore institution display to Users page.

Authentication: do not use `ENV{eppn}` and only step up auth when `ht_users.mfa` is set.

<span class="s1">**Version 7.0.1, 7.0.2, 7.0.3 - June 19, 2018**</span>

Stanford proxy page displays edition statements when available.

Various step-up authentication fixes.

<span class="s1">**Version 7.0.0 - June 18, 2018**</span>

Migration to HathiTrust infrastructure.

<span class="s1">**Version 6.6.8 - May 10, 2018**</span>

Get rid of `rights.restricted` database column for determining who can see which rights combinations.

<span class="s1">**Version 6.6.7 - April 25, 2018**</span>

Get rid of `sdrerror` database table for reporting issues connecting to rights database.

Cache and display `debugSql` and `debugVar` information closer to time of use, rather than at top of page.

Remove User Accounts display of `superadmin` column.

<span class="s1">Add support for HT Data API page image and METS copyright.</span>

<span class="s1">**Version 6.6.6 - April 17, 2018**  
</span>

Turn CRMS-US 1923 start date into 95-year rolling wall. (2018 excludes work on 1923 volumes as they will be pd or pdus in January 2019.)

<span class="s1">**Version 6.6.5 - April 2, 2018**  
</span>

Merge `superadmin` user privilege into `admin`.

Add percents to pd numbers in HathiTrust newsletter report.

Simplify validation algorithm.

<span class="s1">**Version 6.6.4 - March 22, 2018**  
</span>

<span class="s1">Add author and title to `crms-experts@umich.edu` internally-sent e-mail.</span>

<span class="s1">**Version 6.6.3 - March 15, 2018**  
</span>

<span class="s1">Add user id and name to `crms-experts@umich.edu` internally-sent e-mail.</span>

<span class="s1">**Version 6.6.2 - March 13, 2018**  
</span>

<span class="s1">Support `crms-experts@umich.edu` internally-sent e-mail.</span>

<span class="s1">Remove support for unnecessary `exportrecord` database table.</span>

<span class="s1">Remove redundant `expcnt` field from `queue` table.</span>

<span class="s1">Fix SQL errors on Inheritance pages caused by reference to obsolete historical reviews field.  
</span>

<span class="s1">**Version 6.6.1 - January 16, 2018**  
</span>

<span class="s1">Additional transitions from `newproject` to `project` column rename.</span>

<span class="s1">Add advanced reviewer and no hold restriction on `group_volumes` projects for queueing algorithm.</span>

<span class="s1">Fix issue with no meta volume priority upgrade instead of downgrade.</span>

**Version 6.6 - December 11, 2017**

Escape renewal titles that contain HTML-like elements (e.g., RE378347) in Stanford proxy page.

Add Boolean `group_volumes` column in `projects` table with logic to queue volumes on a record the user has reviewed most recently.

Rename `INT` foreign key `newproject` to supersede old `VARCHAR` `project` fields.

**Version 6.5.7 - November 28, 2017**

De-prioritize volumes on the fly in queue that do not have metadata available.

Make Wednesday data report runnable against Training database.

**Version 6.5.6 - November 27, 2017**

Make sure user's current project is set to a sane value on home page.

**Version 6.5.5 - November 1, 2017**

`newsletterReport.pl` script to generate activity report for HathiTrust newsletter placed under version control for running on `latte-1`.

**Version 6.5.4 - October 26, 2017**

Fix attempt to write to nonexistent `.rights` filehandle in training.

**Version 6.5.3 - October 23, 2017**

Restore Wiki link in Review page docs popup.

**Version 6.5.2 - October 19, 2017**

Search `ht_users` by both `userid` and `email` fields and prefer `crms` role for IP address warnings.

**Version 6.5.1 - October 19, 2017**

User Accounts page made 2FA-aware.

Add ability to search by catalog ID in Queue and Determinations pages.

System Summary page displays breakdown by project in addition to priority.

**Version 6.5 - October 16, 2017**

Support running training instance on quod infrastructure.

Remove "change to" column in user admin page and put button in user name cell.

**Version 6.4 - October 11, 2017**

Capitalize rights codes in Review Page radio button names.

Support `ht_users` `identity_provider` field for two-factor support in PageTurner URLs.

**Version 6.3.12 - September 29, 2017**

Fix `Validator_*.pm` rights matching routines not being called with CRMS object.

**Version 6.3.11 - September 27, 2017**

Fix comparison of translated to untranslated review attributes and reasons leading to false conflicts.

**Version 6.3.10 - September 26, 2017**

Show project name in active and historical reviews pages.

Remove candidacy check for possible multi-country publication.

Add facility to capture debugging output as HTML instead of printing to `STDOUT` during overnight processing.

**Version 6.3.9 - September 11, 2017**

Correct ordering of rights on Review Page "?" icon "cheat sheet."

**Version 6.3.8 - August 1, 2017**

Add language filtering exceptions for blank or unknown languages that are probably English.

**Version 6.3.7 - July 12, 2017**

Transition to UM-hosted Jira from `wush.net`.

Add renewal date column and timestamp at top of Zephir TSV renewal file.

**Version 6.3.6 - July 5, 2017**

Export renewal IDs for Zephir with the correct `.tsv` instead of `.csv` suffix.

Final Determinations page ticket IDs link to Jira.

**Version 6.3.5 - June 27, 2017**

Add script to export HTID to Stanford renewal ID mapping for Zephir.

**Version 6.3.4 - June 13, 2017**

Yellow highlighting on Stanford pub dates.

Add volumes with (State) in 110a,b to State gov docs project.

**Version 6.3.3 - May 25, 2017**

Increase Stanford search field font size.

**Version 6.3.2 - May 23, 2017**

Fix CRMS-World determination stats page search results ending up in CRMS-US.

**Version 6.3.1 - May 17, 2017**

Fix wrong project table column in queue load SQL causing ever-dwindling numbers.

**Version 6.3 - May 11, 2017**

Locally host Stanford API search.

Correctly echo Unicode search terms into search fields.

Suppress 'no IP address' warning on User Accounts page for Michigan staff using two-factor authentication.

**Version 6.2.8 - May 4, 2017**

Use accessible label for Provisional Matches page Select All checkbox.

List user ids along with institution in All Review Stats page.

**Version 6.2.7 - April 27, 2017**

Fix issue with filter source clobbering queue source and causing traceback in Add to Queue page.

**Version 6.2.6 - April 26, 2017**

Add no-op option to Add to Queue for testing candidacy; display warning for volumes that should be filtered.

Do not allow Add to Queue to switch volumes from one project to another once they have one or more reviews.

Candidates modules no longer deal with Add to Queue priority or override.

Do not allow 'college press' published volumes into State gov docs.

Add code from Tim Prettyman for enum/chron copyright date extraction.

**Version 6.2.5 - April 4, 2017**

Fix missing SQL parameter in auto-inherit query.

**Version 6.2.4 - April 3, 2017**

Fix missing comma in active review search by volume pages.

Restrict volume and wide volume search to user-selected project in conflict and provisional match pages.

**Version 6.2.3 - March 23, 2017**

Add emergency Stanford links that open in a separate tab because of new <span>X-Frame-Options restrictions.</span>

**Version 6.2.2 - March 14, 2017**

Restore access keys for selecting rights radio buttons in Review Page.

**Version 6.2.1 - March 13, 2017**

Handle ISNI lower-case 'us' for VIAF warning.

**Version 6.2 - March 9, 2017**

Add `autoinherit` flag to `projects` so determinations on projects like New Year do not need approval.

Add Excel import instructions to review search pages.

Remove quotes from author names to avoid confusing VIAF API.

**Version 6.1.7 - March 2, 2017**

Block "Ame" VIAF warning.

**Version 6.1.6 - March 1, 2017**

Fix issue with held expert review being processed.

**Version 6.1.5 - March 1, 2017**

`ic` vs `und` no longer resolved, treated as conflict. (CRMS-US)

**Version 6.1.4 - February 27, 2017**

Restore ability to add users.

Get rid of `cdpp` confirmation message.

**Version 6.1.3 - February 24, 2017**

Fix ambiguous SQL in `CanExportVolume()` project query.

**Version 6.1.2 - February 23, 2017**

Fix `und/ren` and `und/nfi` conflict logic preempted by provisional match logic.

**Version 6.1.1 - February 23, 2017**

Note and recover when VIAF JSON response is unparseable.

Use project, not high priority, to override export restrictions.

**Version 6.1.0 - February 22, 2017**

More aggressively cull volumes in candidates and queue when they go out of scope.

Transition from `Mail::Sender` to `Mail::Sendmail`.

**Version 6.0.10 - February 21, 2017**

Fix broken All Review Stats page due to changed data structure returned by `GetUsers()`.

Fix SQL preventing inheritance submission.

System Summary Active Volumes table shows all processed statuses unless count is 0.

Remove obsolete code for one-off reviews.

**Version 6.0.9 - February 20, 2017**

Treat `und/nfi` vs `und/ren` as conflict.

Remove error message for renewal on post-1963, which was interfering with pub date range volumes.

**Version 6.0.8 - February 13, 2017**

Populate renewal number when importing user review data in conflicts and provisionals.

**Version 6.0.7 - February 9, 2017**

Add Inserts/No Renewal and `und/ren` constraints and error messages.

**Version 6.0.6 - February 9, 2017**

Fix editing user SQL failure due to foreign key constraint on `projectusers`.

**Version 6.0.5 - February 8, 2017**

Suppress SQL warning on Add to Queue page from `CurrentRightsQuery()`.

**Version 6.0.4 - February 8, 2017**

Fix user stats calculation.

Fix division by zero in Wednesday stats report.

Add current project color indicator to review page.

**Version 6.0.3 - February 6, 2017**

Sanity-check user current project value.

**Version 6.0.2 - January 26, 2017**

Allow project-specific items to display on review page when editing volume not in queue.

Always display project name in review page.

**Version 6.0, 6.0.1 - January 25, 2017**

Transition to project-based architecture.