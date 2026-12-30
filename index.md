---
layout: home
title: Home
header:
  title: Human Factors and Simulation Laboratory
  title-color: white
  excerpt: >
    The OU HFS Lab bridges human factors and data analytics to study human performance in complex human-integrated systems.
  # was: The OU HFS Lab bridges human factors, operations research, and data analytics to study human performance in complex human-integrated systems.
  excerpt-color: white
  align: left
  background-image: /assets/img/ouhfs/home/scanpathtower.jpg
feature_row:
  - icon_image: /assets/img/icons/vr_headset.png
    title: National Science Foundation (NSF) CAREER Award  # was: NSF CAREER Project
    label: Featured Research  # was: "Featured Project #1"
    excerpt: Explore the newly developed adaptive learning system in virtual reality.
    url: /research/nsf-career-vr/
    btn_label: View NSF project
    btn_class: mt-3
    color: danger
    icon_color: default
  # Previous version: FAA Control Tower Project only
  #   title: FAA Control Tower Project
  #   excerpt: Analysis of human behaviors and strategies for risk reduction in high-fidelity simulations of real control towers.
  #   url: /research/faa-airport-tower-vr/
  #   btn_label: View FAA project
  - icon: fa fa-plane
    title: Federal Aviation Administration (FAA) funded awards  # was: FAA Projects
    label: Featured Research  # was: "Featured Project #2"
    excerpt: Explore our research projects with the FAA investigating air traffic controllers' visual scanning behaviors to inform training interventions and system design.
    url: /research/faa/
    btn_label: View FAA projects
    btn_class: mt-3
    color: danger
    icon_color: default
  # Previous version (icon-only card). To roll back, restore these lines and delete the version below.
  # - icon: fa fa-ellipsis-h
  #   url: /research.html
  #   icon_only: true
  #   btn_label: Browse All Projects
  #   btn_class: mt-3
  #   color: danger
  #   icon_color: default
  - icon: fa fa-th-large
    title: Browse All Projects
    label: More Research
    excerpt: Browse all projects funded by NSF, FAA, National Academies of Sciences, Engineering, and Medicine (NASEM), and Microsoft Corporation.
    url: /research.html
    btn_label: View all projects  # was: Go to Research page
    btn_class: mt-3
    color: danger
    icon_color: default
---

{% include feature_row.html %}

