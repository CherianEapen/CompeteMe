# Competitor watch — fetch diff 2026-12-07

Period: 2026-12-01 → 2026-12-07. Sources marked *baseline* have no previous snapshot and list only items dated within the last 14 days (or the newest undated items). Full item text is in diff.json.

## Summary

| Source | Vendor | Status | New | Changed | Note |
|---|---|---|---|---|---|
| intune-whats-new | Microsoft Intune | ok | 1 | 0 | 6 items; 1 removed |
| intune-blog | Microsoft Intune | no-change | 0 | 0 | 20 items |
| iru-updates | Iru | ok | 4 | 0 | 50 items; 4 removed |
| hexnode-whats-new | Hexnode | no-change | 0 | 0 | 28 items |
| hexnode-blog | Hexnode | ok | 10 | 0 | 10 items; 10 removed |
| miradore-releases | Miradore | ok | 2 | 0 | 379 items |
| 42gears-press | 42Gears | no-change | 0 | 0 | 104 items |
| 42gears-docs | 42Gears | ok | 12 | 20 | 981 items; 2 removed |
| jamf-pro-release-notes | Jamf | no-change | 0 | 0 | 2 items; v11.34.1 |
| scalefusion-release-notes | Scalefusion | ok | 1 | 0 | 32 items |
| scalefusion-product-updates | Scalefusion | no-change | 0 | 0 | 10 items |
| ivanti-quarterly-releases | Ivanti | no-change | 0 | 0 | 51 items |
| jumpcloud-release-notes | JumpCloud | ok | 2 | 0 | 12 items; 2 removed |
| manageengine-endpoint-central | ManageEngine | ok | 128 | 20 | 399 items; 128 removed |

## Microsoft Intune

### intune-whats-new — ok

Kind: html-sections · Source: https://learn.microsoft.com/en-us/intune/whats-new/

#### New (1)

- **Week of November 30, 2026** — 2026-11-30 — <https://learn.microsoft.com/en-us/intune/whats-new/#week-of-november-30-2026> — Windows: none
  > App management
  > Install available declarative VPP and LOB apps in Company Portal
  > The iOS/iPadOS Company Portal app now supports apps managed through declarative device management (DDM) and assigned as Available for enrolled devices, including both Apple volume-purchased (VPP) apps and line-of-business (LOB) apps. Admins can assign these apps to user groups so users can choose and install them from the Apps tab on their enrolled iPhone or iPad.
  > Important
  > The iOS/iPadOS Company Portal app itself must be configured as a DDM-managed app to display available DDM app assignments. This requirement applies to both VPP and line-of-business (LOB) apps.
  > For more information, see Manage Apple volume-purchased apps and Add an iOS/iPadOS line-of-business app.
  > Applies to:
  > iOS/iPadOS

### intune-blog — no-change

Kind: rss · Source: https://techcommunity.microsoft.com/t5/s/gxcuf89792/rss/board?board.id=MicrosoftIntuneBlog

No new or changed items.

## Iru

### iru-updates — ok

Kind: rss · Source: https://www.iru.com/updates/rss.xml

#### New (4)

- **Review Duplicate Synced Users and Groups, plus Provisioning Updates** — 2026-12-04 — <https://www.iru.com/updates/2026/12/01/review-duplicate-synced-users-and-groups/> — Windows: none
  > When directory sync finds a user or group that already exists in Iru, you now decide what happens with that record. This release also expands the inbound System for Cross-domain Identity Management (SCIM) user list, adds a failing provisioning flag to each application if needed, and syncs Cost Center from Google Workspace.

- **Windows Endpoint Agent 1.27.8** — 2026-12-02 — <https://www.iru.com/updates/2026/12/02/windows-endpoint-agent-1-27-8/> — Windows: high
  > We've released Windows Endpoint Agent 1.27.8. App inventory now includes 32-bit apps installed per user and reports a consistent architecture for every app, so you can see which apps run natively on Arm-based Windows devices.

- **Iru Agent for Mac Release 5.2.12 (5406)** — 2026-12-01 — <https://www.iru.com/updates/2026/12/01/iru-agent-for-mac-release-5.2.12-5406> — Windows: none
  > We’ve released Iru Agent for Mac 5.2.12 (5406). This update will be released to all tenants over the coming days.

- **What's New in Iru \| AI Governance and Essential Eight** — 2026-11-27 — <https://www.iru.com/updates/2026/11/27/whats-new-in-iru> — Windows: none
  > Highlights we cover this week in What's New in Iru:

## Hexnode

### hexnode-whats-new — no-change

Kind: next-data · Source: https://www.hexnode.com/whats-new/

No new or changed items.

### hexnode-blog — ok

Kind: rss · Source: https://www.hexnode.com/blogs/feed/

#### New (10)

- **How to Tell Which Devices Actually Need an Available Patch** — 2026-12-04 — <https://www.hexnode.com/blogs/identify-devices-that-need-a-specific-patch/> — Windows: none
  > The challenge of determining which endpoints actually need a patch
  > For IT administrators managing diverse enterprise endpoint environments, identifying devices that need a specific patch is a critical operational challenge. The availability of a security or software update does not necessarily mean every endpoint requires it.
  > Enterprise devices often run different operating system versions, software builds, and processor architectures. While some endpoints may require a newly released patch, others may already have the relevant fix through a previous or superseding update. Devices without the affected software may not require the patch at all.
  > Manually cross-referencing available updates against individual device configurations becomes increasingly difficult as endpoint fleets expand. Administrators must review software inventories, installed updates, and device-specific information across multiple platforms, making it time-consuming to establish an accurate list of endpoints that require remediation.
  > What happens when IT teams misidentify patch requirements?
  > Inaccurate patch targeting exposes organizations to preventable security risks, operational disruptions, and increased administrative overhead. IT teams may overlook endpoints that require critical security fixes while directing resources toward unnecessary installations.
  > Determining patch applicability is therefore an essential prerequisite for effective enterprise patch management. It establishes a reliable foundation…

- **Troubleshooting Missed macOS Updates: A Diagnostic Guide for IT Teams** — 2026-12-04 — <https://www.hexnode.com/blogs/troubleshoot-missed-macos-software-updates/> — Windows: none
  > Why do managed Macs miss software updates?
  > Troubleshooting missed macOS updates requires IT teams to understand why managed Macs remain on older operating system versions despite having assigned update policies. Common causes include device readiness issues, policy configurations, and incomplete installations.
  > Assigning an update policy establishes the expected update behavior but does not guarantee successful installation. Insufficient storage, connectivity issues, update deferrals, or installation errors can prevent devices from completing updates as intended.
  > Before initiating another update, IT administrators should review device readiness, update policy settings, and installation status to identify where the update process was interrupted and determine the appropriate corrective action.
  > What are the risks of unresolved macOS update failures?
  > Unresolved macOS update failures can increase security exposure, create patch compliance gaps, and complicate endpoint management. Key risks include:
  > Security exposure: Missing security patches can leave devices vulnerable to known exploits.
  > Compliance gaps: Outdated macOS versions may fail to meet organizational patching requirements.
  > Version inconsistencies: Different OS versions complicate application compatibility and technical support.
  > Administrative overhead: Repeated update attempts without identifying the underlying cause consume IT resources, delay remediation, and may interrupt employee productivity.
  > Common causes of misse…

- **What IT Teams Should Look for in a Third-Party Patch Catalog** — 2026-12-04 — <https://www.hexnode.com/blogs/third-party-patch-catalog-checklist/> — Windows: none
  > An IT team discovers a vulnerable application but cannot find a deployment-ready update in its patch catalog. A third-party patch catalog checklist helps IT teams identify such coverage gaps before selecting a patch management solution.
  > However, application coverage represents only one evaluation criterion. Delayed catalog publication can extend vulnerability exposure, while inadequate package validation can introduce deployment risks. Moreover, limited version visibility can make it difficult to identify applicable updates.
  > Evaluating how providers source, validate, publish, and maintain updates helps IT teams identify a catalog that meets their operational requirements.
  > What is a third-party patch catalog?
  > A third-party patch catalog is an organized collection of update information for applications from third-party software publishers. Depending on its implementation, a catalog may also contain installation packages. Patch management solutions use these catalogs to identify, acquire, and deploy supported application updates.
  > Three key terms explain how catalogs support third-party patch management:
  > Third-party application patching: The process of applying updates to third-party software.
  > Patch package: The installation files and associated instructions necessary to apply an update.
  > Patch metadata: Information describing an update, such as its version, release date, and applicability.
  > For example, a software vendor releases a browser update. Subsequently, the catalog provid…

