# Surfactant-Keyed Superhydrophobic Pore Fuses in a Brine Line for Continuous Pipeline Leak Watch

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Pollution Control](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=pollution-control)

---

### Why We Invented This Technology
Docket: open problem #12278 from the problem list (no invention yet). Multi sibling 2/3.

### The Innovation
## Abstract
A low-cost, brine-filled polyethylene tube is buried beside an oil pipeline. Every half metre its wall carries a "pore fuse": a superhydrophobic membrane that holds pressurised brine in, covered by an oil-swellable layer storing an oil-soluble surfactant. Soil water cannot release the surfactant, but leaked oil can. The surfactant then collapses the interfacial tension that keeps the pores shut, and brine escapes. Pressure sensors at each kilometre node detect and locate the loss. The same tube registers digging, vehicle loads, tearing, crushing and exposure. A randomised daily pressure challenge, borrowed from secure protocols, proves that each section is still live. Alerts are georeferenced, signed and independent of human sight.

## Background & Prior Work
Patrols are the incumbent. Search found the nearest relatives: [US 4,305,068](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4305068), a liquid-filled tube that leaked product degrades; [US 9,279,738](https://patents.justia.com/inventor/glen-stevick), a microporous tube that admits oil for optical detection; and [US 5,021,766](https://patents.google.com/patent/US5021766A/en), buried liquid-filled hoses for intrusion sensing. None of the excerpts reviewed describes pores opened by an oil-released surfactant.

**Margin:** for a 100 L/h buried leak, estimated detection is about 18 times faster than patrol.

*Basis:* the 14-day interval (problem statement) gives a 168 h average wait, assuming the next patrol sees the leak. Here, oil must fill a soil sphere of 1.1 m radius (5.6 m³) at an assumed 15% oil content, or 0.84 m³. That takes 8.4 h, plus 1 h for sensing: 168 ÷ 9.4 ≈ 18. At 10 L/h the margin is about 2; near 5 L/h it disappears against an ideal patrol.

## Competitive Landscape & Strategic Edge
Distributed acoustic fibre sensing is the strongest technical rival, and where usable fibre already lies beside the pipe it should be considered first. New fibre and interrogators are costly over thousands of kilometres. Hydrocarbon-sensing cables and vapour-sampling tubes detect oil well but are typically used on shorter, high-consequence stretches (recalled). Computational leak detection uses existing flow meters but can miss small leaks and cannot see digging. The blind spot is that membrane developers treat surfactant wetting as a failure. Here that failure is triggered on purpose, by oil alone. The result is a sensing line based on irrigation tubing, which can be made and spliced locally, with electronics only at the nodes.

## Core Concept
**Line construction.** The line is polyethylene dripline, 16 mm outside diameter with a 1.2 mm wall, ploughed in about 0.6 m deep and 1.0 m from the pipe axis. It is filled with filtered 8% calcium chloride brine, which lowers the freezing point without lowering surface tension. Every 0.5 m, a 100 × 6 mm wall slot is covered, from inside to outside, by:
1. A coarse polymer support mesh.
2. A 100 µm gate membrane of polypropylene or polyethylene, with pore walls textured by silane-treated silica. Largest pore is 0.6 µm, mean pore about 0.3 µm.
3. A 0.5 mm oil-attracting nonwoven holding the key: at least 15 mg of low-HLB sorbitan ester surfactant bound in 100–300 µm SEBS rubber beads. SEBS swells in oil but not in water.
4. A perforated abrasion cover.

**Why the fuse is selective.** Pore holding pressure is ΔP = 4γ|cosθ|/d. Three states matter:

| State at pore | Interfacial tension γ | Holding pressure |
|---|---|---|
| Dry or wet soil, effective θ = 150° | 72 mN/m | 415 kPa (0.6 µm) |
| Oil without key, θ near 180° | ~25 mN/m | 167 kPa (0.6 µm), 333 kPa (0.3 µm) |
| Oil with key | ≤4 mN/m (target) | 27 kPa (0.6 µm), 53 kPa (0.3 µm) |

The line runs at 60–200 kPa gauge. Water alone leaves every pore shut. Oil without the key would open few pores or none, because oil also makes the brine contact angle less favourable to entry. Oil carrying the key opens even average pores. The fuse therefore behaves as a two-factor lock: oil must arrive, and it must dissolve the key.

**Why superhydrophobicity is essential.** In flooded soil the air trapped in the pores may dissolve. The pores stay vapour-filled only if holding pressure exceeds the brine's *absolute* pressure, about 301 kPa at the upper limit. A smooth hydrophobic pore of the same size (θ = 115°) holds only about 203 kPa and would fail. The textured pore's 415 kPa target passes with a 1.38 margin. Each membrane batch must show a measured liquid entry pressure of at least 415 kPa.

**Sections and nodes.** A section is up to 1 km long, with no more than 12 m of elevation range so that every fuse stays inside the pressure window. Steeper ground gets shorter sections. Each node serves two adjoining sections and contains:
- One buried 8 L diaphragm tank per section, with about 4 L of gas.
- Pressure sensors with 10 Pa resolution, sampled at 50 Hz, and 0.1 K temperature sensors.
- A small reversible pump between the two sections, and latching isolation valves.
- A small solar panel, battery and LoRa radio relaying to a cellular or satellite gateway about every 20 nodes.

**Oil alert.** One opened fuse passes an estimated 0.2–1.5 L/h. The controller computes temperature-corrected loss from both tanks and raises an oil alert when net loss exceeds 40 mL within 6 h. At 1 L/h this takes under 3 minutes.

**Location.** The two tanks equalise within minutes, so each supplies half the loss Q. With both pressures referenced to their pre-event baselines, the distance from node 1 is:

x = L/2 + (P₁ − P₂)/(R′Q)

R′ is hydraulic resistance per metre, about 1.8 × 10⁶ Pa·s/m⁴. At 1 L/h the gradient is about 0.5 Pa/m, so 10 Pa of error shifts the location about 20 m. Expected accuracy is ±40 m, worsening at smaller flows. The controller then closes the valves to limit brine loss.

**Digging, vehicles and ground change.** These use the same tube:
- **Encroachment:** soil loading sends pressure pulses to both ends. Arrival difference Δt = t₁ − t₂ gives x = (L + cΔt)/2, with wave speed c calibrated on site (expected 100–250 m/s). An alert requires three or more pulse pairs above five times background within 60 s. If their location stays within 30 m, the event is classed as digging; if it moves, as a vehicle.
- **Cut or rupture:** sudden loss above 20 L/h.
- **Crushing or kinking by ground movement:** increased R′ in the daily challenge.
- **Erosion exposure:** larger daily thermal volume swing. An exposed 20 m length gives roughly 23 mL for a 20 K swing, against about 6 mL for a fully buried kilometre.

**Pressure challenge.** A sealed tube can fail silently if it is frozen, blocked or bypassed. Once daily, the node derives a secret start time and volume (50–150 mL) from HMAC(node key, date ‖ previous record hash). It pumps that volume from one section into its neighbour. The far-end tanks must show the predicted volume change and equalisation time within 15%. This confirms hydraulic continuity and recalculates R′. Two failures mark the section "unwatched" on the map and trigger an alert, so silence is never read as safety.

**Traceable record.** Every alert carries chainage, WGS-84 coordinates, uncertainty, event class, raw pressure trace, time, previous record hash and digital signature.

## Physics & Logical Feasibility
Brine flow is driven by stored tank pressure; oil supplies only the chemical trigger. For a mean 0.3 µm pore, estimated permeability is 7 × 10⁻¹⁶ m². A fully opened 6 cm² fuse at 100 kPa therefore passes about 1.5 L/h. Oily soil will reduce this. Moving 100 mL per challenge takes about 10 J at 100 kPa before pump losses.

Critical assumptions are that textured pores sustain an effective 150° angle, that the key reaches 4 mN/m or less against calcium brine at 10 °C, and that oil physically reaches the tube. Pressure pulses must also survive 500 m of flexible tubing; estimated amplitude there is about 7% at 1 Hz. The line detects oil causing discoloration, not colour itself. Surface-only staining that never soaks down to a fuse will be missed.

## Implementation Readiness & Key Constraints
Tubing, tanks, sensors and radios are mature. The keyed fuse is estimated at TRL 3, so **the integrated system does not yet meet YPF's TRL 6–9 requirement**. The pilot is intended to reach about TRL 6.

A 12-week, $20,000 plan (estimate):
- **Weeks 1–4:** screen surfactants with YPF crude and products; test entry pressure, bleed and flooding. Stop if keyed opening pressure exceeds 60 kPa.
- **Weeks 5–8:** build a 200 m line with four nodes and local splicing.
- **Weeks 9–12:** release 1–20 L of oil into sealed soil containers fitted with live fuses. Run water-only controls, blind digging, vehicle, kink and cut trials.

A 200 m trial cannot prove kilometre-scale pulse range, so a coiled 1 km tube should be tested hydraulically. Ploughing near live pipe requires pipe location, YPF approval and hand excavation at congested points.

## Utility & Purpose
The design addresses the days between patrols and the places patrols cannot reach. Operators receive a mapped event instead of relying on somebody noticing a stain. Landowners, rural communities and water users benefit from smaller releases. At 100 L/h, the estimated release before detection falls from 16.8 m³ with average patrol timing to about 0.94 m³. Repair crews also learn whether the event resembles oil, digging, crushing or a cut before travelling. First use should be on inaccessible stretches, water crossings and theft-prone areas, followed by extension to the full route. Patrols required by regulation continue, but can be directed by evidence.

## Potential Applications & Impact
The line could protect crude and refined-product pipelines, tank farms, fuel depots, airport hydrants and railway fuelling yards. Changing the key and its carrier could adapt the fuse to solvents or transformer oil, subject to chemical screening. Shorter lines could surround storage tanks at sites that cannot afford fibre interrogators.

The wider contribution is a chemically addressed pore: a passive barrier that opens only when a target liquid releases its own wetting agent. This may enable unpowered spill barriers and single-use safety valves. The volumetric pressure challenge could also check other sealed sensing lines whose failures are currently silent. Over time, open designs could make continuous monitoring practical for smaller operators and older pipelines without fibre.

## Market/Adoption Feasibility (If Applicable)
Estimated installed cost is $1,100/km: $250 tubing, $200 fuses, $250 node equipment and $400 ploughing. Across 3,100 km this is about $3.4 million, excluding rock excavation, river crossings, permits, engineering and maintenance. These figures need Argentine quotations. Irrigation suppliers and agricultural contractors offer a plausible local manufacturing, installation and repair base. A tripped fuse is replaced by cutting out a short length and fitting standard couplers. Full-route coverage requires bored, strapped or hand-laid tubing wherever ploughing is impossible; any gap must be shown as unwatched. Adoption will depend mainly on false-alarm rate, fuse life and access to the right-of-way.

## Risk & Counterarguments
The most serious risk is silent key ageing: microbes may degrade sorbitan esters, and the pressure challenge cannot detect that. Each node therefore stores buried witness fuses for annual oil testing. Surfactant bleed, biofilm or membrane defects could cause false trips, though these fail visibly. Oil may flow downward or along the pipe trench and bypass an offset tube, so critical sites may need a second line. Very small leaks can remain undetected for days. A full section holds about 145 L of brine and 12 kg of salt; valves limit release, but sensitive soils need review. Pressure traces could reveal lawful activity on private land, so access and retention rules are necessary.

## Open Questions & Future Research Directions
Key questions are how long the surfactant survives in Argentine soils, how quickly waxy or weathered crude releases it at 5–15 °C, and how membrane entry pressure changes after years of brine contact. Trials should measure detection probability against leak rate, soil type and tube offset, rather than report one sensitivity. Work is also needed on pulse attenuation, livestock and farm-machinery false alarms, and minimum detectable ground movement. Non-biodegradable keys, such as silicone polyethers, deserve comparison for performance and environmental safety. Different keys or pore sizes along the tube might distinguish crude from refined fuel. Independent groups should publish failed as well as successful fuse tests.

## Novelty Threshold Justification
**Medium Novelty.** Fluid-loss leak tubes, oil-permeable tubes and buried hydraulic intrusion lines are known. US 4,305,068 relies on destruction of the tube wall; US 9,279,738 lets oil enter; US 5,021,766 senses intrusion. What appears new is a pressurised brine line whose intact superhydrophobic pores are opened by surfactant released only by leaking oil, with pore size chosen so that holding pressure exceeds absolute brine pressure when dry but falls below gauge pressure when keyed. Its combination with an unpredictable volumetric liveness challenge is a further distinction. The non-obvious step is recognising that oil contact alone may not open such pores. This conclusion rests on three searches and excerpts, not a full claims review.

## References & Prior Art Checks
- [US 4,305,068](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4305068): degradable liquid-filled tube; its background also describes a pressurised pneumatic version.
- [US 9,279,738, inventor listing](https://patents.justia.com/inventor/glen-stevick): microporous oil-admitting tube.
- [US 5,021,766](https://patents.google.com/patent/US5021766A/en): buried hydraulic intrusion hoses.
- [WO 1993/023728](https://patents.google.com/patent/WO1993023728A1/en): expanded-PTFE leak cable.
- [Superhydrophobic glass-microfibre membrane](https://www.nature.com/articles/s41598-020-78271-9): water breakthrough up to 62.7 kPa, well below this design's target.
- Recalled: Young–Laplace and Hagen–Poiseuille equations; HMAC (RFC 2104).

**Prior art searched:**
1. "patent pipeline leak detection pressurized liquid-filled tube porous hydrophobic wall, hydrocarbon contact lowers surface tension, liquid escapes through pores, pressure drop alarm". Used: US 4,305,068; US 9,279,738; WO 1993/023728.
2. "superhydrophobic membrane water breakthrough pressure oil-triggered valve oil-soluble surfactant release wetting gate leak sensor buried pipeline". Used: glass-microfibre membrane paper; no oil-triggered gate found.
3. "buried fluid-filled tube pressure sensor pipeline third-party intrusion detection hydrocarbon leak hose degrades dissolves on contact with oil loss of pressure patent". Used: US 4,305,068; US 5,021,766.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/surfactant-keyed-superhydrophobic-pore-fuses-in-a-brine-line-for-continuous-pipeline-leak-watch)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-surfactant-keyed-superhydrophobic-pore-fuses-in-a-brine-line-for-continuous-pipeline-leak-watch)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-surfactant-keyed-superhydrophobic-pore-fuses-in-a-brine-line-for-continuous-pipeline-leak-watch)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Surfactant-Keyed-Superhydrophobic-Pore-Fuses-in-a-Brine-Line-for-Continuous-Pipeline-Leak-Watch.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Surfactant-Keyed-Superhydrophobic-Pore-Fuses-in-a-Brine-Line-for-Conti.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Surfactant-Keyed-Superhydrophobic-Pore-Fuses-in-a-Brine-Line-for-Con.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/qAy9Lg6R7Z1NsZNULeIPRHcZ2d47ddK9alXoR3utUUQ)
- [View Implementation Guide on Arweave](https://arweave.net/Pm7h0-qH7bcs-gaqqO7xiWfgjnijIQb6f3DcC_KrC6Q)

**Suggested Citation:**
> Unpatentable.org (2026). *Surfactant-Keyed Superhydrophobic Pore Fuses in a Brine Line for Continuous Pipeline Leak Watch.* Defensive Publication Series.
> https://unpatentable.org/innovation/surfactant-keyed-superhydrophobic-pore-fuses-in-a-brine-line-for-continuous-pipeline-leak-watch

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Pollution Control",
  "published": "2026-12-28",
  "arweave_main_tx": "qAy9Lg6R7Z1NsZNULeIPRHcZ2d47ddK9alXoR3utUUQ",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Pm7h0-qH7bcs-gaqqO7xiWfgjnijIQb6f3DcC_KrC6Q",
  "value_unlocked": "$0.1B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
