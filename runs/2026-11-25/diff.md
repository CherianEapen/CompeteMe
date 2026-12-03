# Competitor watch — fetch diff 2026-11-25

Period: 2026-11-16 → 2026-11-25. Sources marked *baseline* have no previous snapshot and list only items dated within the last 14 days (or the newest undated items). Full item text is in diff.json.

## Summary

| Source | Vendor | Status | New | Changed | Note |
|---|---|---|---|---|---|
| intune-whats-new | Microsoft Intune | ok | 0 | 1 | 6 items |
| intune-blog | Microsoft Intune | ok | 2 | 0 | 20 items; 2 removed |
| iru-updates | Iru | ok | 14 | 0 | 50 items; 14 removed |
| hexnode-whats-new | Hexnode | ok | 3 | 0 | 28 items |
| hexnode-blog | Hexnode | ok | 10 | 0 | 10 items; 10 removed |
| miradore-releases | Miradore | ok | 1 | 0 | 376 items |
| 42gears-press | 42Gears | ok | 1 | 0 | 104 items |
| 42gears-docs | 42Gears | ok | 4 | 16 | 970 items; 1 removed |
| jamf-pro-release-notes | Jamf | ok | 2 | 0 | 2 items; v11.34.1; 14 removed |
| scalefusion-release-notes | Scalefusion | no-change | 0 | 0 | 31 items |
| scalefusion-product-updates | Scalefusion | no-change | 0 | 0 | 10 items |
| ivanti-quarterly-releases | Ivanti | ok | 24 | 0 | 51 items; 40 removed |
| jumpcloud-release-notes | JumpCloud | ok | 5 | 0 | 12 items; 5 removed |
| manageengine-endpoint-central | ManageEngine | ok | 11 | 0 | 399 items; 11 removed |

## Microsoft Intune

### intune-whats-new — ok

Kind: html-sections · Source: https://learn.microsoft.com/en-us/intune/whats-new/

#### Changed (1)

- **Week of November 16, 2026 (Service release 2611)** — <https://learn.microsoft.com/en-us/intune/whats-new/#week-of-november-16-2026-service-release-2611> — Windows: high
  Added:
  + Microsoft Intune Suite
  + Share device diagnostics during Remote Help sessions on Windows
  + Microsoft Intune Remote Help now supports sharing device diagnostics during attended Windows sessions. After the Sharer (end user) consents, helpdesk agents can review system details and resource usage to troubleshoot faster. End users can view the shared data and stop sharing at any time. Declining the request doesn't end the Remote Help session, so assistance can continue without sharing diagno…
  + For more information, see Use diagnostic data reports in attended Windows sessions.
  + Keep work files in OneDrive for Business with Edge for Business on Windows
  + Microsoft Intune now supports controlling where Microsoft Edge for Business saves downloaded work files on Windows. In your Windows app protection policy, set Send org data to to Selected apps and select OneDrive for Business as the allowed destination. Downloads from the Edge work profile go to OneDrive for Business instead of the local disk. This capability requires Microsoft Edge version 158 o…
  + The new setting is:
  + Allowed data destinations: Select OneDrive for Business to allow work-file downloads to OneDrive for Business.
  + For more information, see Data transfer app protection policy settings for Windows.
  + New and updated settings for Windows in the settings catalog
  + Microsoft Intune now includes updated Microsoft Edge and Google Chrome administrative templates and new Cloud PC device reset settings in the Windows settings catalog. You can configure these policies in a Windows settings catalog profile.
  + The Microsoft Edge template refresh includes these new settings:
  + Microsoft Edge 154: AutofillSettings
  + Microsoft Edge 156: Control Remix availability (RemixAvailability), available for devices and users
  + Microsoft Edge 157: AllHttpAuthSchemesAllowedForProxies
  + Microsoft Edge 157: BlueprintGWAAvailability
  + Microsoft Edge 157: CloudManagementEnrollmentToken
  + Microsoft Edge 155 updates existing policy text without adding settings. The Google Chrome templates are updated to version 153.0.8010.53.
  + The CloudPCDevice policy area includes two device-scoped reset settings:
  + AllowAuthenticatedUserReset controls refresh or full reset for authenticated users.
  + AllowAnyUserReset controls refresh or full reset without requiring authentication.
  + For more information, see Microsoft Edge policies, Create a policy using settings catalog, and CloudPCDevice Policy CSP.
  + Windows, subject to each setting's supported device and OS applicability
  + Manage Windows Server devices with Microsoft Intune (Insider preview)
  + Important
  + Windows Server management in Microsoft Intune is for testing and evaluation in nonproduction environments only. Microsoft doesn't support production use of Windows Server management in Intune.
  + Microsoft Intune now includes management for eligible Windows Server Insider preview builds. Use familiar Intune workflows to manage Windows Server devices alongside Windows devices.
  + Note
  + Only Windows Server Insider preview builds can be enrolled in Microsoft Intune. Server enrollment is not supported in production Intune environments.
  + Windows Server management in Intune and the Windows Insider Program are available through opt-in. Follow the linked registration and download instructions, then register and sign in before downloading a build.
  + This is prerelease software. Windows Server Insider Preview builds may be substantially modified before they are commercially released. These builds are for testing purposes only, and not for production use. Microsoft is not obligated to provide any support services for this preview software.
  + This preview includes persistent physical servers and virtual machines (VMs) running Desktop Experience, including persistent single-session hosts. Server Core, multisession, ephemeral, and nonpersistent hosts aren't included.
  + Before enabling server enrollment, review existing Windows policy and app assignments. Use dedicated server pilot groups and assignment filters to separate servers from Windows devices.
  + Server enrollment is blocked by default. To opt in, allow server devices in your enrollment restrictions profile. For details, see Blocking server devices.
  + On enrolled pilot servers, you can:
  + Apply supported device configuration and endpoint security policies, including settings catalog policies, custom configuration profiles, and administrative templates.
  + Evaluate supported compliance policies and use device compliance with Microsoft Entra Conditional Access.
  + Deploy and monitor Win32 apps.
  + Configure supported Windows Update ring settings.
  + View device inventory and policy, app, and compliance status.
  + … 9 more added lines

### intune-blog — ok

Kind: rss · Source: https://techcommunity.microsoft.com/t5/s/gxcuf89792/rss/board?board.id=MicrosoftIntuneBlog

#### New (2)

- **Intune’s journey to faster device management** — 2026-11-18 — <https://techcommunity.microsoft.com/t5/microsoft-intune-blog/intune-s-journey-to-faster-device-management/ba-p/4574234> — Windows: medium
  > A new employee’s first morning should be about getting started, not waiting for their laptop to complete management tasks. Every day after that, apps and policy changes should reach the device with fewer unnecessary delays. IT needs timely information coming back to see what completed and where to focus next.
  > Responsiveness has two parts: how quickly a change reaches the device and how quickly the result becomes visible in Microsoft Intune. Recent improvements address both, from initial provisioning to everyday management and troubleshooting.
  > Reduce the wait during device setup
  > Newly enrolled devices check in more frequently to pick up configuration, and compliance policies, along with other assignments before settling into their normal cadence.
  > Before, finishing enrollment could still leave a device waiting for dynamic group membership processing before the right apps and policies became available. With enrollment time grouping, Intune can establish that targeting during enrollment, helping newly enrolled devices receive their assigned apps and policies sooner. By removing that intermediate wait, newly enrolled devices can get to work quickly on Windows, Apple and Android platforms.
  > But responsiveness continues beyond the initial device provisioning. Previously, reaching the desktop could leave remaining assignments waiting for another routine check. Now, completing the Enrollment Status Page or Windows Autopilot device preparation prompts an immediate check for remaining r…

- **What’s new in Microsoft Intune at Microsoft Ignite** — 2026-11-18 — <https://techcommunity.microsoft.com/t5/microsoft-intune-blog/what-s-new-in-microsoft-intune-at-microsoft-ignite/ba-p/4570003> — Windows: medium
  > The IT teams today are under pressure. As employees adopt AI tools and build their own agents to elevate productivity, IT must secure and govern where AI runs, what it can access, and what it can do. At the same time, AI-driven vulnerabilities expose security gaps at a rate that could outpace the best Security and IT teams. The challenge is no longer just enabling AI safely; it’s closing those gaps across a growing digital estate fast enough to stay ahead.
  > This week at Microsoft Ignite, we are unveiling new Microsoft Intune capabilities to help IT meet those challenges head-on. From securing the environments where AI runs to reducing exposure across the digital estate, these capabilities give administrators new ways to simplify management while protecting company data.
  > Govern agent access and set execution boundaries
  > AI is changing the physics of cybersecurity: agents are becoming a new class of insider threat actor. Attacks are becoming autonomous, and existing security gaps are amplified at machine speed. For IT, that means turning AI governance goals into practical controls for agent access, execution environments, and company resources.
  > Securing AI starts with visibility into the agents running in your environment, including those IT hasn’t approved. Microsoft Agent 365 brings together detection capabilities from Microsoft Defender, Microsoft Entra, and Intune to help identify those agents. With Intune's new software compliance policy, available in public preview, IT can…

