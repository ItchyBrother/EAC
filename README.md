# Enhanced Astronaut Complex (EAC)

**Version 1.8.1 | Honoring the Journey — Legacy Bridge Performance Hotfix**

Enhanced Astronaut Complex gives your Kerbals careers, not just crew assignments. It extends the stock Astronaut Complex with training, recruitment, aging, retirement, recovery leave, service history and optional practical graduation examinations. Build an experienced astronaut corps, manage availability between missions and preserve the history of your space program as generations of Kerbals come and go.

EAC is designed to complement stock gameplay. It can provide an integrated personnel-management experience on its own, or defer overlapping functions to supported specialist mods when their assemblies are loaded.

[Downloads](https://github.com/ItchyBrother/EAC/releases) · [Change log](https://github.com/ItchyBrother/EAC/blob/main/CHANGE_LOG.md) · [Report an issue](https://github.com/ItchyBrother/EAC/issues) · [KSP forum](https://forum.kerbalspaceprogram.com/topic/229909-enhanced-astronaut-complex-eac)

## 🎬 Official EAC Video Showcase

**Every Kerbal Has a Story.**

Discover how Enhanced Astronaut Complex brings the
astronaut career journey full circle — from recruitment
and training to exploration, retirement and remembrance.

[![Enhanced Astronaut Complex - Official Showcase](https://img.youtube.com/vi/t0nzpW_U4Pw/maxresdefault.jpg)](https://youtu.be/t0nzpW_U4Pw)

▶ [Watch the official showcase on YouTube](https://youtu.be/t0nzpW_U4Pw)

---

## What's new in 1.8.1 — Legacy bridge performance hotfix

This focused maintenance update addresses [GitHub Issue #63](https://github.com/ItchyBrother/EAC/issues/63), a community-reported performance problem caused by repeated checks for the obsolete standalone Contract Configurator bridge during flight.

- **Reduced flight overhead:** legacy bridge detection now uses a cached result and refreshes when a possible bridge assembly loads, rather than repeatedly scanning loaded assemblies every frame.
- **Preserved safety:** EAC explicitly recognizes its own embedded bridge without mistaking it for an obsolete standalone copy. Genuine legacy bridge conflicts still trigger the protective warning and disable EAC.
- **Verified fix:** all seven automated bridge monitor scenarios passed, as did the maintainer's in-game legacy DLL rejection and recovery tests. The original reporter independently confirmed the performance improvement: the worst recorded bridge-check peak fell from 188.574 ms to 0.046 ms, approximately 99.98% lower on the tested installation.

The unified single-DLL installation remains unchanged. No new save migration or career repair is intended. Fully exit KSP before upgrading and restart after installing the updated package. Back up the complete career folder as usual. These profiler measurements are specific to the tested installation and do not guarantee overall frame rates.

Thank you to dave1904 for identifying the issue, contributing a potential solution and testing the revised build.

## What's new in 1.8.0 — Honoring the Journey

EAC 1.7 brought the astronaut career lifecycle full circle. EAC 1.8 builds on that foundation with a more meaningful place to honor the Kerbals who served, a more flexible Hall of History and practical tools for managing mission records.

- **Memorial Wall:** redesigned granite-style plaques, a default **Fallen in Service** view for K.I.A. and deaths on mission, and an **All** view for other deceased Kerbals, including those who died in retirement. Crew memorials bring confirmed participants and casualties of a mission together where reliable historical evidence exists.
- **Music of remembrance:** optional ambient memorial music and a one-time rendition of *Taps* when deliberately selecting a fallen Kerbal. The ambient music resumes afterward. Music is off by default and has its own volume control.
- **A more flexible Hall of History:** drag the lower-right corner to resize, use Maximize / Restore and retain local window preferences. Service Records filters now occupy a separate movable window, leaving more room for personnel records. Program First badges are larger and easier to read.
- **Control your Mission Archive:** choose Prompt on recovery, Auto-archive or Do not archive. Exclude an individual recovery or remove an identifiable completed mission from the archive through Edit > Delete mission, with confirmation. These actions preserve underlying crew flight records, achievements and death information.
- **Clearer retirement and Lost rosters:** deceased retirees remain in Retired, with age and retirement duration fixed at death. Retirement durations show years, days and hours. Lost is reserved for classified mission fatalities; legacy deaths of unknown cause remain remembered in Memorial > All. The Space Center roster uses compact wrapped rows and disabled Non-Recallable buttons where appropriate.
- **Performance and maintainability:** cached mission views, timelines, memorial associations and GUI styles reduce repeated work; recovery exclusions use indexed vessel lookups. Native roster scrolling and diagnostic logging have been refined.

The unified installation remains unchanged, including optional Contract Configurator integration. Back up the complete career folder before upgrading. See the [detailed change log](https://github.com/ItchyBrother/EAC/blob/main/CHANGE_LOG.md) for technical details and limitations.

## What's new in 1.7.1 — Assigned-tab visibility hotfix

This maintenance release corrects an EAC 1.7.0 regression in which the stock Astronaut Complex Assigned tab could appear empty despite displaying the correct assigned-crew count. When KSP reused the Available scroll-list container, EAC's Available-row visibility locks could incorrectly remain active after switching to Assigned.

EAC now releases those locks for confirmed assigned crew, reconciles row visibility on tab activation and refresh, and retains the Available-tab ownership safeguards. The affected established career was tested on KSP 1.12.5, where all five previously hidden assigned Kerbals became visible again. The maintainer also completed roster-tab switching, reopening, duplicate-row and tooltip checks, and a regression test in the development career.

**This is a UI-only hotfix.** The Kerbals and their assignments were not lost. No save-format changes, career repair or new migration are required when upgrading from 1.7.0. Back up your complete career folder as usual. The unified installation and optional Contract Configurator integration remain unchanged.

## What's new in 1.7.0

EAC 1.7 completes and extends the career-history features introduced in 1.6, improves performance during long careers, strengthens save-data protection and makes graduation examinations more varied and practical.

- **Mission Archive and Mission Timeline:** follow missions, their participating crew and significant events recorded as they happen, alongside the existing Hall of History and Service Records.
- **Improved Service Records and crew advice:** search, filter and sort flight-qualified personnel; follow links between missions and service history; view richer, expandable Suggested Next Crew recommendations.
- **Practical graduation exams:** all 40 examination scenarios are retained. Six advanced laboratory exams have been redesigned, with automatic deployment to the field laboratory and revised hands-on objectives. Airlift and aborted-takeoff examinations have also been corrected.
- **One installation package:** Contract Configurator support is embedded in `EAC.dll`; the former separate EAC Contract Configuration package is no longer required. Contract Configurator itself remains optional.
- **Safer career data:** external history revisions and archived Kerbal versions are associated with the loaded save. Missing or unverifiable data triggers a protective warning with read-only inspection and explicit recovery options.
- **Recruitment and roster improvements:** accurate stock hiring prices, a configurable astronaut-profession allowlist, applicant reload controls in both recruitment interfaces, and improved retirement, Lost and R&R handling.
- **Performance and stability:** reduced repeated roster and history processing, cached frequently used UI and reflection data, and moved suitable file-scanning work away from the main game thread.

See the [detailed change log](https://github.com/ItchyBrother/EAC/blob/main/CHANGE_LOG.md) for the complete 1.7 release notes and earlier versions.

## The future of EAC — Honoring the Journey

EAC 1.7 brought the original vision for Enhanced Astronaut Complex full circle: giving Kerbals meaningful careers, from recruitment and training through active service, recognition, retirement and remembrance. EAC 1.8 revisits the Hall of History to give that journey the recognition it deserves, while improving the everyday tools used to manage it.

With this release, the planned feature set is complete. The emphasis moving forward will be on stability, performance, compatibility, save-game integrity and maintaining the functionality already available.

This does not mean EAC is being abandoned. Bug fixes, compatibility updates and necessary improvements may continue as issues are identified.

Much of what EAC has become is the result of community suggestions, bug reports, testing and feedback. Thank you to everyone who has contributed to the journey.

*Fly safe, and remember the Kerbals who made your space program possible.*

## Requirements and installation

| Component | Requirement |
| --- | --- |
| Kerbal Space Program | 1.12.x; development testing on 1.12.5 |
| HarmonyKSP / Harmony2 | Required |
| Contract Configurator | Optional; required only for contract-based final examinations |
| Crew R&R, Earn Your Stripes, FlightTracker, DeepFreeze, Kronometer | Optional integrations |
| Kerbal Changelog | Optional in-game release notes |

### Manual installation

1. Exit KSP and back up the complete career folder for each save you intend to upgrade.
2. Install [HarmonyKSP](https://github.com/KSPModdingLibs/HarmonyKSP), if not already installed.
3. Download the EAC 1.8.1 unified release from [GitHub Releases](https://github.com/ItchyBrother/EAC/releases).
4. For an upgrade, follow the migration instructions below before installing the new package.
5. Extract the supplied `GameData/EAC` folder into your KSP installation's `GameData` directory. Do not create a nested `GameData/GameData` directory.
6. If you want graduation exams, install Contract Configurator as well. Review the EAC final exam setting after loading your career.
7. Start KSP, load your career at the Space Center and review EAC's settings.

A typical installation contains:

```text
Kerbal Space Program/
  GameData/
    000_Harmony/
    ContractConfigurator/          (optional)
    EAC/
      Plugins/
        EAC.dll
      Config/
        ApplicantTraits.cfg
      Audio/
        Memorial.ogg
        Taps.ogg
      Agencies/
      Contracts/
      Craft/
      Icons/
      PluginData/
        Scenarios/
      changelog.cfg
      EAC.version
      README.md
      CHANGE_LOG.md
      LICENSE.md
```

### Upgrading from EAC 1.7.x or 1.8.0

Back up the complete career folder and any custom configuration, then replace the installed EAC mod with the new unified package. Verify that no obsolete standalone `EAC_CCBridge.dll` remains anywhere in `GameData` and keep binary backups outside `GameData`. Retain the matching `saves/<career>/EAC/` directory and its historical revisions and archive payloads. No manual career-data conversion is intended. EAC 1.8 adds mission recording preferences and recovery-exclusion records; do not assume that an older EAC version will honor these new settings if you downgrade. Keep a pre-upgrade backup.

### Upgrading from EAC 1.6.x or earlier

**Important: the old standalone EAC Contract Configuration add-on must not be installed alongside EAC 1.7.0 or later.**

- Back up the entire `saves/<career>/` directory, especially its `EAC/` subdirectory. Back up any custom EAC configuration or contract edits separately.
- For manual installations, move the old `GameData/EAC` installation outside `GameData` and install the new unified package in its place. Reapply compatible customizations selectively; do not copy old DLLs or outdated examination contracts back into the new installation.
- Ensure neither `EAC_CCBridge.dll` nor `EAC_CCBridge.dll.disabled` remains in the installed EAC folder. Do not rename the old bridge to reactivate it. Check all of GameData for obsolete standalone EAC_CCBridge.dll copies or backups; keep any backups outside GameData. A safety check protects against conflicts if a legacy bridge is detected.
- If possible, complete or resolve active graduation contracts before upgrading, and keep a pre-upgrade backup of careers with examinations in progress.
- Do **not** remove `saves/<career>/EAC/` as part of a mod upgrade. That folder can contain the authoritative history and archived roster of your career.

For CKAN-managed installations, use the updated package metadata when it becomes available. The former EAC Contract Configuration companion package is superseded for 1.7.0; remove it through CKAN rather than mixing managed files and a manual installation. If the updated CKAN package is not yet indexed, use the GitHub release for a manual installation after removing the old managed packages. Contract Configurator may remain installed for EAC or other mods.

## Main features

### Training and graduation

Train Kerbals over a period of game time rather than awarding experience instantly. Training duration and costs scale with the intended experience level and can use funds, science or both. Trainees are kept out of the ordinary available-crew and assignment lists while unavailable for duty.

With Contract Configurator present and EAC final exams enabled, training can culminate in practical, profession-specific examinations. EAC manages trainee eligibility, the assigned Kerbal and graduation state; Contract Configurator handles the mission objectives. Without Contract Configurator, EAC's normal training path remains available.

### Recruitment and starting crews

The Space Center EAC window and Astronaut Management interface provide applicant management and applicant replenishment. Hiring costs follow KSP's recruitment-cost calculation, and the Space Center interface displays the cost and available funds.

By default only Pilots, Engineers and Scientists are eligible as EAC applicants. Tourist-type Kerbals and the Tourist trait are excluded. Other professions can be authorized by internal trait name in `GameData/EAC/Config/ApplicantTraits.cfg`, including through ModuleManager patches. The stock astronaut professions remain enabled even if the file is absent. Changes to the allowlist take effect after restarting KSP.

EAC does not delete excluded applicants or retroactively remove existing hired Kerbals. This protects passengers and other third-party contract personnel.

When Earn Your Stripes is not loaded, EAC can also offer new-game starting crew setup: retain or replace the original crew, select gender and profession filters and set the initial crew count. When sufficient slots are requested, the selected stock professions are represented.

### Aging, retirement and recall

Kerbals age using the active game's calendar where available. Retirement and mortality can be configured or disabled, and optional mission old-age death rules are available. Retirement removes personnel from the active assignment pool; eligible retirees can return through Recall, subject to EAC's rules and available capacity. Experience can decline during retirement, and permanent recall ineligibility is retained across reloads and archival.

Retired Kerbals remain in the Retired roster after death, including cold-archived retirees. Their displayed age and time in retirement stop at death; they cannot be recalled. Retirement duration is displayed in years, days and hours using EAC's active calendar lengths. In the Space Center EAC interface, the Recall action is replaced by a disabled **Non-Recallable** button for permanently ineligible or archived personnel; normal funds and capacity requirements still apply.

Default age settings are retirement minimum 37, retirement maximum 47, retired-death minimum 50 and maximum hire age 45 (configurable from 18 to 120).

### Astronaut Complex and crew management

EAC extends the stock roster with retirement and historical status handling, assignment duration and appropriate availability filtering. Assigned, training, retired, Lost, frozen and recovering personnel are kept out of ordinary crew assignment where applicable. The Lost tab in both interfaces lists classified K.I.A. and Died on Mission cases, not deceased retirees or unconfirmed missing personnel. Stock-only deaths without reliable EAC classification remain in the Hall of History's All memorial view. Roster counts and scrolling follow the displayed categories. The Space Center R&R view shows internal EAC recovery leave and Crew R&R vacations; it is informational rather than a place to train or retire recovering crew.

### Crash recovery and rest

Crash severity can lead to recovery leave or retirement depending on difficulty settings. EAC's native post-mission rest is based on mission time and a configurable recovery percentage, with a maximum rest duration. Positive short recovery periods receive a minimum visible duration. When Crew R&R is loaded, EAC delegates overlapping recovery behavior to that mod.

DeepFreeze-aware mission-time tracking counts time spent awake, not cryosleep, when calculating recovery fatigue. Recovery save requests are coordinated with stock vessel recovery to avoid interfering with an unfinished recovery transaction.

### Suggested Next Crew

The VAB/SPH advisor uses career history to suggest available crew based on experience, time since their last mission and service history. Expand the recommendation details to understand why a Kerbal was suggested. It does not fill seats automatically, enforce a rotation, impose morale penalties or override the player's choices. The advisor is delegated when Crew R&R is loaded.

### Veteran recognition, suits and Badass progression

When Earn Your Stripes is not loaded, EAC can manage veteran eligibility, suit presentation and optional Badass progression. Recognition can use flight count, mission hours, milestones and profession restrictions. Existing qualifying careers can be evaluated, and milestone rolls are persisted to avoid repeat rolls after reload. Badass progression remains optional and off by default.

### Calendar support and notifications

EAC supports stock Kerbin and Earth time bases and compatible active custom calendars. When available, Kronometer's formatter is used for lifecycle dates and historical labels; otherwise EAC falls back to its own formatting. The formatter does not change stored universal time.

Birthday, training, retirement, death, recovery, veteran and Badass notifications can be configured by category, with HUD and KSP Message System presentation options.

## Hall of History

The Hall of History preserves the people and achievements of your space program:

| View | Purpose |
| --- | --- |
| Memorial | Remember Fallen in Service by default, or select All to include other deceased personnel. View individual plaques, portraits when available, and evidence-supported crew memorials. |
| Milestones | Review program achievements and recognized firsts with larger category badges and a featured detail badge. |
| Service Records | Explore individual career files, flight history, mission time and distinctions. Search, filter and sort flight-qualified Kerbals using a separate movable filter window. |
| Missions | Explore the Mission Archive, crew participation and chronological mission events; edit or exclude identifiable completed recoveries. |

Resize the Hall by dragging its lower-right corner, or use **Maximize / Restore**. Window preferences are retained locally. Service Record filters remain applied when their separate window is closed.

### Memorial Wall — Fallen in Service

The default filter includes EAC-classified K.I.A. and Died on Mission entries, retaining their distinct cause labels. **All** includes other deceased personnel, including retirement deaths and legacy deaths of unknown cause. Crew memorials use recorded mission participants and confirmed casualty information; unknown outcomes are not invented. The memorial is not an accident-investigation system: EAC's K.I.A. classification does not establish the detailed physical cause of a stock death.

Enable Memorial music in the Memorial view if desired (off by default). The original ambient track plays while the Memorial is visible. Deliberately selecting a fallen Kerbal plays *Taps* once, then the ambient track resumes. Refreshes and repeated selections do not restart the tribute. The music fades when leaving the Memorial or disabling playback, with a separate volume control.

### Mission Archive and test flights

In **Advanced Settings > Mission Archive**, choose one of three mutually exclusive modes:

| Mode | Behavior |
| --- | --- |
| Prompt on recovery | Present the mission archive recovery card. |
| Auto-archive | Record recoveries using default mission details. |
| Do not archive | Pause new observed mission events and exclude recovered test flights from the Missions archive. |

For test or debugging flights, select **Do not archive** before launch, apply the setting and leave it enabled until recovery. Re-enable the normal mode afterward. You can also select **Do not archive** on an individual recovery card. If a mission was archived by mistake, select its identifiable completed recovery in Missions, choose **Edit > Delete mission**, and confirm. For an uncrewed mission, select its observed Recovery entry where available. Ambiguous, unfinished and legacy missions without reliable recovery identity are protected from deletion.

Exclusion hides the matching recovery and associated observed events from the Mission Archive using a save-local recovery marker rather than physically deleting the raw journal. It does not erase native flight/service records, stock achievements, Program First evidence, deaths or gameplay consequences such as experience and recovery leave. Separate legacy historical evidence may still appear. Loading a save from before an exclusion can restore that mission's previous visibility by design.

Mission events such as orbital milestones, landings, EVAs and flag planting are recorded with event-time context when available. Program First recognition is attributed to identifiable participants, not an arbitrarily selected crew member. Service Records require confirmed flight evidence: hiring or classroom training alone does not create a flight-qualified record. This does not erase the Kerbal's underlying lifecycle information.

Earlier careers may contribute stock `CAREER_LOG` accomplishments and compatible FlightTracker history. EAC does not invent missing mission dates, vessels, crews or firsts when the original data does not identify them.

## Optional Contract Configurator graduation examinations

EAC 1.7 includes examination contracts, agencies, craft and scenario assets in the unified release. No separate bridge DLL or changes to Contract Configurator itself are required.

EAC tracks the trainee, profession, target level and exam state. Only the assigned trainee can receive graduation credit; completion is reconciled without duplicate graduation awards. Failed or cancelled exams have recovery handling so a trainee can return to a valid training path.

### Advanced field laboratory examinations (Level 3)

| Profession | Examination | Practical objective |
| --- | --- | --- |
| Engineer | Operation Cold Start | Expand the electrical power system. |
| Engineer | Operation Silent Station | Install communications equipment. |
| Engineer | Operation Night Shift | Install exterior access and lighting equipment. |
| Scientist | Operation Weather Watch | Conduct environmental observations and research. |
| Scientist | Operation Strange Goo | Perform experiments, retrieve data and restore instrumentation. |
| Scientist | Operation Deep Ground | Conduct geological, gravity and seismic research. |

Accept the laboratory exam, then select the deployed laboratory in the Tracking Station. EAC deploys the trainee and support personnel automatically; a separate transportation flight is no longer mandatory. Only one advanced laboratory examination may be offered or active at a time.

The Level 1 Abort Takeoff exam no longer requires the aircraft to become airborne. The Level 3 Scientist and Engineer Island Airlift exams have revised passenger objectives, including delivery of the engineer to the Island Airfield and return to KSC without that passenger for the Engineer variant.

### Temporary Academy personnel

Laboratory assistants and designated exam passengers created by EAC are temporary. They are cleaned up when safe after their examination duties and are not intended to become permanent astronauts. Brief roster appearances during recovery are normal, and personnel left aboard an EVA vessel may need separate recovery. Normal recruits, rescue-contract Kerbals and unrelated Contract Configurator participants are outside this cleanup's intended scope.

## Settings

Open **Space Center > Settings > Difficulty Options > EAC** for the basic configuration. The EAC Space Center window provides **Advanced Settings** for detailed options.

Settings include training duration and costs, age and retirement rules, recovery leave, starting crew options, crew advice, veteran/suit/Badass behavior, notifications, mission archive recording mode, final exams when available, external data storage, cold roster archival and diagnostic logging. Settings persist with the career.

## Save data, backup and recovery

### Embedded and external records

EAC-owned records can be kept in the `.sfs` save or stored externally by revision. External History/Record storage and the hybrid cold roster archive are optional and default off for new careers. They can help manage long-running saves with substantial historical data.

Typical external data locations are:

```text
saves/<career>/
  persistent.sfs
  EAC/
    data/revisions/
    cold-roster/
    HallPortraits/
```

Cold archiving is intended for permanently Lost and non-recallable retired Kerbals. Recallable retirees and protected personnel (including crew in active vessels or contracts, DeepFreeze crew and vacationing crew) remain in the stock roster. Archived entries are presented according to the same lifecycle rules as live records: deceased retirees remain in Retired, and Lost shows classified mission fatalities. Legacy deaths of unknown cause remain in Memorial > All. The underlying archive storage classifications are not changed by these presentation rules, and archived personnel do not become available for ordinary crew assignment.

EAC 1.7 uses save-specific archive membership and immutable payload versions, with identity and lifecycle checks during loading. Older snapshots are protected from later retirement or death states. The previous legacy archive migration remains supported. Disabling cold archival is intended to restore verified archived Kerbals to the stock roster through a normal save. Archive payloads may remain as safety copies for older saves; do not manually prune them.

**Always back up or transfer the entire career folder, not just `persistent.sfs`.** Copy a different career to a separate save folder with its matching external data. A `.sfs` alone is not necessarily a complete EAC backup.

### If EAC reports a career data warning

If a required revision or archived payload is missing or cannot be verified, EAC protects the career by suspending normal EAC writes and archive changes. You can inspect the available roster in read-only mode.

The preferred solution is to restore the matching dataset and reload the career. If the missing information is permanently unavailable, EAC offers two explicit recovery paths:

| Option | Result |
| --- | --- |
| Repair Current Career | Prepare a repaired snapshot for the existing career, retaining its folder, craft, named saves and unrelated mod files. |
| Create Recovered Career Copy | Prepare a separate playable copy based on the loaded save, retaining the original career. Other named saves, saved craft and unrelated external mod files are not automatically copied. |
| Continue Read-Only | Inspect the available information without rebuilding the protected EAC data. |

Recovery requires confirmation and verified backups. It retains information that can be verified from the loaded save and available external records. History or archived Kerbals stored exclusively in lost files cannot be reconstructed. A repaired career initially uses embedded records with external storage, cold archival and automatic roster cleanup disabled; review the roster before re-enabling those options.

**To complete Repair Current Career:** after the repair-prepared message, close EAC, return to KSP's main menu without quitting KSP or loading another save, wait for the activation result and then reload the original career. Read-only mode remains active until this reload; it is not necessary to repeat the repair. Keep the recovery backups until the repaired career has been checked and saved successfully.

## Compatibility and known limitations

| Optional mod | EAC behavior |
| --- | --- |
| Contract Configurator | Enables contract-based graduation exams when selected. Other CC contracts remain independent. |
| Crew R&R (CrewRandR) | Delegates overlapping rest and crew-advice functions when its DLL is loaded. |
| Earn Your Stripes | Delegates overlapping recognition, suit and starting-crew functions when loaded. |
| FlightTracker | Uses compatible historical flight information where appropriate; EAC has native mission history independently. |
| DeepFreeze | Respects frozen status and awake mission time, with improved death persistence. |
| Kronometer | Uses compatible active calendar formatting. |
| Kerbal Changelog | Shows the supplied release notes in game. |

Merely having a mod ZIP in `GameData` does not activate delegation. The relevant assembly must be loaded.

- Temporary exam personnel may be visible briefly during recovery, and third-party flight trackers may retain their historical entries.
- Classroom trainees are not yet consistently represented in the Assigned roster category.
- Five of the six redesigned laboratory exams were completed during development testing. Operation Strange Goo and the final Island Airlift changes still need additional validation. Report any objective that does not register.
- The applicant allowlist was tested with standard EAC recruitment. Live Kerbin-Side Remastered GAP compatibility, passenger contracts and third-party trait extensions require further community testing.
- Intermittent duplicate stock recovery remains an area to monitor. EAC has recovery save coordination and duplicate-processing protection; report reproducible cases.
- Historical data recovery is limited to surviving, verifiable records. Retain complete backups.

## Reporting problems

Open an [issue on GitHub](https://github.com/ItchyBrother/EAC/issues) with the EAC and KSP versions, installed relevant mods, reproduction steps and `KSP.log`. Include screenshots and relevant EAC settings where useful. For an exam issue, include the contract name, assigned Kerbal, profession, target level and objective that did not register. For a persistence issue, describe which career/save was loaded and whether the corresponding external dataset was present. Preserve backups before attempting repairs.

## Development and distribution

Since EAC 1.7, the core and embedded Contract Configurator integration have been distributed as a single DLL and one package. Development build artifacts, standalone bridge binaries and obsolete companion-package content should not be distributed. The release package includes the required examination assets, configuration, Hall of History artwork, `Audio/Memorial.ogg`, `Audio/Taps.ogg`, documentation and version metadata. A SHA-256 checksum accompanies the ZIP.

The Issue #63 regression harness can be run from the source repository after building the single DLL. In Windows PowerShell, from the EAC project root:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Tests\Issue63\Run-BridgeMonitorTests.ps1" -EacDll ".\bin\Debug\EAC.dll"
```

The seven monitor-level tests complement, rather than replace, in-game KSP/Mono testing. Test sources and build tooling belong in the source repository, not in the player-facing GameData package.

Development history: [#50](https://github.com/ItchyBrother/EAC/issues/50), [#53](https://github.com/ItchyBrother/EAC/issues/53), [#57](https://github.com/ItchyBrother/EAC/issues/57), [#58](https://github.com/ItchyBrother/EAC/issues/58), [#59](https://github.com/ItchyBrother/EAC/issues/59), [#60](https://github.com/ItchyBrother/EAC/issues/60), [#61](https://github.com/ItchyBrother/EAC/issues/61), [#63](https://github.com/ItchyBrother/EAC/issues/63).

## License

This mod is licensed under a [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License](https://creativecommons.org/licenses/by-nc-nd/4.0/).

[![CC BY-NC-ND 4.0](https://licensebuttons.net/l/by-nc-nd/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

You are free to:

- download and use this mod personally,
- share or redistribute the original mod unchanged for non-commercial purposes.

You are not allowed to:

- modify, adapt, or create derivative works from the code or assets,
- use any part of this mod for commercial purposes.

By downloading or using this mod, you agree that:

- you use this mod at your own risk,
- the author is not liable for issues, damages, or problems that may occur from using it,
- you agree to hold the author harmless from claims or liability,
- if you share the mod, you must give appropriate credit to the original author, provide a link to the license, and indicate if any changes were made,
- you may not remove or alter copyright or license information.

Copyright © 2026-2027 ItchyBrother. All Rights Reserved except as expressly licensed above.

## Credits

- Kerbal Space Program by Squad / Private Division.
- Thanks to the KSP modding community.
- Thanks to KSP forum user edgomes27, John Marley, Chaotic Protocol, green_stalk, and dave1904 for testing EAC.
- Thanks to the HarmonyKSP maintainers and the Harmony project for the Harmony library used by EAC.
- Thanks to the Kerbal Changelog maintainers and contributors for the in-game changelog utility.
- Thanks to linuxgurugamer, whose work indirectly inspired parts of EAC's crew-management direction.
- Thanks to severedsolo for the Earn Your Stripes and FlightTracker mods, which EAC can integrate with when present.
- Thanks to JPLRepo / DeepFreeze Continued maintainers for the DeepFreeze ecosystem that EAC can detect and respect when present.
- Memorial audio: original synthesized ambient instrumental and a newly synthesized rendition of the traditional public-domain bugle call *Taps*, based on the [U.S. Air Force Band's Twenty Bugle Calls](https://www.music.af.mil/Portals/33/Bands/USAF%20Band/PDFs/Twenty%20Bugle%20Calls.pdf), printed page 9. No third-party audio recording is used.

## AI-assisted development disclosure

The new memorial audio assets were also created with AI-assisted procedural synthesis.

Artificial intelligence (AI) tools were used during the development of EAC to assist with code review, validation, test planning, analysis of diagnostic logs and selected code refactoring. AI tools were also used to create some of the images used in EAC. AI was used as a development and creative aid, not as a substitute for developer review or hands-on testing or coding.

All code included in EAC, including AI-assisted changes, was personally reviewed, verified and tested by me, ItchyBrother, the author and maintainer of EAC. Final design decisions, acceptance of code changes and responsibility for the release remain with me. Known limitations and areas requiring further gameplay testing are documented above.
