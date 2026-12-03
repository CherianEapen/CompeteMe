# MobiControl Competitor Update — two weeks, 16 Nov to 1 Dec 2026

Coverage: 2026-11-16 – 2026-12-01 · Generated: 2026-12-03

## Executive summary

- AI agent governance became the dominant theme across the field. At Ignite, Microsoft framed agents as "a new class of insider threat actor" and announced Agent 365, which combines Defender, Entra and Intune detection to find agents running in an environment including ones IT never approved, alongside a new Intune software compliance policy in public preview. In the same fortnight Ivanti took its MCP server to general availability, JumpCloud added AI Gateway permissions to custom admin roles, and 42Gears certified SureMDM to ISO/IEC 42001 for AI management systems. Five vendors, two weeks.
- Ivanti is back. The Q4 release finally published after an eight-week gap, so the source does not need re-pointing after all. For Windows it brings 26H2 support in Endpoint Manager and day-zero 26H2 readiness in the Secure Access Client, plus approval-gated device wipe and retire in Neurons for MDM.
- Hexnode shipped Deployment Rings — phased rollout with gate-controlled stages and success criteria — which is the same ring-based rollout concept Intune shipped in September. Two competitors now have it as a named feature; MobiControl assembles the equivalent from groups and schedules.
- Migration tooling continues to appear. Hexnode's Genie AI Discovery is an AI assistant that migrates Mac fleets off third-party MDMs with zero-wipe protections, following 42Gears' Windows CLI enrollment built for the same purpose in October.
- Two data caveats this time, both handled rather than hidden: ManageEngine's feed re-published sixteen months of history in the second week, which looks like 134 new rows but contains nothing newer than 20 November; and because both scheduled runs completed their fetch but not their analysis, this single report covers two weeks rather than one.

## Top signals

| Signal | Vendor | Why it matters | Urgency |
|---|---|---|---|
| Microsoft positions AI agents as an insider threat class and ships detection for unapproved agents | Microsoft Intune | Agent 365 pools Defender, Entra and Intune signals to find agents running in the estate, and a new Intune software compliance policy enters public preview. Microsoft is defining the vocabulary and the control surface for AI on managed endpoints, which sets what customers will ask every UEM vendor for. | Respond |
| Ivanti returns with Windows 11 26H2 support and MCP general availability | Ivanti | Endpoint Manager adds 26H2 support and the Secure Access Client claims day-zero 26H2 readiness. Separately MCP server access moves from tech preview to GA, making Ivanti the first tracked vendor with a generally available governed AI connection to its own operational data. | Watch |
| Hexnode ships Deployment Rings for phased rollout | Hexnode | Gate-controlled stages with success criteria before a company-wide release. Intune shipped deployment plans in September; this makes ring-based rollout a named feature at two competitors and a reasonable RFP line item. | Watch |
| 42Gears certifies SureMDM to ISO/IEC 42001 for AI management systems | 42Gears | An independent BSI audit of AI governance, risk management and human oversight inside the product. In regulated and public-sector procurement an AI governance certificate is the kind of thing that becomes a scored requirement, and 42Gears is first among tracked vendors to hold one. | Watch |
| Approval gates and audit trails arrive for destructive device actions | Ivanti, Jamf | Ivanti's Neurons for MDM now requires approval before a device wipe or retire, after Jamf added an action log for lock, wipe, unmanage and delete in 11.34.0. Accidental or malicious mass wipes are a live risk in shared and frontline fleets. | Watch |

## Vendor detail

### Ivanti

The Q4 2026 release published during the first week, ending the eight-week silence flagged in the last four reports. Twenty-four product blocks; the Windows-relevant and AI items are below.

#### Windows 11 26H2 support in Endpoint Manager and day-zero readiness in Secure Access Client

