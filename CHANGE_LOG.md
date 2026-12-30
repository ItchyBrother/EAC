# Enhanced Astronaut Complex (EAC)
# Change Log

### 2026-1230: EAC v1.8.1 — Legacy Bridge Performance Hotfix for KSP >= 1.12.x

This maintenance release resolves [Issue #63](https://github.com/ItchyBrother/EAC/issues/63), a community-reported flight performance problem caused by repeated legacy Contract Configurator bridge detection.

#### Performance and legacy bridge safety

- Replaced repeated assembly discovery in the legacy bridge safety check with a cached detection result. Discovery is performed initially and refreshed when a possible bridge assembly loads, rather than scanning loaded assemblies every frame in Flight or at the Space Center.
- Assembly-load notifications invalidate the cached result; classification is deferred to a safe read. The exact assembly loaded from EAC's embedded resource is explicitly registered as EAC-owned, avoiding false legacy detections during Mono's assembly-load notification.
- Genuine standalone legacy bridges remain blocked, including a separately loaded assembly with the same name. Retained the existing safety warning, startup suppression and read-only scenario preservation. Detection diagnostics identify an actual conflicting bridge.
- No intended changes to mission recording, scheduled flight saves, external data or cold archive cleanup, graduation exam rules or career save formats.

#### Validation

- All seven automated Issue #63 bridge monitor scenarios passed on Windows .NET Framework, including preloaded, late-loaded, background-loaded and EAC-owned bridge identity cases.
- Maintainer testing confirmed normal KSP startup, embedded Contract Configurator activation and normal flight operation. The genuine legacy DLL rejection test and normal operation after removing the conflicting DLL and restarting KSP also passed.
- Independent testing by the original reporter confirmed the fix on the affected installation. In the supplied profiler reports, average legacy bridge safety execution fell from 0.751–0.878 ms in 1.8.0 to 0.001 ms in the 1.8.1 test build; the worst recorded peak fell from 188.574 ms to 0.046 ms (approximately 99.98% lower).
- The reporter's logs confirmed embedded bridge activation and successful loading of 120 Kerbal records, with no EAC-attributable exceptions identified. Profiler measurements describe the tested installation, not guaranteed frame rates or the elimination of unrelated stutter.

#### Packaging and compatibility

- Version metadata updated to 1.8.1. The single-DLL unified package is retained; HarmonyKSP is required and Contract Configurator remains optional.
- Fully exit KSP before upgrading, remove any obsolete standalone EAC_CCBridge.dll from GameData and restart KSP after installing the update. No new save migration or career repair is intended. Back up the complete career folder, including its EAC subdirectory, as usual.
- Thanks to dave1904 for identifying the performance problem, contributing a potential solution and independently testing the revised build.

### EAC v1.8.0 — Honoring the Journey for KSP >= 1.12.x

EAC 1.8 revisits the Hall of History and the everyday crew-management experience, building on the unified 1.7 release and retaining the 1.7.1 Assigned-tab correction. This release focuses on remembrance, usability, mission recording control and maintainability rather than a new gameplay or graduation system.

#### Hall of History and remembrance

- Redesigned memorial plaques with dark granite-style presentation, subdued citation text and wrapping details.
- Default **Fallen in Service** filter includes EAC-classified K.I.A. and Died on Mission entries while retaining their individual cause labels. **All** includes other deceased personnel, including deaths in retirement and stock-only deaths with unknown cause. No historical death classification is invented.
- Added evidence-supported crew memorials showing recorded mission participants and casualty associations; uncertain outcomes remain uncertain.
- Added lower-right resize handle, maximize/restore and remembered local window preferences. Moved Service Records filtering to a separate movable window; filters remain active when closed.
- Added optional memorial ambience with independent volume and fade behavior. Selecting a fallen Kerbal deliberately plays a synthesized rendition of *Taps* once, then resumes ambience. Automatic selection, refresh and repeat clicks do not restart the tribute; playback stops when leaving the Memorial. Music defaults to off. Both audio files are included in the intended distribution; no third-party recording is used.
- Enlarged existing Program First badge slots from 66 to 96 GUI units in the Milestone list and from 74 to 128 in selected details. Increased card space, moved View/Selected below the badge and enabled wrapping of long labels and detail titles. Existing artwork, category mapping, aspect ratio and texture caching remain unchanged.

#### Astronaut Complex and Space Center roster consistency

- Deceased retirees remain in Retired, including cold-archived entries; age and time retired freeze at death. Recall is permanently unavailable. Retirement duration is expressed in years, days and hours using EAC calendar lengths.
- Lost now contains classified mission fatalities (K.I.A. and Died on Mission) only. Unconfirmed missing personnel and stock-only deaths without reliable cause classification are not presented as mission fatalities. Legacy deceased records remain in Memorial > All; the underlying cold archive membership and lifecycle data are preserved.
- Corrected misleading AVAILABLE labels for dead personnel and aligned retirement status, age and duration across both interfaces. Recall is revalidated when requested, with existing eligibility, funds and capacity restrictions retained.
- Improved Space Center roster wrapping and action column sizing; removed repetitive recall eligibility text from Retired rows and added a disabled Non-Recallable button for permanently ineligible and archived personnel.
- Fixed overflowing native Retired roster scrolling using guarded ScrollRect binding and restoration; improved Applicants panel layout refresh. Retained the 1.7.1 Assigned-tab visibility correction and existing duplicate-row and tooltip protections.

#### Mission Archive controls and recovery exclusion

- Added three mutually exclusive radio-button modes in Advanced Settings: Prompt on recovery, Auto-archive and Do not archive. The normal default remains Prompt on recovery. Settings are career-specific and applied through the existing settings workflow.
- Do not archive pauses newly observed mission events and excludes recovered test flights. Select before launch and retain the setting until recovery; resume normal recording afterward. Added an individual Do not archive option to both the stock recovery Archive page and EAC's fallback recovery prompt.
- Added Edit > Delete mission with confirmation for identifiable completed recoveries, including eligible uncrewed Recovery entries. Unfinished, ambiguous and legacy entries without reliable recovery identity are protected.
- Exclusion is save-local and identifies the recovery cycle using vessel identity and recovery time; it is not a blanket vessel blacklist. Previously observed raw events remain internally available and are excluded from the archive projection. Legacy stock historical evidence may remain visible separately.
- Native crew flight and service records, stock accomplishments, death information, Program First evidence and ordinary gameplay consequences remain intact. Loading an earlier save restores the earlier exclusion state. No manual save migration is intended; retain a complete pre-upgrade backup and do not assume older EAC versions will honor the new preferences or markers.

#### Performance, diagnostics and source organization

- Cached sorted and filtered mission lists and visible selection keys, recovered crew indexes, observed crew status and chronological timeline events per vessel. Cache invalidation follows data refresh, filter changes and save scope.
- Cached Fallen in Service entries and crew memorial associations; indexed recovery/exclusion boundaries by vessel GUID while preserving prior event-order and comparison behavior.
- Reused Space Center word-wrap GUI styles and avoided redundant inactive audio operations. Reduced repetitive healthy-row TooltipDiag output while retaining pass summaries and failure diagnostics. Added Debug-only MissionViewCache rebuild diagnostics.
- Extracted Hall of History Memorial, Audio and Layout responsibilities into partial-class source files. Preserved the existing window class and updated explicit project compile references.
- No broad refactoring of external persistence, graduation exams, recovery coordination or recall eligibility policy. Performance improvements target repeated GUI work; actual gains depend on career size, scene and mod configuration.

#### Development validation and compatibility

- Development testing on KSP 1.12.5 covered the Hall of History, memorial music and tribute playback, mission editing/exclusion and save/reload, roster consistency, scrolling, retirement, quickload, career switching, sorting and filtering, and visual scaling. TC2, TC3 and TC4a passed their reported functional checklists; TC4's full recording-mode retest and external data/cold archive qualification were carried forward to final release qualification.
- A historical external revision was reported missing during TC2 cleanup; protective cleanup suspension was observed. The warning was not repeated in the subsequent TC3 log, but that alone does not establish recovery of the missing revision. Preserve backups and investigate missing data rather than deleting references or disabling safety checks.
- The unified EAC package is retained; HarmonyKSP is required and Contract Configurator remains optional. Both memorial audio assets and existing examination assets must be included in release packaging. Back up the complete career folder, including its EAC subdirectory, before upgrading.

### 2026-1125: EAC v1.7.1 — Astronaut Complex Assigned-tab Visibility Hotfix for KSP >= 1.12.x

This focused maintenance release corrects a post-release regression in EAC 1.7.0. The stock Astronaut Complex could show the correct Assigned count but no crew rows, while EAC's Space Center Assigned view still listed those Kerbals. The affected crew and their assignments remained intact.

#### Astronaut Complex roster presentation
- Corrected handling of the shared stock Available/Assigned scroll-list container. Available-specific row visibility locks are released for confirmed assigned personnel when switching to Assigned.
- Retained Available-tab ownership filtering so assigned and otherwise ineligible crew do not appear as available astronauts.
- Reconciled EAC-hidden Assigned rows during tab activation and roster refresh, including after DeepFreeze synthetic-row handling, with safeguards against activating inactive duplicate rows.
- Added verbose `[AssignedVisibility]` diagnostics to report visible assigned rows and released EAC visibility locks.

#### Validation and compatibility
- Verified in the affected SimNASA production career on KSP 1.12.5: all five assigned ISS crew became visible again; the log confirmed five Available visibility locks were released. Normal external revision loading, cold archive loading and subsequent saves were observed.
- The maintainer reported passing repeated roster-tab switching, Available exclusion, closing/reopening the Astronaut Complex, duplicate-row and tooltip checks, and regression testing in the Code development career.
- Changes are confined to Astronaut Complex UI presentation; no intended changes to crew assignments, retirement eligibility, exam contracts, external data storage or save formats. No new save migration or career repair is required for this hotfix.

#### Packaging
- Version metadata updated to 1.7.1. The unified EAC package is retained; HarmonyKSP remains required and Contract Configurator remains optional.

### EAC v1.7.0 — Bringing the Journey Full Circle for KSP >= 1.12.x

EAC 1.7 is intended to conclude the major planned feature-development cycle and bring the original Kerbonaut career-management vision to completion. Building on community feedback, this release prioritizes performance, save-data integrity, career and mission history, and maintainability. Ongoing support is not ending: bug fixes, compatibility updates and necessary improvements may continue as issues are identified.

EAC 1.7 builds on the 1.6 career-history system with a Mission Archive, richer Service Records and crew recommendations, revised practical graduation examinations, substantial performance improvements and safer external save-data handling. The release also consolidates Contract Configurator integration into the main EAC package. Development testing was conducted on KSP 1.12.5.

#### Mission Archive, Service Records and crew recommendations — [#50](https://github.com/ItchyBrother/EAC/issues/50)

- Added the Mission Archive and Mission Timeline to the Hall of History, linking crew participation to mission events and preserving event-time context for major achievements.
- Expanded the historical record beyond recovery-time summaries to include significant events during a mission and associated Program First recognition where supported by recorded evidence.
- Added Service Record search, filtering, sorting and mission cross-links. Service Records now require confirmed flight evidence rather than hiring or training alone; underlying career data is retained.
- Improved Suggested Next Crew using native career experience and added collapsible recommendation details. Recommendations remain advisory only.
- Retained conservative interpretation of legacy stock history rather than fabricating missing mission or crew information.

#### Performance and architecture — [#50](https://github.com/ItchyBrother/EAC/issues/50), [#53](https://github.com/ItchyBrother/EAC/issues/53), [#60](https://github.com/ItchyBrother/EAC/issues/60)

- Removed unnecessary stock CAREER_LOG flight recounts from routine saves and reduced duplicate mission-time synchronization and roster passes.
- Added or refined roster, assigned-vessel, portrait, reflection and UI lookup caches; reduced repeated Astronaut Complex watchdog, tooltip, badge, Recall-button and native-row work.
- Added persistence-generation groundwork and improved reuse of unchanged external history revisions.
- Moved external revision-reference scanning to a background worker with conservative validation before cleanup; retained idle, time-warp and save-change safeguards.
- Introduced background Hall of History save-file projection and reusable history caching. Debug validation compares projected historical data with the full parser and can fall back to the full tree on a mismatch.
- In development tests, projected parsing input was approximately 63–66% smaller, with cached main-thread refreshes of about 11–12 ms. These measurements are examples from tested careers, not guaranteed timings for every installation.
- Replaced repeated cold archive record cloning in roster watchdog paths with a reusable ownership index.
- Reduced idle processing, legacy migration polling and verbose logging allocations; consolidated diagnostics through the normal EAC logging infrastructure.
- Reorganized graduation, Contract Configurator bridge and Astronaut Complex row responsibilities into focused source areas, and removed redundant development/watchdog code where appropriate.
- Marked the older destructive retired-roster cleanup as legacy/advanced; reversible archival is preferred.

#### Save integrity, external data and career recovery — [#53](https://github.com/ItchyBrother/EAC/issues/53), [#60](https://github.com/ItchyBrother/EAC/issues/60)

- Hardened external file writing, validation, identity checks and archive recovery; retained normal KSP save operations rather than the obsolete routine post-save rewrite of persistent.sfs.
- Strengthened revision retention and cleanup checks so unverifiable references do not trigger destructive housekeeping.
- Reworked cold roster membership to follow the loaded save, using immutable archived payload versions and identity/lifecycle verification rather than indiscriminately merging a folder-wide archive index.
- Added protection against cross-career contamination and retirement/death events leaking into earlier save timelines.
- Added validated legacy archive migration and missing-index recovery handling; retained safety copies and avoided deletion of unverified archived payloads.
- Corrected DeepFreeze death detachment at the vessel and part levels and cleared pending mission-death flags only after the recorded stock death was confirmed.
- Added automatic warnings for missing or unverifiable required data. EAC suspends normal writes and archive changes while allowing read-only inspection of available roster data.
- Added confirmed recovery options with verified backups: Repair Current Career or Create Recovered Career Copy. Recovery reconstructs available data without guessing historical records that are no longer present.
- Current-career repair prepares a verified snapshot and activates it at the main menu, preserving the existing career folder and leaving named saves, saved craft and unrelated mod data in place. Reload the original career after activation to resume normal access.
- Added explicit repair-prepared/reload-required instructions and recovery diagnostics. The repair flow was exercised successfully in the RC5.3c development test.
- Repaired saves start with embedded data and external storage, cold archival and automatic roster cleanup disabled until the player has verified the restored career.
- External data remains optional. Back up the complete career folder, including its EAC subdirectory. Missing files containing unique historical records cannot be reconstructed from a stock save alone.

#### Astronaut Complex, retirement and recovery — [#53](https://github.com/ItchyBrother/EAC/issues/53), [#57](https://github.com/ItchyBrother/EAC/issues/57), [#60](https://github.com/ItchyBrother/EAC/issues/60)

- Corrected permanent recall eligibility so ineligible retirees cannot become recallable through later reloads or archival.
- Fixed archived K.I.A./Lost entries appearing in Available and corrected Lost/Retired ownership and counts. Added a Lost-list fallback when the native container cannot be located reliably.
- Preserved roster hiding during facility refreshes to avoid archived crew briefly appearing in Available.
- Corrected Space Center R&R population for both EAC recovery leave and Crew R&R vacations; removed management actions from the informational recovery tab.
- Improved retirement/recall handling, including cost and eligibility corrections.
- Retained duplicate EAC recovery-processing protection and strengthened the save barrier so deferred persistent saves do not interrupt stock recovery or its dialog/vessel-removal sequence.
- Retained DeepFreeze and FlightTracker integrations and compatibility handling for legacy career data.
- Targeted recovery regression tests passed; intermittent duplicate stock recovery has been observed during development and remains an area for monitoring.

#### Recruitment and profession compatibility — [#58](https://github.com/ItchyBrother/EAC/issues/58), [#59](https://github.com/ItchyBrother/EAC/issues/59)

- Fixed hiring cost incorrectly falling back to 62,000 funds on KSP 1.12.5. EAC now uses `GameVariables.Instance.GetRecruitHireCost(recruitCount)`.
- Introduced a centralized applicant eligibility check based on Kerbal type and trait. Pilot, Engineer and Scientist remain eligible by default; Tourist-type Kerbals and the Tourist trait are excluded.
- Added `GameData/EAC/Config/ApplicantTraits.cfg` with configurable `allowedTrait` entries for additional astronaut professions and ModuleManager patch support. Restart KSP after changing the allowlist.
- Applied eligibility consistently to applicant lists, counts, hiring, rejection, Reject All and identifiable native applicant rows.
- Kept existing hired crew and excluded third-party applicants intact rather than deleting or modifying potential contract participants.
- Added hiring cost and available funds to the Space Center Applicants view.
- Added Reload Applicants to both the Space Center and Astronaut Management interfaces, with eligible applicant counts and consistent filtering.
- Standard recruitment regression tests passed. Kerbin-Side Remastered GAP and third-party profession extensions remain subject to external compatibility testing.

#### Graduation examinations and Contract Configurator — [#57](https://github.com/ItchyBrother/EAC/issues/57), [#61](https://github.com/ItchyBrother/EAC/issues/61)

- Retained the complete set of 40 graduation examination scenarios; revised objectives, descriptions, mission briefings and examination availability diagnostics.
- Corrected exam assignment and Surface Research Package completion handling, active exam persistence, duplicate graduation awards and recovery from failed or cancelled exams.
- Restricted graduation credit to the assigned trainee and improved scenario initialization, crew deployment and practical objective tracking.
- Redesigned six Level 3 Engineer/Scientist field laboratory examinations. Automatically deploy the trainee and support engineer; select the laboratory in the Tracking Station to begin without a mandatory transportation flight. Prevent overlapping advanced laboratory exams.
  - Engineer: Operation Cold Start (power), Operation Silent Station (communications), Operation Night Shift (exterior access and lighting).
  - Scientist: Operation Weather Watch (environmental observations), Operation Strange Goo (experiments, data retrieval and instrument restoration), Operation Deep Ground (geological, gravity and seismic research).
- Corrected Level 1 Abort Takeoff so becoming airborne is not required.
- Revised Level 3 Scientist Island Airlift passenger exchange and Engineer Island Airlift delivery/return requirements.
- Improved temporary Academy personnel registration, persistence and safe cleanup, scoped to EAC-generated exam assistants/passengers rather than ordinary recruits or unrelated contracts.
- Extended protection against false crash injuries during intentional EVA construction to Level 2 and Level 3 Engineer exams; genuine accidents retain normal crash handling.

#### Installation and packaging — [#57](https://github.com/ItchyBrother/EAC/issues/57), [#60](https://github.com/ItchyBrother/EAC/issues/60), [#61](https://github.com/ItchyBrother/EAC/issues/61)

- Unified the distribution into one EAC package, with the Contract Configurator bridge embedded in `EAC.dll` and all required examination assets included. Contract Configurator remains optional; no changes to Contract Configurator itself are required.
- Added a legacy-bridge safety interlock. Remove obsolete `EAC_CCBridge.dll` and `.disabled` copies and do not install the old EAC Contract Configuration companion package alongside 1.7.0.
- Implemented release-package automation, embedded-bridge and asset validation, and SHA-256 distribution checksum generation.
- Reviewed the CKAN transition from separate packages to the unified distribution. Updated metadata is a separate publication step; do not assume it is already indexed.

#### Known limitations and validation notes

- Temporary examination personnel may remain briefly visible after recovery; dropped-off personnel on EVA may require separate recovery. Third-party flight tracking mods may retain their historical entries.
- Classroom trainees are not yet consistently included in the Assigned roster category.
- Five of the six redesigned field laboratory examinations were successfully completed during development. Operation Strange Goo and the final Island Airlift revisions require additional validation; only one advanced laboratory examination may be offered or active at a time.
- GAP-specific compatibility and custom-trait expansion have not yet received comprehensive external testing.
- Comprehensive older-timeline, first-time-installation and final Release/package qualification were listed as outstanding in the RC5 review. This entry does not assert completion beyond the documented testing.
- Report exam objective, assigned Kerbal, profession, target level, reproduction steps and KSP.log for examination problems; include complete relevant save/backup context for persistence problems.

### 2026-1015: EAC v1.6.5 — Kronometer Custom Calendar Date Display Compatibility for KSP >= 1.12.x

This maintenance release addresses [GitHub issue #50](https://github.com/ItchyBrother/EAC/issues/50): EAC birthday notifications and other dated UI text previously showed stock-style year/day labels (for example, `Yr 2, Day 38`) rather than the player's active Kronometer calendar (for example, `7th Feb, 1961`). EAC now uses the compatible active Kronometer formatter where available instead of attempting to reconstruct custom month names, date offsets, or leap-year display rules.

#### Kronometer date presentation
- Added optional full and compact date formatting through the active Kronometer calendar formatter, while retaining existing EAC formatting as a fallback when Kronometer is absent or its formatter cannot be used.
- Updated shared date formatting used by birthday, retirement, death, training, and other lifecycle notifications.
- Extended the compatible date presentation to applicable Astronaut Complex and EAC Lost/Retired roster dates, Hall of History memorials/milestones, Service Records, and Flight Roster labels.
- Compact formatting is used where UI space is limited; Kronometer's configured formatter determines the actual calendar wording and date offsets.

#### Compatibility and testing
- Kronometer remains **optional**; it is not a new dependency for EAC Core or the Contract Configurator add-on.
- The change is limited to display formatting. No intended changes to stored universal-time timestamps, Kerbal age progression, birthday/retirement/death timing, training duration, external EAC history storage, save formats, or the 1.6.4 editor performance improvements.
- A Kronometer tester on KSP 1.12.5 reported **all nine test-checklist items passed** in the 1.6.5 TC2 evaluation, including notifications, roster/history dates, save/reload behavior, and month/year boundary checks. The maintainer accepted the tester's report without requesting additional screenshots or independent reproduction.

#### Packaging
- Updated final EAC and EAC_CCBridge version reporting to **1.6.5**.
- EAC Core and EAC Contract Configuration should be installed at matching 1.6.5 versions.

### 2026-1011: EAC v1.6.4 — VAB/SPH Retired-Crew Microstutter Performance Fix for KSP >= 1.12.x

This maintenance release addresses [GitHub issue #54](https://github.com/ItchyBrother/EAC/issues/54): periodic VAB microstutter associated with `EditorCrewRetiredHider.Update()` in KSP Performance Profiler. The change reduces repeated crew-dialog discovery work while keeping the editor's retirement-enforcement behavior intact.

#### Editor crew-dialog performance
- Cached reflection metadata for fields and properties used to locate the stock crew assignment dialog, avoiding repeated member enumeration.
- Throttled unsuccessful crew-dialog type resolution and fallback Unity object discovery to a retry interval of five seconds.
- Skipped crew-dialog list scrubbing when EAC has no retired records. Scrubbing removes retired entries that might still be present in the stock crew-assignment UI.
- Retained the one-second `HideRetiredKerbals()` roster-enforcement cycle. **Roster polling and the Unity `FindObjectOfType()` fallback have not been removed.**
- Preserved retired-crew exclusion in the VAB/SPH crew selector and existing crew-dialog compatibility fallbacks.

#### Testing and compatibility
- KSP 1.12.5 testing by the reporting user and maintainer showed substantially lower steady-state `EditorCrewRetiredHider.Update()` overhead and improvement in the originally reported stutter. Peak timings vary with scene and test conditions.
- The change is confined to editor crew-hider performance. No intended changes to retirement eligibility, save/load callbacks, EAC history/revisions, or the optional hybrid cold roster archive; no save-format migration is required by this patch.
- Thanks to Chaotic Protocol for EAC testing.

#### Packaging
- Updated EAC and EAC_CCBridge version reporting to 1.6.4.
- EAC Core and EAC Contract Configuration should use matching 1.6.4 releases.

### 2026-0922: EAC v1.6.3 — Time-Warp Save Coalescing and Hybrid Cold Roster Archive for KSP >= 1.12.x

This update addresses the smaller periodic hitches that could remain during long high-rate time warps after the 1.6.2 external-revision cleanup fix and introduces a redesigned Lost/Retired cold archive that avoids the 1.6.0 rehydrate/strip/rewrite cycle.

#### Time-warp save coalescing
- Normal deferred EAC saves are now held while KSP is above 1x time warp.
- Multiple EAC state changes during a warp are coalesced into the same pending save.
- The pending save flushes after KSP returns to 1x, avoiding repeated full `persistent.sfs` writes during long warps.
- Critical `RequestImmediateSave()` paths are unchanged and still save immediately during time warp, including assigned mission deaths and DeepFreeze thaw fatalities.
- Added verbose logging when a normal EAC save is first deferred by active time warp so the behavior can be verified from `KSP.log`.
- The 1.6.2 deferred/throttled external History/Record revision cleanup remains unchanged.

#### Hybrid Lost/Retired cold roster archive
- Fixed the EAC Space Center Retired/Lost tabs so they merge cold-roster index entries as display-only `(Archive)` rows instead of showing only Kerbals still present in the live stock roster.
- Added a new **opt-in, default-OFF, reversible** cold-roster archive under `saves/<save>/EAC/cold-roster` without restoring the 1.6.0 post-save rewrite design.
- Enabling the cold archive now creates `cold-roster/index.cfg` immediately, even when no Kerbal is currently eligible, so the enabled state is visible on disk.
- Cold-archive save scans now emit an aggregate diagnostic summary (stock/retired/dead/eligible/deferred/failure/archive counts) when the result changes.
- Fixed cold-archive candidate discovery when KSP's `onGameStateSave` callback tree does not yet contain `ROSTER`: EAC now enumerates the live `CrewRoster` and serializes candidates with `ProtoCrewMember.Save()`.
- After one or more Kerbals are cold-archived, EAC requests one ordinary follow-up save so the pruned live roster is guaranteed to be persisted without any post-save `persistent.sfs` rewrite.
- Cold-archived retirees continue through EAC aging: each new birthday advances `LastAgedYears` and uses the same retired old-age death probabilities as live retirees.
- When a cold retiree dies, EAC atomically updates the archived KERBAL to `Dead`, refreshes its archived EAC record, and moves the cold index entry from `retired` to `lost` so reversal cannot resurrect the Kerbal.
- On load, cold death lifecycle data is reconciled back into EAC records so a death remains durable even if time-warp save coalescing delayed the normal persistent/history save before an interrupted session.
- A stock `Dead` KERBAL is sufficient for permanent-Lost eligibility; an EAC `DeathUT` is retained when available but is no longer required.
- Recallable retired Kerbals remain in KSP's normal stock `CrewRoster` and `persistent.sfs`, preserving normal EAC Recall behavior.
- Retired Kerbals are cold-archive eligible only after their effective recall stars reach 0.
- Permanently `Dead` Kerbals can be cold-archived; `Missing` Kerbals are deliberately kept in the stock roster because stock KSP can use that state for respawnable crew.
- DeepFreeze crew, Crew R&R vacation crew, assigned/live-vessel crew, and Kerbals still referenced by an active stock contract are kept in the stock roster.
- EAC writes and verifies an immutable per-Kerbal payload and cold-roster index before removing the stock KERBAL record during the normal KSP save callback.
- While enabled, the new cold archive never reloads/re-writes `persistent.sfs` after KSP saves and does not globally rehydrate archived Kerbals during normal loads.
- The Astronaut Complex Lost and Retired tabs can render archived Kerbals as display-only rows from the small cold-roster index; archived retirees do not expose Recall controls.
- EAC History/Record data remains available for archived Kerbals so Hall of History and historical career information are preserved.
- Disabling the option restores cold-archived Kerbals to the live stock roster and requests a normal save so they are embedded back into `persistent.sfs`.
- Cold files are retained as safety copies until a later game load verifies those Kerbals were actually restored by the stock save; only then are the external cold-archive files removed.
- The legacy 1.6.0 `roster-archive.cfg` path remains migration-only; existing legacy references still use the one-time 1.6.1 compatibility restoration before the new archive can take over.

#### Packaging
- Updated EAC and EAC_CCBridge version reporting to 1.6.3.
- EAC Core and EAC Contract Configuration should use matching 1.6.3 versions.

### 2026-0921: EAC v1.6.2 — Time Warp / External History Storage Performance Hotfix for KSP >= 1.12.x

This hotfix addresses a second performance issue found after the 1.6.1 release. During long high-rate time warps, changing EAC History/Record data could create new external revisions frequently. EAC then performed a full reference scan of the save folder immediately after each new revision, producing repeated multi-second pauses.

#### External History/Record cleanup hotfix
- New external History/Record revisions are still written immediately when EAC data changes.
- Removed synchronous external-revision cleanup from the save callback.
- Revision cleanup is now deferred until save activity has been idle for 15 real-time seconds.
- Cleanup does not run while KSP time warp is active.
- Full revision cleanup is throttled to no more than once every five real-time minutes.
- Pending cleanup is cleared when changing careers so housekeeping from one save cannot carry into another.
- The conservative reference scan and safety-copy rules are otherwise unchanged.

#### Applicant slot display
- When KSP does not expose a finite Astronaut Complex crew cap and EAC uses `Int32.MaxValue` as its internal fallback, the Applicants display now shows `Unlimited` instead of `2147483647`.
- This is a display-only change; hiring/capacity logic is unchanged.

#### Packaging
- Updated EAC and EAC_CCBridge version reporting to 1.6.2.
- EAC Core and EAC Contract Configuration should use matching 1.6.2 versions.

### 2026-0921: EAC v1.6.1 — Lost/Retired Roster Archive Performance Hotfix for KSP >= 1.12.x

This hotfix addresses severe post-save and facility-transition pauses caused by the EAC 1.6.0 Lost/Retired external roster archive path. Testing on KSP 1.12.5 isolated recurring 10–16 second stalls to the post-save archive pass.

#### Lost/Retired roster archive hotfix
- Disabled external Lost/Retired stock-roster archival in EAC 1.6.1.
- Retired and Lost Kerbals now remain in KSP's normal `persistent.sfs` roster instead of being stripped and rewritten after every save.
- Removed the normal post-save `persistent.sfs` reload/strip/rewrite cycle that caused the long stalls.
- Existing 1.6.0 legacy roster archive references are rehydrated back into the stock roster once during migration.
- After a successful migration, subsequent KSP starts do not repeatedly rehydrate those Kerbals and normal saves no longer run the roster archive pass.
- Migration and subsequent cold-start behavior were verified in KSP 1.12.5.

#### External EAC History/Record storage
- External storage for EAC-owned History/Record data remains supported and unchanged.
- Unchanged external History/Record data continues to reuse the current external revision.
- Updated EAC load logging to describe external EAC history data without implying that Lost/Retired roster archiving is still active.

#### Packaging
- Updated EAC and EAC_CCBridge version reporting to 1.6.1.
- EAC Core and EAC Contract Configuration should use matching 1.6.1 versions.

### 2026-0901: EAC v1.6.0 — Service Records, External Data, and Career History for KSP >= 1.12.x

This release expands the Hall of History into a lightweight Kerbal career-history system, adds optional external EAC data storage and retired/lost roster archival for long-running careers, adds a configurable maximum hire age, and includes an additional performance/persistence hardening pass. The 1.6.0 development build has been exercised in KSP 1.12.5 with Service Records, Program Firsts, embedded/external datastore migration, roster rehydration, revision reuse, archive cleanup, version reporting, and the current-save migration-callback regression path verified in-game.

#### Hall of History Service Records - GitHub issue #46
- Expanded the Flight Roster Tracker into Hall of History Service Records for each Kerbal.
- Added recovered-flight history with flight classification, vessel, primary body, recovery date, mission duration, time since last flight, and total EAC-tracked mission time.
- Added conservative import of existing KSP CAREER_LOG accomplishments for older careers without inventing missing vessel, date, duration, or crew information.
- Added Kerbal portraits to Service Records using the existing Hall of History portrait capture and fallback system.
- Added Career Distinctions and Program First recognition with visible star badges on the Service Records roster and detailed Service File.
- Program First wording is presented in Hall-style form such as First Suborbital Flight at Minmus.
- Program Firsts are assigned to the participating crew where EAC can identify the crew reliably.
- Verified in KSP 1.12.5 that native flight history is recorded, portraits display, and Program First stars persist and appear in Service Records.

#### External EAC datastore and roster archive - GitHub issue #47
- Added optional external storage for growing EAC-owned Kerbal records under the save folder EAC data directory.
- External storage is off by default for new careers and can be enabled from EAC Advanced Settings.
- Existing saves that are already using external data continue using their referenced external revision.
- Added a one-time informational message recommending external storage for long-running careers.
- Added reversible migration between embedded EAC records in persistent.sfs and the external EAC datastore.
- Added external archival of Retired and Lost Kerbals while keeping Active, Available, and Assigned Kerbals in the normal KSP roster.
- Archived Kerbals are rehydrated when loading so EAC, the Astronaut Complex, and Hall of History can continue using them.
- Added immutable save revision references so persistent, quicksaves, named saves, and backups can restore the correct EAC historical state.
- Added content hashing so unchanged EAC data reuses the current external revision instead of creating a new file on every save.
- Added reference-aware cleanup that protects revisions and roster payloads still referenced by any save and retains three additional safety copies.
- External write or validation failure falls back to embedded save data rather than risking loss of EAC records.
- Verified in KSP 1.12.5 that migration works in both directions, retired/lost roster data archives and rehydrates, unchanged revisions are reused, and old unreferenced revisions and archive payloads are cleaned up.

#### Maximum hire age - GitHub issue #49
- Added a configurable Max hire age setting to EAC Aging settings.
- Default maximum hire age remains 45, preserving the previous default hire-age distribution.
- Supported maximum hire-age range is 18 through 120.
- New Kerbal age generation now respects the configured upper limit and persists the setting with the career.
- Static boundary and persistence checks passed; dedicated in-game hire-age ceiling verification is still recommended before release.

#### Performance and persistence hardening
- Reduced per-frame Service Records allocations by caching the sorted Service Record name list, sorted career events, Career Distinctions, and Program First display data.
- Service Record flight history and the Flight Roster now render directly from append-ordered native history instead of allocating and sorting temporary flight lists every frame.
- Latest-flight lookup in the Flight Roster is now O(1) by reading the final append-ordered flight entry.
- Cached Flight Roster Kerbal-name lists using the existing UI cache interval.
- Removed `EACCareerHistory.SyncAllAvailableCrew()` from the normal save path so KSP autosaves/quicksaves/scene saves no longer serialize and parse every Kerbal `CAREER_LOG`; legacy reconstruction remains on load and recovery-time synchronization handles new missions.
- Added a shared `.sfs` reference scanner used by the external datastore and roster archive cleanup paths.
- Simplified `EACOptionalModRegistry` main-thread cache access by removing unnecessary per-lookup locks while retaining positive and negative caches.
- Added a reusable shared SHA-256 provider for external datastore and roster archive hashing.
- Corrected runtime startup version reporting to EAC v1.6.0 and verified the loaded EAC/EAC_CCBridge assemblies report 1.6.0.0 in KSP 1.12.5.
- Hardened legacy `RosterRotationScenario` cleanup by routing it through EAC's already-working guarded save callback instead of a separate startup-time `onGameStateSave` subscription.
- Verified on a current 1.6.0 career that the previous migration-subscription warning is gone and normal external revision reuse/roster archive save processing remains healthy.
- A true legacy save containing `RosterRotationScenario` is still recommended for final end-to-end upgrade-path verification before release.

#### Persistence and data safety
- EAC external save references are kept small so long-running career history does not continuously enlarge persistent.sfs.
- Historical Service Record data is stored with EAC-owned records when external storage is enabled.
- External archive and datastore cleanup are conservative and keep referenced data plus rollback safety copies.

## Notes for EAC 1.6.0

1. **External EAC data storage is opt-in for new careers.** It is disabled by default and can be enabled from EAC Advanced Settings. Saves already using the external datastore remain on the external path unless the player explicitly migrates them back.
2. **Retired/Lost roster archival is separate from active crew.** Active, Available, and Assigned Kerbals remain in KSP's normal roster. Retired/Lost Kerbals can be archived and rehydrated by EAC when needed.
3. **Program Firsts are conservative.** EAC only assigns a historical first when the participating crew can be identified reliably; it does not guess from incomplete legacy KSP history.
4. **Issue #49 is implemented and has passed static boundary/persistence checks.** A focused in-game test that changes the maximum hire age and hires several new Kerbals is still recommended before release.
5. **Performance/persistence hardening has been exercised on current 1.6.0 saves.** Service/Flight roster caching, external revision reuse, roster archive processing, and the removal of the migration subscription warning have all been observed in KSP 1.12.5.
6. **Legacy scenario cleanup remains backward-compatibility code.** The callback path is now hardened, but a real older save containing `RosterRotationScenario` is still the best final validation of backup + legacy-node removal.

### EAC v1.5.1 — Applicant Hiring Funds Hotfix for KSP >= 1.12.x

#### Applicant hiring funds fix
- Fixed EAC applicant hiring bypassing the normal Astronaut Complex recruitment charge.
- EAC now calculates the next recruitment cost before changing the applicant roster state so recruitment cost scaling is preserved.
- Career-mode hires through either EAC hire entry point now deduct Funds using the CrewRecruited transaction reason.
- Hires are blocked when available Funds are below the required recruitment cost; game modes without a Funds economy remain free to hire.
- Both EAC hire paths now use one shared routine for cost validation, roster updates, saving, cache invalidation, and Astronaut Complex refresh.
- If a roster update fails after Funds were charged, EAC attempts to refund the recruitment cost and reports hire or refund failures.
- Successful EAC hires are logged with the Kerbal name and charged amount even when Verbose UI logging is disabled.
- Verified in KSP 1.12.5 with consecutive EAC hires that the expected recruitment cost is deducted.
- No save-format changes.

#### Packaging
- EAC Core and EAC Contract Configuration remain separate packages and should use matching 1.5.1 versions.
- Contract Configurator integration behavior is unchanged in this hotfix.

### EAC v1.5.0 — Calendars, Package Split, and Retired UI Fixes for KSP >= 1.12.x

#### Custom calendar support
- Added active custom-calendar day and year support for age/date calculations and presentation.
- Improved compatibility with Kronometer, JNSQ, and rescaled Kopernicus / Sigma Dimensions systems.
- Preserved stock Kerbin-time and Earth-time behavior.
- Added a safe fallback when custom calendar values are unavailable or invalid.

#### EAC Core and EAC Contract Configuration packages
- Split the 1.5.0 release into EAC Core and the optional EAC Contract Configuration add-on.
- EAC Core no longer ships the Contract Configurator bridge or exam content and has no Contract Configurator dependency.
- EAC Contract Configuration ships the active EAC_CCBridge.dll plus contracts, agencies, craft, and scenarios.
- EAC Contract Configuration requires EAC Core 1.5.0 and Contract Configurator.
- Both packages use version 1.5.0 and should be installed at matching versions.

#### Bridge installation and upgrades
- Removed the old EAC_CCBridge.dll.disabled rename workflow from 1.5.0 packaging.
- Players without Contract Configurator install only EAC Core.
- Players using final exams install the EAC Contract Configuration add-on, which provides EAC_CCBridge.dll already enabled.
- Upgrade instructions remove stale EAC_CCBridge.dll.disabled files from EAC 1.4.x or earlier.
- Updated README, troubleshooting, packaging notes, and version metadata for the new release model.

#### Reflection and optional-mod discovery performance
- Added lock-protected process-lifetime caches for ReflectionUtils.FindField and ReflectionUtils.FindProperty.
- Cache keys include the target type and ordered candidate names; successful lookups and misses are both cached.
- Routed repeated Astronaut Complex row, tooltip, and badge reflection through the shared cache without changing lookup order, event wiring, value handling, or fallbacks.
- Added a shared optional-mod registry for Earn Your Stripes, Crew R&R / CrewQueueTwo, Contract Configurator, and EAC_CCBridge assembly/type discovery.
- Removed repeated loaded-assembly and AppDomain scans from individual optional-mod adapters.
- No public or internal method signatures, call sites, settings, or save formats changed.

#### Hall of History allocation reductions
- Cached milestone day-group counts during data refresh instead of rebuilding them during every OnGUI repaint.
- Reused normalized crew-name arrays and added a case-insensitive memorial-name index for milestone portrait links.
- Cached memorial role, service, metrics, and summary display strings when entries are built.
- Cleared the new indexes with the existing Hall refresh while preserving data rules, sorting, filtering, layout, and visible wording.

#### Retired-tab tooltip and refresh fixes
- Fixed the Recall tooltip so it works regardless of pointer approach direction.
- Added hover arbitration between the Recall tooltip and the row's normal Kerbal-information tooltip.
- Restored the crew tooltip immediately when moving from Recall back onto the row.
- Replaced recall-time full Astronaut Complex rebuilding with a targeted row update that preserves unaffected rows and the native Available list.
- Replaced retirement-time full rebuilding with a deferred EAC-only Retired-row refresh for manual and automatic retirement.
- Rebound new Retired rows to the correct crew member and ensured their crew-information tooltips are active immediately.
- Removed temporary raycast and pointer diagnostics after successful in-game verification.
- Astronaut Complex tab creation, list-anchor discovery, and native-list ownership behavior were not changed.

#### Astronaut Complex source organization
- Moved roster badge updates, crew-count calculations, stock-crew filtering, roster-name lookup, and badge reflection helpers into AstronautComplexACPatch.Badges.cs.
- Routed the remaining badge-text property lookups through ReflectionUtils.FindProperty.
- Preserved the existing tab entry points, Retired-tab registration, ForceRefresh entry point, and native-list ownership methods.

### EAC v1.4.1 — Starting Crew Setup Hotfix for KSP >= 1.12.x

#### Hotfix for GitHub issue #41
- Fixed the EAC Starting Crew Setup dialog appearing repeatedly in existing saves after entering and exiting buildings or otherwise changing scenes.
- Made the starting crew setup session identity stable across scene changes by using save folder, save title, and game seed instead of unstable runtime state.
- Existing EAC-managed saves with persisted EAC roster records are now treated as already past starting crew setup if they do not yet have the EAC 1.4 setup-complete flag.
- No save-breaking changes.

### EAC v1.4.0 — Integrated Career Crew Management for KSP >= 1.12.x

#### EAC 1.4 overview
- Major stabilization, refactor, and career-management release.
- Crew R&R and Earn Your Stripes remain optional; EAC does not require either mod.
- EAC now provides EAC-native recovery leave, veteran recognition, suit presentation, Badass progression, starting crew setup, and Suggested Next Crew behavior when the relevant specialist mod is not loaded.
- EAC can now cover the major Crew R&R / Earn Your Stripes style use cases itself while adding broader EAC career systems such as training, retirement, Hall of History, DeepFreeze-aware mission-time handling, and advisory crew recommendations.
- EAC still defers to Crew R&R and Earn Your Stripes when those mods are installed as loaded assemblies.

#### Astronaut Complex roster fixes
- Fixed tab contamination where Assigned, Retired, Lost/KIA/Dead, Training, Recovering, Frozen, or otherwise unavailable Kerbals could appear in Available.
- Enforced tab ownership while the Astronaut Complex is open.
- Fixed synthetic Retired tab activation by avoiding unsafe stock UIList.SetActive reflection for custom tabs.
- Added assignment duration display in the Assigned tab.
- Improved Astronaut Complex row reflection caching and roster-name reuse during list rebuilds.

#### Recovery and Crew R&R compatibility
- Added loaded-assembly detection for Crew R&R.
- If Crew R&R is loaded, EAC recovery settings and overlapping Suggested Next Crew behavior are disabled or delegated.
- If Crew R&R is not loaded, EAC provides configurable recovery leave.
- Fixed recovery leave for focused-vessel recovery and Space Center / Tracking Station / map-style recovery paths.
- Added recovery-state rehydration from EAC records if KSP clears stock inactive state during scene changes.
- Added a minimum visible recovery floor for positive recovery leave.

#### DeepFreeze compatibility
- Improved DeepFreeze freeze/thaw lifecycle handling.
- Frozen Kerbals are treated as an external lifecycle state rather than normal active, missing, or deceased crew.
- Frozen time is excluded from recovery fatigue.
- Awake mission time before freezing is accumulated and preserved.
- Awake mission time after thawing is added to the preserved pre-freeze time.
- Recovery after DeepFreeze now uses total awake mission time, not frozen duration.

#### Earn Your Stripes compatibility and EAC-native alternatives
- Added loaded-assembly detection for Earn Your Stripes.
- If Earn Your Stripes is loaded, EAC defers veteran, suit, and starting crew behavior.
- If Earn Your Stripes is not loaded, EAC can provide EAC-native veteran recognition, suit presentation, and starting crew setup.

#### Veteran, suit, and Badass progression
- Added configurable EAC-native veteran requirements using flight count, flight hours, optional milestone requirement, and optional class restrictions.
- Existing saves can be evaluated so already-qualified Kerbals can be promoted retroactively.
- Added optional default and veteran suit presentation when Earn Your Stripes is not loaded.
- Added optional conservative Badass progression with milestone roll tracking.
- Added HUD and Message App recognition notifications for Veteran and Badass recognition.

#### New-game starting crew setup
- Added EAC-native new-game starting crew setup when Earn Your Stripes is not loaded.
- Added Keep Default Crew and Replace Default Crew startup choices.
- Added gender filters, class filters, and configurable starting crew count.
- When all three classes are selected and crew count is three or more, EAC guarantees at least one Pilot, one Engineer, and one Scientist.
- Fixed startup setup not reappearing for later new saves in the same KSP session.
- Centered the startup setup window to avoid awkward stock popup overlap.

#### Suggested Next Crew Advisor
- Added first-pass Suggested Next Crew Advisor for VAB/SPH.
- Advisor is suggestion-only and does not auto-fill stock crew slots.
- Recommendation labels are Needs experience, Due for flight, Long service priority, and Recently flew.
- Fixed recommendation priority so Needs Experience is the top recommendation.
- Suggested Next Crew is disabled or delegated when Crew R&R is loaded.

#### Settings and notifications
- Reworked EAC settings to keep the stock Difficulty Settings screen more compact.
- Moved detailed and lower-frequency settings into an EAC Advanced Settings window.
- Added Advanced Settings access from the EAC Space Center window.
- Moved message subcategories, veteran, suit, Badass, starting crew, auto-clean, and debug settings into Advanced Settings.
- Changed Auto-clean unreferenced retired/dead Kerbals into a one-shot command that resets unchecked after Apply.
- Re-enabling Message App support now defaults all EAC message categories back on.

#### Defaults, save migration, and persistence
- Updated default aging values: retire minimum 37, retire maximum 47, retired death minimum 50.
- Migrated EAC scenario save data to EACScenario.
- Removed stale or empty legacy RosterRotationScenario nodes from persistent saves.
- If legacy data-bearing EAC save information is found, EAC backs up the persistent file before cleanup and notifies the user at Space Center.
- Empty legacy scenario stubs are removed silently without backup or popup.
- Added or updated persistence for recovery state, Badass roll tracking, starting crew setup state, DeepFreeze-aware accumulated mission time, and settings.

#### Internal refactor and performance
- Split broad EAC 1.4 feature code into clearer service boundaries.
- Refactored veteran, suit, Badass, starting crew, and Suggested Next Crew logic into smaller services.
- Added type-keyed reflection caches in repeated UI and recovery paths.
- Replaced repeated dictionary snapshots in stale training cleanup with a key-list cleanup pass.
- Added Space Center UI instance refresh path and DeepFreeze bridge refresh throttling.
- Preserved existing save scheduling and idle-disabled runner behavior.

### 2026-0520: EAC v1.3.1 — Roster, DeepFreeze, Contracts, and Dependencies for KSP >= 1.12.x

#### Astronaut Complex roster tabs
- Fixed a bug where Kerbals from one Astronaut Complex tab could appear under another tab after switching views.
- Fixed the reported LOST-tab case where Available Kerbals could appear while viewing LOST.
- Tightened tab-specific filtering for Available, Assigned, Retired, and Lost lists after KSP rebuilds the Astronaut Complex UI.
- Improved roster cleanup timing so EAC re-applies the correct tab filter after UI refreshes rather than leaving stale rows visible.

#### DeepFreeze compatibility
- Added optional DeepFreeze compatibility handling.
- EAC now treats DeepFreeze frozen/suspended Kerbals as an external lifecycle state instead of processing them as normal active, missing, or deceased crew.
- Fixed the reported case where a Kerbal could be marked KIA after being taken out of suspended animation.
- DeepFreeze remains optional; EAC should continue to load normally when DeepFreeze is not installed.

#### Contract Configurator final-exam contracts
- Deferred all Contract Configurator final-exam XP awards until contract completion.
- Changed all affected AwardExperience blocks from awardImmediately = true to awardImmediately = false.
- Updated Level 1/2 Scientist rover science contracts so CollectScience no longer handles recovery directly.
- Changed affected Scientist CollectScience objectives from recoveryMethod = Recover to recoveryMethod = None.
- Added an explicit final rover/test-article recovery objective using EACRecoverVesselWithPart after the science objective completes.
- Updated visible contract titles, notes, and synopses so the intended flow is clear: collect science first, then recover the rover/test article.

#### Affected Scientist contracts
- EAC.Graduation.Scientist.Level1.KSCSurvey
- EAC.Graduation.Scientist.Level1.MysteryGoo
- EAC.Graduation.Scientist.Level1.InstrumentCalibration
- EAC.Graduation.Scientist.Level1.AtmosphericData
- EAC.Graduation.Scientist.Level1.ShorelineExpedition
- EAC.Graduation.Scientist.Level2.ThermometerRoverSurvey
- EAC.Graduation.Scientist.Level2.GooFieldSurvey
- EAC.Graduation.Scientist.Level2.PressureFieldSurvey
- EAC.Graduation.Scientist.Level2.GravityCalibration
- EAC.Graduation.Scientist.Level2.SeismicMotionCalibration

#### Required dependency documentation
- Documented HarmonyKSP / Harmony2 as a required dependency for EAC.
- Updated installation notes to verify GameData/000_Harmony before starting KSP with EAC enabled.
- Updated compatibility, troubleshooting, and packaging notes for the HarmonyKSP dependency.

#### Kerbal Changelog support
- Added Changelog.cfg support for the Kerbal Changelog mod.
- Added EAC release notes in Kerbal Changelog format for in-game display.
- Updated README installation, compatibility, troubleshooting, and packaging notes for Changelog.cfg.

#### Notes
- HarmonyKSP / Harmony2 is required. EAC will not load correctly without GameData/000_Harmony installed.
- Kerbal Changelog remains optional. EAC should still load without Kerbal Changelog installed.
- DeepFreeze remains optional. DeepFreeze compatibility only applies when DeepFreeze is installed.
- Contract Configurator remains optional. Final exam contract mode requires Contract Configurator and the EAC CC bridge.
- Mods that heavily replace or rebuild the Astronaut Complex UI may still conflict with EAC roster-tab adjustments.

### 2026-0516: EAC v1.3.0 — Contract Configurator Final Exams for KSP >= 1.12.x

#### Contract Configurator final exams
- Added optional Contract Configurator final-exam support for EAC training progression.
- Added support for EAC final exam requirements and completion behaviours through the EAC CC bridge.
- Added final exam tracking by Kerbal trait, target level, and exam ID.
- Added exam rotation support so the same exam is not repeatedly selected when alternatives exist.
- Added recovery handling for Kerbals who were pending or active in a Contract Configurator final exam when final exams are later disabled or Contract Configurator is removed.
- EAC now falls back to the normal training award path when final exam contracts are no longer available.

#### Scenario vessel and craft provisioning
- Added support for EAC-provided exam craft and scenario vessels for Contract Configurator exams.
- Added support for loading scenario vessels into the current save for contracts that require a pre-positioned test article.
- Added cleanup safeguards so spawned scenario vessels can be removed after use while protecting crewed vessels.

#### Applicant management
- Optimized applicant rejection by caching reflected KerbalRoster rejection methods.
- Fixed Reject All so it rejects all intended applicants instead of skipping entries while the applicant list changes.
- Added validation so applicant rejection only acts on valid applicant Kerbals.

#### Astronaut Complex roster fixes
- Fixed cases where retired Kerbals could temporarily appear in the Available tab after applicant rejection or retirement.
- Fixed cases where dead or missing Kerbals could appear in the Available tab after KSP rebuilt the Astronaut Complex roster.
- Improved Available / Retired / Lost tab cleanup after KSP UI refreshes.
- Cleaned up the EAC LOST tab so dead Kerbals no longer show an unnecessary current-age column while still showing useful age-at-death text.

#### Aging, retirement, and mission death
- Optimized aging and mission-death cleanup reflection paths.
- Cached proto-vessel and ConfigNode member lookups used when removing deceased Kerbals from assigned vessels.
- Confirmed mission old-age death cleanup removes deceased Kerbals from assigned but unlaunched vessels.
- Improved retirement and recall timestamp handling.

#### Performance and internal cleanup
- Reduced repeated reflection scans in applicant, vessel, aging, and mission-death paths.
- Reduced unnecessary roster and vessel list allocations.
- Improved crew-name cache correctness when roster contents change without a crew-count change.
- Preserved Contract Configurator spawned-vessel association order while reducing avoidable list copies.

### 2026-0505: EAC v1.2.1 for KSP >= 1.12.x

#### Fixed potential issues with Kerbin/Earth time. Earth time will now show correctly throughout EAC.
- Fixed issue with dismissed Kerbals who were Training still showing up.
- Minor code clean up.

### 2026-0412: EAC v1.2.0 for KSP >= 1.12.x

#### Fixed issue with Crash Detection giving a false positive.
- Fixed Space Center startup lags on heavily modded installs of KSP.
- Hall of History now only initiates when called, not at startup.
- Retired Tab added helper code so it fast loads versus scanning every object.
- Reduced calls from three to one on the persistent file.

### 2026-0411: EAC v1.1.9 — Jeremiah for KSP >= 1.12.x

#### This release is a behind-the-scenes maintenance update. It does not change gameplay, but it improves performance and reliability in crew-related screens, fixes a small retired-roster edge case, and cleans up the mod's internals for easier future updates.

### 2026-0409: EAC v1.1.8 for KSP >= 1.12.x

#### Improved retired-kerbal hiding performance by caching CrewAssignmentDialog field lookups after the first live dialog is found.
- Reduced repeated reflection overhead in ScrubRetiredFromObject() by reusing cached field references.
- Skipped unnecessary roster scans in HideRetiredKerbals() when no retired kerbals exist.

### 2026-0327: EAC v1.1.7 for KSP >= 1.12.x

#### Recovery / R&R
- Fixed a recovery timing bug where MissionStartUT could be cleared before post-mission recovery leave was calculated.
- Fixed a related flight-scene status-change issue where MissionStartUT could be wiped too early when a kerbal changed from Assigned to another roster state.
- Normal recovery leave now explicitly requests a save after it is applied, so rest/recovery state persists reliably.
- Fixed RestDay Max = 0 so it now behaves as a true zero cap instead of acting like no cap.
- Fixed a multi-crew crash-recovery issue where vessel-wide base recovery leave could be re-applied multiple times during no-injury outcomes. Base recovery leave is now only applied once per vessel recovery.

#### FlightTracker / veteran progression
- Fixed a bug where the one-time EAC to FlightTracker flight-count sync only ran when verbose logging was enabled. It now runs correctly for all users.
- Fixed veteran hour progression so FlightTracker takes precedence when installed.
- Fixed a potential double-counting issue where veteran service-hour growth could add both FlightTracker recorded hours and current mission time for the same flight.
- Veteran flight counts now also prefer FlightTracker when it is installed, instead of mixing or max-merging counts.

#### Retirement / morale
- Fixed a retirement-probability bug for kerbals who had never flown a mission.
- New kerbals were previously treated as if they had been inactive for an extreme amount of time, causing retirement odds that were far too high immediately after training.
- Never-flown kerbals are now treated as fresh rather than long-neglected veterans.

#### Persistence / save consistency
- Fixed a save-time flight-count drift issue where writing a reconciled flight total to the save file could also overwrite the live in-memory value for the rest of the session.
- Save reconciliation now preserves the live runtime record while still writing the corrected value to disk.

#### Internal cleanup / behavior consistency
- Recovery leave, crash leave, and veteran progression behavior were tightened up to better respect the intended precedence rules when external mods such as FlightTracker are installed.
- Reduced redundant recovery processing and verbose-log spam in multi-crew recovery edge cases.

### 2026-0326: EAC v1.1.6 for KSP >= 1.12.x

#### Added mission-time tracking that runs independently of aging.
- Added syncing in flight-scene startup, Kerbal status changes to/from Assigned, and KSC periodic update.

### 2026-0325: EAC v1.1.5 for KSP >= 1.12.x

#### Recovery timing updates
- Base recovery leave now uses each kerbal's own MissionStartUT.
- Crash recovery leave base time also uses each kerbal's own MissionStartUT.
- Recovery no longer uses vessel.missionTime for EAC leave calculations.
- Added per-kerbal verbose logging so you can verify missionDays, missionStartUT, baseRecoveryDays, and maxDays.
- If a kerbal's MissionStartUT was never set or is invalid, EAC now treats their personal mission duration as 0 for base recovery leave rather than falling back to vessel age.

### 2026-0324-1: EAC v1.1.4 for KSP >= 1.12.x

#### Fixed issue with RestDay and Recovery percentages not working as expected. Thanks Terensky!

### 2026-0324: EAC v1.1.3 for KSP >= 1.12.x

#### Fixed Training
- Level-up training now uses the configurable TrainingStarDays setting instead of hardcoded 30.
- Training confirmation preview now uses TrainingStarDays.
- Training overlay duration preview now uses TrainingStarDays.
- Recall refresher remains fixed at 30 days, unchanged.

### 2026-0323: EAC v1.1.2 for KSP >= 1.12.x

#### UI / Skinning
- Updated EAC UI styling to use KSP's native HighLogic.Skin instead of relying on BRP-only or generic GUI.skin styling.
- Applied KSP skin usage to main EAC windows, Hall of History windows, and related button and label styles.
- Removed the temporary custom gray window override and switched to pure KSP skin window styling.
- Windows now match stock KSP more closely, and theme mods such as HUDReplacer and ZTheme can affect EAC window appearance naturally.

#### Memorial / Hall of History
- Changed the memorial page label from Service Time to Flight Hours for clarity.
- Memorial flight-hours display now prefers FlightTracker data when available.
- Removed EAC fallback mission-hours display from the memorial page.
- If FlightTracker is not installed, or no flight-hours data is available, Flight Hours is not shown instead of displaying an unclear unavailable message.
- Confirmed and retained separate Flights tracking in EAC.

#### Recovery / Vacation Time
- Made recovery-time settings visible in the settings UI.
- Added a new Recovery time section in the Aging column.
- Added Recovery leave percentage setting, adjustable from 0 percent to 100 percent; 0 percent disables EAC recovery leave calculation.
- Reworked restDays to act as RestDay Max, now used as the maximum recovery/vacation time cap.
- If CrewRandR is installed, it takes precedence over EAC's internal recovery-time system.

#### Crash Detection / Crash Penalties
- Reworked crash detection so crash penalties apply to the craft the crew is currently occupying rather than detached-stage incidents.
- Fixed an issue where detached boosters or staged-off parts crashing later could trigger a penalty on the occupied vessel.
- Added split/separation-aware crash handling and detached-vessel matching so clean staging does not count against the crewed vessel.

### 2026-0316: EAC v1.1.1 for KSP >= 1.12.x

#### UI and portrait fixes
- Made EAC windows more opaque.
- Adjusted some windows to not open on top of each other.
- Adjusted portrait capture so that valid portraits are captured versus static screens.
- Portraits are stored in /saves/(savegamename)/EAC/HallofPortraits.
- Minor logic fixes and visual fixes.

### 2026-0314: EAC v1.1.0 for KSP >= 1.12.x

#### New features and improvements
- Added crash outcome handling, including configurable injury and medical-retirement style penalties on recovery.
- Added support for mission old-age death checks for Kerbals serving beyond retirement age.
- Added new Space Center / Astronaut Complex UI extensions for retirement, training, and retired crew management.
- Added Hall of History with Memorial Wall, portrait capture, Milestone Wall, and veteran presentation/status support.
- Added optional cleanup of unreferenced retired Kerbals, with safeguards to avoid removing stock-referenced data.
- Improved notifications, save/persistence handling, and optional mod compatibility behavior.

#### Internal reliability and maintenance refactoring
- Centralized save scheduling.
- Safer reflection helpers.
- Better logging and diagnostics.
- Fewer silent failures.
- Stronger UI/object discovery checks.

### 2026-0307: EAC v1.0.2 for KSP >= 1.12.x

#### Debug and Astronaut Complex performance fixes
- Fixed issue with Debug information not being sent to the KSP.log as expected.
- EAC will now clearly show ACOpenPolls=0 ExpensiveScans=0 ScanMs=0.0 FPS=0.0 in Debug mode.
- Fixed ACOpenCache scan throttling.
- Reworked AstronautComplexHook.
- Stopped scanning entirely when Astronaut Complex is closed; Harmony hooks are used as the trigger.

### 2026-0306: EAC v1.0.1 for KSP >= 1.12.x

#### Initial performance and Astronaut Complex fixes
- Fixed issue with slow framerate. Clean install improved FPS by 20+ FPS.
- Further optimized code.
- Reordered tabs in Astronaut Complex to Available/Assigned/Retired/Lost.
- Added configurable cost to recall retired Kerbals.
- Added further debugging options.

### 2026-0303: EAC v1.0.0 for KSP >= 1.12.x

#### Initial release.
