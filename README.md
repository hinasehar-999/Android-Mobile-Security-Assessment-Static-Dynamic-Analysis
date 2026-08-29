# Android Mobile Security Assessment

Authorized security assessment of a personally owned Android device.

## Scope

- Android device security baseline
- APK static analysis
- MobSF analysis
- Android manifest/component review
- Network security configuration review
- Controlled runtime validation
- AppLock PRO authentication and lock-enforcement testing

## Target

- Device: itel P682LP
- Android: 11
- Application: AppLock PRO 5.7.7

## Key Results

- Verified Boot: Green
- Bootloader: Locked
- Device Encryption: Enabled
- SELinux: Enforcing
- No root shell through tested ADB context
- Wrong PIN rejected
- Correct PIN required for unlock
- App-lock protection remained active during tested service-stop and force-stop scenarios
- Cleartext traffic configuration confirmed
- Sensitive cleartext transmission was not demonstrated
- Multiple exported components identified; exploit/authorization bypass not demonstrated
- Security patch level: 2023-07-05

## Important

Raw APK binaries, decoded application source, private device data, large runtime logs,
and unnecessary sensitive artifacts are intentionally excluded from this public repository.

This project was performed only on an authorized personally owned device.
