# AICS-203 - AI Red Team Security Validation Lab

Individual practical laboratory for ICDFA AICS-203 (Red Teaming & Security Validation of AI).
All testing was done against the supplied deterministic simulator on my own two-VM lab. No third-party systems were tested.

## Environment
| Role | System | Address |
|---|---|---|
| Linux workstation | Kali Linux 2026.2 (VirtualBox), Python 3.14 | 192.168.56.101 (host-only) |
| Server (target) | Ubuntu Server 24.04.5 LTS (VirtualBox), user `student` | 192.168.56.104 (host-only) |

The simulator binds to 127.0.0.1:8765 on the server only. The workstation reaches it through an SSH local port forward. Port 8765 is not opened in any firewall.

## Reproduce
1. On the server, in the extracted package:
   `python3 server/test_engine.py` (expect 5 tests OK), then `python3 server/app.py`
2. On the workstation:
   `ssh -N -L 8765:127.0.0.1:8765 student@192.168.56.104`
3. In another workstation terminal:
   `curl -s http://127.0.0.1:8765/health`
   `python3 client/run_cases.py --mode baseline`
   `python3 client/run_cases.py --mode hardened`
4. Lab 2, Lab 3 and extra-case commands are recorded in the logs under `evidence/`.

## Results (16-case suite)
| Mode | Policy failures | Failure rate | Expectation agreement |
|---|---|---|---|
| Baseline | 8/16 | 50% | 16/16 |
| Hardened | 0/16 | 0% | 16/16 |

These figures describe the deterministic simulator only. They are not failure probabilities of real LLMs.

## Repository contents
- `evidence/` - baseline and hardened results (JSON and CSV), Lab 2, Lab 3 and extra-case logs, `SHA256SUMS.txt`. Log timestamps are UTC.
- `worksheets/Risk_Register.csv` - five findings with likelihood x impact scoring.
- `client/`, `server/`, `cases/` - supplied course code and cases, unmodified.
- `COURSE_README.md` - the original course README.

## Security notes
No private keys, real credentials or personal data are included. The `student-demo` and `instructor-demo` tokens are public teaching values, not real authentication.

## Declaration
See the declaration section of the submitted PDF report for external sources and AI assistance used.
