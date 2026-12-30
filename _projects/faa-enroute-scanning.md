---
# title: FAA En Route Visual Scanning and Conflict Mitigation
title: En Route Visual Scanning and Conflict Mitigation
funder: FAA
combined_into: /research/faa/  # shown on the Research page as part of the combined FAA section (not on its own)
order: 3
start_date: 2016-09-13
icon: fa fa-plane
# image and gallery: moved into the "En Route Air Traffic Control" container below
# image: /assets/img/ouhfs/research/ATC_display.png
# gallery:
#   - /assets/img/ouhfs/research/eyetracking3.png
#   - /assets/img/ouhfs/research/correlation2.jpg
tags:
  - faa
  - air traffic control
  - eye tracking
  - workload
  - data visualization
card_summary: Characterizing expert controller scan patterns, aircraft comparisons, workload, and mitigation strategies in dynamic radar tasks.
overview: >
  This project family analyzes eye tracking and multimodal data from air traffic controllers to understand search, comparison, workload, and training opportunities.
details:
  - The work examines duration, search structure, comparison behavior, and visual scan path representations in realistic radar settings.
  - It also connects eye movements with neuroimaging and workload indicators to study how task complexity changes performance.
researchers_title: Researchers & Collaborators
researchers:
  - Dr. Ziho Kang (PI)
  - Dr. Saptarshi Mandal
  - Dr. Ricardo Palma Fraga
  - Sarah McClung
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
  # title: FAA En Route Visual Scanning and Conflict Mitigation
  title: En Route Visual Scanning and Conflict Mitigation
  excerpt: >
    Air traffic control eye tracking, workload analysis, and conflict mitigation research.
  background-image: /assets/img/ouhfs/home/scanpathtower.jpg
---

<!-- Photos moved here from `image:` and `gallery:` in the front matter -->
<div class="lab-card lab-showcase">
  <h3>En Route Air Traffic Control</h3>
  <div class="lab-showcase__intro">
    <p>En route controllers manage aircraft as they cruise between airports, using radar displays to monitor traffic, compare aircraft, detect potential conflicts, and issue commands. This project analyzes eye tracking and other data from air traffic controllers working in realistic radar tasks to understand how they search the display, compare aircraft, and manage their workload as task complexity changes, and to identify opportunities for training.</p>
  </div>
  <div class="lab-showcase__intro lab-showcase__after">
    <p>The image below shows a simulated en route radar display (left), where each aircraft is shown with a data block listing its call sign, altitude, and other flight information. On the right, a controller's eye movements are overlaid on the same display. Each numbered circle is an eye fixation, numbered in the order it occurred, and the lines show the rapid eye movements between fixations. Together, they form the controller's visual scan path.</p>
  </div>
  <figure class="lab-showcase__item lab-showcase__item--wide mt-3 mb-0">
    <img src="{{ '/assets/img/ouhfs/research/ATC_display.png' | relative_url }}" alt="En route radar display and a controller's visual scan path" loading="lazy">
    <figcaption>A simulated en route radar display (left) and a controller's visual scan path overlaid on it (right).</figcaption>
  </figure>
  <div class="lab-showcase__intro lab-showcase__after">
    <p>Visual scan paths can be represented in different ways. Below, a controller's eye movement trajectory is drawn directly on the radar display (left), and the same eye movement data are represented as a network (right). In the network, each node is an area the controller looked at, and the links show how their gaze moved between areas.</p>
  </div>
  <figure class="lab-showcase__item lab-showcase__item--wide mt-3 mb-0">
    <img src="{{ '/assets/img/ouhfs/research/eyetracking3.png' | relative_url }}" alt="Eye movement trajectory on a radar display and its network representation" loading="lazy">
    <figcaption>Eye movement trajectory on the radar display (left) and a network representation of the scan path (right).</figcaption>
  </figure>
  <div class="lab-showcase__intro lab-showcase__after">
    <p>To study workload, the team examined how task demands changed during a scenario. The charts below show how the number of aircraft and the number of controller commands changed over time, how the number of commands related to the number of aircraft, and how the number of commands differed across low, medium, and high task demand.</p>
  </div>
  <figure class="lab-showcase__item lab-showcase__item--wide lab-showcase__item--two-thirds mt-3 mb-0">
    <img src="{{ '/assets/img/ouhfs/research/correlation2.jpg' | relative_url }}" alt="Charts of aircraft count and controller commands over time and by task demand" loading="lazy">
    <figcaption>Number of aircraft and controller commands over time and across task demand levels.</figcaption>
  </figure>
</div>
