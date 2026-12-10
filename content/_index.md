---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2026-07-01
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: |
        Dr. Michael Chuah is a Senior Scientist and Team Lead within the Embodied AI & Robotics chapter at A*STAR's Institute of Advanced Intelligence and Computing. He drives research in embodiment-aware learning for humanoids and quadrupeds, with a focus on perceptual locomotion, physical self-awareness, and novel multi-dimensional force sensors. By grounding robot control in environmental physics, his work enables legged systems to navigate complex urban and unstructured outdoor environments safely and autonomously.
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: lg
      avatar:
        size: large
        shape: circle

  - block: collection
    id: publications
    content:
      title: Publications
      text: |
        [Google Scholar](https://scholar.google.com/citations?hl=en&user=iBU4CfIAAAAJ)
      filters:
        folders:
          - publications
    design:
      view: citation

  - block: collection
    id: talks
    content:
      title: Recent & Upcoming Talks
      filters:
        folders:
          - events
    design:
      view: card

  - block: collection
    id: news
    content:
      title: Recent News
      subtitle: ''
      text: ''
      page_type: blog
      count: 10
      filters:
        author: ''
        category: ''
        tag: ''
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ''
      offset: 0
      order: desc
    design:
      view: card
      spacing:
        padding: [0, 0, 0, 0]
---
