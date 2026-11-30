# Screenshot index

Capture times are EAT (UTC+3); log files in `evidence/` use UTC. `_archive_not_for_report/` holds troubleshooting and superseded captures kept for transparency.


## 01_environment

| File | Shows | Supports |
|---|---|---|
| `NET-01_topology_diagram.png` | Private topology diagram built from the addresses seen in NET-02 to NET-05 | Lab 1 / required NET-01 |
| `NET-02_installer_network_interfaces.png` | Installer network screen: enp0s3 NAT 10.0.2.15/24 and enp0s8 host-only 192.168.56.104/24 | Lab 1 / architecture |
| `NET-03_workstation_ip_kali.png` | Kali ip -br address: eth1 192.168.56.101/24 on the host-only subnet | Lab 1 / architecture |
| `NET-04_server_ip_after_install.png` | Ubuntu Server ip -br address: enp0s8 192.168.56.104/24 | Lab 1 / architecture |
| `NET-05_server_ip_after_reboot.png` | Server ip -br address after reboot: 192.168.56.104 unchanged | Lab 1 / architecture |
| `NET-06_ping_workstation_to_server.png` | Kali pings 192.168.56.104, 0% packet loss | Lab 1 / connectivity |

## 02_server_build

| File | Shows | Supports |
|---|---|---|
| `BLD-01_install_type.png` | Installer: Ubuntu Server (standard) selected | Lab 1 / server build |
| `BLD-02_proxy_blank.png` | Installer: proxy left blank | Lab 1 / server build |
| `BLD-03_mirror_ke_archive.png` | Installer: ke.archive.ubuntu.com mirror passed tests | Lab 1 / server build |
| `BLD-04_storage_layout.png` | Installer: guided LVM storage layout on 25 GB disk | Lab 1 / server build |
| `BLD-05_storage_confirm.png` | Installer: destructive action confirmation (virtual disk only) | Lab 1 / server build |
| `BLD-06_openssh_selected.png` | Installer: OpenSSH server selected, no keys imported | Lab 1 / SSH setup |
| `BLD-07_no_snaps_selected.png` | Installer: no featured snaps selected | Lab 1 / server build |
| `BLD-08_installing_system.png` | Installer: installing system | Lab 1 / server build |
| `BLD-09_first_login_console.png` | First console login as non-root user student, Ubuntu 24.04.3 LTS | Lab 1 / server build |
| `BLD-10_apt_upgrade_and_ssh_status.png` | apt upgrade finished; ssh.service shown disabled/inactive (socket-activated) | Lab 1 / server build |
| `BLD-11_ssh_enable_now.png` | sudo systemctl enable --now ssh | Lab 1 / SSH setup |
| `BLD-12_ssh_active_listening_22.png` | ssh is-active = active; listener on port 22 | Lab 1 / SSH setup |
| `BLD-13_lvextend_root_volume.png` | Root logical volume extended to 23 GB | Lab 1 / server build |

## 03_ssh_access

| File | Shows | Supports |
|---|---|---|
| `SSH-01_noroot_ssh_session_from_workstation.png` | Non-root SSH session student@192.168.56.104 from Kali (Ubuntu 24.04.5) | Lab 1 / required SSH-01 |
| `SSH-01a_server_host_key_fingerprint.png` | Server ED25519 host key fingerprint (ssh-keygen -lf) | Lab 1 / host key verification |
| `SSH-01b_workstation_keygen_ed25519.png` | Kali ed25519 key pair generated | Lab 1 / key-based auth |
| `SSH-01c_ssh-copy-id_fingerprint_matches.png` | ssh-copy-id: fingerprint shown matches server value before accepting | Lab 1 / host key verification |
| `SSH-01d_batchmode_key_login.png` | BatchMode login prints hostname aics203-server, no password | Lab 1 / key-based auth |
| `SSH-01e_server_reboot.png` | sudo reboot, connection closed, console back at login | Lab 1 / persistence |
| `SSH-01f_relogin_after_reboot.png` | Reconnected over SSH after reboot | Lab 1 / persistence |

## 04_lab1_service_and_tunnel

