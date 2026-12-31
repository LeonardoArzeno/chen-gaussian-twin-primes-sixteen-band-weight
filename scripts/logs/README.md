# Logs of the runs of December 31, 2026

- `certificate_rerun_2026-12-31.txt` - `python scripts/run_certificate.py` (Python 3.10, MSVC `cl`,
  Visual Studio 2022). The resulting `cert_output.json` coincides with the archived one in every
  field except `elapsed_sec`.
- `wei_w4_and_baseline_wsl_2026-12-31.txt` - the documented command of Wei's release v1.0.4
  (doi:10.5281/zenodo.24591257), `python3 w4/verify_w4_certificate.py --recompute-baseline`, run unchanged under
  WSL2 (Ubuntu 24.04, Python 3.12.3, g++ 13.3.0). Exit code 0, final line `W4 certificate verified`.
- `wei_baseline_windows_2026-12-31.txt` - the baseline verifier `verify_twin_upper_sieve_cert.py`
  alone, under Windows (Python 3.12.10). Exit code 0.

The release archive of Wei used for these runs has MD5 `0f09d9239a536baa4779e30c14aaa258` (the
checksum shown on the Zenodo record), and `verify_twin_upper_sieve_cert.py` has SHA-256
`734ce737ef5200563e2212aeaf35fda9a55755d17d2a2bcb1d72b72e03b040ab` (the value printed in Wei's
archived log).

Excluding the lines with running times, the output of the second run coincides with Wei's archived
`w4/verify_output.txt` (26 lines) and the output of the third with `verify_output.txt` (11 lines).
In particular

    K_4  <= 3930062966026102679764871 / 2^80
    K_W4 <= 3929839217556685433665497 / 2^80

Wei's code is not redistributed here.