## Iru

### iru-updates — ok

Kind: rss · Source: https://www.iru.com/updates/rss.xml

#### New (14)

- **What's New in Iru \| November 20th** — 2026-11-20 — <https://www.iru.com/updates/2026/11/20/whats-new-in-iru> — Windows: none
  > Highlights we cover this week in What's New in Iru:

- **Inbound SCIM, Google Workspace Group Sync, and More** — 2026-11-19 — <https://www.iru.com/updates/2026/11/19/inbound-scim-google-workspace-group-sync/> — Windows: none
  > Workforce Identity now takes users and groups from any identity provider (IdP) that supports System for Cross-domain Identity Management (SCIM) 2.0 and syncs groups from Google Workspace. Log entries are more informative, and managing authentication policies is easier, too.

- **New Windows Auto Apps** — 2026-11-18 — <https://www.iru.com/updates/2026/11/18/windows-auto-apps> — Windows: high
  > New Windows Auto Apps have been added to the catalog and are now available for all Iru Endpoint customers.

- **New macOS Auto App: Antigravity IDE** — 2026-11-18 — <https://www.iru.com/updates/2026/11/18/macos-auto-app-antigravity-ide> — Windows: none
  > A new Auto App, Antigravity IDE, has been added to the catalog and is now available for all customers.

- **New macOS Auto App: balenaEtcher** — 2026-11-18 — <https://www.iru.com/updates/2026/11/18/macos-auto-app-balenaetcher> — Windows: none
  > A new Auto App, balenaEtcher, has been added to the catalog and is now available for all customers.

- **New macOS Auto App: Cinema 4D 2026** — 2026-11-18 — <https://www.iru.com/updates/2026/11/18/macos-auto-app-cinema-4d-2026> — Windows: none
  > A new Auto App, Cinema 4D 2026, has been added to the catalog and is now available for all customers.

- **New macOS Auto App: Kiro** — 2026-11-18 — <https://www.iru.com/updates/2026/11/18/macos-auto-app-kiro> — Windows: none
  > A new Auto App, Kiro, has been added to the catalog and is now available for all customers.

- **New macOS Auto App: Parsec** — 2026-11-18 — <https://www.iru.com/updates/2026/11/18/macos-auto-app-parsec> — Windows: none
  > A new Auto App, Parsec, has been added to the catalog and is now available for all customers.

- **New macOS Auto App: Setapp** — 2026-11-18 — <https://www.iru.com/updates/2026/11/18/macos-auto-app-setapp> — Windows: none
  > A new Auto App, Setapp, has been added to the catalog and is now available for all customers.

- **New macOS Auto App: Superwhisper** — 2026-11-18 — <https://www.iru.com/updates/2026/11/18/macos-auto-app-superwhisper> — Windows: none
  > A new Auto App, Superwhisper, has been added to the catalog and is now available for all customers.

- **Iru Agent for Mac Release 5.2.9 (5403)** — 2026-11-17 — <https://www.iru.com/updates/2026/11/17/iru-agent-for-mac-release-5.2.9-5403> — Windows: none
  > We’ve released Iru Agent for Mac 5.2.9 (5403). This update will roll out to all tenants over the coming days.

- **What’s New in Iru \| November 13th** — 2026-11-13 — <https://www.iru.com/updates/2026/11/13/whats-new-in-iru> — Windows: none
  > Highlights we cover this week in What's New in Iru:

- **Deploy Apple declarations with Custom Declarations** — 2026-11-12 — <https://www.iru.com/updates/2026/11/12/deploy-apple-declarations-with-custom-declarations> — Windows: none
  > Use Apple declarative device management (DDM) configurations right away, even before there’s a dedicated Library Item for them. Paste or upload your declaration JSON in the new Custom Declarations Library Item, and Iru checks each declaration against Apple’s schemas as you type, flagging issues on the exact line. If a built-in Library Item already covers what you’re configuring, Iru points you to it. Once the item is assigned, you see the status of every declaration on every device, with Apple’s error text when one fails. Available for macOS, iOS, iPadOS, tvOS, and visionOS.

- **Iru Agent for Windows Endpoint Agent 1.26.15** — 2026-11-11 — <https://www.iru.com/updates/2026/11/11/windows-endpoint-agent-1-26-15> — Windows: high
  > We've released Iru Agent for Windows Endpoint Agent 1.26.15

## Hexnode

### hexnode-whats-new — ok

Kind: next-data · Source: https://www.hexnode.com/whats-new/

#### New (3)

- **Deployment Rings** — 2026-11-06 — <https://www.hexnode.com/forums/topic/introducing-deployment-rings-for-automations/> — Windows: none
  > Automates phased device rollouts using gate-controlled stages and success criteria to catch issues before a company-wide release.
  > Badge: New Feature

- **Genie AI Discovery** — 2026-10-30 — <https://www.hexnode.com/forums/topic/macos-migration-with-genie-ai-discovery/> — Windows: none
  > An AI setup assistant that automates migrating Mac fleets from third-party MDMs with built-in zero-wipe data protections.
  > Badge: New Feature
  > Platforms: macOS

- **Assets Management** — 2026-10-13 — <https://www.hexnode.com/forums/topic/asset-management/> — Windows: none
  > A centralized IT inventory system to track hardware lifecycles, manage equipment checkouts, and conduct QR-based audits.
  > Badge: New Feature

### hexnode-blog — ok

Kind: rss · Source: https://www.hexnode.com/blogs/feed/

#### New (10)

- **Lost rugged devices: Choosing remote lock, Lost Mode, or wipe** — 2026-11-24 — <https://www.hexnode.com/blogs/lost-rugged-device-response/> — Windows: none
  > Why Do Lost Rugged Devices Create a Unique Incident Response Dilemma for IT?
  > Misplaced rugged endpoints require a tiered lost rugged device response rather than a binary lock-or-wipe reaction because they are high-value shared assets operating in dynamic field environments. Treating every missing unit as stolen triggers unnecessary factory resets and downtime, whereas passive monitoring leaves corporate sessions vulnerable.
  > In frontline environments—warehouses, logistics fleets, retail floors, and field service—rugged handhelds and tablets rotate across multiple shifts. Workers frequently leave shared devices on loading docks, in delivery vehicles, or at customer sites. Shared ownership creates accountability gaps that delay incident reporting.
  > Factory-resetting a temporarily misplaced, high-value enterprise rugged device protects local storage, but wipes offline configurations and requires extensive manual re-provisioning once the unit is found. Conversely, under-reacting leaves corporate apps, cached inventory, and session tokens exposed.
  > What Are the Business Risks of Choosing the Wrong Recovery Action on a Lost Rugged Device?
  > Misjudging a lost rugged device response exposes organizations to two costly extremes: severe operational downtime from premature data destruction, or preventable data breaches from delayed containment.
  > A premature full wipe carries immediate operational penalties. Wiping a misplaced unit strips device configurations, offline workflows, and Wi-Fi/VP…

- **5 Reasons Why You Need Unified Endpoint Management in 2026** — 2026-11-24 — <https://www.hexnode.com/blogs/why-use-uem-solutions/> — Windows: high
  > IT teams are managing more devices across more locations than ever before. Organizations supporting hybrid work need to manage endpoints across office and remote locations.
  > What is unified endpoint management?
  > Unified endpoint management (UEM) is a software platform that helps IT teams enroll, configure, secure, monitor, and manage various endpoints from a centralized console.
  > Whether you are supporting remote employees, on-field technicians, or frontline workers, a modern management strategy is essential. Here are five reasons why a UEM solution is critical for your organization in 2026.
  > 1. Centralized device and platform management
  > Electronic devices like laptops, tablets, and rugged scanners power daily business operations. However, managing diverse operating systems across multiple locations can be a logistical challenge.
  > UEM platforms streamline this process by providing a single console for all endpoint management tasks. IT admins can automate deployments through zero-touch enrollment methods and pre-approved provisioning.
  > Key management capabilities include:
  > Centralized application installation, removal, and automated patching.
  > Location tracking and geofencing for on-field devices.
  > Kiosk lockdown functionalities to restrict devices to specific apps or websites.
  > Advanced remote troubleshooting, such as Hexnode’s Live Terminal for Windows, which allows admins to run commands securely from the cloud.
  > 2. Advanced endpoint security and threat response
  > Device and data secur…

