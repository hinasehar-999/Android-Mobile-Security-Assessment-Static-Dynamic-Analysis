# ANDROID MOBILE SECURITY ASSESSMENT

## Personal Android Device Security Review

**Assessment Type:** Authorized Personal Device Security Assessment
**Assessment Status:** Completed
**Assessment Environment:** Kali Linux Virtual Machine
**Primary Tools:** ADB, MobSF v4.5.2, Apktool 2.7.0
**Testing Model:** Static Analysis, Runtime Validation, Device Security Baseline

---

# 1. Executive Summary

This assessment evaluates the security posture of a personally owned Android device through a controlled and authorized mobile security assessment.

The assessment covers device-level security controls, application inventory, selected application static analysis, application attack surface, network-security configuration, local-storage indicators, authentication-related security controls, and privacy observations.

A secure ADB-over-Wireless-Debugging connection was established between the Android device and Kali Linux. Device baseline information and the installed third-party application inventory were collected and preserved as evidence.

AppLock PRO (`com.ibragunduz.applockpro`) was selected as the initial application for deeper static analysis. The application APK and its split APK components were acquired directly from the authorized personal device. SHA-256 hashes were recorded to establish evidence integrity.

MobSF v4.5.2 was used to perform static analysis of the application. The analysis identified multiple security observations, including exported components, minimum Android SDK compatibility, potential hardcoded values, cryptographic API usage, storage-related APIs, and network-security configuration.

Manual validation demonstrated that several scanner-generated findings were attributable to third-party libraries or did not independently demonstrate an exploitable vulnerability. A network-security configuration weakness was confirmed in the analyzed APK, where cleartext traffic is explicitly permitted for `127.0.0.1` and `admost.com`. However, actual sensitive-data transmission over cleartext HTTP has not been established during the current assessment phase.

The assessment remains in progress. Additional device-wide security checks, application-level validation, network observations, and final risk classification will be performed before the assessment is considered complete.

---

# 2. Assessment Objectives

The primary objectives of this assessment are:

1. Establish a security baseline for the Android device.
2. Identify the installed application attack surface.
3. Analyze selected applications for security weaknesses.
4. Review application permissions and exported components.
5. Assess network-security configuration and cleartext-traffic exposure.
6. Identify potential insecure storage and cryptographic practices.
7. Review authentication and device access-control configurations.
8. Identify privacy and third-party tracking observations.
9. Validate automated scanner findings through manual testing.
10. Produce an evidence-based mobile security assessment report.

---

# 3. Scope

## 3.1 In-Scope Assets

The assessment covers:

* Personally owned Android device
* Android operating system configuration
* Installed third-party applications
* Selected application APK files
* Application manifest and component configuration
* Application network-security configuration
* Application static code-analysis results
* Device security settings relevant to mobile hardening
* Authorized runtime behavior of selected applications

## 3.2 Out-of-Scope Assets

The following are not intentionally targeted:

* Third-party systems without authorization
* Other users' devices or accounts
* Unauthorized access to external services
* Credential theft
* Password or PIN extraction
* Session-token theft
* Unauthorized access to private messages or personal data
* Destructive or irreversible testing

Testing is restricted to the personally owned device and authorized application-analysis activities.

---

# 4. Authorization and Testing Ethics

Testing was performed against the assessor's personally owned Android device.

The purpose of the assessment is defensive security validation and professional security assessment practice. Testing activities were limited to controlled actions required to identify and validate security weaknesses.

No attempt was made to obtain or disclose real account passwords, PINs, OTPs, recovery codes, private messages, authentication cookies, or other sensitive credentials.

---

# 5. Assessment Environment

## 5.1 Kali Linux Environment

| Component            | Value                                        |
| -------------------- | -------------------------------------------- |
| Virtual Machine RAM  | 8 GB                                         |
| CPU                  | 4 cores                                      |
| Disk                 | 120 GB                                       |
| Available filesystem | Approximately 53 GB at baseline verification |
| ADB                  | Wireless Debugging                           |
| Docker               | Enabled                                      |
| MobSF                | v4.5.2                                       |
| Apktool              | 2.7.0-dirty                                  |

The Kali VM was upgraded from approximately 4 GB to 8 GB RAM to support resource-intensive APK static analysis and decompilation.

---

# 6. Target Device Information

