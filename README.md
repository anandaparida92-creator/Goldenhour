# GoldenHour Route 🚑
**Trauma-Capability-Aware Ambulance Dispatch & Hospital ER Pre-Arrival System**

> **Submitted for:** Road Safety Hackathon 2027 — Centre of Excellence for Road Safety (CoERS), IIT Madras & PanIIT Odisha Summit 2027  
> **Theme:** Theme 03 — Emergency Care that Saves Crash Victims

---

## 1. Theme & Problem Definition
* **Theme:** Theme 03 — Emergency Care that Saves Crash Victims.
* **Problem:** In India, road crash severity has escalated to **36.3 deaths per 100 accidents** (up from 21.6 in 2005). Currently, bystanders and ambulance drivers rely on standard navigation apps (e.g., Google Maps) that route patients to the *geographically nearest* medical facility. Along high-speed corridors like **NH-16 in Odisha (Cuttack–Bhubaneswar–Khordha–Tangi)**, the nearest facility is frequently a Primary Health Centre (PHC) or small clinic lacking a 24×7 CT scanner, blood bank, or neurosurgeon. Critical trauma patients lose their **Golden Hour** in fatal secondary inter-hospital transfers.
* **Road Users & Location:** Two-wheeler riders, pedestrians, and highway commuters injured along the **NH-16 Odisha corridor**, particularly during night-time and rural highway crashes.

---

## 2. Solution Overview
**GoldenHour Route** replaces blind "nearest-building" navigation with a **triage-driven, trauma-capability-aware routing and ER pre-alert engine**:
* **Who Uses It:** 108/EMS ambulance paramedics, Good Samaritan bystanders, and Hospital Emergency Room (ER) trauma teams.
* **What It Does:**
  1. **Rapid Field & Telemetry Triage:** Captures crash GPS, impact G-force telemetry (or 1-tap visual clinical flags: *Unconscious, Head/Spine Trauma, Severe Bleeding, Limb Fracture*), and classifies injury severity (`CRITICAL RED`, `MODERATE YELLOW`, `MINOR GREEN`).
  2. **Capability-Aware Routing ("Right Hospital, Not Nearest Clinic"):** Filters out under-equipped clinics, verifies live ICU bed availability, and routes the ambulance directly to the fastest capable trauma center (e.g., AIIMS Bhubaneswar or SCB Medical College Cuttack).
  3. **45-Minute Rural Stabilization Failsafe:** If a patient has severe uncontrolled bleeding and the nearest Tier-1 center is >45 minutes away, the engine automatically schedules an airway/hemorrhage stabilization pit-stop at the nearest Tier-2 hospital first.
  4. **Live Hospital ER Pre-Alert:** Pushes incoming ETA, impact G-force, and an actionable ER preparation checklist (*Reserve CT Bay, Page Neurosurgeon, Cross-match O- Blood*) to the receiving hospital before arrival.

---

## 3. How It Works (Architecture)
1. **Input Layer (IoT Telemetry / Paramedic UI):** Receives crash coordinates `(lat, lng)`, peak impact `G-force`, and clinical trauma flags.
2. **Triage & Scoring Engine:**
   * Computes severity level and minimum required `trauma_tier` (Tier 1 = 24×7 CT + Blood Bank + Neurosurgery + ICU; Tier 2 = Stabilization + Ortho + Blood; Tier 3 = Basic PHC/CHC).
   * Calculates total time-to-definitive-care:
     $$T_{\text{total}} = T_{\text{drive}} + (15 \times \text{ER\_Load\_Factor}) + P_{\text{capability\_mismatch}}$$
3. **Output Layer (Split-Screen Web App):**
   * **Paramedic Map View:** Displays live OpenStreetMap/Leaflet routing with color-coded polylines and an audit trail explaining why closer Tier-3 clinics were skipped.
   * **Hospital ER Dashboard:** Displays real-time patient telemetry and trauma bay readiness status.

---

## 4. Setup & Run Instructions
### Option A: Live Web Demo
* **Live Prototype Link:** `[Paste your Bolt.new / Lovable / Vercel live link here once deployed]`

### Option B: Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/goldenhour-route-odisha.git
   cd goldenhour-route-odisha