- **Designing MSP user roles around technician responsibilities** — 2026-11-24 — <https://www.hexnode.com/blogs/msp-technician-role-design/> — Windows: none
  > Why Do Flat Technician Permissions Fail Growing MSPs?
  > Flat technician permissions fail growing Managed Service Providers (MSPs) because blanket administrative access scales risk exponentially with every new client tenant and staff hire. Without structured MSP technician role design, every engineer inherits unrestricted visibility and modification rights across all customer environments, turning routine ticket resolution into a multi-tenant liability.
  > For many MSP owners and IT service managers, flat permissions start as a practical shortcut. During rapid client onboarding or high-volume SLA crunches, assigning default “Super Admin” privileges unblocks ticket queues immediately without forcing leads to configure granular access policies upfront.
  > As client portfolios expand, however, undifferentiated access creates immediate operational friction across service tiers:
  > L1 helpdesk technicians gain unrestricted access to destructive endpoint actions, global configuration profiles, and unrelated client portals.
  > L2 and L3 escalation engineers must navigate cluttered, unsegmented tenant lists, slowing down incident response and increasing the chance of applying policy changes to the wrong customer.
  > Billing and administrative staff receive unnecessary technical control over production endpoints simply to view license counts and subscription usage.
  > What Happens When MSP User Roles and Permissions Are Over-Provisioned?
  > Multi-tenant privilege creep occurs when MSP staff gradually accumu…

- **Top Microsoft Endpoint Manager alternatives to use in 2026** — 2026-11-23 — <https://www.hexnode.com/blogs/top-microsoft-endpoint-manager-alternatives-to-use/> — Windows: medium
  > Microsoft Endpoint Manager alternatives give organizations more options for managing diverse enterprise device environments. Although Microsoft Intune provides cloud-based endpoint management, it may not address every organization’s operational requirements. Businesses must consider platform compatibility, application management, security controls, and deployment flexibility.
  > Microsoft formerly used the Microsoft Endpoint Manager name for its endpoint management portfolio. It now uses Microsoft Intune for cloud-based endpoint management and Microsoft Configuration Manager for traditional endpoint management. Configuration Manager supports internet-based management through its Cloud Management Gateway. It also integrates with Intune through co-management and tenant attach. The Intune admin center supports selected management functions for connected Configuration Manager devices.
  > The right alternative depends on your existing infrastructure, device fleet, and management priorities.
  > What Should You Look for in Microsoft Endpoint Manager Alternatives?
  > Before choosing among Microsoft Endpoint Manager alternatives, prioritize operating system support, enrollment methods, application management, security controls, remote access, deployment options, and licensing.
  > Evaluation factor
  > What organizations should check
  > Operating system support
  > Supported platforms, OS versions, device types, and feature availability per platform.
  > Device enrollment
  > Automated provisioning, zero-touch enrollm…

- **Testing Contextual MFA requirements for higher-risk actions in Hexnode IdP** — 2026-11-20 — <https://www.hexnode.com/blogs/contextual-mfa-testing/> — Windows: none
  > Why Do Static MFA Policies Fail During High-Risk Actions?
  > Static, login-only multi-factor authentication (MFA) verifies user identity solely at the start of a session, leaving active sessions exposed if session tokens are subsequently hijacked or leaving privileged workflows vulnerable if attackers establish new sessions using compromised credentials. Once an initial token is issued, static policies fail to re-evaluate risk when users initiate privileged or sensitive operations.
  > This architectural limitation forces IAM and IT administrators into an operational trade-off. Enforcing blanket MFA prompts on every routine sign-in creates MFA fatigue, conditioning employees to reflexively approve fraudulent push notifications during credential-stuffing attacks. Conversely, trusting an initial single sign-on (SSO) token across an entire workday allows attackers with a stolen session cookie to access sensitive workflows unchallenged.
  > To eliminate that blind spot, administrators configure step-up MFA rules triggered by changes in user, device, or network context. Yet writing a conditional rule does not guarantee enforcement under pressure. Without rigorous contextual MFA testing, teams frequently miss conflicting policy precedence, overly broad exclusion groups, or undetected endpoint posture changes—allowing high-risk actions to execute without secondary verification.
  > What Happens When Contextual MFA Rules Are Deployed Without Testing?
  > Deploying unverified contextual MFA policies cr…

- **Supporting multiple endpoints simultaneously with Hexnode Remote View** — 2026-11-20 — <https://www.hexnode.com/blogs/concurrent-remote-support-sessions/> — Windows: medium
  > Why does troubleshooting one endpoint at a time slow down IT support?
  > Troubleshooting one endpoint at a time slows IT support because technicians must finish or disconnect active remote sessions before addressing other devices, extending employee downtime and delaying incident resolution.
  > Consider an IT technician handling overlapping requests—several remote employees reporting the same application crash after a software update, alongside a macOS connectivity issue and a frontline mobile device failing to access corporate resources. When a remote support tool permits only one active session, each endpoint must be investigated sequentially, forcing the technician to repeat diagnostic steps before identifying whether the issues share a common cause.
  > As endpoint inventories expand across Windows, macOS, and mobile platforms, sequential troubleshooting becomes difficult to scale and creates several operational bottlenecks:
  > Growing helpdesk backlogs: New support requests accumulate while technicians work through active sessions one by one.
  > Repeated context switching: Disconnecting and reconnecting to devices interrupts troubleshooting workflows and increases technician workload.
  > Prolonged employee and frontline downtime: Users remain unable to access critical applications while awaiting support, stalling operations across remote offices, retail stores, or warehouses.
  > Limited device comparison: Technicians cannot immediately inspect multiple affected endpoints in parallel or compa…

- **Planning XDR agent updates and tamper protection together** — 2026-11-20 — <https://www.hexnode.com/blogs/xdr-agent-maintenance/> — Windows: medium
  > Why Do XDR Agent Updates and Tamper Protection Conflict?
  > Endpoint self-defense controls cannot distinguish legitimate XDR agent maintenance from malicious defense evasion. Consequently, tamper protection blocks agent updates unless upgrades carry explicit cryptographic authorization. During uncoordinated rollouts, anti-tamper mechanisms misidentify standard upgrade routines as active attacks. This immediately blocks the file and service modifications required to deploy updated sensor builds.
  > OS-native self-defense mechanisms continuously guard core agent components. Windows leverages kernel-mode drivers and Protected Process Light (PPL), while macOS utilizes user-space System Extensions via the Endpoint Security framework. Externally initiated upgrades immediately trigger endpoint self-defense mechanisms. These controls flag binary replacements, daemon or service restarts, and protected configuration or registry edits as tampering. These defenses then immediately halt or roll back the installation.
  > This creates an operational dilemma for Security Admins and CISOs:
  > Disabling tamper protection globally during maintenance windows opens an exploitable gap for adversaries who actively monitor for disabled defenses.
  > Enforcing rigid self-defense locks without coordinated update rules stalls sensor upgrades across Windows and macOS fleets, leaving endpoints stuck on outdated builds.
  > What Happens When XDR Agent Updates and Anti-Tamper Controls Are Misaligned?
  > Managing XDR sensor upda…

- **Retiring outdated operational documents with Hexnode’s Remove File action** — 2026-11-20 — <https://www.hexnode.com/blogs/outdated-endpoint-document-removal/> — Windows: none
  > The Hidden Risk of Obsolete Files on Managed Devices
  > For IT and endpoint administrators managing distributed fleets, maintaining strict file hygiene is a critical operational challenge. Specifically, leaving deprecated price lists, service manuals, or legacy SOPs on frontline rugged devices creates immediate operational chaos. Consequently, accessing superseded documentation disrupts workflows, causes incorrect billing, and creates inconsistent service delivery across locations.
  > Furthermore, in rapidly changing environments, relying on manual, localized file updates is physically impossible. For instance, IT teams cannot dispatch technicians to every endpoint across hundreds of sites just to delete old files. Ultimately, this manual approach scales poorly and leaves distributed workforces relying on inaccurate data. Therefore, without systematic outdated endpoint document removal, organizations face mounting administrative overhead and fragmented device consistency.
  > Why Unmanaged Operational Documents Lead to Compliance Nightmares
  > Beyond administrative friction, leaving unmanaged files on corporate devices introduces severe business and regulatory risks. When frontline employees execute tasks based on deprecated safety or privacy protocols, the organization rapidly falls out of compliance. In heavily regulated sectors like healthcare, finance, or manufacturing, acting on an outdated data handling manual or legacy safety checklist can trigger immediate audit failures. Establi…

