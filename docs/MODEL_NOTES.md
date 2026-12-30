# LAB 67 — Model notes / ملاحظات النموذج

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

Educational only. This lab is **not dam design, not an official dam-safety
assessment, not a code-compliance check**, and not a substitute for a licensed
dam engineer or a regulator. Every simplified model below is labelled in the
page in Arabic and English. Synthetic samples are labelled. No CFD and no real
measurements are claimed for simplified models.

تعليمي فقط. ليس تصميم سد ولا تقييم سلامة رسمي ولا فحص مطابقة كود ولا بديلاً عن
مهندس مرخّص أو جهة تنظيمية. كل نموذج مبسّط موسوم في الصفحة بالعربي والإنجليزي،
والعيّنات الاصطناعية موسومة. لا CFD ولا قياسات حقيقية لنماذج مبسّطة.

## 1. Gravity-dam stability (per metre)
Trapezoid section (vertical upstream face, crest `a`, base `B`, height `H`):
`W=γc·H(a+B)/2`, centroid by rectangle+triangle decomposition.
Hydrostatic `Pu=½γwH₁²` at `H₁/3`, `Pd=½γwH₂²` at `H₂/3`, `γw=9.81 kN/m³`.
Uplift is piecewise linear heel→drain→toe; drain pressure
`pd=pt+(1−E)(p_linear(xd)−pt)` with input effectiveness `E` (labelled
simplification of drainage behaviour). Pseudo-static seismic inertia `kh·W`
plus simplified labelled Westergaard hydrodynamic resultant
`Pw=0.583·kh·γwH₁²` at `0.4H₁`. Resultant `xR`, eccentricity `e=xR−B/2`,
base pressures `q=V/B(1±6e/B)` (linear model; tension outside the middle
third is warned, not redistributed), sliding `FS=(μV+cB)/ΣH`, overturning FS
as resisting/overturning moments about the toe.
Limits: no cracking, no foundation deformation/interaction, no dynamic
(time-history) analysis, no internal stress or gallery/anchor modelling,
overtopping (`H₁>H`) rejected rather than modelled.

## 2. Reservoir storage
`A(z)=A₀(z/H)^m`, `V(z)=A₀H/(m+1)·(z/H)^(m+1)` analytic integral. Dead/live/
flood from input depths. Evaporation loss on the FSL area only (labelled
simplification). Days of supply only at positive net draft, otherwise shown
as —. Yield `Qin−losses+Vlive/Tdrought` is a **labelled simplified** teaching
figure, not a reliability/operation study (no inflow series, rule curves or
environmental flows).

## 3. Spillway, gates, jump
Ogee `Q=C·Le·H^1.5`, `Le=L−2(nKp+Ka)H` (USBR-style contraction coefficients
as inputs). Gate orifice `Q=Cd·b·e·√(2gHg)` (free-flow orifice; no submergence
or partial-gate curve). Jump: `Fr₁=V₁/√(gy₁)`, sequent depth
`y₂=y₁/2(√(1+8Fr₁²)−1)` for a rectangular horizontal basin; basin length
`Lb≈6.1y₂` is a **labelled simplified** rule of thumb, not USBR basin design.
Cavitation index `σ=(10.3−0.24)/(V²/2g)` is a **labelled simplified screen**
(atmospheric minus vapour head over velocity head; no local pressure
coefficients, aeration or surface-irregularity analysis).

## 4. Level-pool routing (Modified Puls)
Real step-by-step Modified Puls with bisection solve of
`2S(z₂)/Δt+O(z₂)=(I₁+I₂)+(2S₁/Δt−O₁)`, storage from this section's own
area–elevation curve, outflow `Qbase+C·L·max(0,z−zcrest)^1.5`. Inflow is a
**labelled synthetic** triangular or gamma hydrograph
(`I=Qbase+(Qp−Qbase)(t/tp)^(k−1)e^(−(k−1)(t/tp−1))`, peak at `tp`).
Level-pool (horizontal surface) assumption labelled; not dynamic-wave
routing, not gate-operation rules, not flood forecasting.

