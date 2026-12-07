# MobiControl Competitor Update — week ending 7 Dec 2026

Coverage: 2026-12-01 – 2026-12-07 · Generated: 2026-12-07

## Executive summary

- A quiet week after Ignite, with one sharp contrast on Windows application inventory. Iru's new Windows agent reports the architecture of every installed application so administrators can see which apps run natively on Arm-based Windows devices, and now picks up 32-bit apps installed per user. In the same week Miradore published a known issue stating its Windows 11 Applications list has not updated since late September because of a change or defect in the Windows application inventory interface.
- Scalefusion added secret input parameters to scripts on Windows, macOS and Linux: values are entered in the upload wizard rather than hardcoded, delivered securely to devices, and hidden from dashboard administrators. Script-based management is where credentials usually leak, so this is a well-aimed change.
- 42Gears extended Shared Device Mode with NFC badge and QR code sign-in backed by PIN or FIDO2 security keys, with Entra ID, PingFederate or its own SureIdP as the identity provider. Note this new section covers Android shared devices; their Windows Shared Device Mode from November is a separate implementation.
- Microsoft shipped nothing for Windows — the only release-note item is an Apple Company Portal change. Jamf and Ivanti were unchanged, and JumpCloud shipped administrative minor work.
- ManageEngine again reported a large batch of new rows that contained nothing recent. That source has now produced three successive false batches, so it was repaired this week rather than only annotated; the fix is verified and the vendor has in fact published nothing since 27 November.

## Top signals

| Signal | Vendor | Why it matters | Urgency |
|---|---|---|---|
| Iru reports application architecture for Arm-based Windows devices | Iru | Administrators can see which installed applications run natively on Arm versus emulated, plus 32-bit apps installed per user. As Copilot+ and other Arm Windows hardware spreads, 'will our app estate run natively' becomes a real migration question that inventory has to answer. | Watch |
| Miradore's Windows 11 application inventory has been broken since late September | Miradore | Publicly documented as a known issue caused by a change or defect in the Windows application inventory interface. Ten weeks of stale application data is a concrete, citable gap — and a reminder to check MobiControl against the same underlying Windows interface change. | Respond |
| Scalefusion adds secret input parameters to Windows scripts | Scalefusion | Credentials are supplied through the upload wizard instead of being hardcoded, hidden from dashboard administrators and protected if a script leaks. Hardcoded secrets in management scripts are a common audit finding. | Watch |
| 42Gears adds NFC badge and FIDO2 sign-in to Shared Device Mode | 42Gears | Tap-a-badge then PIN or security key, with Entra ID or PingFederate as the identity provider, is the frontline shift-change workflow. Android today, but it extends the shared-device and identity stack they built around Windows in November. | Watch |

## Vendor detail

### Iru

Four updates. One Windows agent release that is more substantial than its length suggests; the rest is identity and directory work.

#### Windows Endpoint Agent 1.27.8: per-user 32-bit apps and app architecture reporting