| Attribute                | Value                     |
| ------------------------ | ------------------------- |
| Device Model             | itel P682LP               |
| Android Version          | Android 11                |
| Android SDK              | API 30                    |
| CPU ABI                  | arm64-v8a                 |
| Security Patch Level     | 2023-07-05                |
| Device Encryption        | Enabled                   |
| Screen Lock              | PIN configured            |
| Biometric Authentication | Face unlock configured    |
| ADB Debugging            | Enabled during assessment |
| Developer Options        | Enabled during assessment |

### Security Observation

Device encryption was confirmed as enabled.

A PIN-based screen lock and face authentication were manually confirmed on the device.

ADB and Developer Options were enabled specifically to support the authorized security assessment. These settings should be disabled after completion of testing unless they are intentionally required.

---

# 7. Application Inventory

The device contained multiple third-party applications. A package inventory was collected using Android Package Manager and stored as evidence.

Examples of identified third-party applications included:

* WhatsApp
* Instagram
* Snapchat
* TikTok
* AppLock PRO
* V380 Pro
* Multiple games and utility applications

The complete package inventory is stored in:

`Evidence/third_party_packages.txt`

---

# 8. Evidence Acquisition

## 8.1 Selected Application

**Application:** AppLock PRO
**Package:** `com.ibragunduz.applockpro`

The application was selected as the initial deep-analysis target because it provides security-sensitive functionality such as application locking, privacy protection, notification protection, and authentication-related controls.

## 8.2 APK Components Acquired

The installed application was identified as a split APK installation consisting of:

* `base.apk`
* `split_config.arm64_v8a.apk`
* `split_config.en.apk`
* `split_config.xhdpi.apk`

Total acquired APK size was approximately 106 MB.

---

# 9. APK Integrity

SHA-256 hashes were calculated immediately after APK acquisition.

## Base APK

**SHA-256:**

`f592f20bc9204153ac0db0ce933a8ab5a6ae7eb70b09cf3a977faafdcccebc21`

The base APK hash was rechecked later during the assessment and remained unchanged.

Additional hashes for the split APK components are stored in:

`Evidence/app_hashes.txt`

---

# 10. Application Information

| Attribute         | Value                       |
| ----------------- | --------------------------- |
| Application Name  | AppLock PRO                 |
| Package Name      | `com.ibragunduz.applockpro` |
| Version Name      | 5.7.7                       |
| Version Code      | 57700                       |
| APK Size          | 99.25 MB                    |
| Target SDK        | 35                          |
| Minimum SDK       | 24                          |
| MobSF Version     | 4.5.2                       |
| Security Score    | 45/100                      |
| Tracker Detection | 20/432                      |

The MobSF-generated machine-readable report is stored at:

`Reports/applock_mobsf_report.json`

The report integrity hash is stored at:

`Evidence/mobsf_report_hash.txt`

---

# 11. Static Analysis Methodology

Static analysis was performed using:

* MobSF v4.5.2
* Apktool 2.7.0
* Android Package Manager
* SHA-256 hashing
* Grep-based source inspection
* Android package metadata inspection

The APK was decoded using Apktool to inspect:

* AndroidManifest.xml
* Network Security Configuration
* Application components
* Services
* Activities
* Application code references
* Storage-related functionality
* Network references

---

# 12. MobSF Static Analysis Summary

MobSF reported:

* Security Score: 45/100
* Network Security: 2 High scanner findings
* Manifest Analysis: 1 High and multiple Warning observations
* Code Analysis: 4 High, 10 Warning, and 3 Informational scanner findings
* Tracker Detection: 20 detected trackers

MobSF results were treated as **candidate findings**, not automatically confirmed vulnerabilities.

Manual validation was performed to distinguish application-owned security weaknesses from third-party library behavior and scanner false positives.

---

# 13. Finding Register

| ID     | Finding                                                      | Scanner Status          | Current Assessment Status                       |
| ------ | ------------------------------------------------------------ | ----------------------- | ----------------------------------------------- |
| F-01   | Cleartext traffic permitted for `127.0.0.1` and `admost.com` | High                    | Configuration confirmed; runtime impact pending |
| F-02   | Minimum SDK allows Android 7.0 installation                  | High                    | Contextual / Low                                |
| F-03   | Multiple exported application components                     | Warning                 | Manual validation required                      |
| F-04   | Potential hardcoded sensitive information                    | Warning                 | Not confirmed                                   |
| F-05   | Insecure random number generator                             | Warning                 | Not confirmed in application-owned code         |
| F-06   | Raw SQLite / possible SQL injection                          | Warning                 | Not confirmed in application-owned code         |
| F-07   | External storage access                                      | Warning                 | Not confirmed as sensitive data exposure        |
| F-08   | Temporary file usage                                         | Warning                 | Not confirmed in application-owned code         |
| F-09   | MD5 / SHA-1 usage                                            | Warning                 | Not confirmed in application-owned code         |
| OBS-01 | Sensitive information logging                                | Informational           | Observation                                     |
| OBS-02 | Tracker detection                                            | Informational           | Privacy observation                             |
| OBS-03 | Firebase / Remote Config                                     | Informational / Warning | Configuration observation                       |
| OBS-04 | ADB / Developer Options enabled                              | —                       | Assessment configuration                        |