- **Asset Tag Automation for Endpoint Inventory: Benefits and Best Practices** — 2026-12-03 — <https://www.hexnode.com/blogs/asset-tag-automation-endpoint-inventory/> — Windows: none
  > What is asset tag automation for endpoint inventory management?
  > Asset tag automation for endpoint inventory involves automating the assignment, retrieval, or reuse of organizational asset identifiers within endpoint management workflows. It helps IT teams maintain consistent device identification while reducing manual data entry.
  > Automated assignment creates or populates asset tag values, while automated retrieval and reuse leverage existing values in supported configurations.
  > Asset tags vs. other endpoint identifiers
  > Asset tags complement other endpoint identifiers by providing an organization-defined reference for tracking devices throughout their lifecycle, supporting broader asset management practices. Unlike manufacturer-assigned identifiers, asset tags follow internal inventory management conventions.
  > Identifier Assignment method Purpose Inventory relevance
  > Asset tag
  > Organization-defined
  > Identify organizational assets
  > Asset tracking and reconciliation
  > Serial number
  > Manufacturer-assigned
  > Identify individual hardware units
  > Hardware identification and warranty tracking
  > Device name
  > System-generated or administrator-defined
  > Identify endpoints within operational environments
  > Device recognition and administration
  > Management platform device ID
  > Management platform-generated
  > Identify individual managed device records
  > Centralized device management and record association
  > How automated asset tag workflows work
  > Automated workflows that reuse existing asset tag values can rely on two…

- **5G Network Slicing on iOS: What Enterprise IT Teams Should Know** — 2026-12-03 — <https://www.hexnode.com/blogs/5g-network-slicing-ios/> — Windows: none
  > Why conventional mobile connectivity falls short of enterprise requirements
  > Enterprise mobile applications have different connectivity requirements. While video conferencing requires sufficient bandwidth and low latency, mobile payment applications depend on reliable connectivity. Conventional mobile connectivity can cause these applications to compete for shared network resources, particularly during periods of congestion.
  > For distributed workforces, inconsistent network performance can disrupt remote collaboration, field service operations, real-time shipment tracking, and other business-critical workflows. IT administrators have limited control over how cellular network resources are allocated to individual applications.
  > 5G network slicing on iOS addresses this limitation by enabling eligible managed applications to use carrier-provisioned network slices designed for specific connectivity and operational requirements.
  > The business impact of inconsistent mobile network performance
  > Network congestion, variable latency, and inconsistent connectivity can disrupt business-critical mobile workflows, even when devices have access to high-speed cellular networks.
  > For enterprises managing distributed mobile endpoints, these disruptions can result in:
  > Delayed transactions: Interruptions in payment processing, order fulfillment, and inventory updates.
  > Interrupted communications: Unstable video calls and remote assistance sessions.
  > Reduced workforce productivity: Employees spending t…

- **Custom Polygonal Geofences for More Precise Device Management** — 2026-12-03 — <https://www.hexnode.com/blogs/custom-polygonal-geofences-device-management/> — Windows: none
  > The challenge of managing devices within complex geographical boundaries
  > Managing enterprise endpoints across warehouses, manufacturing facilities, construction sites, and logistics hubs requires geographical boundaries that reflect actual operational areas. Custom polygonal geofences for device management address this requirement by allowing IT administrators to define virtual boundaries around irregularly shaped locations.
  > Conventional circular geofences use a fixed center point and radius to establish geographical boundaries. However, operational areas rarely follow uniform geometric shapes. A circular geofence around a warehouse, for example, may include adjacent public roads or neighboring properties while excluding authorized loading areas.
  > This mismatch makes it difficult for IT teams to distinguish authorized device movements from geographical boundary violations.
  > Organizations therefore need flexible geofence configurations that align more closely with physical site layouts, supporting more reliable location-based device monitoring and compliance assessments across enterprise environments.
  > What happens when geofence boundaries are inaccurate?
  > Inaccurate geofence boundaries can result in misleading compliance assessments, unnecessary alerts, operational disruptions, and gaps in device movement monitoring.
  > These discrepancies increase administrative overhead and undermine the effectiveness of location-based security controls.
  > Geofencing: All you need to know
  > Explore h…

- **The Role of Instant Debugging in Endpoint Troubleshooting** — 2026-12-03 — <https://www.hexnode.com/blogs/instant-debugging-endpoint-troubleshooting/> — Windows: medium
  > Why traditional endpoint troubleshooting slows IT teams down
  > An employee’s business application crashes during a critical task. A remote kiosk stops responding, or a Windows service fails unexpectedly. IT administrators must investigate the issue, often relying on support tickets, screenshots, and repeated requests for diagnostic information.
  > Traditional endpoint troubleshooting introduces delays at every stage. Administrators may need to collect logs manually, inspect device configurations, or coordinate remote sessions with affected users. Each interaction adds time before the underlying issue can be identified, particularly across distributed endpoint environments.
  > Instant debugging for endpoint troubleshooting offers a more direct approach. By accessing live diagnostic information and investigating errors as they occur, IT teams can identify potential causes without waiting for multiple support exchanges or requiring physical access to affected devices.
  > The operational cost of delayed endpoint troubleshooting
  > Unresolved endpoint issues disrupt more than individual devices. Application failures interrupt employee workflows, unresponsive customer-facing kiosks affect service delivery, and recurring errors across geographically distributed fleets complicate IT operations.
  > Prolonged troubleshooting increases mean time to resolution (MTTR) as administrators spend additional time collecting diagnostics, coordinating with users, and escalating unresolved tickets. Repeated help…

- **Android Enterprise Container Deactivation and Its Impact on Managed Devices** — 2026-12-03 — <https://www.hexnode.com/blogs/android-enterprise-container-deactivation/> — Windows: medium
  > Android Enterprise container deactivation can form part of an organization’s response to password non-compliance. However, defining password requirements alone does not establish how IT teams should respond to violations. Administrators must also consider the operational impact of restricting managed applications.
  > This article explains container deactivation, its operational implications, and the considerations for configuring it through Hexnode UEM.
  > What is Android Enterprise container deactivation?
  > Android Enterprise container deactivation describes an implementation-specific capability that can restrict managed application availability in response to non-compliance. The exact enforcement conditions and operational behavior depend on the management solution.
  > Android Enterprise provides organizations with capabilities for managing and securing Android devices and applications. A work profile separates work applications and data from personal content. The term work container commonly refers to this managed environment.
  > However, Android Enterprise management modes differ in scope. Company-owned devices with work profiles also support certain device-wide policies. In contrast, fully managed deployments provide broader administrative control over company-owned devices intended exclusively for work.
  > Password non-compliance occurs when a device fails to meet configured password requirements. For example, a device password may not satisfy the required complexity criteria.
  > How do p…

- **Why Encrypted Data Transfer Matters for Enterprise Device Content** — 2026-12-03 — <https://www.hexnode.com/blogs/encrypted-data-transfer-enterprise-content/> — Windows: none
  > The challenge of securing enterprise content across endpoints
  > Distributing sensitive corporate content across geographically dispersed endpoints, hybrid work environments, and shared devices creates significant security challenges for IT teams. As employees access corporate information beyond traditional network boundaries, encrypted data transfer for enterprise content becomes essential to protecting sensitive information during transmission.
  > Transferring confidential documents through untrusted networks or unauthorized file-sharing channels increases the risk of data interception and unauthorized access. Decentralized distribution practices also limit IT visibility into how corporate content reaches endpoints.
  > IT administrators must ensure that corporate files reach authorized devices through secure communication channels. This requires a centrally managed content distribution strategy that protects data in transit while maintaining administrative control over file delivery.
  > What is encrypted data transfer for enterprise content?
  > Encrypted data transfer for enterprise content is the process of converting readable corporate data (plaintext) into an unreadable format (ciphertext) to protect it during transmission. Only parties with the appropriate cryptographic keys can decrypt and access the original information.
  > Encryption helps maintain the confidentiality of enterprise documents, configuration files, training materials, and other business-critical content during distribu…

- **Content Containerization and the Challenge of Protecting Work Files** — 2026-12-03 — <https://www.hexnode.com/blogs/content-containerization-work-files/> — Windows: none
  > The challenge of protecting corporate files across enterprise endpoints
  > As organizations distribute corporate content across an expanding range of endpoints, IT administrators face increasing challenges in maintaining control over work files. Content containerization for work files addresses the need to manage corporate content within defined boundaries while supporting employees’ operational requirements.
  > Employees rely on corporate documents, training materials, operational manuals, and confidential business information to perform their daily tasks. However, these files can become dispersed across local storage, application directories, and shared folders as employees download, access, and store content.
  > Without centralized content management, IT administrators may struggle to determine which files reside on specific endpoints, whether employees use the latest approved documents, and whether outdated content remains on devices.
  > The challenge becomes more complex when organizations manage multiple operating systems, distributed workforces, and personally owned devices. IT teams must balance corporate content availability with security requirements while minimizing the administrative effort involved in managing work files.
  > What happens when corporate content remains unmanaged?
  > Unmanaged corporate content increases the risk of unauthorized access, accidental disclosure, and uncontrolled file duplication. It also creates operational and compliance challenges for organizations…

## Miradore

### miradore-releases — ok

Kind: link-list · Source: https://www.miradore.com/knowledge/releases/

#### New (2)