- **Secure PIN printing on ChromeOS: Requirements and configuration with Hexnode** — 2026-11-20 — <https://www.hexnode.com/blogs/chromeos-secure-printing/> — Windows: medium
  > Why is secure PIN printing necessary on shared ChromeOS devices?
  > Secure PIN printing on ChromeOS prevents confidential documents from being released at shared printers until the user enters a PIN. This reduces the risk of sensitive information being exposed through unattended print jobs.
  > Consider an employee printing confidential financial records from a managed Chromebook to a shared department printer. If distracted before picking it up, anyone passing the tray can read or remove the pages—a risk shared across schools, clinics, and enterprises.
  > ChromeOS secure printing addresses this exposure by holding print jobs on compatible printers until the user authenticates with a PIN at the device.
  > However, enforcing this protection requires more than enabling a policy. IT administrators must verify supported ChromeOS versions, printer capabilities, connection protocols, and administrative configurations.
  > What are the security and operational risks of printing without PIN protection?
  > For IT teams managing distributed ChromeOS environments, inconsistent printing configurations introduce additional challenges:
  > Unsecured print output: Users submit sensitive documents without enabling available security controls.
  > Tray exposure: Payroll files, financial summaries, and client records left unattended violate privacy mandates like HIPAA, GDPR, or FERPA.
  > Configuration drift: Departments configure printers independently, leading to unpatched firmware or disparate security levels.
  > Administra…

- **Introducing Asset Management in Hexnode UEM: Track Hardware from Checkout to Repair** — 2026-11-19 — <https://www.hexnode.com/blogs/it-asset-management-hexnode-uem/> — Windows: medium
  > Managing organizational hardware goes beyond maintaining an inventory. IT teams need to track asset assignments, monitor maintenance, verify physical locations, and manage equipment throughout its lifecycle.
  > Hexnode’s new Asset Management add-on brings inventory tracking, asset assignments, maintenance scheduling, and physical audits into a centralized system within Hexnode UEM. Integrated with managed endpoints and user directories, it provides visibility into organizational hardware, from individual devices and peripherals to bulk inventory and asset bundles.
  > What’s New: Centralized IT Hardware Asset Management in Hexnode
  > Hexnode’s Asset Management module introduces a comprehensive IT Asset Management (ITAM) system for tracking and managing organizational hardware throughout its lifecycle.
  > The module supports four asset categories:
  > Trackable Assets: Serialized hardware with individual records and lifecycle tracking.
  > Detected Assets: Peripherals automatically discovered and logged through managed endpoint telemetry, including connected mice, USB printers, and Bluetooth devices.
  > Pool Assets: Bulk inventory, such as standard keyboards and mice, managed through quantity-based checkouts.
  > Asset Kits: Assignable hardware bundles created using specific assets or asset-type templates.
  > A centralized dashboard displays asset availability, assignments, repairs, pool units, and bundles. Administrators can also review recent activities, warranty alerts, asset status distributions, and a…

## Miradore

### miradore-releases — ok

Kind: link-list · Source: https://www.miradore.com/knowledge/releases/

#### New (1)

- **Patch installation on macOS 27 and later, notification service address change, Android wallpaper change fix, easy access to Customer Success Manager contact details in the MSP Portal** — <https://www.miradore.com/knowledge/releases/patch-installation-on-macos-27-and-later-notification-service-address-change-android-wallpaper-change-fix-easy-access-to-customer-success-manager-contact-details-in-the-msp-portal/> — Windows: medium
  > In this article
  > Toggle
  > Patch installation on macOS 27 and later
  > We introduced patch management support for Mac devices running macOS 27 or later. Patch installation settings work the same as for earlier macOS versions, but OS updates are installed by a configured deadline. The devices must be supervised and DDM must be enabled for them. For more information, see Mac patch management.
  > Notification service address change
  > We changed the address from where wake-up requests to managed Windows and Mac devices are sent from mdnotificationservice.azurewebsites.net to notificationservice.miradore.com. To ensure that device management is uninterrupted, create a firewall opening for notificationservice.miradore.com. For more information, see Firewall openings needed to manage devices with Miradore.
  > Android wallpaper change fix
  > We fixed an issue where initiating the changing of the wallpaper on Android devices via the Set wallpaper action and the Wallpaper configuration profile was possible on devices enrolled with a work profile (Fully managed with work profile, Work profile). This option was incorrectly offered and deployment failed. With the fix, the wallpaper can only be changed on devices enrolled as Fully managed. For more information on changing the wallpaper on managed Android devices, see Set or change wallpaper on Android devices.
  > Easy access to Customer Success Manager contact details in the MSP Portal
  > You can now easily access your Customer Success Manager's contact details…

## 42Gears

### 42gears-press — ok

Kind: link-list · Source: https://www.42gears.com/press-releases

#### New (1)

- **42Gears Achieves ISO/IEC 42001:2023 Certification for Artificial Intelligence Management Systems** — 2026-11-12 — <https://www.42gears.com/press-releases/42gears-achieves-iso-iec-420012023-certification-for-artificial-intelligence-management-systems/> — Windows: medium
  > 42Gears Achieves ISO/IEC 42001:2023 Certification for Artificial Intelligence Management Systems
  > Independent audit by BSI validates 42Gears' AI governance, risk management, and human oversight frameworks within its flagship SureMDM platform.
  > BENGALURU, India — November 12, 2026 - 42Gears, a global leader in Unified Endpoint Management (UEM), today announced that it has achieved certification to ISO/IEC 42001:2023, the international standard for Artificial Intelligence Management Systems (AIMS). Following a rigorous independent audit conducted by the British Standards Institution (BSI), 42Gears is now recognized for establishing, implementing, maintaining, and continually improving structured governance across its AI-enabled enterprise capabilities.
  > The certification covers 42Gears' role as a producer, provider, and user of AI systems integrated within its flagship SureMDM platform. This includes the utilization of third-party large language models (LLMs) to deliver AI-powered unified endpoint management services across key global sectors - including Banking & Financial Services, Healthcare & Life Sciences, Industrial & Supply Chain Operations, and Consumer & Commercial Services.
  > Achieving ISO/IEC 42001:2023 demonstrates that 42Gears embeds accountability, transparency, and human oversight across the AI lifecycle, while establishing robust governance frameworks for the responsible development, deployment, and use of AI technologies, including the adoption and use of Large Lan…

### 42gears-docs — ok

Kind: sitemap · Source: https://docs.42gears.com/suremdm/sitemap.xml

#### New (3 shown of 4)

- **pingfederate as external identity provider** — 2026-11-24 — <https://docs.42gears.com/suremdm/system-settings/system-settings/system-settings/account-settings/sureidp/identity-providers/external-identity-providers/microsoft-entra-id/pingfederate-as-external-identity-provider> — Windows: none
  > PingFederate as an External Identity Provider
  > Integrating PingFederate as an External Identity Provider (IdP) in SureIdP enables organizations to authenticate users across their existing PingFederate-connected identity repositories, directories, databases, and upstream authentication sources.
  > This integration allows administrators to:
  > Authenticate users through PingFederate during Shared Device Mode (SDM) sign-in.
  > Automatically create and synchronize user accounts in SureIdP using Just-in-Time (JIT) provisioning.
  > Enforce SureIdP Authentication Policies and enable Application Single Sign-On (SSO).
  > Prerequisites
  > Before configuring PingFederate in SureIdP, ensure the following requirements are met:
  > Verified Domain in SureIdP: Your organization's custom email domain must be added and verified under Settings → Account Settings → Identity & Access Management → SureIdP → Domains before enabling JIT provisioning.
  > PingFederate Environment Requirements:
  > Administrator access to the PingFederate Admin Console.
  > A reachable HTTPS PingFederate runtime server URL secured with a valid TLS certificate.
  > Part 1: Configure PingFederate
  > Complete the following steps in your PingFederate Admin Console to set up directory authentication and create the OAuth/OIDC client required by SureIdP.
  > (The steps below illustrate a standard LDAP/Active Directory setup using an HTML Form IdP Adapter, though any PingFederate-supported data store or authentication source can be used.)
  > Step 1.1: Configure the Direct…