Windows  ·  Windows relevance: high · [Source](https://www.ivanti.com/releases/2026/q4)

**What changed:** Endpoint Manager adds Windows 11 26H2 support and Ubuntu 26 support. Ivanti Secure Access Client Desktop claims day-zero readiness for Windows 11 26H2 and macOS 27, so customers can upgrade without waiting for client compatibility, alongside standardisation work across Windows and macOS.

**So what for MobiControl Windows:** Completes the 26H2 picture this report has tracked since mid-October: Microsoft shipped the baseline and day-zero settings, Iru declared support, and Ivanti now claims it across both management and secure access. Three vendors have made public 26H2 claims. The open question from the 12 October report is unchanged and now more pressing — MobiControl's 26H2 position needs to be known and stated somewhere a customer can find it.

#### MCP server access reaches general availability

Windows, macOS, Linux  ·  Windows relevance: medium · [Source](https://www.ivanti.com/releases/2026/q4)

**What changed:** MCP moves from tech preview to GA with admin-controlled activation, described as a governed connection between AI experiences and trusted operational information grounded in the Ivanti Neurons System of Record. Two further tech previews accompany it: AI Insights and Recommendations, which surfaces prioritised issues and next steps across devices, vulnerabilities and the software estate without acting automatically; and Conversational AI Reporting, which generates reports through natural language.

**So what for MobiControl Windows:** Ivanti previewed MCP in Q3 and has now shipped it. Combined with JumpCloud's released MCP workflow control in October, the pattern is clear: competitors are exposing their management data and operations to AI clients rather than only building chat into their consoles. The practical implication for SOTI is an API and integration question — whether MobiControl's data and actions are reachable by an AI client at all — more than an AI feature question.

#### Approval required before device wipe or retire, plus enrollment and audit controls

Windows, Android, iOS  ·  Windows relevance: medium · [Source](https://www.ivanti.com/releases/2026/q4)

**What changed:** Neurons for MDM adds Wipe/Retire Protection requiring approval before a device wipe or retire; restriction of device registration by OS platform; audit logs for device enroll and unenroll within a Space; and device OS type as a filter in Device Cleanup settings. Phased rollout of Android in-house apps is also included.

**So what for MobiControl Windows:** Worth a direct check. A four-eyes gate on wipe and retire is a control that security reviewers ask about and that is awkward to retrofit. Jamf shipped the audit-trail half of this in 11.34.0 a fortnight earlier. For shared and frontline Windows fleets, where a mistaken mass wipe is operationally catastrophic, this is a credible RFP line. 42Gears' Four Eyes Framework has existed in its documentation for some time, so MobiControl may be the outlier if it has no equivalent.

#### Patch and remediation: AI-prioritised deployment status, stage-then-activate patch groups

Windows  ·  Windows relevance: medium · [Source](https://www.ivanti.com/releases/2026/q4)

**What changed:** Autonomous Patch Management surfaces AI-generated insights naming the top three patch deployment statuses prioritised by impact, in tech preview. Predictive Remediation adds stage-then-activate control in Patch Groups, ownership-aware visibility and sharing, business criticality auto-imported from three more scanners normalised to a 1-5 scale, and scope-aware access control.

**So what for MobiControl Windows:** Continues the patch-intelligence thread running through Ivanti, ManageEngine and Scalefusion since September. The specific idea worth borrowing is stage-then-activate: preparing a patch group without committing it, which is the same safety instinct as deployment rings and approval gates. Three different capabilities in this fortnight all point at reducing the blast radius of an administrative action.

#### Velocity rugged platform: project recovery and offline forms

Android, Windows  ·  Windows relevance: medium · [Source](https://www.ivanti.com/releases/2026/q4)

**What changed:** The Velocity Console can import a Velocity deployment file (.wldep) to recover from loss of a full Console Project, and screen rotation settings are enhanced. Velocity Forms adds store-and-forward, so forms can be downloaded to a device, completed without a network connection, and transmitted once the device reconnects and authenticates.

**So what for MobiControl Windows:** Relevant because it shows where Ivanti's rugged investment went after Avalanche reached end of life in September 2025. Velocity continues to receive functional work, and offline store-and-forward forms is a genuine warehouse and field-service capability. Ivanti has not abandoned rugged; it has consolidated it.

### Microsoft Intune

Ignite dominated. Two blog posts and a set of additions to the already-published service release 2611; no new weekly section in the second week.

#### Agent 365 and Intune software compliance policy announced at Ignite

18 Nov 2026  ·  Windows, macOS  ·  Windows relevance: high · [Source](https://techcommunity.microsoft.com/t5/microsoft-intune-blog/what-s-new-in-microsoft-intune-at-microsoft-ignite/ba-p/4556120)

**What changed:** Microsoft frames agents as "a new class of insider threat actor" and positions AI governance as practical controls over agent access, execution environments and company resources. Microsoft Agent 365 brings together detection from Defender, Entra and Intune to identify agents running in an environment, including those IT has not approved. A new Intune software compliance policy enters public preview.

**So what for MobiControl Windows:** This is the one to form a position on. Microsoft has moved in three months from a preview Defender setting, to a named AI agent inspection control, to an entire product for discovering unapproved agents — and it has set the framing that agents are an insider threat requiring discovery and boundaries. Customers will bring that framing to SOTI. The answer need not be a feature; "here is what MobiControl does and does not do about AI agents on managed Windows devices" is a legitimate answer, but the absence of one is not.

#### Remote Help diagnostics sharing and Edge work-file controls on Windows

16 Nov 2026  ·  Windows  ·  Windows relevance: high · [Source](https://learn.microsoft.com/en-us/intune/whats-new/#week-of-november-16-2026-service-release-2611)

**What changed:** Remote Help supports sharing device diagnostics during attended Windows sessions: after the end user consents, helpdesk agents can review system details and resource usage. Separately, Windows app protection policy can restrict where Microsoft Edge for Business saves downloaded work files, with a new Allowed data destinations setting naming OneDrive for Business. The settings catalog also gained refreshed Edge and Chrome administrative templates and Cloud PC device reset settings including AllowAuthenticatedUserReset.

**So what for MobiControl Windows:** Diagnostics-during-remote-session is the practical one: seeing system details and resource usage without a separate collection step shortens support calls, and consent-gated sharing is the right design. Worth comparing against what SOTI Remote Control surfaces alongside the session. The Edge download destination control is narrower but shows app protection policy reaching into where work files land on Windows.

#### Intune's journey to faster device management

18 Nov 2026  ·  Windows  ·  Windows relevance: medium · [Source](https://techcommunity.microsoft.com/t5/microsoft-intune-blog/intune-s-journey-to-faster-device-management/ba-p/4556089)

**What changed:** A consolidated statement of the responsiveness work: reducing waits during device setup, getting apps and policy changes to devices with fewer delays, and making results visible in the console faster. Microsoft frames responsiveness as two parts — how quickly a change reaches the device, and how quickly the result becomes visible.

**So what for MobiControl Windows:** Microsoft has now packaged the push-versus-poll changes this report tracked individually since September into a single marketing narrative. That matters because it turns a series of incremental changes into a comparison axis competitors will be measured on. SOTI should be able to state MobiControl's position on both halves — delivery latency and reporting latency — in a sentence.

### Hexnode

Three features on the What's new page, the first since the October batch, plus twenty blog posts across the fortnight. The rugged thread noted in the 10 November report continues.

#### Deployment Rings for phased rollout

6 Nov 2026  ·  Windows, macOS, Android  ·  Windows relevance: high · [Source](https://www.hexnode.com/forums/topic/deployment-rings/)

**What changed:** Automates phased device rollouts using gate-controlled stages and success criteria, to catch issues before a company-wide release.

**So what for MobiControl Windows:** Direct comparison. Intune shipped deployment plans in September with rings, timing control and Multiple Admin Approval; Hexnode has now shipped the concept too. MobiControl can achieve staged rollout through groups and schedules, but a named rings feature with success criteria and gates is both easier to demonstrate and easier to score in an RFP. This is the second time in three months a rollout-safety concept has appeared at two competitors at once.

#### Genie AI Discovery for migrating Mac fleets off third-party MDMs

30 Oct 2026  ·  macOS  ·  Windows relevance: none · [Source](https://www.hexnode.com/forums/topic/genie-ai-discovery/)

**What changed:** An AI setup assistant that automates migrating Mac fleets from third-party MDMs, with built-in zero-wipe data protections.

**So what for MobiControl Windows:** No Windows exposure today, but note the pattern: this is the third migration-from-incumbent tool in two months, after 42Gears' Windows CLI enrollment and Hexnode's own side-by-side migration playbook. Competitors are investing in the mechanics of displacement, and using AI to lower its difficulty. If a Windows equivalent appears, it belongs in the respond column.

#### Asset Management, and continued rugged and competitive content

19 Nov 2026  ·  Windows, macOS, Android  ·  Windows relevance: medium · [Source](https://www.hexnode.com/blogs/introducing-asset-management-in-hexnode-uem/)

**What changed:** A centralised IT inventory system tracking hardware lifecycles, equipment checkouts and QR-based audits. Blog coverage over the fortnight included lost rugged devices and choosing between remote lock, Lost Mode and wipe; top Microsoft Endpoint Manager alternatives; planning XDR agent updates alongside tamper protection; supporting multiple endpoints simultaneously with Remote View; secure PIN printing on ChromeOS; and a set of 2027 prediction pieces.

**So what for MobiControl Windows:** Asset lifecycle and checkout tracking is adjacent to UEM rather than core to it, and it is the kind of capability that wins a consolidation argument. The lost-rugged-device piece continues the rugged content push flagged on 10 November — three consecutive fortnights of rugged material. The Microsoft Endpoint Manager alternatives post shows where they are hunting for displacement traffic.

### 42Gears

First press release in months, and continued revision of the Windows Shared Device Mode and SureAccess pages shipped in early November.

#### ISO/IEC 42001:2023 certification for AI management systems

12 Nov 2026  ·  Windows, macOS, Android, iOS  ·  Windows relevance: medium · [Source](https://www.42gears.com/press-releases/42gears-achieves-iso-iec-42001-2023-certification-for-artificial-intelligence-management-systems/)

**What changed:** 42Gears announced certification to ISO/IEC 42001:2023, the international standard for Artificial Intelligence Management Systems, following an independent audit by the British Standards Institution. The company describes it as validating AI governance, risk management and human oversight frameworks within SureMDM.

**So what for MobiControl Windows:** A procurement play rather than a product one, and a well-timed one. As every vendor ships AI features, the buyer's question shifts from what the AI does to how it is governed, and a third-party certificate answers that on a form. In regulated, public-sector and European deals this can become a scored requirement. Worth finding out whether SOTI holds or is pursuing ISO/IEC 42001, because the gap is easier to close now than after it appears in an RFP.

#### Windows Shared Device Mode and SureAccess documentation revised again

23 Nov 2026  ·  Windows  ·  Windows relevance: high · [Source](https://docs.42gears.com/suremdm/windows-desktop/windows-desktop-manage/shared-device-mode/sdm-profile-creation)

**What changed:** The SDM profile creation page and the Windows SureAccess profile page were both revised, and the Windows Server static jobs page changed. A new SureIdP OS Login page also appeared under a reorganised system-settings path.

**So what for MobiControl Windows:** Shared Device Mode for Windows, reported in detail on 10 November, remains under active revision three weeks after launch — consistent with a feature in live rollout rather than a documentation drop. The strategic read is unchanged and still the most directly competitive item of the quarter: shared Windows device management gated on 42Gears' own identity product.

### JumpCloud

Seven entries across the fortnight. Steady platform work plus one more step in agent governance.

#### AI Gateway access in custom admin roles

30 Nov 2026  ·  Windows, macOS, Linux  ·  Windows relevance: medium · [Source](https://jumpcloud.com/support/release-notes-2026#november-30th-2026)

**What changed:** AI Gateway access can be granted through a custom admin role. Under Agent Management, administrators are given View for read-only access or Full Access for those who manage MCP servers and authorized AI clients. Public preview.

**So what for MobiControl Windows:** Administrative permissions for who may manage MCP servers and AI clients is a small feature with a large implication: JumpCloud now treats AI infrastructure as a managed object with its own RBAC. That is the natural consequence of October's MCP workflow control, and it is the operational shape this capability takes once it is real.

#### App Catalog expansion for Windows and macOS

23 Nov 2026  ·  Windows, macOS  ·  Windows relevance: medium · [Source](https://jumpcloud.com/support/release-notes-2026#november-23rd-2026)

**What changed:** Two batches of catalogue additions covering roughly fifty applications. The Windows list includes .NET Desktop Runtime 8 and 9, ASP.NET Core Runtime 9, ChatGPT (Unified), WireGuard, TeamViewer, TigerVNC, TightVNC, Foxit PDF Editor, Bloomberg Terminal, Beyond Compare, Everything and LucidLink.

**So what for MobiControl Windows:** Catalogue breadth is a quiet but real evaluation criterion — administrators check whether their line-of-business applications are already packaged. Note ChatGPT appearing as a catalogue application on Windows, the same pattern seen at Iru in October: AI assistants are now ordinary managed software, which is the other half of the agent governance story.

#### Separate enforcement for major and minor macOS updates; unified Apple Restrictions policy

20 Nov 2026  ·  macOS, iOS  ·  Windows relevance: none · [Source](https://jumpcloud.com/support/release-notes-2026#november-20th-2026)

**What changed:** The declarative Automatic macOS Updates policy allows independent enforcement, grace periods and local enforcement times for major OS upgrades versus minor OS updates, so minor updates can continue to be enforced while a major upgrade is delayed. A unified Apple Restrictions policy consolidates macOS and iOS/iPadOS controls across system settings, privacy, biometrics, iCloud and Apple Intelligence into one policy.

**So what for MobiControl Windows:** The major-versus-minor split is the transferable idea and applies directly to Windows: feature updates and quality updates carry very different risk, and customers want to hold one while enforcing the other. ManageEngine made the same distinction with its dedicated Feature Pack workflow in September.

### Miradore

Two releases, and signs of recovery from the Apple declarative management problem disclosed in October.

#### Patch management for macOS 27, and a new Android enrollment API endpoint

macOS, Android  ·  Windows relevance: none · [Source](https://www.miradore.com/knowledge/releases/)

**What changed:** Patch management support for Macs running macOS 27 or later, with OS updates installed by a configured deadline. Also a notification service address change, an Android wallpaper fix, a new API v2 endpoint for enrolling fully managed Android devices, and an Android file deployment wizard update.

**So what for MobiControl Windows:** Worth noting as a correction to the competitive picture. Miradore disclosed in October that Apple's removal of legacy MDM update commands had affected its OS update management; it has now shipped macOS 27 patch support. The gap identified then is closing, so the competitive line about Miradore missing the declarative migration should be retired or restated carefully.

### Scalefusion

No release notes in either week. One blog post formally launching a capability that appeared in the 23 October release.

#### OneIdP Cloud RADIUS launched publicly

30 Nov 2026  ·  Windows, macOS, Android, iOS  ·  Windows relevance: medium · [Source](https://blog.scalefusion.com/introducing-scalefusion-oneidp-cloud-radius/)

**What changed:** The marketing launch of OneIdP Cloud RADIUS, framed around the identity problem in network authentication: shared Wi-Fi credentials give identical access to employees, contractors and people who left the organisation months ago, and VPN credentials managed separately from identity create the same gap.

**So what for MobiControl Windows:** The capability was covered in the 2 November report; this is the positioning. The argument they have chosen — that network access should be tied to identity rather than to a shared secret — is a good one and will be used in competitive conversations. Relevant to any MobiControl customer still distributing Wi-Fi profiles with static credentials to Windows fleets.

### Iru

Thirteen genuine updates across the fortnight, with the centre of gravity firmly on identity and macOS. One Windows item.

#### New Windows Auto Apps; identity expansion and an AI governance focus

18 Nov 2026  ·  Windows, macOS  ·  Windows relevance: medium · [Source](https://www.iru.com/updates/2026/11/18/new-windows-auto-apps)

**What changed:** Additional Windows Auto Apps added to the catalogue. Workforce Identity gained inbound SCIM 2.0 user and group provisioning from any compliant identity provider plus Google Workspace group sync, and single sign-on pre-configuration templates for 303 applications. The 27 November weekly roundup is titled AI Governance and Essential Eight.

**So what for MobiControl Windows:** Iru's Windows cadence has slowed markedly — one catalogue update across two weeks, against Windows agent or feature releases in five of the eight weeks before. Its investment has moved to Workforce Identity. The Essential Eight reference is worth noting: aligning to a named national security framework, as Microsoft did with STIG in October, is becoming a standard way to make compliance claims concrete.

### ManageEngine

Eleven genuine rows in the first week, all fixes and small enhancements. The second week's 134 rows are a feed artefact, explained in source status.

#### Security fixes, replication reliability and application elevation

19 Nov 2026  ·  Windows  ·  Windows relevance: medium · [Source](https://www.manageengine.com/products/desktop-central/hotfix-readme.html)

**What changed:** Emergency NGINX security fixes applied; Tomcat upgraded to 9.0.123; Distribution Server replication failures caused by TLS errors and HTTP 401 responses fixed; application elevation corrected where policy matching depended on environment-variable-based folder path rules; Active Directory authentication improved for domains using a custom LDAPS port; user logon history mapping accuracy fixed; an Allow Intranet Sites option added to Web Filter; and the Summary Server now notifies administrators when a new service pack is available.

**So what for MobiControl Windows:** No competitive capability, but two useful observations. The application elevation defect sits in the same privilege-management area that Intune and 42Gears have both been building out, and shows the complexity of getting path-based elevation rules right. The emergency NGINX patching is a reminder that on-premise UEM products carry the customer's web-stack patching burden too — an argument that cuts both ways in on-prem versus cloud discussions.

### Jamf

Jamf Pro 11.34.1, a security maintenance release.

#### Security fix for request validation

macOS  ·  Windows relevance: none · [Source](https://learn.jamf.com/r/en-US/jamf-pro-release-notes-11.34.1/Resolved_Issues)

**What changed:** Fixed a security issue caused by problems with request validation.

**So what for MobiControl Windows:** None.

## Cross-platform signals worth knowing

- **Ivanti:** Unified Endpoint Management added Linux support, described as a customer-requested platform expansion supporting patch management initiatives. — _Fourth vendor to add or extend Linux management this autumn after Hexnode patch management, Scalefusion SUSE support and remote control, and ManageEngine's Linux patch fixes. Linux coverage is becoming a standard mixed-fleet checklist item._
- **Ivanti:** ITSM packaging was restructured to support a progression from core service and asset management to full enterprise service management, and from manual operations to agentic AI-driven and autonomous workflows. — _Vendors are starting to encode an AI maturity path into commercial packaging, not just into features. Expect tiering that charges for autonomy._
- **Iru:** Workforce Identity now accepts inbound SCIM 2.0 provisioning from any compliant identity provider and offers SSO templates for 303 applications. — _Iru is building an identity product alongside its device management, the same move as 42Gears with SureIdP and JumpCloud from the opposite direction. Identity and device management continue to converge from both sides._
- **Microsoft Intune:** The settings catalog gained Cloud PC device reset settings including AllowAuthenticatedUserReset, controlling refresh or full reset for authenticated users. — _Self-service device reset for Cloud PCs is the virtual-desktop counterpart to the re-provisioning speed competition seen in physical shared-device management._

## Appendix A. Source status

| Source | Status | Note |
|---|---|---|
| intune-whats-new | ok | Week 1: service release 2611 edited with several Windows additions. Week 2: no change |
| intune-blog | ok | 2 new posts in week 1, both Ignite-related; none in week 2 |
| iru-updates | ok | 16 reported new across both weeks, 13 genuinely dated in period after filtering re-presented items |
| hexnode-whats-new | ok | 3 new features in week 1 (dated 13 Oct to 6 Nov, published in a batch), none in week 2 |
| hexnode-blog | ok | 20 new posts across the fortnight — the filter removal on 12 Nov is working as intended; this volume was previously invisible |
| miradore-releases | ok | 1 new release page each week |
| 42gears-press | ok | 1 new press release, the first since tracking began |
| 42gears-docs | ok | 4 new and 16 changed in week 1; 1 new and 3 changed in week 2 |
| jamf-pro-release-notes | ok | moved to Jamf Pro 11.34.1 in week 1; no change in week 2 |
| scalefusion-release-notes | no-change | no release notes in either week — the longest Scalefusion gap since tracking began |
| scalefusion-product-updates | ok | 1 new post in week 2 |
| ivanti-quarterly-releases | ok | Q4 2026 published, 24 product blocks. This resolves the eight-week gap flagged since 12 October; the source does NOT need re-pointing and should stay as is |
| jumpcloud-release-notes | ok | 5 new entries in week 1, 2 in week 2 |
| manageengine-endpoint-central | ok | Week 1: 11 genuine rows. Week 2: 134 reported new and 134 removed, but the batch spans builds 11.4.2526 to 11.5.2627.73 with dates from 28 Jul 2025 to 20 Nov 2026 and contains nothing dated after 20 Nov — the feed re-published its history rather than adding content. Nothing from week 2 is reported as news |

## Appendix B. Method

This report covers two weeks, 16 November to 1 December 2026, combining two scheduled runs. Both fired late — Wednesday 25 November and Tuesday 1 December rather than their Mondays — because the machine was unavailable at the scheduled time, and both completed their fetch but stopped before their analysis step, so neither produced a report at the time. This report was written in-session from the two preserved diffs, with the fetched data unmodified. All fourteen sources were reachable in both runs and none errored. Three data caveats. ManageEngine's second-week batch of 134 rows is a feed re-population covering sixteen months of history, verified by build number and publication date, and contributes nothing to this period. Iru's feed continues to re-present previously reported items, which were filtered out by publication date. Ivanti's Q4 page carries no publication dates, so its items are dated only to the quarter. Hexnode's twenty blog posts in a fortnight reflect the filter removal made on 12 November; prior reports that described Hexnode weeks as marketing-only may have under-covered that source.
