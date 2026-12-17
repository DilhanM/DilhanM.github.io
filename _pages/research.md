---
layout: page
permalink: /research/
title: Research
nav: true
nav_order: 2
---

<style>
  /* Layout for this page: justified text, figures at the top right with text wrapping around them,
     each section heading starting below the previous section's figure. Figures go full width on phones. */
  article p {
    text-align: justify;
  }
  article figure {
    float: right;
    width: 50%;
    margin: 0.3rem 0 1rem 1.5rem;
  }
  article figure .caption {
    text-align: left;
  }
  article h4 {
    clear: both;
  }
  @media (max-width: 576px) {
    article figure {
      float: none;
      width: 100%;
      margin: 0 0 1rem 0;
    }
  }
</style>

#### Quantum Molecular Structure Encoding

{% include figure.liquid path="assets/img/research/qmse-circuit.png" class="img-fluid rounded" caption="<b>Figure 1.</b> QMSE encoding of butanone. Top left: structural formula of butanone with numbered atoms. Top right: the data encoding matrix, where diagonal entries map to atomic masses and off-diagonal entries encode bonded atom pair masses and bond order. Bottom: the resulting parametrised quantum circuit, where diagonal and off-diagonal entries of the encoding matrix map to single- and two-qubit gates respectively." alt="Quantum molecular structure encoding of 2-butanone: numbered molecular structure, its hybrid-adjacency encoding matrix, and the corresponding quantum circuit of Ry and Rxx rotations" %}

Mapping a dataset onto a quantum circuit, known as data encoding, is the first step in any quantum machine learning (QML) algorithm. The choice of encoding determines how well a quantum learning model can distinguish between inputs. For chemical applications, it is therefore natural to look for bespoke encoding schemes that can capture the rich structural information in chemical data. We developed [Quantum Molecular Structure Encoding](https://doi.org/10.1088/2632-2153/ae304f) (QMSE), a chemically aware data encoding scheme that maps molecular structural properties to quantum circuits. Atomic masses and bond orders are mapped to single- and two-qubit rotations in a parametrised quantum circuit, as demonstrated for butanone in Figure 1. QMSE improves the state separability between encoded molecules compared to conventional QML data encoding schemes, and outperforms them on classification and regression benchmarks.

We are now extending QMSE beyond small organic molecules into a general-purpose chemical data encoding framework for QML, and applying it to a range of different chemical systems.

#### Quantum Algorithms for Electronic Structure

In collaboration with AstraZeneca, Algotithmiq, IBM, and the Hartree Centre, we demonstrated a quantum computing pipeline for [modelling proton-transfer processes](https://doi.org/10.1039/D5CP04097C) on quantum computers, treating both electrons and nuclei quantum mechanically. Starting from a highly accurate but resource-intensive setup, we showed how systematic approximations can be applied to construct quantum circuits that still capture the important physics of proton transfer.

More recently, hybrid quantum-classical algorithms based on the [Quantum Selected Configuration Interaction](https://doi.org/10.1103/dmn4-snfx) (QSCI) method have gained a lot of interest in the quantum computing community. These methods work by sampling a quantum state prepared on a quantum processor, and projecting the system Hamiltonian onto the subspace spanned by the configurations sampled by the quantum device. The projected Hamiltonian is then diagonalised classically. We are now exploring methods in this family, such as [SqDRIFT](https://arxiv.org/abs/2508.02578), for challenging electronic structure problems in chemistry.

#### Classical Simulation of Excited-State Dynamics

{% include figure.liquid path="assets/img/research/carotenoid-internal-conversion.png" class="img-fluid rounded" caption="<b>Figure 2.</b> Internal conversion in carotenoids. Photoexcitation (black arrow) populates the bright 1<sup>1</sup>B<sub>u</sub><sup>+</sup> state that is predominantly of electron-hole excitation. The system then undergoes non-radiative relaxation to the dark 2<sup>1</sup>A<sub>g</sub><sup>&minus;</sup> state, which carries both electron-hole and triplet-pair character." alt="Schematic of energy against time: a vertical arrow labelled mu-hat excites the system into the bright 1-1-B-u-plus state, shown as a yellow ellipse holding a positive and a negative charge; a blue curve then descends to the lower-energy dark 2-1-A-g-minus state, shown as that same yellow electron-hole ellipse plus a green ellipse holding two up spins and two down spins" %}

The photophysics of linear $$\pi$$-conjugated molecules is governed by strong electronic correlation and electron-nuclear coupling. The interplay is strikingly evident in carotenoids, light-harvesting biomolecules with a family of "dark" singlet triplet-pair states that are invisible to one-photon absorption spectroscopy. The dark excited states can lie below the "bright" singlet excited states, giving rise to a rich landscape of energy relaxation pathways. They are also candidates for [singlet fission](https://doi.org/10.1021/cr1002613), in which one photoexcited singlet produces two triplets, a process of interest for breaking the detailed balance limit in photovoltaics, enabling production of next-generation photovoltaic devices.

We used the density matrix renormalisation group (DMRG) to simulate these dynamics, treating electron-electron and electron-nuclear interactions on an equal footing. Static DMRG calculations first established that the dark states form [a single family of excitations](https://doi.org/10.1103/PhysRevB.102.125107) differing only in their centre-of-mass energy. We then [developed a dynamical simulation framework](https://doi.org/10.1021/acs.jpca.3c00988) that couples adaptive time-dependent DMRG for the electrons to Ehrenfest dynamics for the nuclei, with Lanczos-DMRG to compute transient absorption spectra from the evolving wavefunction. Applying it, we showed that [internal conversion to the triplet-pair state](https://doi.org/10.1021/acs.jpclett.1c03812) in zeaxanthin occurs within 100 fs, and we [interpreted the measured excited-state spectra of neurosporene](https://doi.org/10.1021/acs.jpca.2c07781). A full account of this work is given in Dilhan's [DPhil thesis](https://doi.org/10.5287/ora-eqmeaerod).