<section class="section bg-secondary lab-home-section pb-4">
  <div class="container">
    <div class="row lab-highlight mb-0">
      <div class="col-lg-12">
        <div class="lab-kicker">Overview</div>
        <h2>Welcome to Human Factors and Simulation Laboratory</h2>
        <ul class="lab-inline-list mb-4">
          <li>Human factors</li>
          <!-- <li>Operations research</li> -->
          <li>Data analytics</li>
          <li>Eye tracking</li>
          <li>Virtual reality</li>
          <li>Multimodal analysis</li>
        </ul>
        <p>
          Researchers at the Human Factors and Simulation Laboratory study how people perceive, decide, learn, and perform inside
          complex socio-technical systems. The lab combines human factors, simulation, and computational analysis to discover patterns
          that can improve training, interface design, and operational safety.
        </p>
        <p>
          Our projects often connect eye tracking, haptic interaction, brain activity, visualization, and predictive modeling.
          Application areas include air traffic control, virtual reality learning, weather forecasting, healthcare systems,
          marketing, and offshore operations.
        </p>

        {% comment %} Hidden for now: "What Makes The Lab Distinct" / "Student Preparation" row
        <div class="row mt-3">
          <div class="col-md-6">
            <div class="lab-kicker">What Makes The Lab Distinct</div>
            <p>
              We develop automated or semi-automated algorithms to characterize and cluster human behaviors, especially from
              spatio-temporal data such as eye movement networks.
            </p>
          </div>
          <div class="col-md-6">
            <div class="lab-kicker">Student Preparation</div>
            <p>
              The lab is a strong fit for students interested in programming, statistics, experimentation, data analysis,
              and human-centered system design.
            </p>
          </div>
        </div>
        {% endcomment %}

        <div class="lab-kicker mt-5">Funded Research Projects</div>
        <!-- Sponsor list: large logo on the left; sponsor name and studies (title line + indented description) on the right -->
        <div class="lab-sponsor-list mt-3">
          <div class="lab-sponsor">
            <img src="/assets/img/ouhfs/home/logos/nsf.png" alt="NSF logo" class="lab-sponsor__logo">
            <div class="lab-sponsor__body">
              <h4 class="lab-sponsor__name">National Science Foundation</h4>
              <ul class="lab-sponsor__projects">
                <li>
                  <strong>CAREER: Non-text-based smart learning in fully immersive multi-person virtual reality</strong> (2020&ndash;2025)
                  <span class="lab-sponsor__desc">Studies how eye movements, haptic interactions, and brain activity can be analyzed in near real time to support learning in multi-person VR.</span>
                </li>
              </ul>
            </div>
          </div>
          <div class="lab-sponsor">
            <img src="/assets/img/ouhfs/home/logos/faa.png" alt="FAA logo" class="lab-sponsor__logo">
            <div class="lab-sponsor__body">
              <h4 class="lab-sponsor__name">Federal Aviation Administration</h4>
              <ul class="lab-sponsor__projects">
                <li>
                  <strong>Eyes on STARS: Advanced eye tracking for en route air traffic control</strong> (2025)
                  <span class="lab-sponsor__desc">Developed a prototype system that captures and visualizes air traffic controllers' eye movements and visual scan paths.</span>
                </li>
                <li>
                  <strong>Human behaviors and risk reduction in control tower simulations</strong> (2018&ndash;2020)
                  <span class="lab-sponsor__desc">Characterized expert controllers' visual scanning strategies in high-fidelity simulations of real airport towers.</span>
                </li>
                <li>
                  <strong>Gamification of visual scanning strategies</strong> (2019&ndash;2020)
                  <span class="lab-sponsor__desc">Explored game-based approaches to training visual scanning strategies.</span>
                </li>
                <li>
                  <strong>En route visual scanning and conflict mitigation</strong> (2015&ndash;2018)
                  <span class="lab-sponsor__desc">Analyzed air traffic controllers' visual search patterns and control strategies on en route displays.</span>
                </li>
                <li>
                  <strong>Center of Excellence for Technical Training and Human Performance</strong> (2016&ndash;2021)
                  <span class="lab-sponsor__desc">OU participated as an institutional partner in this FAA Center of Excellence.</span>
                </li>
                <li>
                  <strong>Universal Design for Learning and multimodal training</strong> (2016&ndash;2018)
                  <span class="lab-sponsor__desc">Explored universal design and multimodal approaches to training.</span>
                </li>
              </ul>
            </div>
          </div>
          <div class="lab-sponsor">
            <img src="/assets/img/ouhfs/home/logos/nas.png" alt="National Academies logo" class="lab-sponsor__logo">
            <div class="lab-sponsor__body">
              <h4 class="lab-sponsor__name">National Academies of Sciences, Engineering, and Medicine (NASEM)</h4>
              <ul class="lab-sponsor__projects">
                <li>
                  <strong>Virtual reality offshore operations training infrastructure</strong> (2016&ndash;2018)
                  <span class="lab-sponsor__desc">Built VR training for safety-critical offshore drilling operations and studied how workers perceive risk.</span>
                </li>
              </ul>
            </div>
          </div>
          <div class="lab-sponsor">
            <img src="/assets/img/ouhfs/home/logos/microsoft.png" alt="Microsoft logo" class="lab-sponsor__logo">
            <div class="lab-sponsor__body">
              <h4 class="lab-sponsor__name">Microsoft Corporation</h4>
              <ul class="lab-sponsor__projects">
                <li>
                  <!-- was: <strong>Two industry research projects</strong> (2021) -->
                  <strong>Heart rate variability (HRV) monitoring with wearable sensors</strong> (2021)
                  <span class="lab-sponsor__desc">Collected HRV in multiple settings, from uncontrolled everyday life to a controlled laboratory with stress and mood induction tasks, using both a wrist-worn sensor and a chest strap.</span>
                </li>
              </ul>
            </div>
          </div>
        </div>

        {% comment %} Hidden for now: previous 5-in-a-row sponsor cards
        <div class="lab-kicker mt-5">Research Sponsors &amp; Projects</div>
        <!-- Research project cards: all 5 in a single row on desktop -->
        <div class="row lab-card-row-5 mt-3">
          <div class="col-6 col-md-4 col-lg mb-4">
            <div class="lab-card lab-card--square lab-card--compact">
              <h4 class="lab-card-title"><img src="/assets/img/ouhfs/home/logos/nsf.png" alt="" class="lab-card-logo">National Science Foundation</h4>
              <p class="lab-card-text">CAREER award on smart learning in multi-person VR.</p>
            </div>
          </div>
          <div class="col-6 col-md-4 col-lg mb-4">
            <div class="lab-card lab-card--square lab-card--compact">
              <h4 class="lab-card-title"><img src="/assets/img/ouhfs/home/logos/faa.png" alt="" class="lab-card-logo">Federal Aviation Administration</h4>
              <p class="lab-card-text">Various collaborations on air traffic control and airport research.</p>
            </div>
          </div>
          <div class="col-6 col-md-4 col-lg mb-4">
            <div class="lab-card lab-card--square lab-card--compact">
              <h4 class="lab-card-title"><img src="/assets/img/ouhfs/home/logos/nas.png" alt="" class="lab-card-logo">National Academy of Sciences</h4>
              <p class="lab-card-text">Funded VR training for safety-critical offshore operations.</p>
            </div>
          </div>
          <div class="col-6 col-md-4 col-lg mb-4">
            <div class="lab-card lab-card--square lab-card--compact">
              <h4 class="lab-card-title"><img src="/assets/img/ouhfs/home/logos/microsoft.png" alt="" class="lab-card-logo">Microsoft Corporation</h4>
              <p class="lab-card-text">Supported two industry research projects in 2021.</p>
            </div>
          </div>
          <div class="col-6 col-md-4 col-lg mb-4">
            <div class="lab-card lab-card--square lab-card--compact">
              <h4 class="lab-card-title"><span class="lab-card-logo lab-card-logo--icon"><i class="fa fa-lightbulb-o" aria-hidden="true"></i></span>Other Non-funded Research</h4>
              <p class="lab-card-text">Self-initiated studies with students and collaborators.</p>
            </div>
          </div>
        </div>
        {% endcomment %}

        {% comment %} Hidden for now: previous card layout (3 cards + 2 cards)
        <div class="row justify-content-center mt-3">
          <div class="col-lg-4 col-md-6 mb-4">
            <div class="lab-card lab-card--square">
              <h4 class="lab-card-title"><img src="/assets/img/ouhfs/home/logos/nsf.png" alt="" class="lab-card-logo">National Science Foundation</h4>
              <p class="lab-card-placeholder">[Content to be added]</p>
            </div>
          </div>
          <div class="col-lg-4 col-md-6 mb-4">
            <div class="lab-card lab-card--square">
              <h4 class="lab-card-title"><img src="/assets/img/ouhfs/home/logos/faa.png" alt="" class="lab-card-logo">Federal Aviation Administration</h4>
              <p class="lab-card-placeholder">[Content to be added]</p>
            </div>
          </div>
          <div class="col-lg-4 col-md-6 mb-4">
            <div class="lab-card lab-card--square">
              <h4 class="lab-card-title"><img src="/assets/img/ouhfs/home/logos/nas.png" alt="" class="lab-card-logo">National Academy of Sciences</h4>
              <p class="lab-card-placeholder">[Content to be added]</p>
            </div>
          </div>
          <div class="col-lg-4 col-md-6 mb-4">
            <div class="lab-card lab-card--square">
              <h4 class="lab-card-title"><img src="/assets/img/ouhfs/home/logos/microsoft.png" alt="" class="lab-card-logo">Microsoft Corporation</h4>
              <p class="lab-card-placeholder">[Content to be added]</p>
            </div>
          </div>
          <div class="col-lg-4 col-md-6 mb-4">
            <div class="lab-card lab-card--square">
              <h4 class="lab-card-title"><span class="lab-card-logo lab-card-logo--icon"><i class="fa fa-lightbulb-o" aria-hidden="true"></i></span>Other Non-funded Research</h4>
              <p class="lab-card-placeholder">[Content to be added]</p>
            </div>
          </div>
        </div>
        {% endcomment %}
        <p class="mt-4 mb-0"><a href="{{ '/grants.html' | relative_url }}">See full funding history</a><span class="lab-link-sep" aria-hidden="true">|</span><a href="#" onclick="window.scrollTo({ top: 0, behavior: 'smooth' }); return false;">Scroll to the top to view our projects <i class="fa fa-arrow-up" aria-hidden="true"></i></a></p>
      </div>
    </div>
  </div>