---

# 14. Finding F-01 — Cleartext Traffic Permitted

## Title

**Cleartext Traffic Permitted by Network Security Configuration**

## Severity

**Pending final risk classification**

MobSF initially classified the observation as **High**.

## CWE

CWE-319 — Cleartext Transmission of Sensitive Information

## Description

The application's Android Network Security Configuration explicitly permits cleartext traffic for two configured domains:

* `127.0.0.1`
* `admost.com`

The configuration was identified as:

`res/xml/applovin_network_security_config.xml`

## Static Evidence

Decoded configuration confirmed:

`cleartextTrafficPermitted="true"`

for both configured domains.

## Additional Evidence

The APK contains AdMost SDK integration references, confirming that AdMost functionality is present in the application package.

However, the static code review did not identify a direct `http://admost.com/...` application endpoint.

## Validation Status

**Configuration weakness confirmed.**

Controlled runtime observation did not demonstrate AppLock PRO transmitting sensitive data over cleartext HTTP to the configured domains.

## Impact

If sensitive application data were transmitted through a cleartext HTTP channel governed by this configuration, confidentiality and integrity of that traffic could potentially be exposed to network-level attackers.

## Current Risk Assessment

At the current stage, the finding should not be presented as a confirmed high-impact data exposure.

## Recommendation

* Disable cleartext traffic wherever operationally possible.
* Prefer HTTPS for all network communication.
* Restrict cleartext exceptions to strictly necessary local functionality.
* Review third-party SDK configuration.
* Confirm that security-sensitive data is never sent through HTTP.

---

# 15. Finding F-02 — Minimum Android SDK

## Title

**Application Supports Older Android Versions**

## Scanner Severity

High

## Observed Configuration

`minSdk = 24`

This allows the application to be installed on Android 7.0 or later.

## Assessment

The assessor's device runs Android 11, therefore the observed minimum SDK does not directly represent a vulnerability on the assessed device.

This should be treated as a compatibility and security-hardening observation rather than a directly exploitable vulnerability against the current device.

## Recommended Action

Where product requirements permit, increase the minimum supported Android version to an appropriately maintained API level.

---

# 16. Finding F-03 — Exported Application Components

## Description

MobSF identified multiple application-owned Activities and Services configured with:

`android:exported="true"`

Examples include:

* `SplashActivity`
* `MainActivity`
* `NotificationSecurityActivity`
* `PermissionBridgeActivity`
* `ImageCropActivity`
* `DesignActivity`
* `WelcomeActivity`
* `RevenueCatPaywallActivity`
* `AppLockService`
* `NotificationService`

## Security Consideration

An exported component can be externally invoked by another application. However, exported status alone does not prove a security vulnerability.

The security impact depends on:

* required permissions
* access-control checks
* intent handling
* sensitive operations performed
* authentication state
* attacker-controlled input

## Runtime Validation

`PermissionBridgeActivity` was directly invoked during authorized testing.

Observed result:

`Status: ok`

The runtime evidence was saved to:

`Evidence/permission_bridge_launch.txt`

## Assessment Status

**Exposed component confirmed. Exploitable authorization bypass not demonstrated.**

## Recommendation

* Restrict exported components to those that genuinely require external access.
* Apply appropriate signature-level permissions where applicable.
* Validate authentication and authorization before performing sensitive operations.
* Validate and constrain externally supplied Intent data.

---

# 17. Finding F-04 — Potential Hardcoded Sensitive Information

## Description

MobSF reported potential hardcoded sensitive information.

The scanner identified thousands of string-like candidates, including values associated with configuration, SDKs, identifiers, and application metadata.

Manual filtering showed that many flagged locations were unrelated to actual application credentials.

The analysis did not establish the presence of a confirmed plaintext password or private credential belonging to the application.

## Assessment Status

**Not confirmed.**

## Recommendation

* Avoid embedding privileged credentials in client applications.
* Use server-side secret management.
* Treat mobile application code and resources as potentially recoverable by an attacker.

---

# 18. Finding F-05 — Insecure Random Number Generator

