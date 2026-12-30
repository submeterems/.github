# SubmeterEMS

**Lightweight Industrial Energy Management System (EMS) for Factories**  
Native Modbus TCP polling & MQTT topic subscription · 5-medium submetering · Single-line & Sankey diagrams · 4-tier TOU costing · Monthly CSV carbon inventories.

- **Website & Technical Portal:** [https://submeterems.com](https://submeterems.com) ([中文文档](https://submeterems.com/zh))
- **Legal Operator:** Yunhui Shuzhi (Changzhou) Information Technology Co., Ltd. (`云汇数智（常州）信息技术有限公司`), Changzhou, Jiangsu, China
- **Deployment Modes:** Cloud multi-tenant SaaS & private on-premise factory LAN / customer-owned VPC
- **Technical Contact:** [contact@submeterems.com](mailto:contact@submeterems.com)

---

## Free Engineering Tools & Open Templates

| Resource | Description | Link |
| :--- | :--- | :--- |
| **Modbus Register Tools (Repo)** | Zero-dependency IEEE-754 FLOAT32 / INT32 / UINT32 4-byte-order (`ABCD`/`CDAB`/`BADC`/`DCBA`) decoder library, Node.js CLI, and 5-medium Modbus TCP / MQTT point-map CSV template | [submeterems/modbus-register-tools](https://github.com/submeterems/modbus-register-tools) |
| **Browser Modbus Register Decoder** | Interactive client-side 16/32-bit register & byte-order decoder with scale/offset math and lossless CSV export | [submeterems.com/tools/modbus-register-decoder](https://submeterems.com/tools/modbus-register-decoder) |
| **4-Tier TOU Electricity Cost Calculator** | Client-side Critical Peak / Peak / Flat / Valley factory volumetric electricity cost calculator (USD / EUR / CNY) | [submeterems.com/tools/tou-electricity-cost-calculator](https://submeterems.com/tools/tou-electricity-cost-calculator) |
| **Factory EMS Buyer's Guide** | Five practical engineering checks and a four-category architectural comparison | [submeterems.com/energy-management-software](https://submeterems.com/energy-management-software) |

---

## Core Architecture Overview

- **Five Metered Energy Media:** Electricity (`kWh`), Solar PV (`kWh`, PR, utilization hours), Water (`t`), Natural Gas (`m³`), and Steam (`t`). Air compressors are monitored electrically (compressed air is not modeled as a separate utility medium).
- **Native Collection Engine:** Built-in Modbus TCP polling (`HOLDING` / `INPUT`) and MQTT subscription (`JSON_KEY`) with `FLOAT` (2 registers), `INT32`, `UINT32`, `INT16`, `UINT16`, linear `scale` / `offsetValue`, hot-reload on save, and distributed `COLLECTOR` failover leases (`10 s` renew / `30 s` timeout). Legacy RS-485 / Modbus RTU meters connect via an external serial-to-TCP or edge MQTT gateway.
- **Data Integrity:** Explicit `REAL`, `SIMULATED`, and `HYBRID` source tags so simulated fallback values are never mixed into verified energy-saving or carbon claims.
- **Access Control & Exports:** 58 tenant RBAC permissions + 2 platform permissions with site-level isolation and verified UTF-8 CSV exports.

---

## Transparent Deployment Boundaries

- **Field Deployment & UI:** SubmeterEMS is deployed at industrial sites in China (available as cloud multi-tenant SaaS or private LAN/VPC) with a Simplified Chinese production interface.
- **Global Engagement:** Remote technical architecture walkthroughs, system-integrator protocol evaluations, and OEM discussions are available worldwide; we do not provide on-site meter installation teams in the US or Europe.
- **Honest Non-Claims:** Public console captures on our website come from our internal test environment with simulated readings to protect live plant confidentiality. v1.0.0 is not marketed as an IEC 61000-4-30 Class A PQ waveform analyzer, does not generate official EU CBAM XML declarations or product LCA certificates, and does not claim unheld SOC 2, ISO 27001, UL, or IEC 62443 certifications.