- **os login with sureidp authentication** — 2026-11-20 — <https://docs.42gears.com/suremdm/system-settings/system-settings/system-settings/account-settings/sureidp/os-login-with-sureidp-authentication> — Windows: medium
  > Configure OS Login profile
  > The OS Login payload empowers IT administrators to customize the operating system login experience and enforce granular access control on devices enrolled with SureMDM Agent.
  > These settings allow administrators to enforce secure login via SureIdP, manage offline credential expiry, enable user account takeover, define platform login screen branding, device-to-user binding and apply conditional access based on location, Wi‑Fi SSID, IP, time, or compliance status.
  > Applicable on Windows, macOS and Linux platforms.
  > Steps to Configure OS Login Profile
  > On the SureMDM Web Console, navigate to: Profiles > Windows / macOS / Linux > Add > OS Login > Configure.
  > Enter a Profile Name and click Add.
  > In the Configure OS Login screen, configure the required options under the available accordions.
  > 3.1 SureIdP Configuration
  > SettingDescription
  > Enable OS login using SureIdP
  > Enforce OS login through SureIdP credentials by enabling this option. If a SureIdP Account is not present on the device, the user will see an "Add SureIdP User" button. Click the "Add SureIdP User" button. Log in using your SureIdP user credentials.
  > Schedule for Offline Password Expiry (days)
  > Set the duration after which credentials will expire when the device is offline. Users must reset their credentials upon reconnecting to SureIdP if their offline password has expired.
  > Note: Even if credentials expire while the device is offline, users can still log in until the device reconnects to the network.…

- **pingfederate sso with shared device mode** — 2026-11-24 — <https://docs.42gears.com/suremdm/system-settings/system-settings/system-settings/account-settings/sureidp/pingfederate-sso-with-shared-device-mode> — Windows: none
  > PingFederate SSO with Shared Device Mode
  > Overview
  > Shared Device Mode (SDM) enables multiple employees to securely use the same Android device across shifts while maintaining individual user authentication and session isolation.
  > For organizations using PingFederate as their Identity Provider (IdP), this solution extends the shared-device experience to enterprise applications that are already federated with PingFederate. Users can authenticate to the shared device using NFC badges, QR codes, or FIDO2 credentials and seamlessly access their assigned applications using their existing corporate identities.
  > This approach allows organizations to retain their existing PingFederate and application federation setup while providing a consistent, seamless Single Sign-On (SSO) experience across shared Android devices, without requiring direct application federation with SureIdP.
  > Use Cases
  > SureIdP supports two deployment models for Application SSO with PingFederate in Shared Device Mode. Choose the model that aligns with your organization's federation architecture:
  > Application SSO with Federation in SureIdP
  > Use this approach if your organization is willing to federate target applications directly with SureIdP using standard federation protocols (SAML 2.0 or OIDC).
  > How it works: PingFederate acts as the upstream External Identity Provider for user authentication, while SureIdP manages the authentication policy and access flow for the applications.
  > High-level setup:
  > Configure PingFederate a…

#### Changed (9 shown of 16)

- **entra sso** — lastmod 2026-11-11 → 2026-11-19 — <https://docs.42gears.com/suremdm/integrations/integration-guides/sso/entra-sso> — Windows: none
  (changed; no line-level detail)

- **profile windows** — lastmod 2026-11-11 → 2026-11-23 — <https://docs.42gears.com/suremdm/integrations/integration-guides/sureaccess/sureaccess-profile-configuration/profile-windows> — Windows: high
  Added:
  + The SureAccess payload in SureMDM combines Zero Trust Network Access (ZTNA) and Web & Data Protection within a single profile for macOS and Windows 11 devices.
  + SureAccess (ZTNA): Provides users with secure access to tunneled resources through the SureAccess tunnel.
  + Web & Data Protection: Enables website filtering by category, blocking of specific URLs, and enforcement of Domain-Based and Application-Based Data Protection policies.
  + note
  + Web Content Filtering, Blocked URLs, and DLP policies operate independently of ZTNA. A SureAccess connection is not required for these protections to take effect
  + Web Protection and Data Protection settings in SureAccess are supported on devices running the following minimum agent versions.
  + PlatformMinimum Agent Version
  + Windows
  + 2.7.0 or later
  + macOS
  + 3.0.9 or later
  + Previously configured within the VPN Configuration payload, SureAccess is now available as a standalone payload in SureMDM. This decoupled architecture separates network tunneling from endpoint security into two independent sections within the same profile:
  + SureAccess Configuration (ZTNA): Manages secure tunnel access and routing rules, including CIDR and FQDN configurations.
  + Web & Data Protection: Enforces category-based Web Content Filtering, Blocked URLs, Domain-Based upload control, and Application-Based DLP policies.
  + The SureAccess payload provides administrators with the flexibility to configure VPN Configuration and Web & Data Protections independently or together, depending on their requirements. Administrators can configure either one of these options or enable both within the same profile.
  + Flexible Deployment Models
  + Depending on your organization's requirements, you can deploy the SureAccess payload using any of the following configurations:
  + Deployment ScenarioVPN ConfigurationWeb & Data ProtectionBehavior on Endpoint
  + Web & Data Protection Only
  + Disabled
  + Enabled
  + Enforces the configured Web & Data Protection controls.
  + SureAccess (VPN Configuration)
  + Enforces the configured SureAccess (VPN Configuration) controls.
  + SureAccess (VPN Configuration) + Web & Data Protection
  + Enforces the configured controls for both SureAccess (VPN Configuration) and Web & Data Protection.
  + Important for Windows: A VPN Configuration payload and a SureAccess payload cannot coexist within the same profile. If both are configured, please ensure to remove the conflicting payload before proceeding.
  + Select the IP ranges (CIDR blocks) that should be accessed through SureAccess. DNS Resolutions are skipped for this IP range and are accessible over IP addresses only. The CIDR list will be populated based on the configuration added in the SureAccess Configuration tab in Account Settings.
  + Select the FQDNs that will be routed through the SureAccess tunnel. The FQDN list will be populated based on the configuration added in the SureAccess Configuration tab in Account Settings.
  + 4. Conf…
  Removed:
  - Use this guide to configure SureAccess in SureMDM for macOS and Windows devices. You can configure the VPN connection, control website access, block specific URLs, and manage data uploads through Dom…
  - Web Protection and Data Protection settings in SureAccess are supported on devices running the following minimum agent versions. Ensure that the installed agent meets or exceeds the specified version…
  - Windows: Agent version 2.6.3 or later
  - macOS: Agent version 3.0.9 or later
  - Important for Windows: A profile containing a VPN Configuration payload cannot also be configured with the SureAccess payload. Remove the conflicting payload before proceeding, if required.
  - Select the IP ranges (CIDR blocks) that should be accessed through SureAccess. DNS Resolutions are skipped for this IP range and are accessible over IP addresses only.
  - Select the FQDNs that will be routed through the SureAccess tunnel.
  - 4. Configure Web & Data Protection
  - Expand Web & Data Protection in the SureAccess payload.
  - Enable Enable Protection Policies.
  - … 36 more removed lines

- **link abm** — lastmod 2026-11-06 → 2026-11-16 — <https://docs.42gears.com/suremdm/ios-device/ios-device-manage/enroll-ios-devices/enrollment-methods-types/apple-business-manager/link-abm> — Windows: none
  (changed; no line-level detail)

- **link abm** — lastmod 2026-11-06 → 2026-11-16 — <https://docs.42gears.com/suremdm/mac-os-device/mac-os-manage/mac-os-enrollment/apple-business-manager-macos/link-abm> — Windows: none
  (changed; no line-level detail)

- **sureidp** — lastmod 2026-09-16 → 2026-11-24 — <https://docs.42gears.com/suremdm/system-settings/system-settings/account-settings/sureidp/> — Windows: none
  Added:
  + Introduction to SureIdP
  + SureIdP is an in-house Identity Provider (IdP) solution integrated within the SureMDM platform. As enterprises increasingly demand flexibility, security, and seamless authentication, SureIdP offers a robust solution for in-house identity management. This solution enhances control over authentication processes and improves the experience for both administrators and end-users by offering tighter in…
  + With SureIdP, administrators can easily create a directory by defining a domain and adding users either manually or by bulk-importing them through a .csv file. This enables the seamless onboarding of multiple users simultaneously.
  + Once users are set up, SureIdP plays a critical role during the device enrollment process. When users attempt to enroll their devices, SureIdP authenticates their credentials, ensuring that only authorized users complete the enrollment. Furthermore, the enrolled device is automatically linked to the authenticated user, streamlining and securing user-device associations.
  + SureIdP is offered as an add-on to the Premium and Enterprise packages.
  + Follow the links below for detailed instructions on each aspect of SureIdP:
  + Configuring SureIdP Directory
  + Enroll Devices with SureIdP Authentication
  + OS Login with SureIdP Authentication

