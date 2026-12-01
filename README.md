# CO₂-Foam Hydraulic Fracturing Pumping Schedule & Rate Design (Python)

Preliminary calculation workflows and Python equation implementations supporting multistage $\text{CO}_2$-foam hydraulic fracturing treatment schedule and injection rate design across conventional (non-foam) and energized $\text{CO}_2$-foam regimes.

---

## Operating Regimes Evaluated

* **Non-Foam Baseline:** Viscoelastic surfactant (VES) fluid ($\text{FQ} = 0\%$)
* **Energized $\text{CO}_2$-Foam Cases:** Foam qualities of **20%, 50%, 60%, 70%, 75%, and 80%**

---

## Engineering & Fluid Design Basis

* **Pay Zone Context:** Codell Sandstone ($\text{TVD } 7,750\text{–}7,950\text{ ft}$, gross thickness $200\text{ ft}$, closure stress $\approx 4,554\text{ psi}$, permeability $\approx 0.01\text{ mD}$)
* **Base Fracturing Fluid:** Viscoelastic surfactant (VES) fluid ($\text{SG} = 1.022$, $\rho = 8.5133\text{ ppg}$)
* **Flush Fluid:** Fresh water ($\text{SG} = 1.000$, $\rho = 8.33\text{ ppg}$)
* **Proppant:** Jordan Sand 20/40 ($\text{SG} = 2.65$)
* **Baseline Schedule:** 7-step stage treatment at a $25.0\text{ bpm}$ downhole/foam rate ($62,406\text{ gal}$ total clean fluid; $117,000\text{ lb}$ total proppant)

---

## Implemented Equations (Eqs. 10.1–10.18)

* **Fluid & Proppant Properties:** Absolute volume factor ($\text{AVF}$), foam density ($\rho_{\text{foam}}$), and slurry density ($\rho_{\text{slurry}}$).
* **Volumes & Mass Balance:** Clean fluid volumes, slurry volumes, stage proppant weight, and sand-to-water ratio ($\text{SWR}$).
* **Blender Concentration & Slurry Factor ($\text{SF}$):**
  $$C_{\text{blender}} = \frac{C_{\text{BH}}}{1 - \text{FQ}}, \qquad \text{SF} = 1 + (C_{\text{sand}} \times \text{AVF})$$
* **Clean, Slurry & $\text{CO}_2$ Injection Rates:**
  * Clean rate without proppant (pad): $Q_{\text{clean, no prop}} = Q_{\text{foam}} \times (1 - \text{FQ})$
  * Clean rate with proppant: $Q_{\text{clean, prop}} = \frac{Q_{\text{clean, no prop}}}{\text{SF}_{\text{BH}}}$
  * Slurry rate with proppant: $Q_{\text{slurry, prop}} = \left(\frac{Q_{\text{clean, no prop}}}{\text{SF}_{\text{BH}}}\right) \times \text{SF}_{\text{blender}}$
  * $\text{CO}_2$ rate without proppant: $Q_{\text{CO}_2\text{, no prop}} = Q_{\text{foam}} \times \text{VF}_{\text{CO}_2} \times \text{FQ}$
  * $\text{CO}_2$ rate with proppant: $Q_{\text{CO}_2\text{, prop}} = (Q_{\text{foam}} - Q_{\text{slurry, prop}}) \times \text{VF}_{\text{CO}_2}$

---

## Assumptions & Placeholders

* **$\text{CO}_2$ Thermophysical Constants:** Downhole $\text{CO}_2$ density ($\rho_{\text{CO}_2}$) and $\text{CO}_2$ volume factor ($\text{VF}_{\text{CO}_2}$, placeholder $810.0\text{ SCF/bbl}$) are defined as top-level constants so they can be updated for specific bottom-hole pressure and temperature conditions.
* **Flush Stage:** Step 7 is modeled as an unfoamed fresh-water flush at $25.0\text{ bpm}$ ($\text{SF} = 1.0000$, $Q_{\text{CO}_2} = 0\text{ SCF/min}$).

---

## Usage

1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<ZainBaloch000>/co2-foam-frac-calcs.git
   cd co2-foam-frac-calcs
