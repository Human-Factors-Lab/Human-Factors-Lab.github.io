---
# title: FAA Airport Tower Risk Analysis in Virtual Reality
# title: Analysis of Human Behaviors and Strategies for Risk Reduction in High-Fidelity Simulations of Real Control Towers
title: Human Behaviors and Risk Reduction in Control Tower Simulations
funder: FAA
combined_into: /research/faa/  # shown on the Research page as part of the combined FAA section (not on its own)
order: 2
featured: true  # featured projects keep a dedicated page; others live only on the Research page
start_date: 2018-04-01
icon: fa fa-plane
# image: /assets/img/ouhfs/research/scanpathtower.jpg  # hidden: same picture as the header
# gallery: moved into the "Control Tower Simulation" container below
#   - /assets/img/ouhfs/research/SEA.png
tags:
  - faa
  - air traffic control
  - tower
  # - virtual reality
  - simulation
  - training
card_summary: Discovering expert air traffic controller scan patterns in realistic tower environments to improve training and reduce risk.
overview: >
  This FAA-supported effort investigates how expert tower controllers visually interrogate airport scenes and how those patterns can inform training tools.
details:
  # - A realistic virtual reality tower environment is used to capture and analyze scan paths in challenging dynamic scenarios.
  - A high-fidelity simulation of a real control tower is used to capture and analyze scan paths in challenging dynamic scenarios.
  - The long-term goal is to identify expert strategies that can be taught to novices to improve safety and performance.
researchers_title: Researchers & Collaborators
researchers:
  - Dr. Ziho Kang (PI)
  - Dr. Ricardo Palma Fraga
  - FAA CAMI collaborators
menu_title: More from This Project
menu_intro: Browse results, publications, and shared resources from this project.
# Optional disclaimer shown below menu_intro in dark gray (same wording as the NSF page)
menu_note: >
  Details of the content will be shared here once the associated work has been published,
  to protect the originality of our work currently under review for publication.
menu:
  - title: Results Showcase
    coming_soon: true
    icon: fa fa-bar-chart
    summary: Visualizations of controller scan patterns and analysis results.
  - title: Publications
    coming_soon: true
    icon: fa fa-book
    summary: Papers and presentations from this project.
  - title: Dataset & Code
    coming_soon: true
    icon: fa fa-database
    summary: Data and analysis resources shared from this project.
header:
  # title: FAA Airport Tower Risk Analysis in Virtual Reality
  # title: Analysis of Human Behaviors and Strategies for Risk Reduction in High-Fidelity Simulations of Real Control Towers
  title: Human Behaviors and Risk Reduction in Control Tower Simulations
  excerpt: >
    FAA-supported research on expert controller scanning strategies and training design in high-fidelity control tower simulations.
  # old excerpt: FAA-supported virtual reality tower research focused on expert scanning and training design.
  background-image: /assets/img/ouhfs/home/scanpathtower.jpg
---

<!-- Photo moved here from the top of the page (was `image:` in the front matter) -->
<div class="lab-card lab-showcase">
  <h3>Control Tower Simulation</h3>
  <div class="lab-showcase__intro">
    <p>Tower controllers must constantly monitor runways, taxiways, aircraft, and displays while issuing clearances. To understand how experts manage this, the research team recorded the eye movements of expert controllers as they worked through challenging, dynamic scenarios in a high-fidelity simulation of a real control tower. The goal is to identify the visual scanning strategies that experts rely on, so that these strategies can be taught to novices to improve safety and performance.</p>
  </div>
  <div class="lab-showcase__intro lab-showcase__after">
    <p>The image below shows an expert controller's eye movements overlaid on the recorded field of view of the simulated tower, which was built using eight 60-inch monitors. Each circle marks an eye fixation: its center shows where the controller looked, its size is proportional to how long the fixation lasted, and its number gives the order of the fixations. The lines show the rapid (saccadic) eye movements between fixations. Together, this sequence of fixations forms a visual scan path.</p>
  </div>
  <figure class="lab-showcase__item lab-showcase__item--wide mt-3 mb-0">
    <img src="{{ '/assets/img/ouhfs/research/scanpathtower.jpg' | relative_url }}" alt="Eye-movement scan path recorded in a high-fidelity control tower simulation" loading="lazy">
    <figcaption>An expert controller's visual scan path recorded in a high-fidelity control tower simulation.</figcaption>
  </figure>
  <div class="lab-showcase__intro lab-showcase__after">
    <p>Comparing many visual scan paths makes it possible to discover the scanning patterns that experts use. In the figure below, similar scan paths are grouped together through clustering. The highlighted clusters show that each participant's scan paths for clear-to-land and clear-to-takeoff tasks formed distinct groups, revealing consistent scanning strategies for each type of clearance.</p>
  </div>
  <!-- Figure moved here from `gallery:` in the front matter -->
  <figure class="lab-showcase__item lab-showcase__item--wide lab-showcase__item--two-thirds mt-3 mb-0">
    <img src="{{ '/assets/img/ouhfs/research/SEA.png' | relative_url }}" alt="Clustering of controller scan patterns for clear-to-land and clear-to-takeoff tasks" loading="lazy">
    <figcaption>Clusters of visual scan paths from two participants (P13 and P14) during clear-to-land and clear-to-takeoff tasks.</figcaption>
  </figure>
</div>
