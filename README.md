# gis-field-notes
Practical notes, snippets, and patterns from 20+ years of GIS and data engineering: ArcGIS Online automation, Python notebooks, AWS Lambda pipelines, and CRM-to-map workflows for nonprofits and healthcare.

Notes are drafted with AI assistance from my own project work and reviewed by me

## Notes index

| When | Topic | Note |
|------|-------|------|
| December 2026 | Moving a demo dashboard into a client's org | [Read](notes/2026-12-moving-a-demo-dashboard-into-a-client-org.md) |
| November 2026 | Not billing for the same scanned page twice | [Read](notes/2026-11-not-billing-twice-for-the-same-page.md) |
| November 2026 | A DMARC record that GoDaddy silently doubled | [Read](notes/2026-11-dmarc-record-godaddy-doubled.md) |
| November 2026 | Login works, uploads fail: diagnosing an SFTP delivery | [Read](notes/2026-11-login-works-uploads-fail-sftp.md) |
| November 2026 | Turning a community-nominated Google Sheet into a GIS database | [Read](notes/2026-11-community-sheet-to-gis-database.md) |
| November 2026 | A Google Maps saved-list export has no coordinates | [Read](notes/2026-11-google-maps-saved-list-has-no-coordinates.md) |
| November 2026 | Emailing yourself when any notebook cell fails | [Read](notes/2026-11-email-when-any-notebook-cell-fails.md) |
| November 2026 | Matching charter schools by code, not by name | [Read](notes/2026-11-matching-charter-schools-by-code.md) |
| November 2026 | iCloud Desktop sync was reverting files in my Git repos | [Read](notes/2026-11-icloud-desktop-sync-reverting-git-repos.md) |
| November 2026 | Two Arcade pop-up bugs that hid until the data changed | [Read](notes/2026-11-two-arcade-popup-bugs.md) |
| November 2026 | A secured layer that rejected a valid token: the Referer header | [Read](notes/2026-11-secured-layer-referer-header.md) |
| November 2026 | "Unterminated string": an LLM's JSON answer cut off mid-sentence | [Read](notes/2026-11-llm-json-cut-off-max-tokens.md) |
| November 2026 | Why a weekly Lambda showed 3 runs and 3 errors | [Read](notes/2026-11-weekly-lambda-3-runs-3-errors.md) |
| November 2026 | A daily AI briefing on the health of client data systems | [Read](notes/2026-11-daily-ai-briefing-client-data-systems.md) |
| November 2026 | Emailing a group's members straight from an ArcGIS Online notebook | [Read](notes/2026-11-emailing-group-members-from-agol-notebook.md) |
| November 2026 | A scheduled Lambda that ran in the wrong mode | [Read](notes/2026-11-scheduled-lambda-ran-in-wrong-mode.md) |
| November 2026 | Overwriting the CSV doesn't update the layer published from it | [Read](notes/2026-11-overwriting-csv-doesnt-update-layer.md) |
| November 2026 | A layer that doubled overnight: diagnosing with CreationDate | [Read](notes/2026-11-layer-doubled-overnight-creationdate.md) |
| November 2026 | Generalizing a one-client repoint notebook into a reusable tool | [Read](notes/2026-11-generalizing-a-repoint-notebook.md) |
| November 2026 | An Arcade number format that dropped a digit | [Read](notes/2026-11-arcade-number-format-dropped-a-digit.md) |
| November 2026 | Dashboards can't use Big Integer fields | [Read](notes/2026-11-dashboards-cant-use-big-integer-fields.md) |
| November 2026 | Keeping an offline Survey123 choice list in sync with a layer | [Read](notes/2026-11-offline-survey123-choice-list-sync.md) |
| November 2026 | A .gitignore that wasn't named .gitignore | [Read](notes/2026-11-gitignore-without-the-dot.md) |
| November 2026 | One guarded delivery notebook instead of two notebooks and two Make scenarios | [Read](notes/2026-11-one-guarded-delivery-notebook.md) |
| October 2026 | Two schedulers, two clocks: a monthly delivery that shipped last month's data | [Read](notes/2026-10-two-schedulers-two-clocks.md) |
| October 2026 | Clipping a plat's context layers without clipping the data | [Read](notes/2026-10-clipping-plat-context-layers-without-clipping-data.md) |
| October 2026 | Matching donors to a messy free-text field for a fundraiser kiosk | [Read](notes/2026-10-matching-donors-messy-free-text-field-kiosk.md) |
| October 2026 | Archiving rows from a visually grouped sheet | [Read](notes/2026-10-archiving-rows-from-a-visually-grouped-sheet.md) |
| October 2026 | "The document must not be an Office file": reading a Google Sheet from Lambda | [Read](notes/2026-10-document-must-not-be-an-office-file.md) |
| October 2026 | Schema landmines in an inherited annual-update layer | [Read](notes/2026-10-schema-landmines-in-inherited-annual-layer.md) |
| October 2026 | Six schools that vanished: missing coordinates, not missing IDs | [Read](notes/2026-10-six-schools-missing-coordinates-not-ids.md) |
| October 2026 | Why a dashboard said it used two web maps | [Read](notes/2026-10-why-a-dashboard-said-it-used-two-web-maps.md) |
| October 2026 | The Survey123 Connect rich-text editor deletes your HTML | [Read](notes/2026-10-survey123-connect-rich-text-editor-strips-html.md) |
| October 2026 | Survey123 calculationMode isn't guaranteed in the web form | [Read](notes/2026-10-survey123-calculationmode-web-form.md) |
| October 2026 | Saving coordinates exactly as the field worker typed them | [Read](notes/2026-10-saving-coordinates-as-typed.md) |
| October 2026 | "No mapping exists from object type MapPoint": two geopoints in one form | [Read](notes/2026-10-two-geopoints-no-mapping-from-mappoint.md) |
| October 2026 | Nightly health checks for Google Sheets CSV data feeds | [Read](notes/2026-10-nightly-health-checks-for-sheets-csv-feeds.md) |
| September 2026 | Make.com formulas that fail without an error | [Read](notes/2026-09-make-formulas-that-fail-without-an-error.md) |
| September 2026 | Four Survey123 field-deployment gotchas | [Read](notes/2026-09-four-survey123-field-deployment-gotchas.md) |
| September 2026 | A Survey123 geopoint constraint that actually works | [Read](notes/2026-09-survey123-geopoint-constraint-that-works.md) |
| September 2026 | Fixing 44 survey points that took the fallback location | [Read](notes/2026-09-fixing-survey-points-that-took-the-fallback-location.md) |
| September 2026 | Arcade can't inject HTML into a Map Viewer pop-up | [Read](notes/2026-09-arcade-cant-inject-html-into-map-viewer-popup.md) |
| September 2026 | An environment variable that exists but is blank | [Read](notes/2026-09-environment-variable-exists-but-blank.md) |
| September 2026 | Batch geocoding that put Texas donors in California | [Read](notes/2026-09-batch-geocoding-texas-donors-in-california.md) |
| September 2026 | Lowercase globalid/objectid fields breaking joins | [Read](notes/2026-09-lowercase-globalid-objectid-breaking-joins.md) |
| September 2026 | Letting members edit their own profiles without database access | [Read](notes/2026-09-member-self-service-profile-updater.md) |
| September 2026 | Make.com formatting tricks for field-data emails | [Read](notes/2026-09-make-formatting-tricks-for-field-data-emails.md) |
| September 2026 | A Survey123 calculated field that silently dropped selections | [Read](notes/2026-09-survey123-concat-dropped-selections.md) |
| September 2026 | Cron in AWS: EventBridge Scheduler, not Rules | [Read](notes/2026-09-eventbridge-scheduler-not-rules.md) |
| September 2026 | The stale Lambda test event that re-ran a two-week-old delta | [Read](notes/2026-09-stale-lambda-test-event.md) |
| August 2026 | Copying records into a layer with domains: bisect the batch | [Read](notes/2026-08-bisecting-failed-edit-batches.md) |
| August 2026 | A Google Sheet as the editable source for a Lambda pipeline | [Read](notes/2026-08-google-sheet-as-editable-source-for-lambda.md) |
| August 2026 | Screening nonprofit leads from IRS bulk data | [Read](notes/2026-08-screening-nonprofit-leads-from-irs-data.md) |
| August 2026 | Protecting donor privacy for outside analysts | [Read](notes/2026-08-donor-privacy-zip-centroid-view-layer.md) |
| August 2026 | Salesforce to ArcGIS with the OAuth Client Credentials flow | [Read](notes/2026-08-salesforce-to-arcgis-client-credentials.md) |
| August 2026 | The arcgis Python package is too big for a Lambda zip | [Read](notes/2026-08-arcgis-package-lambda-container-image.md) |
| August 2026 | Scope filters belong in every query path | [Read](notes/2026-08-scope-filters-in-every-query-path.md) |
| August 2026 | Reuse coordinates in a migration with an address hash | [Read](notes/2026-08-reuse-coordinates-with-address-hash.md) |
| August 2026 | Geocoding fallbacks that don't lie | [Read](notes/2026-08-geocoding-fallbacks-that-dont-lie.md) |
| August 2026 | Never cache OBJECTIDs | [Read](notes/2026-08-never-cache-objectids.md) |
| August 2026 | ArcGIS silently drops attributes with the wrong field names | [Read](notes/2026-08-validate-payload-keys-before-edit-features.md) |
| July 2026 | Check field names and join keys before you map | [Read](notes/2026-07-check-field-names-and-join-keys-before-you-map.md) |
| July 2026 | Suppressed small cells are nulls, not zeros | [Read](notes/2026-07-suppressed-small-cells-are-nulls-not-zeros.md) |
| July 2026 | Prepping federal shortage-area data for ArcGIS Online | [Read](notes/2026-07-prepping-hpsa-shortage-area-data-for-agol.md) |
| July 2026 | A 400 error from a smaller model and the web_search tool | [Read](notes/2026-07-400-error-smaller-model-web-search-tool.md) |
| July 2026 | Every web map in my account said "Modified: today" | [Read](notes/2026-07-web-maps-all-modified-today.md) |
| July 2026 | Deny-lists beat allow-lists for search eligibility | [Read](notes/2026-07-deny-lists-beat-allow-lists-for-search-eligibility.md) |
| July 2026 | The review CSV that hid earlier results | [Read](notes/2026-07-review-csv-that-hid-earlier-results.md) |
| July 2026 | Review before you write to a live layer | [Read](notes/2026-07-review-before-you-write-to-live-layer.md) |
| July 2026 | Using an LLM with web search to fill gaps in a point layer | [Read](notes/2026-07-llm-web-search-to-fill-point-layer-gaps.md) |
| July 2026 | Failed API calls cached as "not found" | [Read](notes/2026-07-failed-api-calls-cached-as-not-found.md) |
| July 2026 | Open data portals aren't all the same | [Read](notes/2026-07-open-data-portals-arent-all-the-same.md) |
| July 2026 | Fixing ArcGIS Hub sitemap XML | [Read](notes/2026-07-fixing-arcgis-hub-sitemap-xml.md) |
| July 2026 | Experience Builder's 10-Arcade-expressions-per-page cap | [Read](notes/2026-07-experience-builder-arcade-expression-cap.md) |