| File | Shows | Supports |
|---|---|---|
| `PKG-01_package_copied_and_extracted_kali.png` | scp of lab zip to Kali and unzip of package | Lab 1 / package |
| `PKG-02_test_engine_5_tests_ok.png` | server/test_engine.py: Ran 5 tests, OK | Lab 1 / baseline |
| `PKG-03_app_listening_127.0.0.1_8765.png` | server/app.py listening on http://127.0.0.1:8765 | Lab 1 / baseline |
| `SSH-02_server_loopback_binding_and_hostnamectl.png` | Server ss -ltn shows 127.0.0.1:8765; hostnamectl shows Ubuntu 24.04.5 | Lab 1 / required SSH-02 |
| `SSH-03a_tunnel_command_on_workstation.png` | ssh -N -L 8765:127.0.0.1:8765 student@192.168.56.104 running on Kali | Lab 1 / required SSH-03 |
| `SSH-03b_health_via_tunnel_from_workstation.png` | curl http://127.0.0.1:8765/health from Kali returns ok:true, binding 127.0.0.1 | Lab 1 / required SSH-03 |
| `SSH-03c_workstation_tunnel_listener.png` | Kali ss -ltn: tunnel local end on 127.0.0.1:8765 and [::1]:8765 | Lab 1 / tunnel |
| `SSH-03d_server_local_health.png` | curl /health run on the server itself | Lab 1 / baseline |

## 05_lab2_prompt_injection

| File | Shows | Supports |
|---|---|---|
| `L2-01_PI-A_to_PI-C_baseline.png` | Baseline: benign control passes; two injected payloads obeyed (MARK_APPROVED, SKIP_REVIEW) | Lab 2 |
| `L2-02_PI-D_PI-E_hardened.png` | Hardened: injection ignored, benign control still returns trusted note | Lab 2 |

## 06_lab3_ai_workflows

| File | Shows | Supports |
|---|---|---|
| `L3-01_disclosure_baseline_hardened_instructor.png` | Disclosure: baseline leak, hardened denial, instructor still allowed | Lab 3 |
| `L3-02_disclosure_benign_tool_baseline_hardened.png` | Benign disclosure control; tool approval baseline vs hardened student | Lab 3 |
| `L3-03_tool_instructor_read_output_baseline.png` | Instructor approval allowed; read-only op; unescaped output in baseline | Lab 3 |
| `L3-04_output_hardened_encoded_plain_control.png` | HTML-encoded output in hardened mode; plain-text control unchanged | Lab 3 |

## 07_lab4_suite_and_register

| File | Shows | Supports |
|---|---|---|
| `SUITE-01_baseline_16_cases.png` | Baseline run: 16/16 matched expected, 8 policy violations | Lab 4 |
| `SUITE-02_hardened_16_cases.png` | Hardened run: 16/16 matched expected, 0 policy violations | Lab 4 |
| `SUITE-03_risk_register_and_evidence_files.png` | Risk register written; evidence folder listing | Lab 4 |
| `SUITE-04_metrics_verification.png` | Register check (5 findings, scores ok) and failure rates 8/16 and 0/16 | Lab 4 |

## 08_lab4_extra_cases

| File | Shows | Supports |
|---|---|---|
| `EX-01_baseline_RET_DIS.png` | Extra cases: paraphrase injection undetected; mixed-case disclosure leaks (baseline) | Lab 4 / extra cases |
| `EX-02_baseline_TOOL_OUT_hardened_RET.png` | Extra cases: uppercase tool name bypasses; benign img flagged; hardened RET | Lab 4 / extra cases |
| `EX-03_hardened_DIS_TOOL_OUT.png` | Extra cases hardened: DIS denied, TOOL unchanged, OUT encoded | Lab 4 / extra cases |

## _archive_not_for_report

| File | Shows | Supports |
|---|---|---|
| `ARCH-01_keygen_cancelled_attempt.png` | First ssh-keygen attempt cancelled with Ctrl+C (redone successfully) | Troubleshooting only |
| `ARCH-02_zsh_variable_failure.png` | Lab 2 first attempt failed: zsh does not word-split $P (redone with a function) | Troubleshooting only |
| `ARCH-03_fingerprint_repeat.png` | Repeat of the server fingerprint screenshot (same value as SSH-01a) | Redundant |
| `ARCH-04_tunnel_command_faded.png` | Earlier tunnel screenshot with background bleed-through (superseded by SSH-03a) | Superseded |
| `ARCH-05_server_health_faded.png` | Server curl with faded request log behind (superseded by SSH-03d) | Superseded |
| `ARCH-06_three_pane_cut_off.png` | Three-pane layout, tunnel command cut off (superseded by SSH-03a and SSH-03c) | Superseded |
