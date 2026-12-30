---
layout: page
permalink: /research/
title: research
nav: true
nav_order: 1
description: Research in spatial audio, room acoustics, and immersive systems.
---

My work connects physical acoustics, real-time systems, and human perception: measuring how real spaces sound, rendering them interactively in AR and VR, and studying how listeners judge the result.

<section class="research-section" id="aar" data-index="01">
  <p class="research-meta">2020—Present · Auditory augmented reality</p>
  <h2>ARAE: Real-time virtual acoustics for AAR</h2>
  <img src="{{ '/assets/img/research-arae.jpg' | relative_url }}" alt="A listener using ARAE on an iPhone in a studio, the ARAE mobile interface, and the reconstructed room model with simulated sound reflection paths">
  <div class="research-video">
    <iframe src="https://www.youtube-nocookie.com/embed/fh6u1okpwWs" title="ARAE-Loop demo video" loading="lazy" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  </div>
  <p>ARAE (Augmented Reality Room Acoustic Estimator) keeps virtual sound sources in auditory augmented reality acoustically consistent with the room the listener is in, as sources and listeners move. On a consumer mobile device, it captures the room geometry with LiDAR, estimates material absorption from camera images, adds a short in-situ acoustic observation, and renders pose-dependent early reflections and late reverberation in real time in six degrees of freedom. It needs neither pre-measured room impulse responses nor a room-specific acoustic model prepared in advance. Compared with dummy-head measurements in four rooms, the rendered responses reproduced the direction of every evaluated change between source–listener configurations, although some differences remained in their magnitudes.</p>
  <p class="research-tags">Room acoustics · LiDAR · Real-time rendering · 6DoF audio · Mobile AR</p>
  <p class="selected-output"><strong>Selected output:</strong> “ARAE-Loop: An Environment-Adaptive System for 6DoF Auditory Augmented Reality,” IEEE VR 2027, to appear.</p>
</section>

<section class="research-section" id="heritage" data-index="02">
  <p class="research-meta">2023—Present · Aural heritage</p>
  <h2>Aural heritage and its reproduction app: Caeli</h2>
  <div class="research-video">
    <iframe src="https://www.youtube-nocookie.com/embed/VU2k_bWb6Lw" title="Caeli demo video" loading="lazy" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  </div>
  <p>Caeli reconstructs the acoustics of heritage sites so that people can walk through them and listen. From a 3D scan and room impulse responses measured at a limited number of points, it builds an acoustic model of the space and renders it in real time in six degrees of freedom, over headphones or loudspeakers. Listeners can compare the model with the measurement where it was taken, play the site's instruments, and hear performers placed in the space. The workflow keeps the on-site measurements linked from capture through reconstruction and verification to long-term preservation in open formats. Sites so far include Daegwangbojeon at Magoksa Temple, a UNESCO World Heritage Site in Korea, and St Paul's Hall in Huddersfield, UK.</p>
  <p class="research-tags">Aural heritage · 6DoF audio · Room impulse responses · VR · Archiving</p>
  <p class="selected-output"><strong>Selected output:</strong> “Caeli: From Sparse Acoustic Measurements to Interactive Aural Heritage,” SA4ME Workshop, IEEE VR 2027, to appear.</p>
</section>

<section class="research-section" id="binaural" data-index="03">
  <p class="research-meta">2023—Present · Perceptual evaluation</p>
  <h2>How listeners judge immersive audio</h2>
  <img src="{{ '/assets/img/research-binaural.jpg' | relative_url }}" alt="Participants evaluating head-tracked binaural renderers in two listening rooms">
  <p>Through listening tests and statistical modeling, I study how listeners form preferences for immersive audio and how their background shapes those judgments. In a study of head-tracked binaural renderers with fifty-three experienced listeners, the East Asian group weighted spatial quality more heavily than timbral quality, whereas the North American group weighted the two more evenly. In a dataset of 139 listeners from six institutions, groups labeled Experienced or Naive by their institution differed only for selected rooms, reproduction formats, and attributes, suggesting that recruitment background alone does not characterize an individual listener's evaluation.</p>
  <p class="research-tags">Psychoacoustics · Binaural audio · Listening tests · Statistics</p>
  <p class="selected-output"><strong>Selected outputs:</strong> “Regional differences in listener preferences for head-tracked binaural audio,” <em>npj Acoustics</em>, 2, 23, 2026. “Behavioral Patterns Associated with Institution-Defined Listener Groups in Immersive Audio Evaluation,” Audio Engineering Society 161st Convention, 2026. Best Student Paper Award.</p>
</section>

<section class="research-section" id="automotive" data-index="04">
  <p class="research-meta">2024—Present · Automotive acoustics</p>
  <h2>Adaptive sound fields for next-generation vehicles</h2>
  <p>A joint research project with Hyundai Motor Company on in-cabin sound fields for Purpose-Built Vehicles, whose cabins are expected to support music listening, conversation, and work in one interior. As project leader, I designed a Max/MSP-based real-time processing framework that combines a 19-loudspeaker immersive playback system with microphone-based active reverberation and acoustic-feedback mitigation. In a large commercial vehicle, the system gave more uniform level and spectra across seats than the factory-installed audio system, produced distinct late-reverberation characteristics for music-oriented presets, and raised rear-seat speech-band SNR in a work mode. We also evaluate these activity-dependent sound fields through listening tests.</p>  <p class="research-tags">Active acoustics · Max/MSP · Multichannel audio · PBV</p>
  <p class="selected-output"><strong>Selected outputs:</strong> “Design of Adaptive In-Cabin Sound Fields for Purpose-Built Vehicles via Multichannel Immersive Audio,” 32nd International Congress on Sound and Vibration (ICSV32), 2026. “Subjective Evaluation of Activity-Dependent In-Cabin Sound Field Control Using a Multichannel Audio System,” Audio Engineering Society 161st Convention, 2026.</p>
</section>
