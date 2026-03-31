### Exploits (33)

| Module | CVE | Description |
|--------|-----|-------------|
| `exploits/keystroke_injection` | CVE-2023-45866 | 0-click Bluetooth HID keystroke injection |
| `exploits/bluffs` | CVE-2023-24023 | BLUFFS session key downgrade |
| `exploits/bluffs_mitm` | CVE-2023-24023 | BLUFFS active MITM attack |
| `exploits/braktooth_esp32` | CVE-2021-28139 | BrakTooth ESP32 LMP crash / ACE |
| `exploits/bluefrag` | CVE-2020-0022 | Android Bluetooth A2DP RCE |
| `exploits/bias` | CVE-2020-10135 | BIAS authentication bypass |
| `exploits/badkarma` | CVE-2020-12351 | BleedingTooth L2CAP type confusion RCE |
| `exploits/badchoice` | CVE-2020-12352 | BleedingTooth A2MP info disclosure |
| `exploits/knob` | CVE-2019-9506 | Key negotiation entropy check |
| `exploits/knob_active` | CVE-2019-9506 | Active key entropy downgrade |
| `exploits/sweyntooth` | CVE-2019-16336+ | SweynTooth BLE link-layer exploits |
| `exploits/blueborne_linux_rce` | CVE-2017-1000251 | Linux BlueZ L2CAP stack overflow RCE |
| `exploits/blueborne_leak` | CVE-2017-0781 | Android Bluetooth info leak |
| `exploits/bnep_heap_disclosure` | CVE-2017-13258 | Android BNEP heap disclosure |
| `exploits/whisperpair` | CVE-2025-36911 | Google Fast Pair hijack — force-pair without pairing mode |
| `exploits/zephyr_ble_smp_crash` | CVE-2025-10456 | Zephyr RTOS BLE fixed-channel integer overflow DoS |
| `exploits/airoha_race_chain` | CVE-2025-20700/20701/20702 | Airoha 3-stage BLE→Classic→RACE RCE chain |
| `exploits/rfcomm_privesc_race` | CVE-2026-23671 | Windows RFCOMM driver race condition — local EoP to SYSTEM |
| `exploits/apple_bt_dos` | CVE-2026-20650 | Apple BT subsystem crash via malformed packets |
| `exploits/harmonyos_bt_oob` | CVE-2026-28540 | Huawei HarmonyOS Bluetooth OOB heap info disclosure |
| `exploits/bluebugging` | - | AT command injection via RFCOMM |
| `exploits/bluesnarfing` | - | OBEX file theft (contacts, SMS, calendar) |
| `exploits/a2dp_inject` | - | A2DP audio injection & media control |
| `exploits/ble_mitm` | - | BLE man-in-the-middle relay |
| `exploits/ble_pairing_downgrade` | - | Force JustWorks/legacy pairing |
| `exploits/ble_replay` | - | BLE GATT capture & replay |
| `exploits/ble_sc_bypass` | - | BLE Secure Connections bypass |
| `exploits/ble_longrange` | - | BT 5.x coded PHY / long-range attacks |
| `exploits/mesh_attack` | - | BLE Mesh provisioning MITM & replay |
| `exploits/unauth_write` | - | Unauthenticated BLE GATT write |
| `exploits/rfcomm_shell` | - | RFCOMM reverse/bind shell |
| `exploits/obex_exploit` | - | OBEX OPP/FTP file push/pull |
| `exploits/pin_bruteforce` | - | Classic Bluetooth 4-digit PIN brute-force |

### Scanners (5)

| Module | Description |
|--------|-------------|
| `scanners/vuln_scanner` | Automatic CVE detection based on device profile |
| `scanners/vuln_scan` | Quick BLE vulnerability scan |
| `scanners/blueborne_scan` | BlueBorne vulnerability detection |
| `scanners/ble_vuln_scanner` | Comprehensive BLE security assessment |
| `scanners/hidden_scanner` | Find non-discoverable devices via brute-force |

### Recon (6)

| Module | Description |
|--------|-------------|
| `recon/discovery` | BLE device discovery with detailed info |
| `recon/gatt_enum` | BLE GATT service/characteristic enumeration |
| `recon/sdp_enum` | Classic SDP service enumeration |
| `recon/adv_parser` | BLE advertisement deep analysis & fingerprinting |
| `recon/oui_lookup` | MAC address manufacturer identification |
| `recon/version_fingerprint` | OS/firmware fingerprinting via Bluetooth |

### DoS (5)

| Module | Description |
|--------|-------------|
| `dos/bluesmack` | L2CAP echo flood |
| `dos/l2ping_flood` | L2CAP ping flood |
| `dos/sdp_flood` | SDP query flood |
| `dos/rfcomm_flood` | RFCOMM connection exhaustion |
| `dos/notify_flood` | BLE notification flood |

### Auxiliary (5)

| Module | Description |
|--------|-------------|
| `auxiliary/hw_detect` | Detect all connected Bluetooth hardware |
| `auxiliary/ble_fuzzer` | BLE ATT/GATT/SMP protocol fuzzer |
| `auxiliary/ubertooth_sniff` | Ubertooth One passive sniffer |
| `auxiliary/nrf_sniffer` | nRF52840 BLE packet capture |
| `auxiliary/btlejack_capture` | BTLEJack connection following & hijacking |

### Post-Exploitation (2)

| Module | Description |
|--------|-------------|
| `post/link_key_dump` | Extract stored link keys from BlueZ |
| `post/bt_impersonation` | Impersonate paired device with stolen link key |