- **microsoft entra id** — lastmod 2026-09-24 → 2026-11-20 — <https://docs.42gears.com/suremdm/system-settings/system-settings/account-settings/sureidp/identity-providers/external-identity-providers/microsoft-entra-id/> — Windows: none
  (changed; no line-level detail)

- **shared device nfc qr auth** — lastmod 2026-09-18 → 2026-11-20 — <https://docs.42gears.com/suremdm/system-settings/system-settings/account-settings/sureidp/shared-device-nfc-qr-auth> — Windows: none
  (changed; no line-level detail)

- **sdm profile creation** — lastmod 2026-11-12 → 2026-11-19 — <https://docs.42gears.com/suremdm/windows-desktop/windows-desktop-manage/shared-device-mode/sdm-profile-creation> — Windows: high
  Added:
  + Available Payloads
  Removed:
  - Payload Scope Distribution Matrix

- **static jobs** — lastmod 2026-06-29 → 2026-11-19 — <https://docs.42gears.com/suremdm/windows-server-jobs-and-profiles/jobs-for-windows-server/windows-static-jobs/static-jobs> — Windows: high
  Added:
  + Static Jobs for Windows Server
  + Using static jobs in SureMDM, you are able to create and deploy individual or multiple tasks and deploy them to either specific devices or a group of devices. To create Windows Server jobs, you can navigate to the following path: SureMDM Console > Jobs > New Job > Windows Server.
  + Available Static Jobs
  + JobDescription
  + Install Application
  + Remotely install or upgrade applications on enrolled devices.
  + File Transfer
  + Transfer files to enrolled devices from the SureMDM console.
  + BitLocker Management
  + Manage drive encryption, recovery key rotation, and decryption on Windows Server devices.
  + Run Script
  + Execute customized scripts on enrolled devices remotely.
  + Execute Program
  + Remotely initiate execution of files on enrolled devices.
  + Device Actions
  + Execute device management actions such as Reboot, Shut Down, and Lock.
  + Text Message
  + Send text or broadcast messages to enrolled devices remotely.
  + Alert Message
  + Transmit emergency notifications with personalized images or videos to enrolled devices.
  + Composite Job
  + Deploy a combination of multiple job types with a single click.
  + Proxy Settings
  + Configure proxy settings on enrolled devices remotely.
  + SureMDM Agent Upgrade
  + Upgrade the SureMDM Agent on enrolled devices without user interaction.
  + Compliance Job
  + Identify device risks and take proactive actions when compliance rules are violated.
  + App Uninstall
  + Remotely uninstall applications from enrolled devices.
  + User Account Management
  + Add, delete, modify, and manage user accounts on Windows Server devices remotely.
  + Causal Job
  + Deploy a combination of jobs or profiles with custom properties in a single click.
  + Deploy Google Chrome
  + Silently install Google Chrome on managed Windows Server devices.
  + SureMDM Agent Settings
  + Configure SureMDM Agent settings on enrolled devices remotely.
  + SureMDM LAPS
  + Automate and manage local administrator passwords on Windows Server devices.

## Jamf

### jamf-pro-release-notes — ok

Kind: jamf-khub · Source: https://learn.jamf.com

#### New (2)

- **New Features and Enhancements > Resolved Issues — Jamf Pro 11.34.1** — <https://learn.jamf.com/r/en-US/jamf-pro-release-notes-11.34.1/Resolved_Issues> — Windows: none
  > Jamf Pro Server: Security Issues
  > Jamf provides the CVE-ID for security issues with high or critical severity when possible.
  > [PI-2780] Fixed: A security issue caused by issues with request validation.
  > [PI-2881] Fixed: A security issue caused by issues with input handling.
  > [PI250021] Fixed: A vulnerability in a third-party library (CVE-2026-111751).
  > [PI250022] Fixed: A vulnerability in a third-party library (CVE-2026-111752).
  > Jamf Pro Server
  > [PI-2789] Fixed: After upgrading from Jamf Pro 11.33.0 to 11.34.0, managed software updates plans created before the upgrade may stop progressing and continue to display their last known state, preventing new plans from being scoped to affected devices.
  > [PI-3034] Fixed: Mobile devices intermittently lose their reported supervision status, causing scoped profiles and apps to be removed until the next inventory update restores them.

- **New Features and Enhancements > Additional Information — Jamf Pro 11.34.1** — <https://learn.jamf.com/r/en-US/jamf-pro-release-notes-11.34.1/Additional_Information> — Windows: none
  > For information on new features and other resolved issues, use the version picker at the top of the page to view previous Jamf Pro release notes.

## Scalefusion

### scalefusion-release-notes — no-change

Kind: d360-index · Source: https://help.scalefusion.com/docs/latest-release-notes-year-{year}

No new or changed items.

### scalefusion-product-updates — no-change

Kind: rss · Source: https://blog.scalefusion.com/category/product-updates/feed/

No new or changed items.

## Ivanti

### ivanti-quarterly-releases — ok

Kind: html-blocks · Source: https://www.ivanti.com/releases

#### New (24)

