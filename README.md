# Examining the Security Posture of Another Anti-Crime Ecosystem
**Author:** Jon “GainSec” Gaines  
**Version:** 1.0 Public Release (1.0PR) — 2026-12-22  

**Contact:** whitepaper@gainsecmail.com

<!-- Zenodo: once the DOI is assigned, add the badge here:
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.<ID>.svg)](https://doi.org/10.5281/zenodo.<ID>)
-->

---

## Overview
This repository hosts the public release of independent security research into a second anti-crime technology ecosystem, informally titled "Verkracked". Specifically Verkada devices were assessed including an outdoor cellular gateway, a wireless alarm hub, an LTE modem module, a bullet security camera/LPR, and an alarm console.

It documents **53 findings** related but not limited to credentials and authentication, improper access control, and debug and maintenance interfaces. Three are rated High, twenty-six Medium, eleven Low, and thirteen Informational. About a dozen related VINCE cases are open, and CVE assignment for the findings remains pending.

**At the request of the Vendor, the issues related to CB62 are excluded from this release. They will be disclosed in an updated version of this whitepaper that is being published on 1/15/27.**

---

## Research Context
This research follows *Examining the Security Posture of an Anti-Crime Ecosystem*, which examined Flock Safety: https://github.com/GainSec/anti-crime-ecosystem-research

Parts of this research were previously published as informal write-ups on GainSec.com, together with the open-source tools used during testing (both listed below). Detailed technical reports were provided to the Vendor during the responsible disclosure process.

This repository serves as the archive for the whitepaper and will be updated as later versions are released.

---

## Responsible Disclosure
All devices were lawfully procured and tested in an isolated lab environment. No production systems, networks, or third-party accounts were accessed. Findings were reported to the Vendor and submitted to CISA through VINCE. At the request of the Vendor, and to protect its customers, this paper does not state the remediation status of any finding. The full disclosure timeline is available within the whitepaper.

**Coordination:** CISA (VINCE)  
**Vendor first notified:** 2026-09-06  
**Vendor notified:** Verkada "the Vendor" (details provided in the whitepaper)

---

## Contents
- `/whitepaper` — PDF publication v1.0 Public Release (v1.0PR)
- `LICENSE` — Combined Creative Commons / Research Use license terms

---

## Citation
If you reference this research, please cite as:

> Gaines, Jon. *Examining the Security Posture of Another Anti-Crime Ecosystem.* GainSec Research, v1.0PR Public Release, 2026.

<!-- Zenodo: once the DOI is assigned, add it to the citation:
> DOI: [10.5281/zenodo.<ID>](https://doi.org/10.5281/zenodo.<ID>)
-->

---

## Legal Notice
This repository and its contents are provided for **defensive security, academic, and public interest research**.  
Do not attempt to reproduce any procedure or test on systems you do not own or have explicit written authorization to assess.  
The full disclaimer can be found within the whitepaper.

---

## Supplemental Scripts and Tools
- [Supplemental verification scripts and tools (Appendix A)](https://github.com/gainsec/verkracked-supplemental)
- [VerkEye](https://github.com/GainSec/VerkEye)
- [CB62 firmware dumper](https://github.com/GainSec/verkada-verkracked-ambrella-CB62-firmwaredumper)
- [Bullet camera lab cloud server](https://github.com/GainSec/verkada-verkracked-bullet-cam-cloud-emulator)
- [Sub-GHz framework](https://github.com/GainSec/verkada-verkracked-subghz-framework)
- [Alarm hub local framework](https://github.com/GainSec/verkada-verkracked-alarm-hub-local-framework)

---

## Informal Technical Write-ups

- [Part 0: Verkracked project introduction](https://gainsec.com/2026/09/06/verkracked-security-research-on-verkada-anti-crime-devices-part-0/)
- [Parts 4 and 5: Local cloud and sub-GHz frameworks for the alarm hub](https://gainsec.com/2026/09/06/verkracked-parts-4-5-local-cloud-and-sub-ghz-frameworks-for-verkada-alarm-hubs/)
- [Part 8: VerkEye](https://gainsec.com/2026/10/04/verkracked-part-8-verkeye/)
