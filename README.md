# Oil-Swollen Ratchet Tags That Click Leak Signatures into Buried Pipeline Sensing Fibre

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Pollution Control](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=pollution-control)

---

### Why We Invented This Technology
Docket: open problem #12278 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
Small pipeline leaks are nearly silent, so vibration-sensing fibre misses them. This design makes the oil produce the signal. Unpowered tags, clipped every 2 m to a buried fibre cable, hold rubber discs that swell in hydrocarbon and drive a one-way ratchet. Each tooth lengthens the fibre path by about half a micrometre, a step that a standard distributed acoustic sensing (DAS) unit can read from tens of kilometres away. Diffusion-controlled swelling spaces the clicks by a square-root-of-time law that digging, traffic and animals do not follow. One cable therefore reports seepage, excavation and ground movement continuously, with coordinates. All components exist today; the tag assembly itself still needs piloting.

## Background & Prior Work
The incumbent is the ground and aerial patrol at intervals of up to 14 days. **Expected margin: about 7–11 times less oil released before detection for a 1 L/min seep in loam.** Basis: the patrol worst case is 14 days × 1.44 m³/day = 20.2 m³ (interval from YPF's brief). This design's estimate is 1.8–2.8 m³ (derived below), and 20.2/2.8 ≈ 7, 20.2/1.8 ≈ 11.

Swelling-polymer fibre sensors are established: [Strathclyde's sensor](https://strathprints.strath.ac.uk/3521/) reads microbend loss by OTDR over 2 km, and a [later version](https://strathprints.strath.ac.uk/11203/) reached 10 km. The closest art, [US20100269941A1](https://patents.google.com/patent/US20100269941A1/en), releases a spring when a restraining material fails, straining or breaking a cable. It appears to give one event. This tag instead gives a counted, phase-limited, time-coded sequence.

## Competitive Landscape & Strategic Edge
DAS vendors sell long-range intrusion and leak monitoring, but detection depends on leak size, position and fibre installation ([PMC study](https://pmc.ncbi.nlm.nih.gov/articles/PMC12390614/)). Hydrocarbon-sensing cables, including TraceTek and PermAlert (recalled), detect contact directly but typically need specialised cable and closely spaced electronics. Computational flow balancing generally struggles below roughly 1% of throughput (recalled rule of thumb). The blind spot is the assumption that a chemical sensor needs its own readout. Here, chemistry is translated into the signal DAS already reads best: a small, sudden strain step. One interrogator could then serve about 80 km, reading 40 km in each direction from an existing pump station.

## Core Concept
**Principle and inversion.** Living biofilm cannot solve this problem at full severity. It responds over days to weeks, varies with soil, and cannot sense excavation. The design therefore uses the nearest non-living principle, the biofilm formation sequence: attachment (oil sorbs), irreversible accumulation (rubber swells and a ratchet locks), quorum (several clicks or tags must agree), and release (a stored-energy step). No organisms are used. The inverted assumption is that the instrument must listen for a leak; here the oil operates the signal.

**Tag construction.** Each tag is a perforated polypropylene housing about 150 mm long, containing:
- **Wick:** an oleophilic polypropylene nonwoven sleeve that admits oil and resists water.
- **Swelling stack:** five natural-rubber or EPDM discs, 20 mm diameter × 2 mm thick, separated by mesh so both faces are exposed.
- **Lever and ratchet:** a 10:1 lever driving a standard cable-tie rack and pawl with 1.2 mm pitch. One tooth equals 0.12 mm of stack growth.
- **Output spring:** about 0.04 N/mm, pressing sideways through a grease-damped flexure on a strain-coupled (tight-buffered) 3 mm cable held between clamps 100 mm apart.

**Phase-limited step.** Lateral deflection is essential. A simple axial tug would be cancelled by compression of the neighbouring soil-held cable. Sideways deflection *d* at mid-span, with half-span *a*, adds real path length:

ΔL ≈ d²/a

With a = 50 mm and preset d₀ = 0.5 mm, each tooth adds about 0.048 N. For an assumed cable lateral stiffness of 1.9 N/mm, this moves the cable 25 µm and adds about 0.5 µm of path. DAS phase is:

Δφ = 4πnξΔL/λ ≈ 9.3 rad/µm (n = 1.468, ξ = 0.78, λ = 1,550 nm)

One tooth therefore gives about 4.6 rad, or 50 nanostrain over a 10 m gauge. Damping spreads the step over at least 5 ms. At a 1 kHz pulse rate that is about 0.9 rad per sample, below the π limit for unambiguous phase unwrapping. A violent snap release would exceed that limit and lose its count. Later teeth give somewhat larger steps, about 6–7 rad by the eighth.

**Time signature.** For a sheet of thickness *h* exposed on both faces, early uptake is:

M/M∞ = 4√(Dt/πh²), valid to about 0.6

Tooth *n* therefore falls at:

tₙ = t₀ + τ(n − φ)²

Here t₀ is oil arrival and φ is any initial partial tooth. The second difference of successive click times is constant at 2τ, whatever t₀ and φ are. This lets software authenticate a leak without knowing when it began. Assuming D = 10⁻¹¹ m²/s and about 56% equilibrium volume swelling, eight teeth take 7.9 h, so τ ≈ 7.4 min and the fourth click comes about 2 h after contact. At D = 10⁻¹² m²/s the fourth click takes about 20 h. D and swelling must be measured for each crude.

**Detection algorithm.**
1. In each 10 m channel, compare median phase in 50 ms windows before and after every transient. Keep persistent, extension-only steps of 3–8 rad.
2. Two such steps within 24 h raise a *watch*.
3. At four steps, compute both second differences. If they agree within ±35% and τ lies between 5 and 120 min, issue a *confirmed hydrocarbon* alert.
4. If several tags overlap, fit up to three superimposed sequences. If swelling is not ideal, fit exponents of 0.4–0.7 once five clicks exist.
5. Agreement from another tag or adjacent channel escalates priority.
6. In parallel, conventional DAS classifiers flag digging, vehicles and large-leak noise within seconds to minutes. Slow, multi-channel strain flags ground movement.

**Installation.** Precision agriculture supplies the deployment method: RTK-guided, tractor-drawn injection, as used for subsurface drip tape. A vibratory plough lays tagged cable about 1.0 m deep and 1.0 m to the side of the pipe, after locating and potholing utilities. Plough vibration, timestamped against RTK position, maps each fibre channel to ground coordinates and removes cable-slack error. Rocky or unploughable sections are hand-trenched. River crossings use clamped or drilled cable, with tags at both banks.

**Leak reach.** With 2 m tag spacing, the farthest pipe point is r = √(1² + 1²) = 1.41 m from a tag. An oil plume of that radius, at 0.35 porosity and 40% oil saturation, holds about 1.64 m³. A 1 L/min leak fills it in about 27 h. Adding 2–20 h for four clicks gives 1.8–2.8 m³ released. Gravity sets a lower limit on detectable flow:

q_min ≈ K_o·π·r²

This is about 0.4 L/min in loam (oil conductivity K_o = 10⁻⁶ m/s) and 3.8 L/min in fine-to-medium sand (10⁻⁵ m/s). In coarse soils, use 1 m spacing and a second cable on the opposite side.

**Surface layer and records.** Sentinel-2 imagery (nominal five-day revisit) and Argentina's SAOCOM L-band radar check discoloration, vegetation stress, encroachment and slope movement. Every alert stores POSGAR/WGS-84 coordinates, pipeline chainage, UTC time, raw phase excerpt, rule version and operator action in a signed, append-only log.

## Physics & Logical Feasibility
The tag's energy comes from sorption: hydrocarbon uptake generates swelling pressure. An assumed 0.3 MPa on a 20 mm disc gives 94 N, or about 9 N after the lever, enough for a light cable-tie pawl. Seasonal temperature change at 1 m depth, assumed at 15 K, expands a 10 mm rubber stack by about 0.03 mm. That is a quarter of a tooth, and the ratchet advances only on new maximum thickness, so annual cycles should not accumulate clicks.

Critical assumptions are a strain-coupled cable, step-measurement noise below about 0.5 rad at 40 km, and liquid or near-saturated vapour reaching the tag. Dilute vapour swells rubber only weakly. Soil temperature also shifts DAS phase, but over minutes to hours, not milliseconds.

## Implementation Readiness & Key Constraints
DAS, imagery and cable ploughing are commercially mature (TRL 8–9). The assembled tag is about TRL 3–4 today, below YPF's requested range. A successful pilot should bring it to about TRL 6.

**Pilot (8–12 weeks, about $20,000, estimated):**
- *Weeks 1–3:* bench-test swelling in YPF crudes and set the spring and damper.
- *Weeks 4–6:* bury 200 m of cable with 60 tags; map it by RTK.
- *Weeks 7–12:* run cable through sealed 1 m³ soil containers dosed with crude, with water, brine, heating and vibration controls. Stage digging nearby.

**Pass criteria:** at least 95% of dosed tags confirmed, no confirmed alerts from controls, and location within 10 m. The budget depends on a loaned or low-cost interrogator. Rollout should start in high-consequence areas, with patrols continuing as regulation requires.

## Utility & Purpose
The system gives YPF a watch over the route that does not depend on eyesight, access roads or daylight. Control-room staff receive a mapped alert stating what was detected: hydrocarbon, digging, vehicle activity or ground movement. Field crews go to a 10 m section instead of searching kilometres. Landowners, rural communities and groundwater users benefit because slow seeps can be found before they surface. Excavation alerts may prevent some ruptures altogether. Immediate uses are farmland crossings, river approaches, illegal-tapping hotspots and stretches that patrols cannot reach. Tag assembly from moulded plastic, rubber and springs suits Argentine workshops.

## Potential Applications & Impact
The same tag could protect tank farms, refinery buried lines, fuel depots, airport hydrants and produced-water lines carrying oil. Changing the swelling material could address other liquids, provided the material's diffusion behaviour gives a recognisable click sequence.

The broader contribution is a general method for giving vibration-only fibre a chemical sense: convert exposure into small mechanical steps whose timing carries proof of their cause. That could make existing DAS investments more useful for environmental protection. Click interval also indicates uptake rate, which may help distinguish light condensate from heavier crude after calibration. Over time, an open tag specification could let several cable, rubber and interrogator suppliers compete, reducing dependence on a proprietary sensing cable.

## Market/Adoption Feasibility (If Applicable)
All figures are planning estimates. Cable ($1,000/km), 500 tags at $2 each ($1,000/km) and ploughing ($3,000/km) total $5,000/km, or $15.5 million for 3,100 km. About 39 interrogators at $120,000 add $4.7 million. Crossings and difficult terrain add $6 million, and software, imagery and engineering $3 million. With 30% contingency, the total is about $38 million, below the $50 million ceiling. Existing right-of-way fibre can provide intrusion alerts first, although loose-tube cable will not reliably carry tag steps. Local agricultural and telecom contractors can supply ploughing and splicing. The main barriers are landowner access, excavation near live pipe and proof of tag lifespan.

## Risk & Counterarguments
Oil may sink past the cable in coarse soil, so placement must follow soil mapping. Clay smearing or natural microbial fouling could slow the wick. Rubber may age, pawls may jam, and old hydrocarbon contamination could trigger genuine but historical alerts; baseline soil surveys are needed. Tags cannot be interrogated individually when idle, so sample tags should be exhumed and tested yearly. Interrogator outages lose click counts, requiring backup power and overlapping coverage. A cable cut blinds everything beyond it unless read from both ends. Seepage beneath river crossings remains harder to detect than on land. Ploughing itself threatens the pipe and needs strict clearance control. DAS can also record human activity, so retention limits and access rules are necessary.

## Open Questions & Future Research Directions
Key measurements are diffusion coefficient and equilibrium swelling for Argentine crudes at 5–25 °C, including weathered and waxy oils. Does click timing remain close to the square-root law when oil supply, not rubber diffusion, controls uptake? How many simultaneous tag sequences can one channel separate? Long-term burial trials should measure false clicks, wick fouling and rubber ageing over several seasons. Vapour-only detection needs testing with light shale oil. Further work could compare disc thicknesses, producing fast and slow sequences in one tag as an additional authenticity check. Field studies should also establish optimum depth and offset by soil class.

## Novelty Threshold Justification
**Medium Novelty.** Hydrocarbon swelling, spring-loaded fibre sensors and DAS are all known. [US20100269941A1](https://patents.google.com/patent/US20100269941A1/en) is closest on chemical triggering; [US 9,279,317](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9279317) is closest on passive acoustic devices read by DAS, but its excerpt shows no hydrocarbon trigger. The searches found no disclosure of the combination claimed here: swelling that indexes a ratchet through multiple irreversible teeth; lateral path-length steps sized and damped to stay countable by DAS; and leak authentication by constant second differences in click times. The timing test is non-obvious because it uses slow diffusion, normally a sensor's weakness, as its proof of cause. Only search excerpts were reviewed, so a full claims search remains advisable.

## References & Prior Art Checks
- [US20100269941A1](https://patents.google.com/patent/US20100269941A1/en), pipeline leakage-sensing device
- [US 9,279,317](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9279317), passive acoustic resonator
- [WO2017087750A1](https://patents.google.com/patent/WO2017087750A1/en), polymer-to-fibre strain in wells
- [US 11,788,917](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11788917), hydrocarbon leak detection cable
- [Strathclyde 2 km](https://strathprints.strath.ac.uk/3521/) and [10 km](https://strathprints.strath.ac.uk/11203/) sensors
- [DAS gas-leak study](https://pmc.ncbi.nlm.nih.gov/articles/PMC12390614/)
- Recalled: Crank, *The Mathematics of Diffusion*; TraceTek; PermAlert
- Unread lead: WO2019165562A1, hydrocarbon leak detection sensor (seen only as a citation)

**Prior art searched:**
1. "patent hydrocarbon swellable polymer mechanical actuator strains optical fiber distributed acoustic sensing pipeline leak detection": used WO2017087750A1 and US 11,788,917.
2. "passive device generates acoustic signal when contacted by hydrocarbon, snap release or ratchet, detected by distributed acoustic sensing fiber cable leak": used US20100269941A1, US 9,279,317 and PMC12390614.
3. "distributed fiber optic sensor hydrocarbon leak swelling elastomer EPDM silicone microbend OTDR strain buried pipeline": used Strathprints 3521 and 11203.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/oil-swollen-ratchet-tags-that-click-leak-signatures-into-buried-pipeline-sensing-fibre)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-oil-swollen-ratchet-tags-that-click-leak-signatures-into-buried-pipeline-sensing-fibre)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-oil-swollen-ratchet-tags-that-click-leak-signatures-into-buried-pipeline-sensing-fibre)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Oil-Swollen-Ratchet-Tags-That-Click-Leak-Signatures-into-Buried-Pipeline-Sensing-Fibre.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Oil-Swollen-Ratchet-Tags-That-Click-Leak-Signatures-into-Buried-Pipeli.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Oil-Swollen-Ratchet-Tags-That-Click-Leak-Signatures-into-Buried-Pipe.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/XU7OEU_aNTNFNVdweVHcKxirUo1CE-155JWeA_WPhE8)
- [View Implementation Guide on Arweave](https://arweave.net/-rKSykiR8jwt02CnJYVM1Febke1yHbaIzj4A3s0NkOA)

**Suggested Citation:**
> Unpatentable.org (2026). *Oil-Swollen Ratchet Tags That Click Leak Signatures into Buried Pipeline Sensing Fibre.* Defensive Publication Series.
> https://unpatentable.org/innovation/oil-swollen-ratchet-tags-that-click-leak-signatures-into-buried-pipeline-sensing-fibre

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Pollution Control",
  "published": "2026-12-28",
  "arweave_main_tx": "XU7OEU_aNTNFNVdweVHcKxirUo1CE-155JWeA_WPhE8",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "-rKSykiR8jwt02CnJYVM1Febke1yHbaIzj4A3s0NkOA",
  "value_unlocked": "$0.6B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
