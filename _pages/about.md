---
permalink: /
description: "Arash Firuzan — research in computer architecture, AI accelerators, reconfigurable Network-on-Chip architectures, and hardware systems."
author_profile: false
---

<section class="af-hero" aria-label="Introduction">
  <div>
    <p class="af-hero__eyebrow">Research · Architecture · Innovation</p>
    <h1>Arash Firuzan</h1>
    <p class="af-hero__lead">Exploring efficient computer architectures, reconfigurable interconnects, and hardware systems for AI acceleration.</p>
    <div class="af-tags"><span>Computer Architecture</span><span>AI Accelerators</span><span>Network-on-Chip</span></div>
    <div class="af-hero__links">
      <a class="af-hero__button af-hero__button--primary" href="/publications/">View publications</a>
      <a class="af-hero__button" href="https://scholar.google.com/citations?user=Ezu-7uYAAAAJ&amp;hl=en">Google Scholar ↗</a>
    </div>
  </div>
  <img class="af-hero__art" src="/assets/images/research-network.svg" alt="Abstract vector illustration of a hierarchical reconfigurable network with connected processing nodes" width="760" height="560" fetchpriority="high">
</section>

I work on computer architecture and hardware systems for efficient data movement and deep-learning acceleration. My current research interests focus on reconfigurable Network-on-Chip (NoC) architectures, accelerator interconnects, and optimization methods for mapping processing elements and communication resources.

This website presents selected research directions, implementation work, and technical materials. Project descriptions distinguish ongoing design and evaluation from experimentally validated results; performance claims are included only when supported by reproducible measurements.


## Biography

I hold a Ph.D. in Computer Engineering, specializing in Computer Architecture, from the Science and Research Branch of Islamic Azad University in Tehran, Iran. Dr. Mehdi Modarressi supervised both my M.Sc. and Ph.D. studies. During my doctoral research, I also had the privilege of receiving guidance from Dr. Midia Reshadi.

After defending my Ph.D. proposal, my father's illness required me to return to my family’s hometown, a small and relatively remote city. He later passed away. During the COVID-19 pandemic, with the continued guidance and support of my advisors, I was able to complete my doctoral research and successfully defend my dissertation. Personal and family circumstances eventually led me to remain in that hometown.

This journey has shaped both my personal and academic path. Despite the challenges, I have remained committed to research in computer architecture, reconfigurable Network-on-Chip systems, and efficient hardware for AI acceleration.

## Latest research update

The Muqarnas-NoC 4×4 RTL prototype has completed a 12-case open-loop benchmark comparing tree-only and express-link configurations across uniform, transpose, and hotspot traffic. All cases passed packet-accounting and drain checks. Express links reduced mean end-to-end latency by 9.80% for uniform traffic and 19.54% for hotspot traffic; transpose averages were unchanged. These are preliminary, workload-specific RTL measurements (two seeds, one injection setting), not evidence of overall superiority or a comparison against other NoC designs. [Read the experiment setup, full results, and limitations →](/portfolio/muqarnas-noc/).



A consolidated report of the RTL verification, open-loop experiments, Python model limitations, BookSim baselines, and current integration status is available in the [Muqarnas-NoC simulation report →](/portfolio/muqarnas-noc/#consolidated-simulation-and-verification-report-24-november-2026).

## Research interests

- **AI accelerator architecture:** dataflows, processing-element arrays, and efficient communication for neural-network workloads
- **Network-on-Chip:** topology design, routing, arbitration, switching, and reconfigurable links
- **Hardware optimization:** graph models, placement, traffic-aware configuration, and differential-equation-inspired methods
- **RTL and architecture evaluation:** SystemVerilog, simulation, synthesis flows, and reproducible benchmarking

## Selected research

### Muqarnas-NoC

A hierarchical, reconfigurable NoC concept inspired by the geometric organization of Muqarnas. The design explores structured communication domains, configurable lateral and express paths, and routing mechanisms for many-core accelerator fabrics.

[Explore Muqarnas-NoC →](/portfolio/muqarnas-noc/)

### ANDE — Adaptive Network Differential Equations

An optimization-oriented framework for exploring processing-element placement and interconnect configuration. Its mathematical direction combines continuous optimization and discrete network constraints; convergence properties and practical effectiveness require analytical and experimental validation.

[Explore ANDE →](/portfolio/ande/)

## Research software

Implementation notes, source code, and selected artifacts are published through the [GitHub profile](https://github.com/Afiruzan).

## Collaboration

I welcome technical discussion and research collaboration in computer architecture, AI accelerators, NoC design, and hardware evaluation. The best starting point is my [Google Scholar profile](https://scholar.google.com/citations?user=Ezu-7uYAAAAJ&hl=en) or [GitHub profile](https://github.com/Afiruzan).