## Description

MobSF identified insecure random-number-generation usage.

Manual filtering showed that no application-owned `com/ibragunduz/applockpro` files were identified in the MobSF's insecure-RNG file list.

## Assessment Status

**Not confirmed in application-owned code.**

The observation is likely attributable to included third-party libraries or SDKs.

---

# 19. Finding F-06 — Raw SQLite Query / SQL Injection

## Description

MobSF identified raw SQLite queries.

Manual filtering did not identify application-owned files under:

`com/ibragunduz/applockpro`

within the reported raw-query locations.

## Assessment Status

**SQL injection not confirmed.**

The presence of raw SQLite usage in third-party libraries does not independently prove SQL injection.

---

# 20. Finding F-07 — External Storage Access

## Description

MobSF identified external-storage access and one application-owned reference:

`com/ibragunduz/applockpro/core/utils/MemoryHelper.java`

Manual examination of the decoded class indicated functionality related to external-memory/storage statistics, including methods such as:

* `statExternalMemory`
* `getExternalMemoryUsage`
* `isStorageAvailable`

The evidence did not demonstrate storage of sensitive application data in publicly accessible external storage.

## Assessment Status

**Not confirmed as a sensitive-data exposure vulnerability.**

---

# 21. Finding F-08 — Temporary File Usage

## Description

MobSF reported temporary-file usage.

Manual filtering did not identify application-owned files under:

`com/ibragunduz/applockpro`

for the corresponding MobSF finding.

## Assessment Status

**Not confirmed in application-owned code.**

---

# 22. Finding F-09 — MD5 / SHA-1 Usage

## Description

MobSF reported weak hashing algorithms including MD5 and SHA-1.

Manual filtering did not identify application-owned code associated with the corresponding MobSF MD5/SHA-1 finding categories.

## Assessment Status

**Not confirmed in application-owned security-sensitive code.**

Use of weak hashes within third-party SDKs or non-security contexts should not automatically be treated as a vulnerability.

---

# 23. Privacy Observation — Tracker Detection

MobSF reported:

**20 trackers detected out of 432 tracker signatures**

This observation indicates the presence of third-party tracking or advertising-related SDK indicators in the analyzed APK.

Tracker detection should be treated as a privacy observation rather than a direct security vulnerability.

---

# 24. Firebase / Remote Configuration Observation

Static analysis identified Firebase functionality, including:

* Firebase database integration
* Firebase Remote Config

Remote configuration data included application behavior, advertising settings, feature flags, application version mappings, and other operational configuration.

The presence of Firebase configuration does not itself establish a vulnerability.

Further backend authorization testing would require explicit authorization and is not included in the current static-analysis scope.

---

# 25. Certificate Analysis

The application was identified as signed.

Observed signature schemes included:

* v2 signature: True
* v3 signature: True

The certificate used:

* RSA public key
* 4096-bit key
* SHA-256 certificate hashing

MobSF reported no certificate-analysis High or Warning findings.

---

# 26. Device Security Baseline

The following device-level controls were observed:

| Control           | Result                    |
| ----------------- | ------------------------- |
| Device Encryption | Enabled                   |
| PIN Lock          | Configured                |
| Face Unlock       | Configured                |
| Android Version   | 11                        |
| Security Patch    | 2023-07-05                |
| ADB Debugging     | Enabled during assessment |
| Developer Options | Enabled during assessment |

## Hardening Observation

The Android security patch level is significantly older than the current assessment date.

Because Android patch availability depends on device/vendor support, the patch date should be recorded as a significant hardening concern and investigated against the device's supported update lifecycle.

ADB and Developer Options should be disabled after completion of security testing.

---


# 27A. Dynamic Validation Results

The following controlled runtime tests were completed against the personally owned device and AppLock PRO:

| Test | Result | Classification |
|---|---|---|
| Wrong PIN attempt | Rejected | Pass |
| Correct PIN authentication | Required for unlock | Pass |
| Repeated lock/unlock cycle | Protection remained functional | Pass |
| AppLockService stop | Protected app still required PIN | Pass |
| AppLock PRO force-stop | Protected app still required PIN | Pass |
| Recents exposure test | Protected content not observed | Pass |
| Runtime overlay inspection | AppLock PRO overlay observed | Confirmed implementation |
| AppLockService start request | Service entered foreground state | Attack-surface validation |
| Cleartext runtime observation | No sensitive cleartext transmission demonstrated | Not confirmed |

The exported-component findings therefore remain security-design/attack-surface observations unless future testing demonstrates an unauthorized security impact.