- **Known issue: Windows 11 Applications list not updating** — 2026-09-28 — <https://www.miradore.com/knowledge/releases/known-issue-windows-11-applications-list-not-updating/> — Windows: high
  > On many Windows 11 devices, the Applications list in Miradore stopped updating in late September 2026 due to a change or defect in the Windows application inventory interface.
  > In this article
  > Toggle
  > A change or defect in the Windows application inventory interface caused the Applications tab of the device page of certain Windows 11 devices to show an old "Updated" date since around September 28, 2026. The problem affects Windows 11 devices on recent cumulative updates. The issue has been observed to affect devices running Windows 11, versions 24H2, 25H2, and 26H2 on updates from September 2026 onward (build revision .9550 and later) most significantly, but may affect earlier versions and builds as well.
  > Note: The issue does not affect Windows Home edition devices, since this edition does not support application inventory reporting.
  > Symptoms
  > Affected devices show the following symptoms:
  > Opening a device's page in Miradore, the Applications tab shows an old "Updated" date while other inventory data (such as OS version, hardware information, security status, and client version) is current.
  > The Actions > Sync now option has no effect on the application inventory.
  > Cause
  > The root cause of this issue is currently unknown. However, reports and investigations point to a change or defect in the Windows application inventory interface on newer Windows 11 builds.
  > Effects
  > The management of affected devices is unchanged: applications work normally on the devices and MDM actions other than…

- **New dialogs for remote actions** — <https://www.miradore.com/knowledge/releases/new-dialogs-for-remote-actions/> — Windows: none
  > We replaced the step-by-step wizards for the following remote actions with dialogs:
  > Lifecycle > Unenroll device
  > Lifecycle > Retire
  > Managed Google Play > Create account/work profile (Android only)
  > Managed Google Play > Remove managed Google Play account and Managed Google Play > Remove account (Android only)
  > The functionality of each action remains the same.
  > Have you already subscribed to our newsletter?
  > Fill in your email address to get the latest Miradore news and articles delivered directly to your inbox!
  > To view our Privacy Policy, click here

## 42Gears

### 42gears-press — no-change

Kind: link-list · Source: https://www.42gears.com/press-releases

No new or changed items.

### 42gears-docs — ok

Kind: sitemap · Source: https://docs.42gears.com/suremdm/sitemap.xml

#### New (8 shown of 12)

- **uuid** — 2026-12-04 — <https://docs.42gears.com/suremdm/integrations/integration-guides/sureaccess/sureaccess-profile-configuration/macos-windows-guide/uuid/> — Windows: none
  > Configuration Steps
  > Claude
  > Find Your Organization UUID
  > Depending on your Claude subscription or organization type, you can find the Organization ID (UUID) using one of the following methods:
  > For Enterprise plan members:
  > Navigate to Settings > Account and locate the Organization ID.
  > Alternatively, navigate to Organization Settings > Organization and scroll to the bottom of the page to find the Organization ID.
  > For Console organizations:
  > Navigate to Settings > Organization.
  > Locate the Organization ID displayed on the page.
  > ChatGPT
  > Find Your Workspace UUID
  > To allow access to specific ChatGPT workspaces, you must obtain the Workspace UUID for each workspace you want to allow.
  > Follow these steps to locate the Workspace UUID:
  > Sign in to ChatGPT using your Enterprise administrator account.
  > Navigate to the Admin Settings page.
  > Locate the Workspace ID (UUID) associated with the workspace you want to allow.
  > Copy the Workspace UUID for use in the configuration.

