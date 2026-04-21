## Protocol / Cryptography Weaknesses

*   **CVE-2019-9506 (KNOB)**  
    Bluetooth Classic encryption key length downgrade allowing passive decryption and MITM attacks.

*   **CVE-2020-10135 (BIAS)**  
    Bluetooth authentication bypass enabling device impersonation during pairing.

*   **CVE-2023-24023 (BLUFFS)**  
    Forced session key downgrade in Bluetooth enabling active man-in-the-middle attacks.

***

## Zero‑Click / Over‑the‑Air Remote Code Execution

*   **CVE-2017-1000251 (BlueBorne – Linux)**  
    Pre-auth remote code execution via Bluetooth without pairing.

*   **CVE-2017-0781 (BlueBorne – Android)**  
    Bluetooth service information disclosure on Android devices.

*   **CVE-2020-0022 (BlueFrag)**  
    Android Bluetooth RCE via malformed Bluetooth packets, no user interaction required.

*   **CVE-2023-45866 (HID Keystroke Injection)**  
    Bluetooth HID abuse enabling keystroke injection and command execution without pairing.

*   **CVE-2021-28139 (BrakTooth)**  
    ESP32 Bluetooth stack flaws allowing arbitrary code execution and crashes.

*   **CVE-2019-16336 (SweynTooth)**  
    BLE stack vulnerabilities causing crashes, deadlocks, and potential code execution on many SoCs.

***

## Linux Bluetooth Stack Issues (BlueZ)

*   **CVE-2020-12351 (BadKarma)**  
    Linux Bluetooth daemon vulnerability leading to remote code execution.

*   **CVE-2020-12352 (BadChoice)**  
    Linux Bluetooth information disclosure through weak key negotiation.

***

## Android‑Specific Bluetooth Vulnerabilities

*   **CVE-2017-13258 (BNEP Heap Disclosure)**  
    Bluetooth Network Encapsulation Protocol heap memory leak on Android.

*   **CVE-2025-48593**  
    Android Bluetooth stack vulnerability affecting core Bluetooth services.

***

## Embedded / RTOS / Firmware Bluetooth Bugs

*   **CVE-2019-16336 (SweynTooth)**  
    Widespread BLE firmware bugs across embedded devices.

*   **CVE-2025-10456 (Zephyr BLE Crash)**  
    Zephyr RTOS BLE memory corruption and denial‑of‑service vulnerability.

*   **CVE-2021-28139 (BrakTooth)**  
    ESP32 controller vulnerabilities impacting IoT and embedded products.

***

## Vendor & Ecosystem‑Specific Attacks

*   **CVE-2025-36911 (WhisperPair)**  
    Google Fast Pair hijacking enabling device impersonation and pairing abuse.

*   **CVE-2025-20700 / CVE-2025-20701 / CVE-2025-20702 (Airoha RACE Chain)**  
    Vendor protocol flaws allowing RCE on Airoha‑based Bluetooth audio devices (Sony, Bose, JBL, others).

***

## Privilege Escalation & Platform‑Specific Issues

*   **CVE-2026-23671 (Windows RFCOMM PrivEsc Race)**  
    Race condition in Windows Bluetooth RFCOMM driver leading to SYSTEM privilege escalation.

***

## Denial of Service & Memory Disclosure

*   **CVE-2026-20650 (Apple Bluetooth DoS)**  
    Bluetooth subsystem crash affecting iOS, macOS, watchOS, and tvOS.

*   **CVE-2026-28540 (HarmonyOS Bluetooth OOB)**  
    Huawei HarmonyOS Bluetooth out‑of‑bounds read causing heap information disclosure.

***