## 5. Seepage, uplift, piping
Flow-net `q=k·H·Nf/Nd` per metre with input channel/drop counts (educational
flow net, not FEM). Exit gradient `i_exit=(H/Nd)/l_last` with input last-field
length; critical gradient `ic=(Gs−1)/(1+e)`; piping `FS=ic/i_exit`. Darcy
velocity `v=k·H/B`, pore velocity `v/n`, `n=e/(1+e)`, travel time `B/v_pore`.
Uplift distribution reuses the section-1 drain model. No anisotropy, layering,
cutoff-wall or filter-compatibility analysis.

## 6. Embankment
Infinite-slope `FS=[c′+(γz·cos²β−u)tanφ′]/(γz·sinβ·cosβ)` with labelled
pore-pressure ratio `u=ru·γz` (not a seepage solution; no slip-surface search,
no seismic deformation). Terzaghi filter ratios retention `D15f/d85b≤5` and
permeability `D15f/d15b≥4` (classic teaching bounds; modern filter design uses
more criteria). 1D consolidation `s=H₀/(1+e₀)·Cc·log₁₀((σ₀′+Δσ)/σ₀′)`,
`Tv=cv·t/Hdr²`, degree of consolidation by the standard approximate
`U(Tv)` relations (labelled approximate), `t90` at `Tv=0.848`. No secondary
compression, staged construction or radial drainage.

## 7. Hydropower & water hammer
`hf=f(L/D)V²/2g` (Darcy–Weisbach, input `f`), minor loss `K·V²/2g`,
`Hnet=Hgross−hf−hm`, `P=ρgQHnet·η`, `E=P·8760·CF/1000` GWh/yr with P in MW with input capacity factor.
Joukowsky `ΔH=aΔV/g` for instantaneous full closure; for closure slower than
`2L/a` a **labelled simplified** linear reduction `ΔH·(2L/a)/Tc` is applied —
not a method-of-characteristics transient analysis, no surge tank, no turbine
characteristics.

## 8. Sedimentation, freeboard, checklist
Trap efficiency is a **labelled simplified** logistic fit `TE=100/(1+10^(−(log₁₀(C/I)+2.2)·0.9))` % in `log₁₀(C/I)`
inspired by the Brune curve shape, not the Brune chart itself and not a
sediment-transport model. Reservoir life = capacity / annual deposited volume
(constant rates; no flushing, dredging or density-current venting). Wind setup
`ρair·Cd·U²·F/(ρg·d)` with `Cd=0.0015` and SMB-style wave height
`Hs=0.283(U²/g)·tanh[0.0125(gF/U²)^0.42]` are
**labelled simplified** screens; runup `≈1.5Hs` is approximate. The weighted
checklist (weights declared in the page, total 16) is educational only and
**not an official dam-safety assessment** in any jurisdiction.

## 9. Strict CSV
Exact header `hour,inflow_m3s,outflow_m3s,level_m`; strictly increasing
integer hours, non-negative flows, finite level; all errors collected with
line numbers; any error clears results (no silent normalisation or partial
analysis). Volumes by trapezoid; residual `Vin−Vout`; storage change from
level at an input constant area; level vs cumulative-net-storage least-squares
regression slope and R². The built-in sample is **labelled synthetic** (25 hourly rows, hours 0–24),
generated with level consistent with cumulative net volume at 12 km² so the
balance closes apart from rounding.

## References (educational only)
USBR *Design of Gravity Dams*; USBR *Design of Small Dams*; ICOLD dam-safety
bulletins; Chow, *Open-Channel Hydraulics*; Terzaghi soil mechanics;
Brune (1953) trap-efficiency curves. This lab implements none of them in full
and checks no compliance with them.
