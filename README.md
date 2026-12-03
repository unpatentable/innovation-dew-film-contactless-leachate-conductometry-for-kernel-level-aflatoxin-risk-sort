# Dew-Film Contactless Leachate Conductometry for Kernel-Level Aflatoxin Risk Sorting

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Agriculture & Food Systems](https://unpatentable.org/innovation/?domain=agriculture-food-systems)
**Subdomain:** [Supply Chain Innovation](https://unpatentable.org/innovation/?domain=agriculture-food-systems&subdomain=supply-chain-innovation)

---

### Why We Invented This Technology
Grain traders, regulators and food-safety agencies assume aflatoxin can only be controlled by destructive, lab-based lot sampling (grind, extract, chromatography or test strips), so the informal maize and groundnut chains that feed most of sub-Saharan Africa and South/Southeast Asia are treated as untestable. About 4.5 billion people are chronically exposed, and risk assessments attribute roughly 25,000-155,000 liver cancer cases a year (about 5-28% of the global total) to aflatoxin, concentrated among rural poor households with high hepatitis B prevalence; associated child stunting and periodic acute poisoning outbreaks add to the toll. It stays unsolved because the harm is invisible and delayed, nobody owns the informal chain, the buyers who can pay for testing are exporters (so clean grain is exported and rejected grain flows back to the poorest consumers), and contamination is concentrated in a small fraction of kernels, which makes lot sampling statistically unreliable. If nothing changes, this burden continues indefinitely and likely grows as climate change widens the range of the fungus.

### The Innovation
## Abstract
Aflatoxin concentrates in kernels whose pericarp barrier has failed, yet that failure is electrically invisible in dry grain. This concept "develops" it. Each kernel receives about one micrometre of self-distilled condensate for 1–2 s, so breached, fungus-colonised tissue leaches electrolytes into a film roughly 25,000 times smaller than a seed-vigour soak volume. The resulting surface conductance is read without contact, as Maxwell–Wagner screening of the free-falling kernel in a dual-frequency capacitive gate, and flagged kernels are air-ejected. No reagents, optics, consumables or destructive sampling are used. Estimated running cost is a few US cents per 50 kg bag. The link between leak signal and aflatoxin is a stated hypothesis requiring per-kernel validation.

## Background & Prior Work
Kernel-level aflatoxin sorting is dominated by optics: multispectral sorting of Kenyan maize (Stasiewicz et al., 2017), a low-cost fluorescence-index device followed by manual removal, and hyperspectral imaging. Hand sorting and flotation work (Matumba et al., 2015) but are laborious or wet the grain.

Electrical routes are sparse. A 2024 laboratory study correlated two-frequency impedance (1 kHz, 4 MHz) of peanuts with AFB1 using a benchtop analyser and contact plates. A maize study found dielectric constant at 20–200 kHz a poor aflatoxin predictor (R² ≈ 0.27, per the search snippet). Seed-vigour electrolyte-leakage tests soak seeds for hours. JP2015164407A humidifies seeds for 10–48 h to identify hard seeds by a frequency-band response (full text not reviewed). US 4,000,975 marks pericarp breaks with a fluorescent dye.

None of these combines a seconds-long condensate film, leachate surface conductance and contactless in-line readout for kernel removal.

## Competitive Landscape & Strategic Edge
Industrial colour sorters (Bühler, TOMRA, Satake and low-cost Chinese units) and research fluorescence sorters detect what is visible on the camera-facing surface. They need calibrated illumination, clean optics and dust control. Dielectric grain instruments treat surface water as an error to be avoided. Seed laboratories treat leakage as a slow vigour assay, not a sorting signal.

The blind spot is that surface moisture, applied deliberately and briefly, converts barrier failure into a large, frequency-selectable electrical contrast. The readout needs only a signal generator, two plates and a synchronous detector. It has no lenses to foul and integrates over the whole kernel surface regardless of which face is presented. It is also orthogonal to optics, so the two can be fused later.

## Core Concept
**Principle.** A sound maize kernel is sealed by a waxy, hydrophobic cuticle. Condensate on it beads into isolated droplets and dissolves almost nothing. Where fungal colonisation, insect feeding or cracking has breached the pericarp, the exposed hyphae, aleurone and endosperm are hydrophilic and rich in mobile ions (potassium, phosphate, organic acids). Condensate there spreads into a connected film and is immediately loaded with electrolyte.

This is the seed-testing leakage assay at a different scale. The ISTA bulk test uses 250 mL per 50 seeds (5 mL per seed) for 24 h. A 1 µm film over ~2 cm² is ~0.2 µL, a ~25,000-fold smaller volume, so nanomoles of leachate reach millimolar concentration within about a second. Film conductance is K_s = Λ·Γ, where Λ ≈ 0.015 S·m²/mol for a KCl-like electrolyte and Γ is leached moles per unit area. It is independent of film thickness.

**Contactless readout.** Surface conductance on a particle of radius a acts as added bulk conductivity (O'Konski):

- σ_eff = σ_b + 2K_s/a
- In air, the interfacial (Maxwell–Wagner) relaxation frequency is f_MW = σ_eff / [2π ε0 (ε_p + 2)].

Below f_MW the film screens the interior and the kernel polarises like a conductor (Clausius–Mossotti factor → 1). Above it the kernel is an ordinary dielectric, with factor (ε_p − 1)/(ε_p + 2) ≈ 0.5 for ε_p ≈ 4. Probing at frequency f1 therefore sets a conductance cut-off:

- K_s* = π a ε0 (ε_p + 2) f1
- For a = 4 mm and f1 = 100 kHz, K_s* ≈ 6.7×10⁻⁸ S, i.e. Γ* ≈ 0.45 nmol/cm².

Dry grain cannot self-screen at this frequency. That would need σ_b ≈ 3×10⁻⁵ S/m, well above grain at ≤14 % moisture (estimate: 10⁻⁸–10⁻⁶ S/m). A pure condensate film (≈10⁻⁴ S/m, 1 µm) gives f_MW ≈ 150 Hz and stays invisible. Isolated droplets add equal capacitance at both probe frequencies and cancel.

**Apparatus.**
1. **Feed.** A hopper and aspirated brush strip loose dust. Vibratory V-channels singulate ~12 kernels/s each; eight channels give ≈100 kg/h of maize, modular to 24.
2. **Dew tunnel (0.3–0.4 m).** Kernels ride inclined, vibrated twin PTFE-coated rails at 0.2–0.3 m/s (1–2 s dwell) through air saturated by a heated wick.
   - Control rule: an infrared thermopile reads kernel temperature T_k, and the tunnel dew point is set to T_k + 12–15 K.
   - Rails, walls and gate covers are held ≥2 K above tunnel temperature, so only kernels collect condensate.
   - Estimated flux is ~0.8 g/m²·s (mass-transfer coefficient ~0.03 m/s × ~28 g/m³ vapour-density difference). This deposits ~1 µm, about 0.2 mg per kernel, under 0.1 % of mass.
   - Latent heating of the kernel skin (~3 K, estimate) self-limits wetting.
   - Condensate is distilled in situ, so any water source serves.
3. **Gate.** Kernels drop 30 mm (≈0.8 m/s) between guarded 15 × 15 mm plates set 14 mm apart behind 0.5 mm PTFE covers.

**Measurement.** The plates are driven simultaneously at f1 (30–300 kHz, default 100 kHz) and f2 = 10 MHz, at 1–3 V rms. The receiving plate feeds a transimpedance amplifier and synchronous I/Q detectors sampled at ≥5 kHz. Each ~20 ms transit yields pulse heights ΔC(f1), ΔG(f1) and ΔC(f2).

- Expected signal: ΔC ≈ 4π ε0 a³ Re[K]/d² ≈ 18 fF unscreened, rising towards ~36 fF fully screened.
- Resolution: 0.5 fF corresponds to ≈1 nA at 3 V and 100 kHz, against ~20 pA noise in 500 Hz bandwidth (estimate).
- Screening index: S = ΔC(f1)/ΔC(f2).
- Loss index: L = ΔG(f1)/[2π f1 ΔC(f2)].

The ratios cancel kernel size and, to first order, orientation. Sound kernels should show S ≈ 1.1–1.3 (bulk dispersion, estimate). Screened kernels approach S ≈ 2, with L peaking where f1 ≈ f_MW.

**Decision and removal.** Firmware keeps a running median and median absolute deviation of S and L over the last 2,000 kernels. A kernel is rejected if robust z(S) > 4, z(L) > 4, or S exceeds an absolute cap (e.g. 1.6). Lot-relative thresholds absorb cultivar, moisture and residual-dust effects common to the lot. A solenoid air jet (20–30 ms, 0.2–0.3 MPa) 40 mm below the gate diverts rejects. If the lot median S is itself high, the unit reports "grain too wet", which is a storage-risk warning in its own right. Estimated draw is ~270 W (≈130 W tunnel, ≈100 W compressor, remainder feeder and electronics), with ~0.1 L of water per 50 kg bag.

**Optional embodiments and limits.**
- **Dry reference gate.** A gate before the tunnel gives ΔS per kernel, cancelling shape effects.
- **Second wet gate.** Measured ~1.5 s later, reservoir-fed leaks grow roughly as √t, while exhaustible surface dust plateaus.
- **Three-tone f1 sweep.** This estimates K_s directly.
- **Ultrasonic fog.** Replacing condensation cuts power to ~50 W, but needs water of ≤50 µS/cm and wets the rails.
- **Groundnut kernels.** The testa wets uniformly, so discrimination rests on K_s magnitude. This needs separate calibration and carries higher risk.
- **Detection floor.** A conducting patch's polarisability scales as (16/3) ε0 r³, so leaking regions under ~3–4 mm across (<~1 fF) are likely missed (estimate).

## Physics & Logical Feasibility
Every element follows established physics: dropwise versus filmwise condensation on hydrophobic versus hydrophilic surfaces, electrolyte leakage from damaged seed tissue, O'Konski surface conductance, and Maxwell–Wagner interfacial polarisation. The balances check as follows:

- **Mass.** About 0.2 mg of water per 300 mg kernel (<0.1 %) re-evaporates from the warmed surface.
- **Heat.** About 0.5 J of latent heat per kernel flows into the cooler kernel, so condensation is thermodynamically favoured only on kernels, not on the heated hardware.
- **Signal.** Femtofarad changes at 100 kHz give nanoampere currents, well above amplifier noise.
- **Timing.** A 20 ms transit against 83 ms kernel spacing prevents overlap.

Critical assumptions are that grain moisture is ≤ ~15 %, that kernels are cooler than the tunnel dew point, and that sound cuticles remain predominantly hydrophobic after normal handling. The leak signal measures barrier failure; its correlation with aflatoxin mass is unproven.

## Implementation Readiness & Key Constraints
All components exist: DDS tone generators, JFET-input transimpedance amplifiers, analogue-switch synchronous detectors, microcontrollers, thermopiles, wick humidifiers, solenoid valves and vibratory feeders.

- **Phase 1 (6–9 months).** Build a single-gate bench rig. Measure naturally contaminated kernels from at least three regions, then run per-kernel reference assays (ELISA or LC-MS/MS) to build ROC curves. Proposed go/no-go: ≥70 % of toxin mass removed at ≤8 % mass rejected.
- **Phase 2 (12 months).** Build an eight-channel prototype, quantify dust and cultivar effects, and add the dry-reference gate if needed.
- **Phase 3 (12–18 months).** Run mill-side trials and design for manufacture.

Estimated programme cost is US$3–8 million, far below the ceiling. The main dependencies are single-kernel reference analytics, dust management and tropical-humidity robustness.

## Utility & Purpose
The device targets the point where smallholder maize changes hands: village hammer mills, aggregators and market traders. It removes the minority of kernels with failed barriers before milling makes contamination inseparable. It does this without laboratory tests, reagents or trained analysts. The problem brief cites about 4.5 billion people exposed; Liu and Wu (2010) estimated 25,200–155,000 aflatoxin-attributable liver cancers a year.

Beneficiaries include households using custom milling, school-feeding procurement, small feed mills and seed cooperatives, which gain a seconds-fast integrity test. The "grain too wet" flag additionally warns of storage risk at intake.

## Potential Applications & Impact
- **Add-on to mill intake.** An eight-channel module feeds a hammer mill hopper.
- **Aggregator grading.** The rejected fraction and lot S-distribution act as a low-cost quality indicator.
- **Seed conditioning.** The same gate removes mechanically damaged seed.
- **Research.** Contactless K_s offers a new phenotyping variable for pericarp integrity and kernel-rot resistance breeding.

More broadly, "developing" a latent defect with a transient condensate film and reading it by interfacial polarisation may generalise. Candidates include cracked pulses, coffee and cocoa beans, tree nuts, and insect-bored grain. It may also redirect dielectric grain sensing from bulk moisture toward surface electrochemistry. Open publication prevents enclosure of a mechanism simple enough for local manufacture.

## Market/Adoption Feasibility (If Applicable)
The estimated bill of materials is US$300–600 for eight channels at volume. Amortised over ~10,000 bags, this is about 3–6 US cents per 50 kg bag, plus roughly 0.15 kWh and 0.1 L of water (all estimates). Throughput of ~100 kg/h per module is slower than a hammer mill, so busy mills would need 16–24 channels.

Adoption barriers are willingness to forfeit rejected grain, a mill electricity supply of ~0.3 kW, and local servicing. Enablers are commodity electronics, the absence of consumables, and compatibility with existing aspirators and feeders.

## Risk & Counterarguments
- **Proxy validity.** Asymptomatic, internally colonised kernels with intact pericarp will be missed. Mechanically cracked but toxin-free kernels will be rejected, raising mass loss.
- **Dust.** Field dust can make sound kernels hydrophilic and ion-bearing. Brushing, f1 selection and lot-relative thresholds mitigate this but may not suffice.
- **Carry-over.** Ions left on rails could contaminate following kernels.
- **Small breaches.** These fall below the patch-size floor.
- **Operating conditions.** Very hot kernels or grain above ~15 % moisture defeat the contrast.
- **Regulatory and ethical.** The device reduces risk and does not certify compliance. Reject streams must not re-enter food or unregulated feed channels.

## Open Questions & Future Research Directions
- What fraction of lot aflatoxin mass resides in kernels exceeding K_s*, across cultivars, regions and storage histories?
- How quickly does leachate appear from colonised germ through the tip cap?
- Does the √t kinetic signature reliably separate dust from reservoir leaks?
- What is the optimum f1 by kernel size class?
- Can groundnut testa be handled, or are in-shell approaches needed?
- Does fusion with a single 365 nm fluorescence channel recover asymptomatic kernels?

Engineering directions are rail self-cleaning, tunnel heat recovery and solar operation using the fog variant. Related questions are fumonisin-associated *Fusarium* damage and long-term cuticle weathering effects.

## Novelty Threshold Justification
**Medium Novelty**: a cross-domain synthesis whose central mechanism was not found in recall or in three searches. The closest items and what differs:

- [Peanut impedance spectroscopy](https://link.springer.com/article/10.1007/s11694-024-02884-1): contact plates, dry bulk impedance and a benchtop analyser, with no surface film.
- [JP2015164407A](https://patents.google.com/patent/JP2015164407A/en): 10–48 h humidification to find hard seeds, not seconds-scale leachate.
- [Single-seed conductivity analysers](https://www.seedtest.org/api/rm/94H55RHTJ8G68P4/sti13144-48.pdf): hours-long soaks.
- [US 4,000,975](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4000975): dye marking of pericarp breaks.

What is new is the combination: a self-distilled condensate film as a leachate "developer", read contactlessly through an O'Konski/Maxwell–Wagner screening ratio with a frequency-set conductance cut-off, on free-falling kernels for in-line removal. Three searches cannot establish absence of prior art.

## References & Prior Art Checks
From recall:
- O'Konski, J. Phys. Chem. 1960 (surface conductance).
- Zemann et al. and da Silva & do Lago, Anal. Chem. 1998 (contactless conductivity detection).
- Stasiewicz et al., Food Control 2017.
- Matumba et al., Food Addit. Contam. A 2015.
- Liu & Wu, Environ. Health Perspect. 2010.
- ISTA conductivity vigour test.

**Prior art searched:**
1. Query: "single kernel dielectric OR impedance OR capacitive sensing detection aflatoxin OR Aspergillus infected maize OR peanut kernels sorting"
   - [Peanut impedance spectroscopy, 2024](https://link.springer.com/article/10.1007/s11694-024-02884-1)
   - [Maize electrical properties, CIGR Journal](https://cigrjournal.org/index.php/Ejounral/article/download/4582/2766/21979)
   - [Low-cost fluorescence sorter](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10058786/)
2. Query: "single seed electrolyte leakage conductivity test fungal infected maize kernels Aspergillus flavus leachate conductivity rapid sorting"
   - [ISTA electrical conductivity vigour review](https://www.seedtest.org/api/rm/94H55RHTJ8G68P4/sti13144-48.pdf)
   - [Electrical conductivity tests in maize seeds](https://www.researchgate.net/publication/305184626_Electrical_Conductivity_Tests_in_Maize_Seeds)
3. Query: "contactless conductivity OR "Maxwell-Wagner" OR "surface conductance" seed OR grain kernel "water film" OR condensation OR humidification damaged kernel detection sorting patent"
   - [JP2015164407A](https://patents.google.com/patent/JP2015164407A/en)
   - [US 4,000,975](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4000975)
   - [Grain dielectric moisture review, Sensors 2022](https://www.mdpi.com/1424-8220/22/6/2083)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/dew-film-contactless-leachate-conductometry-for-kernel-level-aflatoxin-risk-sorting)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-dew-film-contactless-leachate-conductometry-for-kernel-level-aflatoxin-risk-sorting)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-dew-film-contactless-leachate-conductometry-for-kernel-level-aflatoxin-risk-sorting)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Dew-Film-Contactless-Leachate-Conductometry-for-Kernel-Level-Aflatoxin-Risk-Sorting.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Dew-Film-Contactless-Leachate-Conductometry-for-Kernel-Level-Aflatoxin.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Dew-Film-Contactless-Leachate-Conductometry-for-Kernel-Level-Aflatox.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/bJ5UbedPMGlJIoE3AH0YqozzF6nodC4Qh9cre0OloIU)
- [View Implementation Guide on Arweave](https://arweave.net/9yiZtcayXraVvvZIlsXWwNGkL6dL_jt2cSaoafXlDdA)

**Suggested Citation:**
> Unpatentable.org (2026). *Dew-Film Contactless Leachate Conductometry for Kernel-Level Aflatoxin Risk Sorting.* Defensive Publication Series.
> https://unpatentable.org/innovation/dew-film-contactless-leachate-conductometry-for-kernel-level-aflatoxin-risk-sorting

---

```json
{
  "domain": "Agriculture & Food Systems",
  "subdomain": "Supply Chain Innovation",
  "published": "2026-12-03",
  "arweave_main_tx": "bJ5UbedPMGlJIoE3AH0YqozzF6nodC4Qh9cre0OloIU",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "9yiZtcayXraVvvZIlsXWwNGkL6dL_jt2cSaoafXlDdA",
  "value_unlocked": "$9.8B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
