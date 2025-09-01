

Details for a **wearable chair design** (a chair you can strap on / fold and sit anywhere). Here’s a structured breakdown:

---

## 1. Kinematic Concept

* **Type**: Passive exoskeleton (like “Lex Chair” or “Archelis”)
* **Degrees of Freedom (DOF):**

  * Hip joint hinge (rotation: \~120°)
  * Knee joint hinge (rotation: \~135°)
  * Ankle joint (small rotation, \~30° for balance)
* **Modes:**

  * **Walking mode**: hinges free → allow natural gait
  * **Seating mode**: lock knee & hip → support body weight

---

## 2. Main Parts

* **Frame**: lightweight aluminum / carbon fiber rods
* **Joints**: rotary hinges with lock/unlock mechanism
* **Locking system**: ratchet, pin lock, or friction brake
* **Straps**: padded, adjustable (waist, thigh, shin)
* **Feet**: rubber sole pads to distribute load

---

## 3. Load & Force Analysis

* Average human weight: 60–80 kg
* Each leg supports \~30–40 kg in seated mode
* Knee joint → max bending moment = $M = W \times L$

  * If thigh length $L ≈ 0.4 m$, load $W ≈ 400 N$
  * $M ≈ 160 Nm$ per joint
* Materials must withstand at least **2× load** (safety factor)

---

## 4. Procedure to Design & Solve

1. **Sketch concept** (CAD: SolidWorks, Fusion 360, FreeCAD).
2. **Define link lengths** (hip–knee, knee–ankle).
3. **Model joints** with DOF and locking constraints.
4. **Run static analysis**:

   * Seated → check stress on knee & hip links.
   * Walking → check hinge clearance.
5. **Select material** (Al 6061, carbon fiber, nylon straps).
6. **Prototype** using 3D printing + off-the-shelf hinges.
7. **Field test** → walking comfort, stability in seating mode.
8. **Iterate** → lighter weight, better ergonomics.

---





Great — I did both. Short, useful, ready to act on.

# Step-by-step calculation example (knee hinge forces)

Assumptions (pick values you’ll change for your user):

* Person mass = **70 kg**.
* g = **9.81 m/s²** → total weight $W_{tot} = 70 \times 9.81 = 686.7\ N$.
* Assume load shared equally by both legs in seated mode → load per leg $W = 686.7/2 = 343.35\ N$.
* Thigh (hip→knee) effective moment arm $L = 0.40\ m$.
* Safety factor $SF = 2.0$.

1. Vertical shear at knee (force the hinge must carry):
   $V = W = 343.35\ N.$

2. Bending moment at knee (which the hinge lock must resist):
   $M = W \times L = 343.35 \times 0.40 = 137.34\ \text{Nm}.$

3. Design moment with safety factor:
   $M_{design} = M \times SF = 137.34 \times 2 = 274.68\ \text{Nm}.$

4. Required locking torque (minimum) — if locking lever radius $r_{lock}$:
   $T_{lock} = \dfrac{M_{design}}{r_{lock}}$.
   Example: if $r_{lock}=0.03\ m$ (30 mm lever), $T_{lock} = 274.68/0.03 = 9156\ \text{N·m}$ — **(this number shows you need a different geometry; use larger r or gear reduction)**.
   More practical: use a geared/wedge lock or a cam with mechanical advantage so actuator torque is reasonable.

5. Shear on hinge pin (worst case): if hinge pin diameter $d$, allowable shear stress $\tau_{allow}$, check:
   Pin shear area $A = \pi d^2/4$.
   Required: $\tau = V / A \le \tau_{allow}$. Solve for d.

6. Link bending: treat thigh link as cantilever loaded at end: max bending stress $\sigma = M_{design} c / I$. Choose material and cross-section so $\sigma$ < allowable / SF.

Quick numeric checklist to size a steel pin (example):

* Want $\tau_{allow}$ for mild steel ≈ 100 MPa (use material data).
* For V = 343.35 N and single shear: $A = V/\tau_{allow} = 343.35 / 100e6 = 3.4335e-6\ m^2$.
* $d = \sqrt{4A/\pi} = \sqrt{4\times3.4335e-6/\pi} ≈ 0.00209\ m ≈ 2.1\ mm$.
  → Use larger pin (e.g., 6–8 mm) to account for dynamic loads and bearing.

# Practical CAD-style sketch plan (what to model & how)

1. Create scale sketch / 2D layout:

   * Human reference: hip, knee, ankle joint centers.
   * Define link lengths: hip→knee = **0.40 m**, knee→ankle = **0.42 m** (adjust to user anthropometry).

2. Model parts in CAD (Fusion360 / FreeCAD / SolidWorks):

   * **Upper link (thigh frame)** — tube/plate with mounting pads for strap.
   * **Lower link (shin frame)**.
   * **Hip hinge** and **knee hinge** — model as separate components with a pin axis. Leave clearance for bushings.
   * **Locking mechanism**: model ratchet + pawl or cam-lock as a component. Include actuation interface (thumb lever or servo mount).
   * **Straps & pads**: model simplified volume for ergonomics.

3. Joints & constraints:

   * Define revolute joints at hip and knee. Set rotation limits: hip \[–20°..+100°], knee \[0°..135°] (example).
   * Add two modes: free (no lock) and locked (joint fixed). In CAD/animation, constrain joint to zero rotation to simulate seating.

4. Materials & cross-sections:

   * Frame: **Al 6061** tube (for lighter weight) or carbon fiber rods.
   * Hinge pins: stainless steel 8–10 mm.
   * Straps: nylon webbing with foam pads.

5. Export & analysis:

   * Run static FEA (apply reaction force at seat attachment equal to W per leg). Check max von-Mises stress and factor of safety.
   * Run motion study: ensure no collisions, comfortable posture, and proper center-of-pressure on feet pads.

6. BOM & off-the-shelf parts:

   * Metric rod ends, hinge assemblies, M6/M8 bolts, 8–10 mm stainless pins, foam pads, quick-release buckles.

# Prototyping & test procedure

1. Build low-cost prototype: plywood/3D-printed joints + aluminum tubes.
2. Fit test with a representative user (observe posture, comfort after 5/15/60 mins).
3. Static test: apply gradually up to 1.5× body weight, inspect for deflection and failure.
4. Dynamic test: walk \~50 steps in “walking mode” and transition repeatedly to “seating mode” 100 cycles.
5. Iterate: reduce weight, improve strap geometry, increase locking reliability.

# Immediate next steps (practical)

* I can produce a:

  * short CAD sketch (dimensioned 2D) you can import, **or**
  * a worked example calculation sheet with variables so you can plug other weights/lengths.









```
https://www.academia.si/wp-content/uploads/2022/01/VIJIN-Mech.-Eengi.-DD-PDF.pdf
https://pmc.ncbi.nlm.nih.gov/articles/PMC8591300/
https://www.mercuryindia.net/wp-content/uploads/2025/05/Pneumatic-Cylinders-AM-AT-series.pdf
https://www.amazon.in/dp/B07N14FTTP/ref=sspa_dk_detail_2?psc=1&pd_rd_i=B07N14FTTP&pd_rd_w=NAdWJ&content-id=amzn1.sym.67d3dec9-3503-44a1-a945-e969d04cca69&pf_rd_p=67d3dec9-3503-44a1-a945-e969d04cca69&pf_rd_r=V237JXGCAMFGVY1A94QA&pd_rd_wg=3CwcX&pd_rd_r=566a7d09-b130-4cf1-8b40-707bf340ac29&sp_csd=d2lkZ2V0TmFtZT1zcF9kZXRhaWxfdGhlbWF0aWM

```