2 Dec 2026  ·  Windows  ·  Windows relevance: high · [Source](https://www.iru.com/updates/2026/12/02/windows-endpoint-agent-1.27.8)

**What changed:** Application inventory now includes 32-bit applications installed per user, and reports a consistent architecture for every application so administrators can see which apps run natively on Arm-based Windows devices.

**So what for MobiControl Windows:** Two separate things worth checking. Per-user installed applications are a long-standing blind spot in Windows inventory — anything installed under a user profile rather than machine-wide is easy to miss, and it matters for licence and vulnerability reporting. The Arm architecture reporting is forward-looking: organisations evaluating Arm-based Windows hardware need to know which of their applications are native, and the inventory tool is where that question gets answered. Worth confirming whether MobiControl's Windows inventory distinguishes per-user installs and reports application architecture.

#### Directory sync duplicate handling and provisioning updates

4 Dec 2026  ·  Windows, macOS  ·  Windows relevance: none · [Source](https://www.iru.com/updates/2026/12/04/review-duplicate-synced-users-and-groups)

**What changed:** When directory sync finds a user or group that already exists in Iru, administrators now choose what happens to that record. The inbound SCIM user list was expanded, a failing-provisioning flag was added per application, and Cost Center now syncs.

**So what for MobiControl Windows:** None directly. Continues Iru's shift of investment toward Workforce Identity noted over the last three reports — its Windows device work has slowed while identity has accelerated.

### Miradore

Two releases, one of which is a known-issue disclosure that matters more than the feature work.

#### Known issue: Windows 11 Applications list not updating since late September

Windows  ·  Windows relevance: high · [Source](https://www.miradore.com/knowledge/releases/known-issue-windows-11-applications-list-not-updating/)

**What changed:** On many Windows 11 devices the Applications list in Miradore stopped updating in late September 2026, which Miradore attributes to a change or defect in the Windows application inventory interface. The Applications tab of affected device pages is therefore stale.

**So what for MobiControl Windows:** Act on this twice. First, defensively: Miradore blames a change in the Windows application inventory interface itself, not their own code. If that is accurate, any product reading the same interface could be affected, and it is worth confirming MobiControl's Windows application inventory has not degraded since late September. Second, competitively: a documented ten-week gap in application inventory is a serious reliability data point in any evaluation where Miradore is the incumbent or the low-cost option — and it should be cited from their own disclosure, not characterised beyond it.

#### Dialogs replace wizards for unenroll, retire and Google Play actions

Windows, Android  ·  Windows relevance: low · [Source](https://www.miradore.com/knowledge/releases/new-dialogs-for-remote-actions/)

**What changed:** Step-by-step wizards replaced with dialogs for Unenroll device, Retire, and the Managed Google Play account and work profile actions. Functionality unchanged.

**So what for MobiControl Windows:** None. Continued UI modernisation, the same pattern Miradore has been running since September.

### Scalefusion

Release of 30 Nov: Dashboard v68.10.0, Windows Deployer v4.1.2.0, Linux agent v5.4.0, macOS agent v6.7.12.

#### Secret input parameters for scripts on Windows, macOS and Linux

2 Dec 2026  ·  Windows, macOS, Linux  ·  Windows relevance: high · [Source](https://help.scalefusion.com/docs/scalefusion-november-30th-2026-release-notes)

**What changed:** Scripts can reference parameters using the format %$script.parameterName%, with values entered in the upload wizard rather than written into the script. Values are delivered securely to devices, cannot be viewed by dashboard administrators, and remain protected if a script is inadvertently leaked. This complements existing support for injecting custom properties into scripts and reading script output back into properties.

**So what for MobiControl Windows:** Worth a direct comparison. Running scripts on Windows endpoints is core UEM functionality, and hardcoded credentials inside those scripts are a recurring audit and penetration-test finding. Separating the secret from the script, and hiding it from console operators, is the correct design and is easy to demonstrate. If MobiControl has no equivalent for its Windows scripts, this is a small, well-scoped gap rather than a strategic one — which usually makes it worth closing.

#### Linux application deployment and new developer APIs

2 Dec 2026  ·  Linux, macOS, iOS  ·  Windows relevance: none · [Source](https://help.scalefusion.com/docs/scalefusion-november-30th-2026-release-notes)

**What changed:** Enterprise application deployment to Linux devices supporting .deb, .rpm and .zst packages. New APIs for custom payload configurations on iOS, macOS and tvOS covering both MDM and DDM payload types, for listing all user and device custom property keys including script bindings, and a v2 endpoint for creating custom properties.

**So what for MobiControl Windows:** No Windows exposure. The Linux application deployment continues the platform-breadth race noted since October, now at four vendors. The custom-property APIs are the more interesting half — exposing property keys and their script bindings is what makes a UEM scriptable by other systems.

### 42Gears

Twelve new documentation pages and twenty changed. The substantial addition is a Shared Device Mode authentication section under SureIdP; the Windows pages that changed are enrollment and policy maintenance.

#### Shared Device Mode sign-in with NFC badge or QR code, plus FIDO2

30 Nov 2026  ·  Android  ·  Windows relevance: none · [Source](https://docs.42gears.com/suremdm/system-settings/system-settings/account-settings/sureidp/shared-device-nfc-qr-auth/nfc-qr-code-authentication)

**What changed:** Six new pages covering Shared Device Mode authentication on shared Android devices. Users identify themselves with an NFC badge or QR code, authenticate against a configured identity provider on first login, then set a six-digit PIN for faster subsequent access, with user-specific profiles and SSO-enabled applications applied automatically. Four combinations are supported: NFC tap or QR scan, each with PIN or a registered FIDO2 security key, including NFC-enabled FIDO2 smart badges. Identity provider options documented are SureIdP itself, Microsoft Entra ID, and PingFederate, with MSAL-based SSO. Where Entra ID is the provider, fast re-authentication covers shift starts, screen unlocks and reboots, and a Forgot PIN reset routes back through Entra for identity verification.

**So what for MobiControl Windows:** Android today, so no immediate Windows parity question — but this is the frontline workflow in healthcare, retail and warehousing, and it is the natural companion to the Windows Shared Device Mode 42Gears shipped in November. Taken together they are assembling a complete shift-worker story: shared device, badge tap, per-user profile, SSO, fast re-auth — with their own identity product underneath and enterprise IdPs supported alongside it. Worth understanding how MobiControl's shared-device and badge-authentication story compares across both platforms, because this is being built as a cross-platform package rather than a Windows feature.

#### Windows enrollment, agent settings and application policy pages revised

4 Dec 2026  ·  Windows  ·  Windows relevance: high · [Source](https://docs.42gears.com/suremdm/windows-jobs-and-profiles/profiles-for-windows/application-policy)

**What changed:** Revisions to the Windows application policy page, Windows agent settings, and all three Windows enrollment settings pages covering Autopilot, Entra-joined and Entra-registered flows. Separately, the SureAccess documentation was reorganised into per-platform guides with a combined macOS and Windows guide, and a page added for installing a SureAccess back-end node.

**So what for MobiControl Windows:** Maintenance rather than new capability, but the SureAccess back-end node page is worth noting — a self-hosted component suggests customers deploying SureAccess at scale or with on-premise requirements, consistent with 42Gears being one of the few competitors with a genuine on-premise offering.

### Microsoft Intune

One release-note section, Apple only. No Windows items and no blog posts in the week after Ignite.

#### Declarative VPP and line-of-business apps in iOS Company Portal

30 Nov 2026  ·  iOS  ·  Windows relevance: none · [Source](https://learn.microsoft.com/en-us/intune/whats-new/#week-of-november-30-2026)

**What changed:** The iOS/iPadOS Company Portal supports apps managed through declarative device management and assigned as Available, covering both volume-purchased and line-of-business apps, provided Company Portal itself is configured as a DDM-managed app.

**So what for MobiControl Windows:** None. Noted only to record that Microsoft shipped nothing for Windows this week; the Ignite announcements covered in the last report are the substance of this period.

### JumpCloud

Two administrative entries.

#### Email template control and PAM Jump Server hardening

3 Dec 2026  ·  Windows, macOS, Linux  ·  Windows relevance: low · [Source](https://jumpcloud.com/support/release-notes-2026#december-3rd-2026)

**What changed:** The Reset Password button can be shown or hidden in password expiration warning, expiration and reset emails, with the accompanying instruction sentence removed when disabled. PAM Jump Server v29 removes password sign-in over SSH to the Jump Server and includes security fixes across Jump Server modules.

**So what for MobiControl Windows:** None. The ability to suppress a reset link in automated emails is a small anti-phishing measure — organisations that train users never to click links in password emails need the vendor's own emails to comply.

### Hexnode

No product releases. Ten blog posts, weighted toward patch operations this week.

#### Patch targeting and third-party catalogue content

4 Dec 2026  ·  Windows, macOS  ·  Windows relevance: low · [Source](https://www.hexnode.com/blogs/which-devices-need-a-patch/)

**What changed:** Posts on determining which devices actually need an available patch, what to look for in a third-party patch catalogue, diagnosing missed macOS updates, asset tag automation for endpoint inventory, custom polygonal geofences, instant debugging in endpoint troubleshooting, Android Enterprise container deactivation, 5G network slicing on iOS, and content containerisation.

**So what for MobiControl Windows:** No product change. The third-party patch catalogue post is the one to note — catalogue breadth for non-Microsoft applications is a recurring evaluation question on Windows, and writing a buyer's guide for it usually precedes competing on it.

### ManageEngine

Nothing published since 27 November. The 128 rows the fetcher reported were an artefact of the source's row window, now fixed.

_No Windows-relevant changes detected this period._

## Cross-platform signals worth knowing

- **Scalefusion:** Shipped a Windows Deployer component at v4.1.2.0 alongside the main Windows MDM agent. — _A separate deployment component suggests provisioning work distinct from ongoing management. Worth watching whether this develops into imaging or bare-metal provisioning, which Ivanti and ManageEngine both offer and MobiControl does not._
- **42Gears:** Added a page for installing a SureAccess back-end node, and reorganised SureAccess documentation into per-platform guides. — _Self-hostable components for their zero-trust access product, consistent with 42Gears being one of the few tracked competitors with a true on-premise deployment. Relevant to deals with data-residency requirements._
- **Iru:** Directory sync now lets administrators decide what happens when a synced user or group already exists, and flags failing provisioning per application. — _Duplicate handling and provisioning failure visibility are unglamorous but they are what makes identity sync trustworthy at scale._

## No change this week

Jamf, Ivanti

## Appendix A. Source status

| Source | Status | Note |
|---|---|---|
| intune-whats-new | ok | 1 new section (Week of 30 Nov), Apple-only content |
| intune-blog | no-change | no posts in the week following Ignite |
| iru-updates | ok | 4 new, all genuinely dated in period |
| hexnode-whats-new | no-change |  |
| hexnode-blog | ok | 10 new posts |
| miradore-releases | ok | 2 new pages, one a known-issue disclosure |
| 42gears-press | no-change |  |
| 42gears-docs | ok | 12 new and 20 changed; the new pages are a Shared Device Mode authentication section and a SureAccess documentation reorganisation |
| jamf-pro-release-notes | no-change | still Jamf Pro 11.34.1 |
| scalefusion-release-notes | ok | 1 new release (30 Nov, Dashboard v68.10.0) |
| scalefusion-product-updates | no-change |  |
| ivanti-quarterly-releases | no-change | expected — Ivanti publishes quarterly and Q4 landed last period |
| jumpcloud-release-notes | ok | 2 new entries |
| manageengine-endpoint-central | ok | Reported 128 new and 128 removed with nothing dated after 27 Nov — the third successive false batch. Root cause found and fixed this week: membership was decided by position in a re-ordered file rather than by date. The source now keeps rows dated within 180 days; re-verified against the live feed, it returns 147 rows and zero new. The repair causes one expected round of removals next run |

## Appendix B. Method

Fourteen sources fetched by the scheduled run on 7 Dec 2026 and compared against the 1 Dec snapshots; all were reachable and none errored. One correction worth recording: the new 42Gears NFC and QR authentication documentation covers shared Android devices, not Windows — their Windows Shared Device Mode, reported on 10 November, is a separate implementation, and the two should not be conflated. ManageEngine's reported batch of 128 new rows was verified as a source artefact rather than vendor activity by checking build numbers and publication dates, and the source was repaired rather than annotated again; nothing from that batch is reported as news. Miradore and Jamf release pages carry no publication dates. As in previous weeks the scheduled run fetched successfully but stopped before its analysis step, so this report was written in-session from that run's preserved diff, with the fetched data unmodified.