</section>

<section class="section lab-home-section pt-4">
  <div class="container">
    <div class="row align-items-center">
      <div class="col-lg-5 mb-4 mb-lg-0">
        <img src="/assets/img/ouhfs/people/NSFZK2026.png" alt="Dr. Ziho Kang" class="lab-image lab-image--small">
      </div>
      <div class="col-lg-7">
        <div class="lab-kicker">Featured Project</div>
        <h2>NSF CAREER Award</h2>
        <p>
          Dr. Ziho Kang received an NSF CAREER award for research on non-text-based smart learning in fully immersive
          multi-person virtual reality using near real-time multimodal analysis of physiological measures.
        </p>
        <p>
          The project studies how eye movement characteristics, haptic interactions, and brain activities can be analyzed
          in time to predict engagement and support adaptive scaffolding in immersive learning environments.
        </p>
        <p><a href="{{ '/grants.html' | relative_url }}">See funding history</a> or <a href="{{ '/research.html' | relative_url }}">read more about research areas</a>.</p>
      </div>
    </div>
  </div>
</section>

<section class="section bg-secondary lab-home-section">
  <div class="container">
    <div class="text-center">
      <button type="button" class="lab-poster-trigger" data-toggle="modal" data-target="#announcementPosterModal">
        <img src="/assets/img/ouhfs/people/Announcement.jpg" alt="NSF CAREER announcement poster" class="lab-image lab-home-poster">
      </button>
      <button type="button" class="lab-poster-caption-trigger" data-toggle="modal" data-target="#announcementPosterModal">
        Click here to better read the descriptions of the above announcement.
      </button>
    </div>
  </div>
</section>

<div class="modal fade" id="announcementPosterModal" tabindex="-1" role="dialog" aria-labelledby="announcementPosterModalLabel" aria-hidden="true">
  <div class="modal-dialog modal-xl modal-dialog-centered lab-poster-dialog" role="document">
    <div class="modal-content lab-poster-modal">
      <div class="modal-header border-0 pb-0">
        <h5 class="modal-title" id="announcementPosterModalLabel">NSF CAREER Announcement</h5>
        <button type="button" class="close" data-dismiss="modal" aria-label="Close">
          <span aria-hidden="true">&times;</span>
        </button>
      </div>
      <div class="modal-body pt-2">
        <iframe
          src="/assets/file/zihokangpostcard.pdf"
          title="NSF CAREER announcement poster PDF"
          class="lab-poster-pdf">
        </iframe>
      </div>
    </div>
  </div>
</div>
