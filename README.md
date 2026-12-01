### Daily arXiv Condensed Matter Digest
  - **Generated at** 2026-12-01T23:43:41.141118
  - **arXiv update** 2026-12-01T05:00:00
  - **Demo** [Daily arXiv Condensed Matter Digest](https://genzuuuu.github.io/arXiv_cond-mat/)
  - **Source** [GitHub repo](https://github.com/genzuuuu/arXiv_cond-mat/)

# Today's arXiv Condensed Matter Physics — Key Advances

## Quantum Algorithms & Computational Methods

Two new packages target simulation bottlenecks. **PyGFMC** brings JAX-based Green's function Monte Carlo to GPUs, reaching ~1000× CPU throughput and scaling to 10⁷ walkers, with a demonstration on quantum spin ice. **VCMC** samples harmonic phonon ensembles for optical spectra of crystals (tested on Si, GaAs, formaldehyde), using clustering to cut electronic-structure calls. **jVMC 2.0** rebuilds a neural-quantum-state VMC library for multi-GPU sharding, adding continuous-space, fermion, and transformer support, with quench dynamics on 10×10 lattices.

- [PyGFMC: GPU-accelerated Green's Function Monte Carlo](https://arxiv.org/abs/2611.37982)
- [VCMC: A Python Monte Carlo Workflow for Optical Electron-Phonon Coupling on Crystalline Systems](https://arxiv.org/abs/2611.38409)
- [jVMC 2.0: A modular and scalable library for neural quantum states](https://arxiv.org/abs/2611.41541)

**OMNIA** introduces a universal neural sampler covering NVT, NPT, μVT and semi-grand ensembles, demonstrated on oxide glasses, SiO₂ polymorphs, alloys, and surface adsorption. Separately, a quantum-compatible assembly-free finite element formulation retains element-local DOFs, reducing Pauli-string cost to Θ(dN^{1/d}); **exa-dmrg** scales DMRG to 512 GPUs on nitrogenase cofactors; and a matrix-free GPU energy minimizer tests the Arruda–Boyce chain-network closure at 10⁷ DOFs, finding only few-percent deviations under inhomogeneous loading.

- [OMNIA: Universal Neural Samplers for Atomistic Simulation](https://arxiv.org/abs/2611.39058)
- [A quantum-compatible assembly-free finite element formulation for solids](https://arxiv.org/abs/2611.38257)
- [exa-dmrg: Toward exascale quantum chemistry with open-source DMRG](https://arxiv.org/abs/2611.41837)
- [Matrix-free GPU energy minimization enables direct finite-strain simulation of the chain network underlying the Arruda-Boyce model](https://arxiv.org/abs/2611.38509)

On the theory side, Kruchkov and Haldane derive a nonperturbative ground-state energy–propagator relation valid for **arbitrary many-body interactions**, fixing the pairwise-only limitation relevant to fractional Chern insulators. **MatCalc** offers a calculator-agnostic workflow harness with a first public foundation-potential benchmark against r2SCAN and experiment (best models reach ~7% median error vs. 22% for PBE-trained).

- [Nonperturbative ground-state energy from propagators for any interaction](https://arxiv.org/abs/2611.38156)
- [MatCalc: A Workflow Harness for Materials Property Calculation and Benchmarking](https://arxiv.org/abs/2611.40407)

## Topology, Quantum Geometry & Non-Hermitian Physics

A striking result: coupling gain and loss topological lattices in a PT-symmetric arrangement exploits exceptional points to **stabilize linewidths**, reaching Q = 3.2×10⁵ in a room-temperature discrete circuit (vs. Q = 88 passive). Niu, Yang and Song show indirect optical transitions are intrinsically non-Hermitian, introducing **circular non-Hermitian shift photocurrents** that persist in non-magnetic systems, and unifying scattering and intrinsic photocurrents under a "skew quantum geometry."

- [Ultrahigh-Q resonances from stabilized exceptional points](https://arxiv.org/abs/2611.38155)
- [Non-Hermitian Photocurrents and Skew Quantum Geometry](https://arxiv.org/abs/2611.38164)

A graph-theoretic **Chern rule** for gapped twin singular flat bands shows the Chern number equals the selected clique chirality, enabling design of molecular and synthetic lattices. Wan et al. report an intrinsic quantum valley Hall phase in monolayers without domain walls, characterized by a bowl-shaped d(k) texture, plus a symmetry-independent refinement of Chern topology via momentum-space "collapse lines." Kim, Kitaev and Ranard propose locally testable conditions distinguishing genuine topological phases from fractons, yielding a circuit-invariant topological entanglement entropy.

- [A graph-theoretic Chern rule for gapped twin singular flat bands](https://arxiv.org/abs/2611.38432)
- [Intrinsic Quantum Valley Hall Effect in Monolayer System](https://arxiv.org/abs/2611.39457)
- [Geometrically Refined Chern Topology](https://arxiv.org/abs/2611.39531)
- [Topological phases and extendible states](https://arxiv.org/abs/2611.39255)

A **6D 2-form ℂP³ code** is proven self-correcting with exponentially long memory below a size-independent temperature, hosts a constant-depth logical CCZ, and is proposed for universal computation via code switching with the 4D ℂP² code; the smallest triangulation gives a [[783,1,4]] code.

- [Toward Universal Fault-Tolerant Quantum Computation with the Self-Correcting 6D 2-Form ℂP³ Code](https://arxiv.org/abs/2611.38233)

## Altermagnetism & Novel Magnetism

Altermagnetism continues to expand. Mock et al. identify which **spin-dependent hopping paths** generate altermagnetic spin splitting, showing paths with nonmagnetic sublattice symmetry contribute nothing, and give an algorithm to find the relevant paths. Šašioğlu et al. engineer **room-temperature d-wave altermagnetism** in short-period superlattices (splittings up to 261 meV, no SOC), with Néel temperatures above room temperature. In MnTe, scanning MOKE visualizes bulk altermagnetic domains, shows field poling, and measures Kerr rotation up to **10 mrad** — larger than standard ferromagnets despite ~10⁶ smaller magnetization. Zhao et al. argue residual orbital magnetization governs the anomalous Hall effect via a generalized Středa relation.

- [Strong Altermagnetic Spin Splitting and How It Arises from Nonmagnetic Atoms](https://arxiv.org/abs/2611.40096)
- [Emergent room-temperature d-wave altermagnetism in antiferromagnetic superlattices](https://arxiv.org/abs/2611.40938)
- [Altermagnetic domains in MnTe with large spontaneous magneto-optical Kerr rotation](https://arxiv.org/abs/2604.14947)
- [Residual orbital magnetization governs the anomalous Hall effect in altermagnets](https://arxiv.org/abs/2606.25999)

In kagome systems, TbTi₃Bi₄ shows two nominally similar metamagnetic steps with distinct character — only the second is frequency-dependent in ac susceptibility and accompanies a Hall peak. Bulk g-wave altermagnetic skyrmion tubes show **mode-selective** curvature modifications (angular orders m → m±3). Yang et al. also propose altermagnetic quantum dots as gate-tunable spin-selective elements, and a d-wave altermagnetic strip on a TI surface is predicted to host spin-polarized Majorana modes.

- [Interplay of field-induced magnetic phases and magneto-transport properties in the kagome antiferromagnet TbTi3Bi4](https://arxiv.org/abs/2611.38990)
- [Bulk g-wave altermagnetism induced mode selectivity in skyrmion tubes](https://arxiv.org/abs/2611.39637)
- [Spin-selective tunneling in altermagnetic quantum dots](https://arxiv.org/abs/2611.41821)
- [Spin-Polarized Majorana Modes from Andreev Confinement in an Altermagnetic Strip](https://arxiv.org/abs/2611.40484)

**Structure chirality** is shown to switch magnon quantum coherence in spirals: screw symmetry forces linear polarization, so spin transport is purely coherence-mediated, and chirality reversal flips the detected voltage sign. In Fe/Gd multilayers, mixed-topology bubbles are identified as intermediates mediating dipole skyrmion formation. Moiré magnetic chaos is predicted in twisted bilayer CrI₃, with final states sensitive to perturbations over five decades.

- [Structural Chirality Switches Quantum Coherence of Magnons](https://arxiv.org/abs/2611.15214)
- [Mixed-Topology Bubbles Mediate Dipole Skyrmion Formation in Fe/Gd Multilayers](https://arxiv.org/abs/2611.38289)
- [Emergence of moiré magnetic chaos in twisted bilayer CrI3](https://arxiv.org/abs/2608.13062)

## Correlated Electrons & Superconductivity

For pressurized La₃Ni₂O₇, Raman spectroscopy reveals a field-sensitive collective mode below ~130 K between 9–14 GPa that disappears as superconductivity develops, and symmetry-selective pair breaking indicates **nodeless, weakly anisotropic multiband s-wave** gaps, disfavoring d-wave. ARPES on strained thin films identifies a strain- and oxygen-tunable **3D Lifshitz transition** of the γ band. DMFT+BSE reproduces the damped spin-wave spectrum and double stripe order. A slave-boson study links electron correlations and e-ph coupling to coupled lattice-spin-charge order.

- [Competing magnetism and weakly anisotropic superconductivity in pressurized single-crystal La3Ni2O7](https://arxiv.org/abs/2611.39741)
- [Reconciling γ-band Fermi-surface topologies in bilayer nickelate thin films: evidence for a three-dimensional Lifshitz transition](https://arxiv.org/abs/2611.39754)
- [Spin-Wave Excitations in La3Ni2O7: A Dynamical Mean-Field Theory and Bethe-Salpeter Equation Study](https://arxiv.org/abs/2611.33298)
- [Electron Correlations and Electron-Phonon Coupling Lock Lattice-Spin-Charge Ordered Structures in La3Ni2O7](https://arxiv.org/abs/2611.40823)

In cuprates, cellular DMFT with vertex corrections (gauge-covariant self-energy twist) computes superfluid stiffness within a few percent, and combining it with the BKT criterion yields a dome limited by phase stiffness underdoped and pairing overdoped — matching experiment. For TBG, a BCS calculation on the topological heavy-fermion model shows that while pairing lives in heavy electrons, **light electrons are crucial for stiffness** via quantum geometry near Γ.

- [Superfluid Stiffness and the BKT Transition Temperature in Models for Cuprate Superconductors](https://arxiv.org/abs/2611.39040)
- [Superfluid weight in a Bardeen-Cooper-Schrieffer (BCS) model of heavy and light fermions of twisted bilayer graphene](https://arxiv.org/abs/2611.41612)

A quantum Monte Carlo study of TBG finds "Dirac trions" — light three-particle bound states (two electrons, one hole) in the fluctuating normal state, orthogonal to higher-energy electrons. Trion and gap structure in twisted cuprates are also tackled with microscopic interlayer tunneling: sign-changing amplitudes and dominant off-vertical tunneling near 45° substantially shrink the TRSB d+id′ region and suppress Josephson critical current, consistent with experiment. For Eu-doped infinite-layer nickelates, angle-resolved transport decouples **twofold phase stiffness** from **fourfold depairing**.

- [Trion Excitations in Twisted Bilayer Graphene: A Quantum Monte Carlo Study](https://arxiv.org/abs/2607.27745)
- [Microscopic Modeling of Interlayer Tunneling in Twisted Bilayer Cuprates](https://arxiv.org/abs/2610.16930)
- [Gap structure and phase diagram of twisted bilayer cuprates from a microscopic perspective](https://arxiv.org/abs/2603.10865)
- [Decoupled symmetries of phase coherence and pairing in Eu-doped infinite-layer nickelates](https://arxiv.org/abs/2611.40196)

In kagome metals, a theory of slow charge fluctuations shows two susceptibility forms — a ridge or isolated peaks — that gap saddle points or face midpoints respectively; sign-problem-free Monte Carlo on an electron-lattice model reproduces CsV₃Sb₅ bond order and a partial pseudogap, with the precursor requiring **all three order-parameter components to coexist**. A separate MFA study maps the t-V kagome phase diagram, and a coupled Ginzburg-Landau/micromagnetic model finds dynamic backaction blueshifts FMR (static screening redshifts it).

- [Precursor pseudogap from charge fluctuations in kagome metals](https://arxiv.org/abs/2611.39928)
- [Charge order and stripes in the t-V model on the kagome lattice at the ground state](https://arxiv.org/abs/2611.39559)
- [Dynamic backaction in ferromagnet–superconductor hybrids: Coupled micromagnetic and Ginzburg–Landau modeling of ferromagnetic resonance](https://arxiv.org/abs/2611.40570)

For noncentrosymmetric superconductors, Levchenko formulates nonreciprocal fluctuation noise: the Josephson peak height depends on the helical wave vector, paraconductivity noise is nonreciprocal, and the third cumulant is finite and field-odd in equilibrium. Related work derives **magnetochiral anisotropy of thermally activated phase slips**, tied to diode efficiency by a universal factor, with the signal exceeding diode asymmetry by barrier-height/T.

- [Nonreciprocal noise of superconducting fluctuations](https://arxiv.org/abs/2611.38419)
- [Magnetochiral anisotropy of thermally activated phase slips in noncentrosymmetric superconductors](https://arxiv.org/abs/2609.08237)

## Ultracold Atoms & Driven Systems

Signatures of the long-sought **anomalous Floquet-Anderson insulator** are reported in driven optical honeycomb lattices: bulk expansion depends non-monotonically on disorder, with a minimum at intermediate disorder coexisting with chiral edge transport. Topological and non-topological **bions** are realized in a spin-1 BEC, with opposite rotation senses and quantitative agreement with theory; magnetic excitations outside the effective SU(2) subspace limit lifetimes. A shaking-lattice scheme modulates spin-exchange interactions between alkaline-earth atoms without requiring large scattering lengths, relevant to Kondo simulation. A pair-correlated variational Monte Carlo ansatz built from the exact trapped two-body solution scales to 10⁵ bosons.

- [Exploring anomalous Floquet-Anderson insulators with ultracold atoms in optical lattices](https://arxiv.org/abs/2611.39385)
- [Experimental Observation of Topological and Non-Topological Bions](https://arxiv.org/abs/2611.40839)
- [Manipulation of Spin-Exchange Interaction Between Ultracold Alkaline-Earth Atoms via Shaking Lattice](https://arxiv.org/abs/2611.40666)
- [Scalable simulation of strongly interacting trapped ultracold bosons with an exact pair-correlated ansatz](https://arxiv.org/abs/2611.40167)

## 2D Materials, Excitons & Light-Matter Interaction

In gated bilayer MoS₂, **layer-selective doping of interlayer excitons** produces a counterintuitive result: electrons in the electron layer give an attractive polaron, while electrons in the hole layer give a repulsive one despite stronger expected Coulomb attraction, explained by bound-state binding vs. Fermi energy. CrSBr's X₂ exciton is shown to sense both spin dynamics and lattice deformation, with magnon-induced shifts up to 10× the static field-induced ratio, revealing exciton-spin-lattice coupling. A Bethe-Salpeter study of Eu³⁺-doped ZrO₂ finds no f–f transitions — instead charge-transfer excitons with holes delocalized on oxygen — challenging Judd–Ofelt-only interpretations.

- [Layer-Selective Interlayer Exciton-Polarons in a 2H-MoS2 bilayer](https://arxiv.org/abs/2611.41021)
- [Nature of exciton-lattice-spin coupling in the van der Waals antiferromagnet CrSBr](https://arxiv.org/abs/2611.41422)
- [Nature of light absorption in Eu3+ doped tetragonal ZrO2 with oxygen vacancies, bulk and [PyGFMC: GPU-accelerated Green's Function Monte Carlo](https://arxiv.org/abs/2611.37982) surface](https://arxiv.org/abs/2611.41466)

A high-throughput screen identifies **686 exfoliable 1D wires** from weakly bonded 3D parents, with three exfoliation criteria and full phonon spectra to flag instabilities. In transition-metal fluorides, rectangular networks (post-perovskite-derived) are favored over honeycomb for 7 of 8 fluorides, with r-FeF₃ showing transport anisotropy exceeding 100. A review surveys point defects in 2D materials; an attribute-enriched graph network predicts dielectric spectra and screens 1,172 structures for photovoltaics, shortlisting 65.

- [High-throughput discovery for one-dimensional exfoliable materials](https://arxiv.org/abs/2611.38314)
- [Beyond the CrI3 Prototype: Rectangular Networks in Two-Dimensional Transition-Metal Fluorides](https://arxiv.org/abs/2611.40602)
- [Point Defects in Two-Dimensional Materials: From Fundamental Coupling to Functional Properties](https://arxiv.org/abs/2611.40026)
- [Attribute-Enriched Crystal Graph Learning for Optical-Spectrum Prediction and Photovoltaic Materials Discovery](https://arxiv.org/abs/2611.40041)

Sulfur plasma enables **H₂S-free reactive sputtering** of sulfides (WS₂, MoS₂ at 300 °C, ZnS, Cu₁.₈S), analogous to oxygen/nitrogen radical sources. A quantum-metric theory predicts universal magnetic scaling of the Voigt effect — quadratic in-plane for 4- and 6-fold lattices, but an unconventional **linear regime** in 3-fold lattices with large fixed out-of-plane order — verified in bilayer CrI₃.

- [Sulfur Plasma Opens Low-Temperature Reactive Sputtering to Diverse Sulfides](https://arxiv.org/abs/2611.38622)
- [Universal Magnetic Scaling of the Quantum Metric: Implications for the Magneto-Optical Voigt Effect](https://arxiv.org/abs/2611.41494)

## Materials Discovery, ML Potentials & Thermodynamics

**RECAST** learns to correct DFT-calculated structures toward experiment, cutting mean volume error from 4.12% to 0.85% and halving bond-length error; trained on universal-MLIP relaxations it corrects them on the fly. Deng et al. introduce a **magnetic ambiguity descriptor** ranking where magnetic information is needed in MLIPs, showing high-ambiguity elements dominate a general-purpose dataset and that geometry-only models miss magnetic-state-dependent structures. **DeepTensorMoment** explores adaptive local representations, and a hierarchical representation (hierMOF) decomposes MOFs into building blocks, cutting errors by up to 55%. A learned 4-dimensional element space suffices for formation energies and reproduces Miedema parameters.

- [RECAST: Approaching experimental accuracy in theoretical calculations of crystal structures](https://arxiv.org/abs/2611.39971)
- [When Is Magnetic Information Needed in Machine-Learning Interatomic Potentials?](https://arxiv.org/abs/2611.39387)
- [DeepTensorMoment: adaptive local representations for fast universal interatomic potentials](https://arxiv.org/abs/2611.40243)
- [Chemical Substructure Representations for Hierarchical Learning in Metal-Organic Frameworks](https://arxiv.org/abs/2611.38905)
- [How many dimensions does chemical identity need? Learned element spaces from structures and compositions](https://arxiv.org/abs/2611.40562)

Two ultralow-thermal-conductivity screens appear: one combines ML prediction, MLIPs and DFT over ~2M structures to find 58 candidates below 2 W m⁻¹K⁻¹ (lowest 0.18 in CsKAu₂), and another uses harmonic descriptors with a fine-tuned universal MLIP to screen 8,974 compounds. For Nd-Fe-B, an ensemble of 84 open binary CALPHAD combinations shows the Nd₂Fe₁₄B feasibility threshold spans −9.26 to −8.33 kJ/mol at 800 K — the prior single value sits at the extreme. A related study shows **one added phase can overturn a stability verdict** (asymmetric hull dependence), tested against the experimental record. EntroVAMP links information entropy of learned coarse-grained states to thermodynamic entropy, reproducing AgI and Li₃PS₄ phase behavior.

- [Accelerated Discovery of Ultralow-Thermal-Conductivity Crystals via Structure-to-Property Prediction and Machine-Learning Interatomic Potentials](https://arxiv.org/abs/2611.38832)
- [Accelerated Discovery of Semiconductors with Ultralow Lattice Thermal Conductivity Using Domain Knowledge and uMLP](https://arxiv.org/abs/2611.40564)
- [An ensemble of open binary CALPHAD assessments quantifies the uncertainty of the Nd2Fe14B feasibility threshold](https://arxiv.org/abs/2611.39074)
- [One phase can overturn a stability verdict: reference-set dependence of thermodynamic stability in Mg-Ir-H](https://arxiv.org/abs/2611.39233)
- [Linking information entropy to atomistic thermodynamics by dynamically coarse-graining graph latent representations](https://arxiv.org/abs/2611.39626)

In confined water, ML potentials map two superionic states — molecular up to 225 GPa, then atomic with symmetric O–H–O bonds — with proton transport switching from Grotthuss to angular hops. A predicted **Mg₂SiO₄He₂** compound becomes stable above 577 GPa, is superionic in He, and has ~¼ the thermal conductivity of Mg₂SiO₄ — a chemical mechanism for delayed hot-Jupiter cooling. Fe–S–O ternary phase diagrams suggest B1 FeO crystallizes first in a Martian core, with two inner-core scenarios. An automated robotic platform maps reaction phase diagrams in a few days, demonstrated on Mg–V–O and Ba–Mn–O.

- [From molecular to atomic superionic water under extreme confinement and pressure](https://arxiv.org/abs/2611.41780)
- [Superionic Helium in Mg2SiO4He2 at Ultrahigh Pressure: Implications for Delayed Cooling of Hot Jupiters](https://arxiv.org/abs/2611.38493)
- [The Fe-S-O ternary phase diagram and inner-core formation in Mars](https://arxiv.org/abs/2611.41206)
- [Automated mapping of reaction phase diagrams in complex oxides](https://arxiv.org/abs/2611.39849)

## Soft Matter, Active Matter & Statistical Physics

Active matter: a **no-go theorem** forbids net transverse drift of chiral particles in uniform shear (π-periodic angular speed vs. antiperiodic velocity), but Poiseuille flow breaks it, yielding a universal focusing law y* ∼ ω^{1/(n−1)} governed only by local flow curvature. An orbit topology classifies active-cluster trajectories by integer winding, with orbit loops appearing as circulation cells in the probability current. First-encounter kinetics of active particles shows mobility can **reduce** encounter time below the optimal static value, and optimal encounters favor asymmetric persistence.

- [Shear No-Go Theorem and Poiseuille Focusing of Chiral Active Particles](https://arxiv.org/abs/2611.41441)
- [Orbit topology of clusters in active matter](https://arxiv.org/abs/2611.41234)
- [First Encounter Kinetics of Active Particles](https://arxiv.org/abs/2611.38989)

A phase-field topology-optimization framework (CRAX) differentiates through fracture simulations with disorder and finds a **point-symmetry-free periodic cell** with no detectable directional strength dependence across 12 orientations; on 7 of 8 benchmarks designs absorb 1.31–4.10× the work of stiffness-optimal counterparts. Granular column collapse reveals a persistent **static core** with a near-constant interface angle (~37°), rationalizing deposit shapes and runout scaling. Penetration resistance in elongated-particle packings exceeds friction-only expectations via stress-induced orientational self-organization.

- [Isotropic Failure Without Symmetry: Stochastic Fracture Topology Optimization Converges on and Rivals Bioinspired Architected Materials](https://arxiv.org/abs/2611.41498)
- [A static-core framework for the slump of an axisymmetric granular column](https://arxiv.org/abs/2611.41275)
- [Penetration Resistance Force in Granular Matter](https://arxiv.org/abs/2611.41297)

Stochastic thermodynamics: a two-increment estimator infers drift in the presence of **correlated noise**, demonstrated on a simulated double well, a tracer in a bacterial bath, and Great Britain grid frequency data. An exact solvable probabilistic cellular automaton interpolating Wolfram rules 23/77/178/232 has an Ising-chain stationary state, size-independent gap, and edge criticality; near edges, metastable timescales scale inversely with distance. A closed-form nested-sum formula for fixed-size matchings on square tori comes with a proven 2-adic valuation theorem.

- [Uncovering nonlinear dynamics hidden by correlated noise](https://arxiv.org/abs/2611.41547)
- [Exact structure and metastability in a probabilistic cellular automaton between Wolfram rules 23, 77, 178 and 232](https://arxiv.org/abs/2611.39857)
- [A closed-form nested-sum formula for fixed-size matchings on square tori](https://arxiv.org/abs/2611.39910)

Event-order information improves time estimation in non-Markovian dynamics: retaining event order cuts timing variance by 60–70% in cultured neuronal recordings and yields exponential precision advantage for thermally activated switching.

- [Event Order as a Resource for Time Estimation in Experimental Non-Markovian Dynamics](https://arxiv.org/abs/2611.41898)
- [Kinetic and Clock Uncertainty Relations in General Non-Markovian Jump Dynamics](https://arxiv.org/abs/2611.41900)

## Experimental Techniques & Quantum Devices

Time-resolved **XMCD ptychography** at SOLEIL achieves sub-100 ps resolution and ~10 nm spatial resolution, tracking domain walls, spin waves, and resonances up to GHz. Scanning NV magnetometry images both static and microwave vortex fields at ~50 nm resolution, finding 40× microwave enhancement near the core. An in-situ replaceable matching "tip-chip" enables impedance-matched microwave STM, imaging the Au(111) herringbone reconstruction (~20 pm height changes) from microwave response alone.

- [Time-resolved X-ray Magnetic Circular Dichroism Ptychography at the HERMES beamline of synchrotron SOLEIL](https://arxiv.org/abs/2611.40044)
- [Nanoscale imaging of ferromagnetic vortex dynamics with scanning NV magnetometry](https://arxiv.org/abs/2608.10310)
- [In situ replaceable matching circuits for quantitative microwave readout of the scanning tunneling junction](https://arxiv.org/abs/2611.39713)

He-ion irradiation increases intrinsic photon sensitivity of amorphous MoSi SNSPDs while lowering switching current, attributed to reduced active thickness and interfacial intermixing. Nb/Al/AlOx/Al/Nb transmons retain identifiable dispersive response up to 2 K (vs. Al reference degrading by 500 mK). A stochastic magnetic tunnel junction sensor detects AC fields from 5–100 Hz with ~9 μT/√Hz noise at 100 Hz, about 2× the binomial floor.

- [Enhancing the Sensitivity of Amorphous MoSi SNSPDs by Helium Ion Irradiation](https://arxiv.org/abs/2611.41014)
- [Characterisation of Superconducting Qubits up to 2 K](https://arxiv.org/abs/2611.40907)
- [Magnetic Field Sensing with Actuated Stochastic Magnetic Tunnel Junctions](https://arxiv.org/abs/2611.38256)

Beyond condensed matter proper, ML-accelerated imaging stands out: **k2rNN** reconstructs real-space images from diffraction patterns in a single step, reaching 1,240 patterns/s, validated on PAL-XFEL data. A deep-learning regressor predicts bainite fractions directly from unsegmented optical micrographs of bearing steel, requiring no segmentation or manual annotation.

- [Accurate non-iterative phase retrieval for time-resolved coherent diffraction imaging at X-ray free electron lasers](https://arxiv.org/abs/2611.39181)
- [Deep Learning Quantification of Bainite Fractions from Optical Micrographs of Bearing Steel](https://arxiv.org/abs/2611.41545)