- **GA — MCP (Model Context Protocol) Server access (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > Expands customer access to MCP through admin-controlled activation. Grounded in the Ivanti Neurons System of Record, MCP provides a governed connection between AI experiences and trusted operational information across the platform, enabling more contextual, relevant, and actionable AI interactions. Customers entitled to the Ivanti Neurons Platform can now enable read-only MCP Server access to begin securely exploring trusted operational data with AI and see MCP Server in action.

- **Tech Preview — AI Insights & Recommendations (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: medium
  > AI Insights & Recommendations uses trusted operational data from the Ivanti Neurons System of Record to surface prioritized issues and recommended next steps across devices, vulnerabilities, the software estate, and other operational areas. The initial experience helps administrators focus on what matters most but does not automatically execute recommended actions.
  > AI Insights & Reccomendations: Prioritize IT and Security Rsks with AI Insights and Recommendations

- **Tech Preview — Conversational AI Reporting (Tier 2) (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > Create reports through natural-language interactions and generate reporting outputs directly through a conversational experience. Powered by trusted operational data from the Ivanti Neurons Platform System of Record, Conversational AI Reporting reduces manual report creation and simplifies access to operational insights.
  > AI Reporting: Turn IT and Security Data Into Actionable AI Reporting

- **Autonomous Patch Management (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: medium
  > Get straight to what matters most—AI-generated insights surface your top three patch deployment statuses, prioritized by impact, so you can act fast instead of digging through dense data (currently in tech preview).

- **Digital Experience Management (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > Improved governance of Bot ownership and and secure collaboration among shared Bots
  > Enhanced variable outputs for orchestration, APIs enables more sophisticated automation and cleaner integrations
  > AI JavaScripts enable increased reusability, accelerate developments, and improve automation consistency

- **Predictive Remediation (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > A tighter remediation loop with stage-then-activate control in Patch Groups, plus ownership-aware visibility and sharing. Smarter, lower-effort prioritization as business criticality auto-imports from three more scanners, normalized to 1–5 with a Medium default. And a more enterprise-ready platform: scope-aware access control, honest scope messaging, sortable grids, and architecture built to scale.

- **Unified Endpoint Management (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > Linux support delivers on customer requested expansion of platform coverage, and supports patch management initiatives
  > Foundational work on End User Workspace lays groundwork for delivering new workspace capabilities through a unified experience
  > Enhancements for security, governance and enterprise readiness: Enables administrative delegation, supports supports security and enterprise governance requirements, and assists customers migrating from on-premises environments
  > Updates to auditing capabilities for improved compliance, traceability, and operational governance
  > Apple Warranty connector increases visibility into hardware lifecycle and warranty status
  > Chip-to-Cloud bulk enrollment significantly reduces deployment effort and improves adoption of remote management capabilities
  > Non-Persistent VDI support improves management of virtual desktop environments, keeps reporting accurate, and provides a stronger migration path from on-premises solutions

- **Mobile Device Management (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: medium
  > Administration/Platform:
  > Wipe/Retire Protection – approval before device wipe/retire
  > Restricting device registration by OS platform
  > Audit logs for device enroll/unenroll within a Space
  > Device OS type as a filter criteria in Device Cleanup Settings.
  > Phased rollout of Android in-house apps, allowing more control over deployment to a large number of devices.
  > Improved tracking and reporting of DDM app management status across devices
  > Apple:
  > Apple OS 27 ongoing rollout of features
  > Lockdown Mode status enables fleetwide reporting on device lockdowns
  > Enhanced logging feature speeding device logs export to Apple Care
  > iOS/macOS 27 admin control over Safari privacy defaults across device fleet
  > MacOS app control to prevent unauthorized applications running on your macOS fleet
  > New Safari minimum version check for BYOD device enrollment
  > Android:
  > Simplify device provisioning with support for self-signed certificates in Ivanti Go
  > Protect sensitive information with notification redaction on locked devices' screen
  > Avoid user disruption with safe updates for in-house applications
  > Gain visibility into eSIM management status to enforce carrier policies
  > Accelerate shared kiosk sign-in with alternate username for LDAP Users
  > Maintain uninterrupted kiosk experiences during configuration changes
  > Strengthen security with automatic device lock outside trusted networks
  > Reduce downtime with battery health insights for Unitech devices

- **Application Control & Privilege Management (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > Scope-based app controls improves administrative security, governance, and alignment with enterprise access controls, including:
  > Cloud asset information
  > Additional device ownership, lifecycle, and classification data
  > Expanded support relationship context
  > Improved onboarding through global tenant orchestration
  > Insight & Recommendations
  > AI Reporting Agent
  > Patch Insights
  > AI Diagnostics Agent

- **Endpoint Manager (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: medium
  > Support for Ubuntu 26
  > Windows 11 26H2 support

- **Endpoint Manager Mobile (EPMM) (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: medium
  > Administration/Platform:
  > VPP v2 support
  > Apple:
  > Visibility to device component health for iOS/iPadOS 27
  > New device details reported status for iOS/macOS 27
  > Android:
  > Tunnel VPN integration into Mobile@Work client

- **Advanced Mobility Capabilities (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > Secure Productivity Apps
  > Email+ for Android: Font type selection gives users more control when composing emails. External sender highlighting helps users identify messages originating outside their organization. Android 17 support and bug fixes
  > Email+ for iOS: Apple platform compatibility updates, including iOS 27 support; Persistent token support to reduce re-enrollment prompts; and a New administrator configuration option for Secure HTML Mode.
  > Sentry
  > Security enhancements
  > TLS 1.3 support
  > Migration to Oracle Linux 9.7
  > Support for Microsoft Hyper-V 2025
  > Access
  > Support for One Ivanti login across MDM and Neurons platform
  > Microsoft Entra External Authentication Methods support to provide customers conditional access for Entra ID within the Ivanti platform.

- **Patch Content Catalog (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > New products and major versions are added to the patch content catalog regularly and your input helps shape what's next. Submit and vote on priorities in Aha! to guide our roadmap.

- **Risk-based Vulnerability Management (RBVM)/Application Security Posture Management (ASPM) (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > We've strengthened risk data with CVE-level findings from Cortex Xpanse and richer CMDB context from ITSM, so you get fewer false signals and more accurate prioritization. Analysts spend less time on repetitive configuration thanks to bulk column and group selection in Playbook. And SLA management gets sharper with visibility into newly-overdue findings, not just the ones already 30+ days late, so you can catch problems before they escalate.

- **Packaging (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > New packaging for Ivanti’s ITSM product and solution family supports your critical journey from core service and asset management to full enterprise service management as well as your evolution from manual service management operations to agentic AI-driven workflows and fully autonomous operations. The previous packaging structure that included standalone products, various bundling options, and solution packages, is now streamlined into two solutions delivered on the Ivanti Neurons Platform:
  > Ivanti ITSM — Delivers all core IT service and asset management capabilities, plus AI Analyst Assist for ITSM, Asset Discovery, and Discovery from the Ivanti Neurons Platform.
  > Ivanti ITSM Premium — Extends the portfolio with intelligent automation, Agentic AI for self-service, and support for a range of Enterprise Service Management workflows, including HR, Facilities, and others.
  > These solutions interoperate flawlessly with Ivanti’s Autonomous Endpoint Management solution, providing a clear path to intelligent, autonomous operations built on authoritative data.

- **Agentic AI (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > This release brings the AI Self-Service Agent to general availability, making Agentic AI in ITSM easier to access, more governed, and more measurable.
  > Key capabilities:
  > WebChat access — Eligible self-service users can interact with Agentic AI through a web-based chat interface in Ivanti ITSM, without requiring Microsoft Teams. The interface supports live agent transfer.
  > Governed incident template selection — The Incident creation agent matches only templates configured under SelfService Templates, giving administrators a controlled template pool for AI-assisted incident creation.
  > Richer incident context with AI attribution — For AI-created incidents, the template description is preserved, a timestamped AI-generated conversation summary is appended and the Source is consistently set to Agentic AI.
  > Clearer service request next steps — After a service request form is selected, users can confirm they're all set, start a new query or transfer to a live agent.
  > Expanded service request analytics — New metrics track deeplinks opened, deeplink engagement rate and conversations with no deeplink opened.
  > Global outcome analytics — A new consolidated metric tracks incidents created plus service request forms opened through AI agent–provided deeplinks.
  > SharePoint as an external knowledge source for the Knowledge Base Agent — administrators can connect SharePoint sites to support AI-powered knowledge searches and responses.
  > Multilingual Agentic AI conversations — users can interact in thei…

- **Connect Secure (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > Ivanti Connect Secure (ICS) 25.1.4.0 advances secure access security, operational resilience, and platform modernization through post-quantum cryptography readiness, enhanced authentication and authorization controls, and expanded cloud-managed security capabilities. New support for large-scale OAuth group-based role mapping, RSA 8.8 migrations, authentication service fallback, TOTP reliability enhancements, extended HTTP/2 support for egress rewriter use cases, and secure-by-default browser protections strengthen security, performance, and availability. Extended cloud-managed controls delivered through Ivanti Neurons for Secure Access also enable organizations and managed service providers to more effectively manage features and services across deployments.
  > Release Notes

- **Ivanti Secure Access (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > Ivanti Secure Access expands centralized security operations with automated license monitoring, IOC-based threat detection through Integrity Monitor, WAF blacklist capabilities to detect or block threats, modular patching, OS-specific ISAC desktop packages, and selective toggling of L3, L4, and L7 features, including Web Access (Rewriter), Secure Application Manager (SAM), and Network-Level VPN Access. These capabilities help organizations and managed service providers reduce risk, respond more rapidly to emerging threats, simplify large-scale gateway operations, and maintain resilient, business-critical access services.
  > Release Notes

- **ZTA (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > Zero Trust Access expands deployment flexibility, scalability, and service continuity for modern Zero Trust environments. New capabilities include server-initiated connections, expanded resource access support, enhanced DNS gateway handling, and offline-access functionality designed to improve availability during controller outages. Together, these updates broaden customer deployment options while improving resiliency and user experience.
  > Release Notes

- **Secure Access Client (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: medium
  > ISAC Desktop:
  > Ivanti Secure Access Client (ISAC) Desktop enhances endpoint access reliability, operating system readiness, and troubleshooting capabilities across Windows and macOS environments. Day Zero readiness for Windows 11 26H2 and macOS 27 enables customers to upgrade to new operating systems with confidence, while standardized ISAC 25.x versioning with ICS and IPS improves release consistency, interoperability, and lifecycle management. Post-quantum cryptography (PQC) readiness helps organizations prepare for future quantum-based threats, while fallback support for Windows Hello for Business, expanded proxy configuration capacity, and enhanced diagnostic tooling simplify deployment and administration. New Zero Trust Access capabilities including packet capture, simultaneous VPN and ZTA connectivity, DNS gateway enhancements, and offline-access support improve visibility, flexibility, and user experience.
  > Release Notes
  > ISAC Mobile:
  > Ivanti Secure Access Client (ISAC) Mobile delivers stronger mobile access security and platform readiness through expanded multi-factor authentication support, post-quantum cryptography enhancements, and operating system compatibility updates. Support for MFA with VPN On Demand and Per-App VPN strengthens authentication for mobile users, while PQC capabilities help safeguard sensitive communications against future cryptographic threats. Day Zero support for iOS 27 ensures ongoing platform compatibility, and new in-app feedback capabilities…

- **Application Delivery Controller (vADC) (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > Ivanti Application Delivery Controller (vADC) enhances security, certificate lifecycle management, and administrative efficiency across application delivery environments. New capabilities include FIPS support for Services Director, multi-site cluster API enhancements, centralized SSL certificate management, automated Let's Encrypt certificate renewal, and streamlined web application firewall rule updates. Together, these improvements simplify operations while helping organizations maintain secure, modern application delivery infrastructures.
  > Release Notes

- **Policy Secure (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > Policy Secure & Profiler network access control (NAC) extends support for the IPS 25.x software release to existing ISA6000 and ISA8000 hardware appliances, enabling customers to migrate from 22.x to 25.x and take advantage of updated security, functionality, and ongoing software support while planning their transition to new ISA appliances. This provides a more flexible modernization path that helps organizations streamline upgrades, extend the value of existing infrastructure, and maintain a consistent operational experience across their network access control environment.
  > Release Notes

- **Velocity Platform (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > The Velocity Console can now import a Velocity deployment file (.wldep) to help recover if a full Velocity Console Project is lost.
  > Enhanced screen rotation settings offer better control for device orientation.

- **Velocity Forms (2026 Q4)** — <https://www.ivanti.com/releases/2026/q4> — Windows: none
  > Store-and-forward capabilities are now available for Forms! Forms can be downloaded to a device for completion even when a network connection isn’t available. Completed Forms can be transmitted once the device reconnects to the network and authenticates to the Ivanti cloud.
  > Duplicate an existing Form in the Forms Editor, and you're easily able to get started creating additional Forms for different processes. Say goodbye to creating common data fields over and over again for different Forms.

## JumpCloud

### jumpcloud-release-notes — ok

Kind: html-sections · Source: https://jumpcloud.com/support/release-notes-{year}

#### New (5)

- **November 23rd, 2026** — 2026-11-23 — <https://jumpcloud.com/support/release-notes-2026#november-23rd-2026> — Windows: medium
  > Enhancement: App Catalog Updates
  > Feature: Software Management
  > We've added the following apps to the JumpCloud App Catalog since November 9, 2026.
  > macOS
  > DeepL
  > Elevate24
  > Fathom
  > Logi Tune
  > LucidLink
  > Mattermost
  > UTM
  > Wacom Tablet
  > Yubico Authenticator
  > Zen Browser
  > Windows
  > .NET Desktop Runtime 9
  > Everything
  > exacqVision Client
  > Foxit PDF Editor
  > GCompris Educational Software
  > LucidLink
  > Mattermost
  > Wacom Tablet
  > Yubico Authenticator
  > See JumpCloud App Catalog Applications for macOS and JumpCloud App Catalog Applications for Windows to learn more.

- **November 20th, 2026** — 2026-11-20 — <https://jumpcloud.com/support/release-notes-2026#november-20th-2026> — Windows: none
  > Enhancement: Separate Enforcement Settings for Major and Minor macOS Updates
  > Feature: Patch Management
  > The declarative device management (DDM) policy for Automatic macOS Updates now lets you configure enforcement for major OS upgrades and minor OS updates separately.
  > Independent enforcement: Enable or disable automatic enforcement separately for major OS upgrades and minor OS updates.
  > Separate grace periods and enforcement times: Set a grace period and local enforcement time for each update type.
  > Flexible rollout: Keep enforcing minor OS updates while you delay automatic enforcement of a major OS upgrade.
  > If automatic enforcement was enabled in an existing policy, both update types will be enforced using that policy's existing grace period and enforcement time. If automatic enforcement was disabled, both options will be disabled.
  > See Create a DDM-Based macOS Patch Policy to learn more.

- **November 19th, 2026** — 2026-11-19 — <https://jumpcloud.com/support/release-notes-2026#november-19th-2026> — Windows: none
  > New: Apple Restrictions Policy for macOS and iOS/iPadOS Devices
  > Feature: Policy Management
  > Streamline Apple device management by configuring restrictions for macOS or iOS/iPadOS through a single, unified policy. You can now effortlessly customize controls across system settings, privacy and security, biometrics, iCloud, and Apple Intelligence & Siri, conveniently from one central place.
  > Consolidated policy: Manage restrictions in one Restrictions policy under Device Management > Policy Management.
  > Granular controls: Expands coverage across system configuration, privacy, biometrics, iCloud, Apple Intelligence & Siri, and more.
  > MDM requirement: Requires Apple MDM enrollment. Availability depends on OS version, enrollment type, and supervision.
  > Avoid conflicts: Do not manage the same restriction across multiple policies to prevent unexpected behavior.
  > See Create a Mac Restrictions Policy and Create an iOS/iPadOS Restrictions Policy to learn more.

- **November 16th, 2026** — 2026-11-16 — <https://jumpcloud.com/support/release-notes-2026#november-16th-2026> — Windows: none
  > Enhancement: Notification Channels, Service Accounts, and Connectors tabs in Settings
  > Feature: Admin Portal
  > The Notification Channels, Service Accounts, and Connectors tabs in Settings have a refreshed look with minor copy updates. Your settings work exactly as before.
  > See Settings in the Admin Portal to learn more.

- **November 11th, 2026** — 2026-11-11 — <https://jumpcloud.com/support/release-notes-2026#november-11th-2026> — Windows: medium
  > Enhancement: App Catalog Updates
  > Feature: Software Management
  > We've added the following apps to the JumpCloud App Catalog since October 7, 2026.
  > macOS
  > Affinity
  > CleanShot X
  > Clip2Net
  > Clockify
  > Ghostty
  > GitKraken
  > IINA
  > Keka
  > Keybase
  > Lens
  > Maccy
  > Mozilla SeaMonkey
  > Nitro PDF Pro
  > OpenWhispr
  > pgAdmin
  > Rancher Desktop
  > Rectangle
  > RingCentral
  > SizeUp
  > SplashtopStreamer
  > TeamViewer
  > TigerVNC
  > UniFi Endpoint
  > Vysor
  > Wispr Flow
  > Zoom Rooms
  > Windows
  > .NET Desktop Runtime 8
  > Affinity
  > Altova XMLSpy
  > ASP.NET Core Runtime 9
  > AutoIt
  > Bandicam
  > Bandicut
  > Beyond Compare
  > BIMvision
  > Bitvise SSH Client
  > Bloomberg Terminal
  > BlueGriffon
  > ChatGPT (Unified)
  > Clip2Net
  > Clockify
  > Keybase
  > Lens
  > Mozilla SeaMonkey
  > PDFsam Basic
  > TeamViewer
  > TigerVNC
  > TightVNC
  > WireGuard
  > Zoom Rooms
  > See JumpCloud App Catalog Applications for macOS and JumpCloud App Catalog Applications for Windows to learn more.

## ManageEngine

### manageengine-endpoint-central — ok

Kind: csv · Source: https://www.manageengine.com/sites/meweb/images/ems/readme/largenl_readme.csv

#### New (11)

- **11.5.2627.72 · BugFixes · ALL** — 2026-11-19 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed an issue that prevented Distribution Servers from completing replication with the Central Server due to TLS failures and HTTP 401 Unauthorized responses.
  > Type: BugFixes; Products: ALL

- **11.5.2627.71 · Enhancements · All** — 2026-11-19 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Enhanced Active Directory authentication during login for domains configured with a custom LDAPS port.
  > Type: Enhancements; Products: All

- **11.5.2627.70 · BugFixes · ALL** — 2026-11-18 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Applied the emergency security fixes released by NGINX to address the vulnerabilities identified as applicable to the product.
  > Type: BugFixes; Products: ALL

- **11.5.2627.69 · BugFixes · DC:SS:MSP:PMP:VMP** — 2026-11-13 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed an issue affecting the accuracy of user logon history mapping.
  > Type: BugFixes; Products: DC:SS:MSP:PMP:VMP

- **11.5.2627.69 · BugFixes · ALL** — 2026-11-13 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Tomcat has been upgraded from 9.0.122 to 9.0.123.
  > Type: BugFixes; Products: ALL

- **11.5.2627.69 · BugFixes · DC:ACP:SS:MSP** — 2026-11-13 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed an issue where applications were not elevated when their policy matching depended on environment variable-based folder path rules.
  > Type: BugFixes; Products: DC:ACP:SS:MSP

- **11.5.2627.69 · BugFixes · DC:MSP:SS** — 2026-11-13 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed Android device enrollment issues occurring with QR Code enrollment using the default QR Manual template in MDM.
  > Type: BugFixes; Products: DC:MSP:SS

- **11.5.2627.69 · BugFixes · DC:MSP:SS** — 2026-11-13 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed recovery key generation issues for Android devices in MDM.
  > Type: BugFixes; Products: DC:MSP:SS

- **11.5.2627.69 · BugFixes · DC:SS:MSP:PMP:VMP** — 2026-11-13 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed an issue where each modification of a Quarantine Policy with email notifications enabled caused duplicate alert emails to be sent.
  > Type: BugFixes; Products: DC:SS:MSP:PMP:VMP

- **11.5.2627.68 · Enhancements · DC:MSP:BSP** — 2026-11-13 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Introduced the Allow Intranet Sites option in Web Filter.
  > Type: Enhancements; Products: DC:MSP:BSP

- **11.5.2627.67 · Enhancements · DC:SS** — 2026-11-12 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > The Summary Server now notifies administrators when a new service pack is available for download.
  > Type: Enhancements; Products: DC:SS

