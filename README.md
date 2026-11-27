# Wallace Tree Adder for a 4-Bit Multiplier (VLSI Design) ⚡

Transistor-level and cell-based **VLSI design, critical-path Logical Effort optimization, and Tanner L-Edit layout** of a **4-bit Wallace Tree Multiplier**, developed at **COMSATS University Islamabad**.

![Wallace Tree Architecture](docs/Wallace_tree.png)

## 📐 Architecture & Adder Count

Multiplying two 4-bit inputs `A[3:0] × B[3:0]` generates 16 partial products reduced across two Carry-Save Adder (CSA) stages and a final Ripple Carry Adder (CPA):

| Stage | Full Adders (FA) | Half Adders (HA) |
| :--- | :---: | :---: |
| Stage 1 (CSA) | 3 | 2 |
| Stage 2 (CSA) | 2 | 1 |
| Final RCA (Vector Merging) | 6 | 1 |
| **Total** | **11** | **4** |

## ⚡ Critical Path & Logical Effort

- **Critical Path:** `17 gate delays` (1 AND + 2 Stage-1 FA + 2 Stage-2 FA + 12 RCA carry chain)
- **Logical Effort Sizing:** `4×` at RCA MSB FAs, `2×` at Stage-2 FAs, `1×` at Stage-1 FAs & AND gates → **~30–40% delay reduction** over uniform minimum sizing.
- **Proposed Literature-Informed Redesign:** 4:2 compressor + 20T transmission-gate FAs + 4-bit CLA cuts critical path to `~9 gate delays` (**~47% faster**) and FA transistor count by **~26%**.
- **Tanner L-Edit Layout:** Cell-based placement with `Metal1` local routing, `Metal2` inter-stage carry buses, DRC, LVS, and parasitic extraction.

## 🛠️ Software & Process Versions

| Component | Exact Version / Spec |
| :--- | :--- |
| **Tanner L-Edit** | 64-bit (Build `2019-May-14`) - binary `.tdb` / `.tdo` |
| **Process Technology** | `Generic 0.25um Technology` (`Generic 0.25um Process`, Microns) |
| **Verification** | DRC, LVS, and RC Parasitic Extraction |

## 📂 Repository Contents

- `layout/` - Tanner L-Edit database (`cep.tdb`, `cep.tdo`)
- `docs/` - Full CEP Report (`CEP - Report.pdf`), schematics (`full_adder.png`, `half_adder.png`, `ripple_carry_adder.png`, `Wallace_tree.png`)

## 👥 Authors

- **Muhammad Abdul Hadi** (`FA23-BCE-056`) - [Portfolio](https://abdulhadi-portfolio.web.app/) · [GitHub](https://github.com/imcalledhadi) · [LinkedIn](https://www.linkedin.com/in/imcalledhadi/)
- **Muhammad Kamran Khan** (`FA23-BCE-054`) · **Muhammad Affan** (`FA23-BCE-057`) · **Muhammad Ather Zaeem** (`FA23-BCE-059`)