# 27. Evidence Repository

The following evidence artifacts have been collected:

## APK Evidence

* `APK/base.apk`
* `APK/split_config.arm64_v8a.apk`
* `APK/split_config.en.apk`
* `APK/split_config.xhdpi.apk`

## Evidence

* `Evidence/app_hashes.txt`
* `Evidence/apk_inventory.txt`
* `Evidence/third_party_packages.txt`
* `Evidence/mobsf_report_hash.txt`
* `Evidence/mobsf_findings_summary.txt`
* `Evidence/applock_package_dump.txt`
* `Evidence/network_url_references.txt`
* `Evidence/admost_references.txt`
* `Evidence/localhost_http_reference.txt`
* `Evidence/permission_bridge_launch.txt`
* `Evidence/device_baseline.txt`

## Reports

* `Reports/applock_mobsf_report.json`
* `Reports/applock_mobsf_report_pretty.json`

## Extracted Application Data

* `Exports/network_config/applovin_network_security_config.xml`
* `Exports/applock_decoded/`

---

# 28. Methodology

The assessment followed the following methodology:

1. Define scope and authorization.
2. Establish ADB connectivity.
3. Collect device baseline.
4. Enumerate installed applications.
5. Select security-relevant application for deeper analysis.
6. Acquire APK components.
7. Calculate SHA-256 evidence hashes.
8. Perform MobSF static analysis.
9. Export and preserve machine-readable results.
10. Decode the APK with Apktool.
11. Manually validate scanner findings.
12. Separate application-owned code from third-party SDK code.
13. Perform controlled runtime component validation.
14. Record evidence.
15. Assign final severity only after validation.
16. Complete device-wide security assessment.
17. Produce final risk matrix and remediation plan.

---

# 29. Current Risk Posture

At the current stage, the assessment has identified several security observations but has **not yet established a critical or high-impact exploitable vulnerability** on the assessed personal device.

The strongest currently confirmed application-level issue is the explicit allowance of cleartext traffic for specific configured domains. Its runtime security impact remains under validation.

The application also exposes multiple exported components, but no authentication or authorization bypass has yet been demonstrated.

Several additional MobSF warnings were reviewed and were found to be associated with third-party libraries or insufficient evidence for a confirmed vulnerability.

---

# 30. Recommendations

## Immediate Device Hardening

1. Install the latest vendor-supported Android security updates if available.
2. Disable Wireless Debugging after assessment completion.
3. Disable Developer Options when not required.
4. Maintain PIN and biometric protection.
5. Review unnecessary permissions for installed applications.

## Application Security

1. Eliminate unnecessary cleartext traffic permissions.
2. Review exported activities and services.
3. Protect sensitive components with appropriate permissions.
4. Validate authorization before sensitive operations.
5. Avoid embedding privileged secrets in client applications.
6. Review third-party SDKs and advertising/tracking components.
7. Ensure sensitive data is not stored in shared/public storage.
8. Use modern cryptographic primitives in security-sensitive code.
9. Minimize application attack surface and unnecessary exported components.

---

# 31. Assessment Limitations

This report represents the current assessment state.

The assessment was intentionally limited to the defined personal-device scope and selected AppLock PRO deep analysis. A full packet-level network campaign, complete storage forensics, and exhaustive security testing of every installed application were outside the completed scope.

The findings in this report are therefore final for the performed assessment scope. They should not be interpreted as a guarantee that no undiscovered vulnerability exists elsewhere on the device or within other applications.

---

# 32. Conclusion

The assessment successfully established a controlled mobile-security testing environment and collected a verifiable evidence set from the personally owned Android device.

The initial AppLock PRO assessment demonstrated the importance of manually validating automated scanner results. Multiple MobSF findings were investigated and several were determined not to represent confirmed application-owned vulnerabilities.

A cleartext network-security configuration weakness was confirmed within the APK. Controlled runtime observation did not demonstrate sensitive information being transmitted over cleartext HTTP to the configured domains.

Multiple exported components were confirmed, but the tested AppLockService did not produce an authentication bypass or loss of protection. AppLock PRO's core PIN-based protection remained effective during the performed negative and persistence tests.

Device-level controls including Verified Boot, encryption, bootloader locking, SELinux enforcement, and the absence of an accessible root shell were positive results. The reported 2023-07-05 security patch level remains the most significant device-hardening concern.

---

# 33. Assessment Status

**Current Status:** Completed

**Next Assessment Phase:**

Device-wide security assessment followed by application-level security checks for selected high-value applications.

**Final Report Status:** Final
