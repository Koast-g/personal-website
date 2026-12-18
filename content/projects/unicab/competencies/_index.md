---
title: "Competencies"
kind: "UniCab, CSC-324"
# Every competency page uses the full width of the page (see .article__body--wide).
cascade:
  wide: true
# The competencies, by level and area. Each card links to its write-up: a page
# in this folder named after the competency in lowercase, spaces as dashes
# (for example  medium-scale-abstraction.md  or  self-learning.md), or else a
# PDF in static/documents/competencies/ named <level key>-<that name>.pdf.
# Until one exists the card says "Coming soon". An area with no competencies
# yet (like the advanced ones) says "To be decided": give it `items` to fill it.
levels:
  - name: "Basic competencies"
    key: "basic"
    areas:
      - name: "Development"
        items:
          - name: "Medium-scale abstraction"
          - name: "Medium-scale architecture"
      - name: "Verification"
        items:
          - name: "Testing strategies"
          - name: "Testing infrastructure"
      - name: "Design"
        items:
          - name: "Needfinding"
          - name: "Ideation"
          - name: "Prototyping"
          - name: "Evaluation"
      - name: "Engineering"
        items:
          - name: "Infrastructure"
          - name: "Self-learning"
          - name: "Process"
          - name: "Collaboration"
  - name: "Advanced competencies"
    key: "advanced"
    areas:
      - name: "Development"
        items:
          - name: "Domain-specific architecture"
      - name: "Verification"
        items:
          - name: "Testing technologies"
      - name: "Design"
        items:
          - name: "Payments, safety, and legal liability"
      - name: "Engineering"
        items:
          - name: "Quality"
---
