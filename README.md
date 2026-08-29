# Android Mobile Security Assessment

### Static & Dynamic Analysis | AppLock PRO | MobSF | Apktool | ADB

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android\&logoColor=white)
![Static](https://img.shields.io/badge/Analysis-Static-blue)
![Dynamic](https://img.shields.io/badge/Analysis-Dynamic-orange)
![MobSF](https://img.shields.io/badge/MobSF-v4.5.2-red)
![Apktool](https://img.shields.io/badge/Apktool-2.7.0-purple)
![Status](https://img.shields.io/badge/Status-Completed-success)

> Authorized security assessment of a personally owned Android device combining static analysis, dynamic validation, and device-security baseline testing.

---

## Executive Summary

This project presents a controlled Android security assessment performed against a personally owned **itel P682LP running Android 11**.

The deep-analysis target was **AppLock PRO v5.7.7**. The assessment combined automated tooling with manual validation to distinguish genuine security weaknesses from scanner warnings, third-party SDK behavior, and configuration observations.

### Assessment Highlights

| Assessment Area            | Result                   |
| -------------------------- | ------------------------ |
| Static Analysis            | ✅ Completed              |
| Dynamic Analysis           | ✅ Completed              |
| Device Security Baseline   | ✅ Completed              |
| MobSF Analysis             | ✅ Completed              |
| APK Integrity Verification | ✅ SHA-256                |
| Authentication Testing     | ✅ Passed tested controls |
| Exported Component Review  | ✅ Completed              |
| Network Security Review    | ✅ Completed              |

---

## Target

**Device:** itel P682LP
**Operating System:** Android 11
**Application:** AppLock PRO 5.7.7
**Package:** `com.ibragunduz.applockpro`

### Application Configuration

| Property     | Value |
| ------------ | ----- |
| Version      | 5.7.7 |
| Version Code | 57700 |
| Minimum SDK  | 24    |
| Target SDK   | 35    |
| UID          | 10230 |

---

## Assessment Methodology

```text
                    ANDROID SECURITY ASSESSMENT
                              │
             ┌────────────────┼────────────────┐
             │                │                │
      STATIC ANALYSIS   DYNAMIC ANALYSIS   DEVICE BASELINE
             │                │                │
       MobSF / Apktool     ADB / scrcpy       ADB Properties
             │                │                │
      Manifest Review     PIN Testing       Verified Boot
      Code Analysis      Lock Testing       Encryption
      Network Config     Service Testing    SELinux
      Components         Overlay Testing    Bootloader
      Permissions        Recents Testing    Patch Level
```

### Static Analysis

* MobSF v4.5.2
* Apktool
* AndroidManifest.xml review
* Network Security Configuration analysis
* Permission review
* Exported component analysis
* Code-analysis review
* APK integrity verification

### Dynamic Analysis

* ADB over Wireless Debugging
* AppLock PRO runtime behavior
* Wrong PIN validation
* Correct PIN validation
* Lock/unlock persistence
* Service-stop validation
* Application force-stop validation
* Recents exposure testing
* Runtime overlay inspection
* Limited runtime network observation

### Device Security Baseline

* Verified Boot
* Bootloader state
* Device encryption
* SELinux
* ADB/root context
* Android version
* Security patch level

---

## Tools & Technologies

`Kali Linux` · `ADB` · `scrcpy` · `MobSF` · `Apktool` · `Android Package Manager` · `SHA-256` · `grep`

---

## Security Findings

| ID     | Finding                                            | Severity                  | Final Classification               |
| ------ | -------------------------------------------------- | ------------------------- | ---------------------------------- |
| F-01   | Cleartext traffic permitted for configured domains | Moderate                  | ✅ Confirmed configuration weakness |
| F-02   | Minimum SDK supports Android 7.0                   | Low / Hardening           | ⚠️ Observation                     |
| F-03   | Multiple exported components                       | Moderate / Attack Surface | ⚠️ Exploit not demonstrated        |
| F-04   | Potential hardcoded sensitive information          | Informational             | ❌ Not confirmed                    |
| F-05   | Insecure RNG usage                                 | Informational             | ❌ Not confirmed                    |
| F-06   | Raw SQLite / possible SQL injection                | Informational             | ❌ Not confirmed                    |
| F-07   | External storage access                            | Informational             | ❌ Not confirmed                    |
| F-08   | Temporary file usage                               | Informational             | ❌ Not confirmed                    |
| F-09   | MD5 / SHA-1 usage                                  | Informational             | ❌ Not confirmed                    |
| OBS-05 | Outdated Android security patch                    | Moderate Hardening        | ⚠️ Confirmed                       |

---

## F-01 — Cleartext Traffic Configuration

The application's Network Security Configuration explicitly permits cleartext traffic for:

```text
127.0.0.1
admost.com
```

The configuration was independently verified in the decoded APK.

### Validation

**Confirmed:** cleartext traffic is permitted by configuration.

**Not demonstrated:** sensitive application data being transmitted over cleartext HTTP during the controlled runtime observation.

### Recommendation

* Remove unnecessary cleartext exceptions.
* Prefer HTTPS for remote communication.
* Restrict localhost exceptions to required functionality.
* Review third-party SDK network configuration.

---

## F-03 — Exported Components

Multiple application components were identified with external accessibility, including security-sensitive services such as:

* `AppLockService`
* `NotificationService`
* `PermissionBridgeActivity`
* `MainActivity`
* `NotificationSecurityActivity`

### Runtime Validation

`AppLockService` was successfully invoked through the authorized ADB shell and observed running as a foreground service.

However, controlled testing did **not** demonstrate:

* PIN bypass
* Privilege escalation
* Unauthorized protected-app access
* Loss of protection after service termination

Therefore, the exported state is classified as an **attack-surface/security-design observation**, not a confirmed exploitable vulnerability.

---

## Dynamic Validation Results

### Authentication & Lock Controls

| Test                   | Result                           |
| ---------------------- | -------------------------------- |
| Wrong PIN              | ✅ Rejected                       |
| Correct PIN            | ✅ Required                       |
| Repeated lock/unlock   | ✅ Protection remained functional |
| AppLockService stop    | ✅ Protection remained            |
| AppLock PRO force-stop | ✅ Protection remained            |
| Recents exposure       | ✅ Protected content not observed |

### Runtime Overlay

During the lock-screen state, an AppLock PRO `APPLICATION_OVERLAY` window was observed using:

```text
package=com.ibragunduz.applockpro
appop=SYSTEM_ALERT_WINDOW
```

The runtime focus also shifted to the AppLock PRO overlay while the protected TikTok activity remained the underlying application.

---

## Device Security Baseline

| Control           | Result                     |
| ----------------- | -------------------------- |
| Verified Boot     | ✅ `green`                  |
| Bootloader        | ✅ Locked                   |
| Device Encryption | ✅ Enabled                  |
| SELinux           | ✅ Enforcing                |
| Root via ADB      | ✅ No root shell accessible |
| Screen Lock       | ✅ PIN configured           |
| Security Patch    | ⚠️ `2023-07-05`            |
| ADB Debugging     | ⚠️ Enabled for assessment  |

### Device Hardening Concern

The assessed device reports a **2023-07-05 security patch level** on Android 11.

This should be treated as a significant hardening concern and reviewed against the latest security update supported by the device/vendor.

---

## APK Integrity

SHA-256 verification was performed on the acquired APK components.

| Component   | SHA-256                                                            |
| ----------- | ------------------------------------------------------------------ |
| `base.apk`  | `f592f20bc9204153ac0db0ce933a8ab5a6ae7eb70b09cf3a977faafdcccebc21` |
| `arm64.apk` | `398262f25fcdb1594c37738a8e74bfa26924ee8c717a15e074e3c1b4a9be2a1d` |
| `en.apk`    | `891ea013e1650faf9d2e6af334b8c9c84b0e9b64b14b92f26ca833ecd2f98332` |
| `xhdpi.apk` | `c9248bd0d402ba431dd02861108ae57bdd9d4fe8ea76b328e9040771d5b99952` |

---

## MobSF Results

MobSF reported:

* **Security Score:** 45/100
* **Network Security:** 2 High scanner findings
* **Manifest Analysis:** 1 High + multiple Warnings
* **Code Analysis:** 4 High, 10 Warning, 3 Informational
* **Tracker Detection:** 20 / 432 tracker signatures

Scanner findings were treated as **candidate findings**, not automatically confirmed vulnerabilities.

> Automated scanning identifies candidates; manual validation establishes security impact.

---

## Privacy Observation

The application contains advertising, analytics, Firebase, and tracker-related components.

MobSF detected:

**20 tracker signatures out of 432**

This is documented as a **privacy observation**, not automatically as a security vulnerability.

---

## Positive Security Controls

The following controls were successfully observed:

* ✅ Verified Boot reported `green`
* ✅ Bootloader locked
* ✅ Device encryption enabled
* ✅ SELinux enforcing
* ✅ No root shell through tested ADB context
* ✅ Wrong PIN rejected
* ✅ Correct PIN required
* ✅ Lock persisted through tested service-stop scenario
* ✅ Lock persisted through application force-stop scenario
* ✅ Protected content not exposed through tested Recents flow

---

## Evidence Handling

The public repository intentionally contains only sanitized, portfolio-safe artifacts.

### Included

* Final assessment report
* Device security baseline
* Assessment methodology
* Final report integrity hash

### Excluded

* Raw APK binaries
* Decoded application source
* Large runtime logs
* Private device information
* Credentials or tokens
* Unnecessary sensitive artifacts

The complete raw evidence remains stored separately in the private assessment archive.

---

## Project Structure

```text
Android-Mobile-Security-Assessment-Static-Dynamic-Analysis/
│
├── README.md
│
├── evidence/
│   ├── device_security_baseline.txt
│   └── final_report_sha256.txt
│
└── report/
    └── android_mobile_security_assessment.md
```

---

## Key Lessons Learned

This assessment demonstrates why professional mobile security testing should combine:

**Automated Scanning + Manual Analysis + Runtime Validation**

A scanner warning should not automatically be treated as an exploitable vulnerability.

The AppLock PRO assessment demonstrated that exported components can create meaningful attack surface without necessarily resulting in an authentication bypass or privilege escalation.

---

## Recommended Remediation

### Device

1. Install the latest vendor-supported Android security update.
2. Disable ADB/Wireless Debugging after assessment completion.
3. Disable Developer Options when not required.
4. Maintain strong screen-lock protection.

### Application

1. Remove unnecessary cleartext traffic exceptions.
2. Restrict unnecessary exported components.
3. Protect security-sensitive components with appropriate permissions.
4. Validate authorization before sensitive operations.
5. Review third-party SDK security and privacy exposure.
6. Keep cryptographic and storage practices aligned with modern security requirements.

---

## Assessment Limitations

This assessment was performed within a controlled personal-device scope.

It did not include:

* Full packet-level network capture campaign
* Full device-wide storage forensics
* Credential/PIN extraction or cracking
* Backend testing of third-party services
* Exhaustive security testing of every installed application

Therefore, this report represents the security posture established by the **performed assessment scope**, not a guarantee that no undiscovered issue exists elsewhere on the device.

---

## Overall Assessment

### Risk Posture

**Moderate Hardening Exposure**

No critical or high-impact exploitable vulnerability was demonstrated during the authorized testing performed.

The most important actions are:

**1. Update the outdated device security patch**
**2. Remove unnecessary cleartext network exceptions**
**3. Review exported security-sensitive components**
**4. Disable ADB/Wireless Debugging after testing**

---

## Disclaimer

This project was conducted exclusively against a personally owned device for authorized defensive security assessment and learning purposes.

No unauthorized third-party systems, accounts, credentials, or private data were targeted.

---

### Assessment Status

**Completed**

**Assessment Type:** Static & Dynamic Android Security Assessment