- **entraid as idp** — 2026-12-01 — <https://docs.42gears.com/suremdm/system-settings/system-settings/account-settings/sureidp/shared-device-nfc-qr-auth/entraid-as-idp> — Windows: none
  > Overview
  > When Microsoft Entra ID (Azure Active Directory) is configured as the identity provider in a Shared Device Mode (SDM) policy in SureIdP, initial user sign-in and identity verification are handled through Microsoft Entra ID rather than SureIdP's built-in directory. Once a user completes initial registration with Entra ID and enrolls a fast re-authentication factor (such as a 6-digit PIN or FIDO2), subsequent shift starts, screen unlocks, or device reboots can use fast re-authentication while supporting Single Sign-On (SSO) across compatible applications.
  > In addition, whenever a user selects Forgot PIN to recover or reset their SDM PIN, authentication is routed back through Microsoft Entra ID first to verify the user's identity before allowing PIN reset.
  > Key Capabilities & Entra ID Behavior
  > SDM Initial Registration & Sign-In: Users authenticate against Microsoft Entra ID during first-time login and registration in Shared Device Mode.
  > Entra-Backed Forgot PIN Recovery: Selecting Forgot PIN triggers authentication with Microsoft Entra ID first before resetting the user's SDM PIN.
  > Fast Re-Authentication After Registration: After initial Entra ID verification and PIN enrollment, returning users can identify themselves (such as via NFC Tap or QR Scan) and unlock/resume sessions using their 6-digit PIN or FIDO2 according to policy triggers.
  > Application SSO & Attribute Mapping: Supports mapping scanned badge/QR identifiers to user attributes (such as Username, Email, or Uniqu…

- **fido2 webauthn** — 2026-11-30 — <https://docs.42gears.com/suremdm/system-settings/system-settings/account-settings/sureidp/shared-device-nfc-qr-auth/fido2-webauthn> — Windows: none
  > Shared Device Mode (SDM) with SureIdP enables users to securely access shared Android devices using FIDO2/WebAuthn authentication in addition to existing PIN-based authentication. Users can identify themselves using an NFC badge or QR code and authenticate using a registered FIDO2 security key or an NFC-enabled FIDO2 smart badge.
  > Overview
  > Shared Device Mode allows multiple users to securely share an Android device while maintaining a personalized user session. Each user can access the applications and device configuration assigned to their profile without requiring a separate device.
  > With SureIdP, administrators can configure users to authenticate using:
  > NFC Tap + PIN
  > QR Scan + PIN
  > NFC Tap + Security Key (FIDO2)
  > QR Scan + Security Key (FIDO2)
  > When FIDO2 authentication is configured, users can register a supported FIDO2 security key during their initial login and use the registered credential for subsequent passwordless authentication.
  > Supported FIDO2 authenticators include compatible USB security keys and NFC-enabled FIDO2 smart badges. The FIDO2 private key remains securely stored on the authenticator and is not stored by SureIdP.
  > Use Cases
  > FIDO2/WebAuthn passwordless authentication in SureIdP Shared Device Mode (SDM) lets organizations replace routine password or PIN entry with hardware-backed FIDO2 security keys—such as USB security keys (YubiKeys) and NFC-enabled FIDO2 smart badges—while preserving fast user invocation via NFC Tap or QR Scan and supporting a 6-digit Sure…

- **msal based sso** — 2026-11-30 — <https://docs.42gears.com/suremdm/system-settings/system-settings/account-settings/sureidp/shared-device-nfc-qr-auth/msal-based-sso> — Windows: none
  > Overview
  > MSAL-based Single Sign-On (SSO) in Shared Device Mode is designed for organizations that use Microsoft Entra ID as their identity provider and have their applications federated with Entra ID.
  > Use this integration when customers want to enable Shared Device Mode with application-level SSO for their Entra-federated applications. Customers do not need to federate their applications again with SureIdP. They can continue using Entra ID as their identity provider while leveraging SureIdP for Shared Device Mode authentication and session management.
  > Customers must have a Microsoft Entra ID P1 license, and Certificate-Based Authentication (CBA) must be enabled in Entra ID to support the SSO flow.
  > note
  > This configuration is supported only on Android devices enrolled in Android Enterprise Device Owner mode.
  > Use Cases
  > MSAL-based Single Sign-On (SSO) in Shared Device Mode is designed for organizations that share Android devices across multiple users and rely on Microsoft 365 applications (such as Outlook, Teams, Word, Edge, etc.)
  > Use this integration when you want users to authenticate once into Shared Device Mode through SureIdP and seamlessly access supported Microsoft 365 apps using a shared MSAL broker session.
  > It is ideal for shift-based frontline teams that require single sign-on across Microsoft apps, quick returning sign-ins, and a clean sign-out between users without separate app login prompts or authentication loops.
  > When to Choose This Over Standard Shared Device Mod…

- **nfc qr code authentication** — 2026-11-30 — <https://docs.42gears.com/suremdm/system-settings/system-settings/account-settings/sureidp/shared-device-nfc-qr-auth/nfc-qr-code-authentication> — Windows: none
  > Shared Device Mode with SureIdP enables users to securely access shared Android devices using NFC badges or QR codes. Users authenticate through a configured Identity Provider during their first login and set a 6-digit PIN for faster subsequent access, while user-specific device profiles and SSO-enabled applications are automatically applied.
  > Overview
  > Shared Device Mode (SDM) allows multiple users to securely share an Android device while maintaining a personalized user session. Each user can access the applications and device configuration assigned to their profile without requiring a separate device.
  > With SureIdP integration, users can identify themselves on the shared device using an NFC badge or QR code and authenticate using a configured Identity Provider. After the initial authentication, users need to use a 6-digit PIN for faster subsequent logins.
  > SureIdP can also provide the authentication context required for SSO-enabled applications, allowing applications to sign in automatically after the user successfully logs in to Shared Device Mode. The SDM policy can also use user attributes to dynamically switch the device profile based on the user's configured attributes.
  > Prerequisites
  > Before configuring Shared Device Mode with SureIdP, ensure the following:
  > SureIdP is configured as the Authentication method in SureLock settings.
  > The required users are available in SureIdP and can be identified through the configured External Identity Provider.
  > Each user's NFC badge or QR…

- **pingfederate sso with shared device mode** — 2026-11-30 — <https://docs.42gears.com/suremdm/system-settings/system-settings/account-settings/sureidp/shared-device-nfc-qr-auth/pingfederate-sso-with-shared-device-mode> — Windows: none
  > Overview
  > Shared Device Mode (SDM) enables multiple employees to securely use the same Android device across shifts while maintaining individual user authentication and session isolation.
  > For organizations using PingFederate as their Identity Provider (IdP), this solution extends the shared-device experience to enterprise applications that are already federated with PingFederate. Users can authenticate to the shared device using NFC badges, QR codes, or FIDO2 credentials and seamlessly access their assigned applications using their existing corporate identities.
  > This approach allows organizations to retain their existing PingFederate and application federation setup while providing a consistent, seamless Single Sign-On (SSO) experience across shared Android devices, without requiring direct application federation with SureIdP.
  > Use Cases
  > SureIdP supports two deployment models for Application SSO with PingFederate in Shared Device Mode. Choose the model that aligns with your organization's federation architecture:
  > 1. Application SSO with Federation in SureIdP
  > Use this approach if your organization is willing to federate target applications directly with SureIdP using standard federation protocols (SAML 2.0 or OIDC).
  > How it works: PingFederate acts as the upstream External Identity Provider for user authentication, while SureIdP manages the authentication policy and access flow for the applications.
  > High-level setup:
  > Configure PingFederate as an External Identity Provider in Sur…

- **sureidp as idp** — 2026-11-30 — <https://docs.42gears.com/suremdm/system-settings/system-settings/account-settings/sureidp/shared-device-nfc-qr-auth/sureidp-as-idp> — Windows: none
  > Overview
  > When SureIdP is selected as the Authentication Provider in a Shared Device Mode (SDM) policy, SureIdP acts as the primary identity provider and directory source for initial user sign-in and registration. Rather than relying on an external identity provider for primary sign-in, users authenticate directly against SureIdP on their first login, and then use fast re-authentication—such as NFC Tap / QR Scan + 6-Digit PIN (or FIDO2 where configured)—for subsequent device access.
  > Using SureIdP as the primary authentication provider also allows organizations to leverage default domain users created in SureIdP, alongside standard domain users.
  > Once a user completes first-time sign-in and sets up their PIN, they can enter the SureLock workspace and apply their assigned profile quickly across subsequent logins.
  > Key Capabilities & Domain Support
  > SureIdP Primary Authentication: Users verify their identity directly with SureIdP during initial sign-in and user registration.
  > Default Domain Users Support: Administrators can use default domain users created in SureIdP (per SureIdP domain configuration) for Shared Device Mode workflows without requiring a separate external IdP account.
  > Consistent Invocation & Fast Re-Authentication: User invocation via NFC Tap or QR Scan and subsequent fast re-authentication via PIN (such as a 6-digit PIN) or FIDO2 follow the same SDM flow, differing primarily in how initial primary authentication is handled through SureIdP.
  > PIN Recovery & Admin PIN R…

- **user attributes** — 2026-12-01 — <https://docs.42gears.com/suremdm/system-settings/system-settings/account-settings/sureidp/user-attributes> — Windows: none
  > Overview
  > User Attributes in SureIdP provide a centralized framework for storing, synchronizing, and sharing user identity properties across your organization. Administrators can maintain standard profile fields alongside custom attributes tailored to organizational requirements—such as Employee ID, Cost Center, or Region.
  > Attributes can be assigned through manual entry or CSV import, synchronized from connected directories or External Identity Providers (IdPs), or populated during Just-in-Time (JIT) provisioning using the attribute keys/identifiers defined in the Attributes section.
  > Once populated in the SureIdP directory, user attributes can be used across the following downstream workflows:
  > Directory & Identity Provider Synchronization: Automatically import and keep user attributes up to date from external Identity Providers (IdPs) and directory integrations.
  > Application Single Sign-On (SSO): Pass selected attributes to SAML 2.0 and OpenID Connect (OIDC) applications as SAML assertions or OIDC claims during authentication.
  > Shared Device Mode (SDM): Dynamically assign device profiles on shared devices based on user attributes such as Department, Role, or Location.
  > Pre-Defined and Custom User Attributes
  > All user attributes are managed centrally in the SureIdP directory.
  > To view or manage user attributes:
  > Log in to the SureMDM Console.
  > Navigate to Settings → Account Settings → Identity & Access Management → SureIdP.
  > In the left navigation pane, go to Directory → Attributes.
  > T…

#### Changed (9 shown of 20)

- **install microsoft authenticator ios** — lastmod 2026-09-11 → 2026-12-04 — <https://docs.42gears.com/suremdm/integrations/integration-guides/conditional-access-suremdm/app-policy-assignment/install-microsoft-authenticator-ios> — Windows: medium
  Added:
  + Configure Microsoft Authenticator and Extensible SSO on iOS Devices for Microsoft Entra ID Enrollment
  + To enable Microsoft Entra ID enrollment and Conditional Access on iOS devices, administrators must ensure that Microsoft Authenticator is installed and the Extensible Single Sign-On (SSO) payload is configured and deployed to the device through SureMDM.
  + Follow these steps to configure the device prerequisites:
  + Ensure that the iOS device is enrolled in the SureMDM Console.
  + Create a SureMDM Profile with an Application Policy to install the Microsoft Authenticator app on the device. Alternatively, you can manually install the app from the App Store.
  + note
  + Click here to learn more about deploying an iOS App Store application to a device.
  + Configure and deploy the Extensible SSO payload to the same iOS device using the SureMDM Console.
  + FieldConfiguration
  + SSO Provider
  + Select Microsoft Enterprise SSO via Authenticator App
  + Extension Identifier
  + com.microsoft.azureauthenticator.ssoextension (auto-populated)
  + Single Sign-On Type
  + Redirect (auto-populated)
  + URLs
  + The following URLs will be auto-popuulated:
  + - https://login.microsoftonline.com
  + - https://login.microsoft.com
  + - https://sts.windows.net
  + - https://login.partner.microsoftonline.cn
  + - https://login.chinacloudapi.cn
  + - https://login.microsoftonline.us
  + - https://login-us.microsoftonline.com
  + Shared Device Mode
  + Enable this option to configure Microsoft Authenticator in Shared Device mode for a seamless user experience and secure sharing across the organization. Available in iOS 14.0 / iPadOS 14.0 or later.
  + ExtensionData
  + Enter a dictionary of arbitrary data to be passed to the app extension as key-value pairs.
  + Ensure that the Extensible SSO payload is successfully deployed to the device before proceeding with Microsoft Entra ID registration.
  + Once Microsoft Authenticator is installed and the Extensible SSO payload is deployed, ensure that Conditional Access is enabled from the SureMDM Server.
  + Open the SureMDM Agent app on the iOS device.
  + The Microsoft Entra ID registration notification is displayed only when Microsoft Authenticator is installed. If the app is not installed or its installation is still in progress, the notification will not be displayed.
  + Navigate to the Status section and tap Microsoft Entra ID device registration. This option is available below the existing Mailbox option.
  + The Microsoft Authenticator app will launch. Authenticate using your Microsoft Entra ID credentials and complete the registration process.
  + After successful authentication, the device will be enrolled in Microsoft Entra ID and will be subject to the applicable Conditional Access policies.

- **macos install company portal** — lastmod 2026-09-11 → 2026-12-04 — <https://docs.42gears.com/suremdm/integrations/integration-guides/conditional-access-suremdm/app-policy-assignment/macos-install-company-portal> — Windows: medium
  Added:
  + Install Company Portal and Configure Extensible SSO with Platform SSO on macOS
  + To register macOS devices with Microsoft Entra ID and enforce Conditional Access policies, administrators must install the Microsoft Company Portal app and configure the Extensible Single Sign-On (SSO) payload with Platform SSO settings through the SureMDM Console.
  + The Extensible SSO configuration enables macOS devices to use Microsoft Enterprise SSO through the Company Portal app. The Platform SSO configuration enables users to authenticate with their Microsoft Entra ID credentials and supports the Platform SSO registration and authentication experience on macOS.
  + Follow the steps below to configure these prerequisites.
  + Install Microsoft Company Portal
  + To install Microsoft Company Portal on macOS devices, follow these steps:
  + Ensure that the macOS device is successfully enrolled in the SureMDM Console.
  + Create a SureMDM Profile and configure an Application Policy to install the Microsoft Company Portal app on the enrolled macOS device.
  + Alternatively, you can manually download and install the Company Portal app using this link.
  + note
  + Click here to learn more about deploying a macOS application through SureMDM.
  + Configure Extensible SSO with Platform SSO
  + To configure Extensible SSO and Platform SSO on macOS devices, follow these steps:
  + Navigate to Profiles in the SureMDM Console and create or edit a macOS Profile.
  + Navigate to the Extensible SSO payload under the applicable profile configuration section.
  + Add an SSO configuration and configure the following settings under the SSO Configuration tab:
  + FieldConfiguration
  + SSO Provider
  + Select Microsoft Enterprise SSO via Company Portal App
  + Extension Identifier
  + com.microsoft.azureauthenticator.ssoextension (auto-populated)
  + Team Identifier
  + UBF8T346G9 (auto-populated)
  + Single Sign-On Type
  + Redirect (auto-populated)
  + URLs
  + The following URLs will be auto-popuulated:
  + - https://login.microsoftonline.com
  + - https://login.microsoft.com
  + - https://sts.windows.net
  + - https://login.partner.microsoftonline.cn
  + - https://login.chinacloudapi.cn
  + - https://login.microsoftonline.us
  + - https://login-us.microsoftonline.com
  + Denied Bundle Identifiers
  + Leave unconfigured unless specific applications need to be excluded from SSO.
  + Screen Locked Behavior
  + Set it to Do Not Handle
  + Navigate to the Platform SSO Configuration tab and Configure the Platform SSO settings as follows:
  + Enable Platform SSO
  + … 21 more added lines

- **profile windows** — lastmod 2026-11-23 → 2026-12-04 — <https://docs.42gears.com/suremdm/integrations/integration-guides/sureaccess/sureaccess-profile-configuration/profile-windows> — Windows: high
  Added:
  + danger
  + Important Security Considerations
  + While SureAccess implements Web Data Protection and prevention, ensuring that end-users have least required privileges and enterprise grade apps on the device is also equally important.
  + End-users with admin access can always uninstall SureAccess or even prevent SureAccess from enforcing restrictions via multiple ways.
  + Select the IP ranges (CIDR blocks) that should be accessed through SureAccess. DNS Resolutions are skipped for this IP range and are accessible over IP addresses only. The CIDR list will be populated based on the configuration added in the SureAccess Configuration tab in Account Setti…
  Removed:
  - Select the IP ranges (CIDR blocks) that should be accessed through SureAccess. DNS Resolutions are skipped for this IP range and are accessible over IP addresses only. The CIDR list will be populated…
  - Tunnelled FQDN List
  - Select the FQDNs that will be routed through the SureAccess tunnel. The FQDN list will be populated based on the configuration added in the SureAccess Configuration tab in Account Settings.
  - Enable Authentication
  - Enables user authentication during SureAccess setup.
  - Review the connection settings before moving to Web & Data Protection.
  - 4. Conf…

- **shared device nfc qr auth** — lastmod 2026-11-20 → 2026-12-01 — <https://docs.42gears.com/suremdm/system-settings/system-settings/account-settings/sureidp/shared-device-nfc-qr-auth> — Windows: medium
  Added:
  + Shared Device Mode (SDM) in SureLock enables multiple frontline workers—such as warehouse operators, retail associates, delivery drivers, and healthcare staff—to share a pool of corporate Android devices while maintaining individual accountability, dynamic profile switching, and seamless application Single Sign-On (SSO).
  + Traditionally, shared device authentication relied on repeated manual entry of usernames and passwords across shift changes, screen locks, and device reboots, creating login friction and operational delays. By integrating SureLock with SureIdP, administrators can configure centralized Shared Device Policies with user identification/invocation, primary authentication, and fast re-authentication.
  + With SureIdP, frontline users can identify themselves via NFC Tap or QR Scan and use SureIdP PIN—alongside passwordless FIDO2 flows where configured—for fast session unlock and re-authentication instead of typing full credentials every time. Once authenticated, SureLock can apply profile switching and launch supported applications with SSO, while still allowing non-SSO or legacy applications to o…
  + Core Capabilities & Fast Unlock Options
  + 1. User Identification & Invocation
  + During sign-in, devices can identify who is using or claiming the shared device:
  + NFC Tap: Users tap an NFC-enabled badge, card, or tag on a supported device (or configured reader) to invoke the login flow and resolve the user account via a mapped identifier (such as Username, Email, or Unique User ID). Where enabled, Tap-to-Logout allows quick session sign-out on a subsequent tap.
  + QR Scan: Users scan a QR code (such as an employee badge or ID card containing an embedded identifier) to invoke sign-in and map the scanned value to the corresponding user profile.
  + 2. Fast Unlock & Re-Authentication Options
  + Rather than forcing frontline workers to repeatedly type full usernames and passwords for every shift start, screen lock, or device restart, SureIdP workflows pair initial verification with faster subsequent access:
  + SureIdP PIN (6-Digit PIN): After initial sign-in and verification with the configured identity provider, users can enroll a 6-digit PIN for fast re-authentication on subsequent logins, screen unlocks, or device reboots.
  + FIDO2 / WebAuthn: Supports passwordless, cryptographic public/private-key authentication (via platform or hardware/NFC FIDO2 authenticators where supported) to eliminate password entry and resist phishing.
  + Key Use Cases & Frontline Scenarios
  + Shift Start & Hot-Swapping Devices: A frontline worker taps an NFC badge or scans a QR badge at the start of a shift. If a different user scans or taps next, the previous session is ended and the new user's workflow and profile are applied.
  + First-Time Login vs. Returning Fast Access: On first use (or user registration), the user authenticates against the configured directory/IdP and sets up their fast unlock factor (such as a 6-digit PIN). On subsequent logins, scanning/tapping followed by PIN entry or FIDO2 speeds up return to work.
  + Screen Lock & Reboot Continuity: When a device locks due to inactivity or restarts during an active workflow, policies can allow fast re-authentication (such as PIN entry) to resume work quickly.
  + Dynamic Profile Switching & Mixed SSO/Non-SSO Apps: Device Profiles can be switched based on mapped user attributes (such as role, department, or user group) and trigger SSO for supported apps while keeping non-SSO apps accessible per device policy.
  + SDM with SureIdP - Related Documentation
  + This guide links to detailed configuration and workflow documentation for each supported integration and authentication method:
  + DocumentFocus & Scope
  + Shared Device Mode with NFC/QR Authentication
  + Configuring NFC tap and QR scan invocation, user ID attribute mapping, profile switching, and device login flows.
  + Shared Device Mode with FIDO2/WebAuthn
  + Passwordless FIDO2/WebAuthn badge or authenticator registration, verification, and passkey lifecycle options…
  Removed:
  - Shared Device Mode with NFC/QR Code Authentication
  - Shared Device Mode with SureIdP enables users to securely access shared Android devices using NFC badges or QR codes. Users authenticate through a configured Identity Provider during their first logi…
  - Shared Device Mode (SDM) allows multiple users to securely share an Android device while maintaining a personalized user session. Each user can access the applications and device configuration assign…
  - With SureIdP integration, users can identify themselves on the shared device using an NFC badge or QR code and authenticate using a configured Identity Provider. After the initial authentication, use…
  - SureIdP can also provide the authentication context required for SSO-enabled applications, allowing applications to sign in automatically after the user successfully logs in to Shared Device Mode. Th…
  - Prerequisites
  - Before configuring Shared Device Mode with SureIdP, ensure the following:
  - SureIdP is configured as the Authentication method in SureLock settings.
  - The required users are available in SureIdP and can be identified through the configured External Identity Provider.
  - Each user's NFC badge or QR code contains a unique identifier that can be mapped to a user attribute.
  - … 37 more removed lines

- **setup windows enrollment settings** — lastmod 2026-09-11 → 2026-12-02 — <https://docs.42gears.com/suremdm/windows-desktop/windows-desktop-manage/windows-device-enrollment/autopilot-enrollment/setup-windows-enrollment-settings> — Windows: high
  Added:
  + <code class="codeBlockLines_e6Vv"><span class="token-line" style="color:#bfc7d5"><span class="token plain">98a7653a-3678-4c69-a0a3-c09ab5d65bdd</span><br></span></code>
  Removed:
  - <code class="codeBlockLines_e6Vv"><span class="token-line" style="color:#bfc7d5"><span class="token plain">8a7653a-3678-4c69-a0a3-c09ab5d65bdd</span><br></span></code>

- **configure windows enrollment settings** — lastmod 2026-09-11 → 2026-12-02 — <https://docs.42gears.com/suremdm/windows-desktop/windows-desktop-manage/windows-device-enrollment/azure-ad-join-enrollment/configure-windows-enrollment-settings> — Windows: high
  Added:
  + <code class="codeBlockLines_e6Vv"><span class="token-line" style="color:#bfc7d5"><span class="token plain">98a7653a-3678-4c69-a0a3-c09ab5d65bdd</span><br></span></code>
  Removed:
  - <code class="codeBlockLines_e6Vv"><span class="token-line" style="color:#bfc7d5"><span class="token plain">8a7653a-3678-4c69-a0a3-c09ab5d65bdd</span><br></span></code>

- **configure windows enrollment settings** — lastmod 2026-09-11 → 2026-12-02 — <https://docs.42gears.com/suremdm/windows-desktop/windows-desktop-manage/windows-device-enrollment/azure-ad-registered-enrollment/configure-windows-enrollment-settings> — Windows: high
  Added:
  + <code class="codeBlockLines_e6Vv"><span class="token-line" style="color:#bfc7d5"><span class="token plain">98a7653a-3678-4c69-a0a3-c09ab5d65bdd</span><br></span></code>
  Removed:
  - <code class="codeBlockLines_e6Vv"><span class="token-line" style="color:#bfc7d5"><span class="token plain">8a7653a-3678-4c69-a0a3-c09ab5d65bdd</span><br></span></code>

- **agent settings windows** — lastmod 2025-12-15 → 2026-12-04 — <https://docs.42gears.com/suremdm/windows-desktop/windows-desktop-manage/windows-device-enrollment/suremdm-agent-windows/install-suremdm-agent-enroll-windows/agent-settings-windows> — Windows: high
  Added:
  + Agent Settings (Windows)
  + On successful launch of the SureMDM Agent application on the device, the SureMDM Agent home screen will appear with Settings options.
  + To view/modify SureMDM Agent settings, follow these steps:
  + Launch the SureMDM Agent application on the device.
  + On the SureMDM Agent home screen, tap Settings.
  + Configure SureMDM Agent Settings:
  + SettingsDescription
  + Settings
  + - Account ID: The Account ID is the identification number for the SureMDM account. Displays the Account ID to which tenant the device is enrolled to.
  + - Server Path: The SureMDM console URL to which devices are enrolled.
  + -Group Path: Indicates the group or folder where the device is categorized within the console
  + Change Device Name
  + -Allows you to assign a custom name to the device. You can choose to set the name manually or automatically based on parameters such as the MAC address, host name, BIOS name, or product serial number. The device name configured here will appear in the device grid of the SureMDM console.
  + Unattended Remote Support
  + -Settings: This option controls how remote support sessions are handled on the device. When set to Allow, sessions can be initiated without user approval. Choosing Deny blocks all remote access attempts. The Prompt option requires user approval before a session begins, while Allow Silently enables sessions to start without notifying the user.
  + Devices
  + Displays a list of devices enrolled by the particular user, along with key details such as device name, operating system, and type. Users can view more information about their enrolled devices.
  + App Store
  + The App Store section displays all applications assigned to the device by the administrator. If no apps have been assigned yet, a message will appear indicating that the app list is currently empty. Users can check back later or contact their administrator for further assistance.
  + Self Service Job
  + The Self Service Job section displays Run Script, OS Update, and BitLocker jobs assigned to the device by the administrator via an Application Policy Profile. It allows end users to execute these jobs on demand, even when the device is offline.
  + File Store
  + The File Store section provides access to files and folders that have been shared with the device by the administrator. It allows users to browse, view, and download documents or resources stored in the shared directory.
  + Just-in-Time Admin
  + The Just-in-Time Admin section allows users to request temporary elevation of privileges from their IT administrator. This feature is used when an application, script, or action requires admin-level access for a limited time. If the feature is not enabled for the current account, a message will prompt the user to contact their administrator for access.
  + Mailbox
  + The Mailbox section allows users to view and manage messages sent by the SureMDM administrator. It provides options to compose new messages, reply to received ones, and clean up the inbox.
  + Troubleshoot
  + This provides key troubleshooting options, including:
  + -Restart Service: Restarts the SureMDM Agent service.
  + -Request Remote Support: Sends a request to the administrator to initiate a remote support session.
  + -Unenroll: Allows users to choose to unenroll and delete the device from the SureMDM console and optionally uninstall the SureMDM Agent from the device.
  + -Collect Logs: Enables saving logs locally and optionally uploading them to SureMDM FileStore.
  + Import-Export Settings: Use this option to export the current SureMDM Agent settings to a File or the cloud. This option can also be used to import settings from the Cloud or a File for quick and easy configuration.

- **application policy** — lastmod 2025-12-30 → 2026-12-04 — <https://docs.42gears.com/suremdm/windows-jobs-and-profiles/profiles-for-windows/application-policy> — Windows: high
  Added:
  + Application Policy Profile
  + The Application Policy profile allows administrators to remotely install and set up applications on the enrolled devices. This functionality simplifies the deployment process, enabling administrators to efficiently manage app distribution and configuration across a fleet of devices.
  + To create a profile to install an application on the enrolled device(s), follow these steps:
  + Navigate to the SureMDM Web Console > Profiles > Windows > Add > Application Policy > Configure.
  + Enter a Profile Name and click Add.
  + On the Select Application Source prompt, choose one of the following options:
  + OptionDescription
  + Applications
  + Use this option to specify the applications that should be installed on the target devices.
  + Self Service Jobs
  + Use this option to deploy Run Script, OS Update, and BitLocker jobs to target devices. These jobs appear in the Self Service Jobs section of the SureMDM Agent, allowing end users to execute them on demand even when the device is offline.
  + Option 1: Applications
  + Select the Applications tile to continue with the standard application deployment workflow:
  + On the Add App prompt, select the following options:
  + App Category:
  + All – Lists all apps available in SureMDM AppStore.
  + EXE – Lists all .exe apps available in SureMDM AppStore.
  + MSI – Lists all .msi apps available in SureMDM AppStore.
  + Web Apps – Lists all Web Apps available in SureMDM AppStore.
  + Microsoft Store for Business – Lists all Microsoft Store for Business apps synced and available in SureMDM AppStore.
  + Third Party Apps – Lists all apps added via Third Party App Catalog in SureMDM AppStore.
  + Apps added via URL – Lists all apps added via a URL in SureMDM AppStore.
  + Select the App Name from the drop-down menu.
  + Depending on the type of app selected, the following options appear:
  + App Version
  + Displays version of the app.
  + Auto Install
  + When enabled, the application will be automatically installed without user intervention based upon the specified Execute Path.
  + Allow Uninstall
  + When enabled, users will be permitted to uninstall the application from the SureMDM App Store. This option is available only if the application is included to the SureMDM App Store.
  + Auto Update
  + When enabled, applications will be automatically updated to the latest version when available in the repository. Performs updates silently without user notification.
  + Include in SureMDM App Store
  + Check this option to include this application in SureMDM App Store.
  + Featured App
  + When checked, this application will be listed in the Featured Apps section on SureMDM App Store client.
  + Download Directory
  + The system path where the file will be downloaded and saved for execution only. Choose the custom path option to customize the download path.
  + Install Arguments (Optional)
  + Modify silent or non-silent installation behavior using install switches or command-line options.
  + … 11 more added lines

## Jamf

### jamf-pro-release-notes — no-change

Kind: jamf-khub · Source: https://learn.jamf.com

No new or changed items.

## Scalefusion

### scalefusion-release-notes — ok

Kind: d360-index · Source: https://help.scalefusion.com/docs/latest-release-notes-year-{year}

#### New (1)

- **Scalefusion November 30th, 2026 Release Notes** — 2026-12-02 — <https://help.scalefusion.com/docs/scalefusion-november-30th-2026-release-notes> — Windows: medium
  > Version Information
  > Scalefusion Dashboard: v68.10.0
  > Scalefusion Bluetooth Manager: v5.3.0
  > Scalefusion macOS MDM Agent: v6.7.12
  > Scalefusion Windows Deployer: v4.1.2.0
  > Scalefusion Linux MDM Agent: v5.4.0
  > Release Notes
  > Application Management for Linux
  > Scalefusion now supports deploying enterprise applications to Linux devices. IT Administrators can upload and deploy the following package types:
  > a. .deb: Debian/Ubuntu family
  > b. .rpm: Fedora/SUSE/Alma family
  > c. .zst: Arch/Manjaro family
  > Securing Input Parameters in Scripts
  > Scalefusion already lets you inject custom properties into scripts and read script output into custom properties. Admins can now also use Input Parameters to avoid hardcoding sensitive data in scripts. This is available for macOS, Linux, and Windows scripts.
  > a. Add a parameter to a script using the format %$script.parameterName%, where $script. is a fixed identifier and parameterName is the parameter's name, such as userName or password.
  > b. After uploading the script, Admins enter the parameter values in the upload wizard.
  > c. These values are securely delivered to devices.
  > As a result, Dashboard Admins cannot view sensitive data in scripts, and the data remains protected even if a script is inadvertently leaked.
  > New Developer APIs
  > New APIs are now available for the following:
  > a. Custom Payload Configurations: Allows third-party systems to read, create, update, delete, and publish custom payload configurations for iOS, macOS, and tvOS. Both MDM and DDM type cust…

### scalefusion-product-updates — no-change

Kind: rss · Source: https://blog.scalefusion.com/category/product-updates/feed/

No new or changed items.

## Ivanti

### ivanti-quarterly-releases — no-change

Kind: html-blocks · Source: https://www.ivanti.com/releases

No new or changed items.

## JumpCloud

### jumpcloud-release-notes — ok

Kind: html-sections · Source: https://jumpcloud.com/support/release-notes-{year}

#### New (2)

- **December 3rd, 2026** — 2026-12-03 — <https://jumpcloud.com/support/release-notes-2026#december-3rd-2026> — Windows: none
  > Enhancement: Hide the Reset Password button in relevant emails
  > Feature: Admin Portal
  > You can now show or hide the Reset Password button in Password Expiration Warning, Password Expiration, and Password Reset emails. Use Reset Password Button in Email Content to enable or disable the button for the selected email. The button is enabled by default.
  > When you disable it, JumpCloud removes the Reset Password button from the email and removes the sentence that tells users to click the button. Update the Message field with reset instructions for your users.
  > See Showing or Hiding the Reset Password Button in Customize Email Templates to learn more.

- **December 1, 2026** — 2026-12-01 — <https://jumpcloud.com/support/release-notes-2026#december-1-2026> — Windows: none
  > Enhancement: PAM Jump Server v29
  > Feature: Privileged Access Management (PAM)
  > Bastion sign-in: PAM Jump Server v29 removes password sign-in over SSH to the Jump Server.
  > Security updates: The release includes security fixes across Jump Server modules.
  > See Update PAM Jump Server for upgrade instructions.
  > November

## ManageEngine

### manageengine-endpoint-central — ok

Kind: csv · Source: https://www.manageengine.com/sites/meweb/images/ems/readme/largenl_readme.csv

#### New (60 shown of 128)

- **11.5.2627.75 · BugFixes · DC:SS:MSP** — 2026-11-27 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Resolved an issue in Device Control that caused high system utilization on agent machines.
  > Type: BugFixes; Products: DC:SS:MSP

- **11.5.2627.75 · BugFixes · DC:SS:MSP:PMP:VMP** — 2026-11-27 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed a breakage in immediate deployment of Office patches for machines under distribution servers.
  > Type: BugFixes; Products: DC:SS:MSP:PMP:VMP

- **11.5.2627.75 · BugFixes · All** — 2026-11-27 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: medium
  > Windows agent file can now be downloaded as a ZIP file containing the agent installer and a configuration file, for improved security.
  > Type: BugFixes; Products: All

- **11.5.2627.61 · BugFixes · DC:SS:MSP:PMP:VMP** — 2026-10-23 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed a vulnerability in sanitizing agent data
  > Type: BugFixes; Products: DC:SS:MSP:PMP:VMP

- **11.5.2627.61 · BugFixes · DC:SS:MSP:PMP:VMP** — 2026-10-23 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed an issue where feature packs bypassed exclusion rules in specific scenarios.
  > Type: BugFixes; Products: DC:SS:MSP:PMP:VMP

- **11.5.2627.59 · BugFixes · ALL** — 2026-10-14 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Tomcat has been upgraded from 9.0.120 to 9.0.122.
  > Type: BugFixes; Products: ALL

- **11.5.2627.59 · BugFixes · DC:MSP:RAP:SS** — 2026-10-13 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed a security issue in Configurations to improve access control over uploaded configuration files.
  > Type: BugFixes; Products: DC:MSP:RAP:SS

- **11.5.2627.54 · BugFixes · DC:MSP:PMP:VMP** — 2026-09-21 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed query inefficiencies causing configuration reports to fail loading.
  > Type: BugFixes; Products: DC:MSP:PMP:VMP

- **11.5.2627.47 · BugFixes · DC:MSP** — 2026-09-07 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Minor enhancements have been made to the Query Reports modules to improve functionality, usability, and security.
  > Type: BugFixes; Products: DC:MSP

- **11.5.2627.46 · BugFixes · DC:MSP** — 2026-09-04 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Minor enhancements have been made to the App Configurations, Query Reports, and Role-Based Access modules to improve functionality, usability, and security.
  > Type: BugFixes; Products: DC:MSP

- **11.5.2627.01 · Enhancements · DC:MSP** — 2026-06-24 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Drive Mapping Configuration now supports custom credentials for SMB network drives, with automatic remapping at user logon for persistent access.
  > Type: Enhancements; Products: DC:MSP

- **11.5.2627.01 · Enhancements · DC:MSP** — 2026-06-24 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Software installation alerts have been enhanced to include the software installed location, providing better visibility into where software is installed on managed devices.
  > Type: Enhancements; Products: DC:MSP

- **11.5.2622.25 · BugFixes · DC:NGAV:ARW** — 2026-08-28 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Minor backup failures caused by the Malware Protection module have been fixed.
  > Type: BugFixes; Products: DC:NGAV:ARW

- **11.5.2622.22 · BugFixes · DC:PMP** — 2026-08-18 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Issues with the Threat Scanner CrowdStrike integration sync have been fixed.
  > Type: BugFixes; Products: DC:PMP

- **11.5.2622.20 · BugFixes · All** — 2026-08-06 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed an issue where unique identification was automatically disabled on agent.
  > Type: BugFixes; Products: All

- **11.5.2622.19 · BugFixes · All** — 2026-08-04 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: medium
  > The issue with the Agent Protection driver causing high CPU utilization on Windows agents has been fixed
  > Type: BugFixes; Products: All

- **11.5.2622.12 · BugFixes · DC:MSP:RAP:SS** — 2026-07-03 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed bulk download issues in the File Manager.
  > Type: BugFixes; Products: DC:MSP:RAP:SS

- **11.5.2622.10 · BugFixes · All** — 2026-07-01 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: medium
  > Issue on agent tray icon causing high CPU utilisation on Windows agents has been fixed.
  > Type: BugFixes; Products: All

- **11.5.2622.08 · BugFixes · DC:MSP:PMP:VMP:SS** — 2026-06-26 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Resolved an issue that caused manual patch deployments to get stuck in Yet To Apply" status."
  > Type: BugFixes; Products: DC:MSP:PMP:VMP:SS

- **11.5.2622.07 · BugFixes · DC** — 2026-06-24 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Issue in selecting user profile while creating deployment template has been fixed.
  > Type: BugFixes; Products: DC

- **11.5.2622.07 · BugFixes · DC** — 2026-06-24 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Issue in updating deployment progress under retry cases has been fixed.
  > Type: BugFixes; Products: DC

- **11.5.2622.07 · BugFixes · DC** — 2026-06-24 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Issue in loading Replicated Images in Image Repository details view has been fixed.
  > Type: BugFixes; Products: DC

- **11.5.2622.05 · BugFixes · DC** — 2026-06-12 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixes a Linux software deployment bug that incorrectly marked packages as Not-Applicable in certain scenarios
  > Type: BugFixes; Products: DC

- **11.5.2616.21 · BugFixes · All** — 2026-07-17 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Resolved an issue causing service restarts during long-running queries in High Availability enabled setups.
  > Type: BugFixes; Products: All

- **11.5.2616.18 · BugFixes · All** — 2026-07-02 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Resolved the connectivity issues between Endpoint Central, Distribution Servers, and agents in specific scenarios
  > Type: BugFixes; Products: All

- **11.5.2616.17 · BugFixes · DC:MSP:VMP:SS** — 2026-06-26 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Enhanced the advanced filter for the InsightVM Vulnerability view
  > Type: BugFixes; Products: DC:MSP:VMP:SS

- **11.5.2616.16 · BugFixes · DC** — 2026-06-24 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Implemented a temporary performance optimization by suspending a feature that was contributing to increased server load, resulting in improved system responsiveness and stability.
  > Type: BugFixes; Products: DC

- **11.5.2616.15 · BugFixes · DC:MSP:SS:RAP** — 2026-06-19 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed remote control access failure in specific scenarios when incomplete certificate chain is present.
  > Type: BugFixes; Products: DC:MSP:SS:RAP

- **11.5.2616.15 · BugFixes · DC:MSP:PMP:VMP:SS** — 2026-06-19 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed an issue where the Antivirus Definition Update deployments stuck in Draft Download InProgress status.
  > Type: BugFixes; Products: DC:MSP:PMP:VMP:SS

- **11.5.2616.12 · BugFixes · All** — 2026-06-05 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed an issue where Active Directory user login failed during LDAP authentication
  > Type: BugFixes; Products: All

- **11.5.2616.12 · BugFixes · All** — 2026-06-05 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Resolved the connectivity issues between Endpoint Central and the Distribution Servers that occurred post PPM upgrade.
  > Type: BugFixes; Products: All

- **11.5.2616.11 · BugFixes · DC** — 2026-06-04 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Issue in OS deployment specific remote office actions has been fixed.
  > Type: BugFixes; Products: DC

- **11.5.2616.10 · BugFixes · All** — 2026-05-29 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > The Nginx component has been upgraded to version 1.29.5.1, and the NginxCustom component has been upgraded to version 1.31.0.1.
  > Type: BugFixes; Products: All

- **11.5.2616.10 · BugFixes · DC:MSP:PMP:VMP:SS** — 2026-05-22 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed an issue with filters in multiple patch views.
  > Type: BugFixes; Products: DC:MSP:PMP:VMP:SS

- **11.5.2616.08 · BugFixes · All** — 2026-05-25 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Tomcat component is upgraded from Version 9.0.115 to 9.0.117
  > Type: BugFixes; Products: All

- **11.5.2616.08 · BugFixes · DC** — 2026-05-22 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Issue in displaying Serial Number in Deployment Status and License Details has been fixed.
  > Type: BugFixes; Products: DC

- **11.5.2616.08 · BugFixes · DC** — 2026-05-22 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Issue of displaying incorrect machine status in License Details has been fixed.
  > Type: BugFixes; Products: DC

- **11.5.2616.08 · BugFixes · DC** — 2026-05-22 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Issue in Recovery configuration during OS Deployment under specific cases has been fixed.
  > Type: BugFixes; Products: DC

- **11.5.2616.08 · BugFixes · DC** — 2026-05-22 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: medium
  > Issue in installing appropriate drivers under specific cases has been fixed.
  > Type: BugFixes; Products: DC

- **11.5.2616.06 · BugFixes · DC:MSP:PMP:VMP:SS** — 2026-05-15 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Addressed a client-side issue affecting the Patch Management view loading experience.
  > Type: BugFixes; Products: DC:MSP:PMP:VMP:SS

- **11.5.2616.06 · BugFixes · DC:MSP:PMP:VMP:SS** — 2026-05-15 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Resolved an issue in the 'Patch Deployment Failed' view where the Failed Patches column was displaying inaccurate data.
  > Type: BugFixes; Products: DC:MSP:PMP:VMP:SS

- **11.5.2616.05 · Enhancements · All** — 2026-05-14 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Agent Notification Server EXE now supports 64-bit architecture for improved scalability and performance.
  > Type: Enhancements; Products: All

- **11.5.2616.04 · BugFixes · DC:MSP:RAP:PMP:SS** — 2026-05-08 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed an issue where remote control failed for machines with identical names in the same domain.
  > Type: BugFixes; Products: DC:MSP:RAP:PMP:SS

- **11.5.2616.04 · BugFixes · DC:MSP:PMP:VMP:RAP:ACP:DCP:SS** — 2026-05-08 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed data mismatch in software inventory between Endpoint Central and ServiceDesk Plus.
  > Type: BugFixes; Products: DC:MSP:PMP:VMP:RAP:ACP:DCP:SS

- **11.5.2616.01 · Features · DC:MSP:ARW:NGAV:SS** — 2026-04-28 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: medium
  > ”Fixed an issue with retrieving .msi file details in the Application Control Module.“
  > Type: Features; Products: DC:MSP:ARW:NGAV:SS

- **11.5.2605.26 · Enhancements · DC:MSP** — 2026-05-29 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Web Content Filter profile now supports Blob URLs.
  > Type: Enhancements; Products: DC:MSP

- **11.5.2605.26 · BugFixes · DC:MSP** — 2026-05-29 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Apple Font profile now supports font file uploads of up to 5 MB.
  > Type: BugFixes; Products: DC:MSP

- **11.5.2605.26 · BugFixes · DC:MSP:PMP:VMP:SS** — 2026-05-29 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed an issue with filters in multiple patch views.
  > Type: BugFixes; Products: DC:MSP:PMP:VMP:SS

- **11.5.2605.24 · BugFixes · DC** — 2026-05-21 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: medium
  > Issue in installing appropriate drivers under specific cases has been fixed.
  > Type: BugFixes; Products: DC

- **11.5.2605.24 · BugFixes · DC** — 2026-05-21 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Issue in Recovery configuration during OS Deployment under specific cases has been fixed.
  > Type: BugFixes; Products: DC

- **11.5.2605.25 · BugFixes · DC:MSP:PMP:VMP:SS** — 2026-05-22 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Resolved a checksum validation error that was causing patch deployment failures on Oracle Linux systems.
  > Type: BugFixes; Products: DC:MSP:PMP:VMP:SS

- **11.5.2605.23 · BugFixes · DC:MSP:PMP:VMP:RAP:ACP:DCP:SS** — 2026-05-15 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Tomcat component is upgraded from Version 9.0.117 to 9.0.118
  > Type: BugFixes; Products: DC:MSP:PMP:VMP:RAP:ACP:DCP:SS

- **11.5.2605.23 · BugFixes · DC:MSP:PMP:VMP:SS** — 2026-05-15 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Resolved an issue in the 'Patch Deployment Failed' view where the Failed Patches column was displaying inaccurate data.
  > Type: BugFixes; Products: DC:MSP:PMP:VMP:SS

- **11.5.2605.23 · Features · DC** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Introducing the Device Timeline feature in DEX Manager, offering a chronological overview of device activity for enhanced monitoring.
  > Type: Features; Products: DC

- **11.5.2605.22 · BugFixes · DC:MSP:VMP:SS** — 2026-05-08 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed incorrect vulnerability detection on Linux caused by epoch version format not being handled in package version comparison.
  > Type: BugFixes; Products: DC:MSP:VMP:SS

- **11.5.2605.20 · BugFixes · DC:MSP:RAP** — 2026-05-04 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Issue where remote sessions failed to initiate under specific scenarios has been fixed.
  > Type: BugFixes; Products: DC:MSP:RAP

- **11.5.2605.20 · BugFixes · DC:MSP:VMP:SS** — 2026-05-04 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Scan failure KB articles are now accessible to users with Vulnerability role.
  > Type: BugFixes; Products: DC:MSP:VMP:SS

- **11.5.2605.20 · BugFixes · All** — 2026-05-04 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Resolved the issue causing the Approved by field to show an incorrect user name after approval.
  > Type: BugFixes; Products: All

- **11.5.2605.18 · BugFixes · DC:MSP:PMP:VMP:SS** — 2026-04-17 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Fixed an issue where Linux endpoints skipped post-deployment reboots.
  > Type: BugFixes; Products: DC:MSP:PMP:VMP:SS

- **11.5.2605.18 · BugFixes · DC:SS** — 2026-04-17 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  > Improved the detection of file extension during data classification in Endpoint DLP module.
  > Type: BugFixes; Products: DC:SS

#### Changed (20)

- **11.5.2627.57 · BugFixes · DC:MSP:BSP** — lastmod 2026-10-07 → 2026-10-10 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: medium
  (changed; no line-level detail)

- **11.5.2627.57 · BugFixes · DC:SS:MSP:PMP:VMP** — lastmod 2026-10-07 → 2026-10-10 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  (changed; no line-level detail)

- **11.5.2627.56 · Enhancements · ALL** — lastmod 2026-10-01 → 2026-10-07 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  (changed; no line-level detail)

- **11.5.2627.54 · BugFixes · DC:MSP:SS:ACP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: BugFixes; Products: DC:MSP:SS:ACP
  Removed:
  - Type: BugFixes; Products: DC:MSP:SS

- **11.5.2622.01 · Enhancements · DC:MSP:SS** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: Enhancements; Products: DC:MSP:SS
  Removed:
  - Type: Enhancements; Products: DC:MSP:SS:VMP

- **11.5.2622.01 · Enhancements · DC:MSP:SS** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: Enhancements; Products: DC:MSP:SS
  Removed:
  - Type: Enhancements; Products: DC:MSP:SS:VMP

- **11.5.2618.02 · BugFixes · DC:MSP:PMP:VMP:RAP:ACP:DCP:SS** — lastmod 2026-05-15 → 2026-05-14 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  (changed; no line-level detail)

- **11.5.2616.04 · BugFixes · DC:MSP:VMP:SS:PMP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: BugFixes; Products: DC:MSP:VMP:SS:PMP
  Removed:
  - Type: BugFixes; Products: DC:MSP:PMP:VMP:SS

- **11.5.2605.07 · BugFixes · DC** — lastmod 2026-03-11 → 2026-03-12 — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  (changed; no line-level detail)

- **11.4.2540.01 · Enhancements · ACP:ARW:BSP:DC:DCP:DLP:PMP:VMP:RAP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: Enhancements; Products: ACP:ARW:BSP:DC:DCP:DLP:PMP:VMP:RAP
  Removed:
  - Type: Enhancements; Products: ACP:ARW:BSP:DC:DCP:DLP:PMP:RAP:VMP

- **11.4.2540.01 · Enhancements · DC:PMP:VMP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: Enhancements; Products: DC:PMP:VMP
  Removed:
  - Type: Enhancements; Products: PMP:VMP:DC

- **11.4.2535.01 · BugFixes · DC:RAP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: BugFixes; Products: DC:RAP
  Removed:
  - Type: BugFixes; Products: RAP:DC

- **11.4.2535.01 · BugFixes · DC:RAP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: BugFixes; Products: DC:RAP
  Removed:
  - Type: BugFixes; Products: RAP:DC

- **11.4.2535.01 · BugFixes · ACP:ARW:BSP:DC:DCP:DLP:PMP:VMP:RAP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: BugFixes; Products: ACP:ARW:BSP:DC:DCP:DLP:PMP:VMP:RAP
  Removed:
  - Type: BugFixes; Products: ACP:ARW:BSP:DC:DCP:DLP:PMP:RAP:VMP

- **11.4.2535.01 · Enhancements · ACP:ARW:BSP:DC:DCP:DLP:PMP:VMP:RAP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: Enhancements; Products: ACP:ARW:BSP:DC:DCP:DLP:PMP:VMP:RAP
  Removed:
  - Type: Enhancements; Products: PMP:RAP:VMP:ACP:ARW:BSP:DC:DCP:DLP

- **11.4.2535.01 · Features · DC:PMP:VMP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: Features; Products: DC:PMP:VMP
  Removed:
  - Type: Features; Products: PMP:VMP:DC

- **11.4.2533.01 · Enhancements · ACP:ARW:BSP:DC:DCP:DLP:PMP:VMP:RAP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: Enhancements; Products: ACP:ARW:BSP:DC:DCP:DLP:PMP:VMP:RAP
  Removed:
  - Type: Enhancements; Products: PMP:RAP:VMP:ACP:ARW:BSP:DC:DCP:DLP

- **11.4.2533.01 · Enhancements · ACP:ARW:BSP:DC:DCP:DLP:PMP:RAP:VMP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: Enhancements; Products: ACP:ARW:BSP:DC:DCP:DLP:PMP:RAP:VMP
  Removed:
  - Type: Enhancements; Products: PMP:RAP:VMP:ACP:ARW:BSP:DC:DCP:DLP

- **11.4.2533.01 · Features · ACP:ARW:BSP:DC:DCP:DLP:PMP:RAP:VMP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: Features; Products: ACP:ARW:BSP:DC:DCP:DLP:PMP:RAP:VMP
  Removed:
  - Type: Features; Products: PMP:RAP:VMP:ACP:ARW:BSP:DC:DCP:DLP

- **11.4.2533.01 · Features · DC:PMP** — <https://www.manageengine.com/products/desktop-central/hotfix-readme.html> — Windows: none
  Added:
  + Type: Features; Products: DC:PMP
  Removed:
  - Type: Features; Products: PMP:DC

