# Respire Studio website specification

This document is the source of truth for the website's intended content, design, and behavior. Replace the prompts below with confirmed requirements. Mark undecided items as **Open** rather than relying on assumptions.

## Project overview

- **Site/business name:** Respire Studio
- **Website address:** https://respire.co.nz
- **Purpose of the site:** It is the main advertisement and communication chanel from the teacher to its audience (students)
- **Primary audience:** Yoga and pilates students. Also the teacher needs to be able to add ad-hoc alerts.
- **Primary visitor action:** Visitor should be able to find and read information about the studio, classes, teaxher and time and place.

## Scope and pages

- **Pages in scope:** Only one longe scrollable page with links to sections at the top
- **Sections and their order:** 
  - [Group Classes](classes-grp.md)
  - [Individual Classes](classes-ind.md)
  - [Pricing](pricing.md)
  - [Studio](studio.md)
  - [Our Teachers](teachers.md)
  - [Our Story](story.md)
- **Out of scope:** 
  - Student registration
  - Classes booking (maybe later)

The current site is a single HTML page with Home, About, Services, and Contact sections. Replace it all.

## Content

- **Approved copy and source material:** use the description from 'Scope and pages' above
- Do not invent factual claims, testimonials, prices, credentials, or contact details. If required information is unavailable, leave a clear placeholder or ask.

## Visual direction

- **Desired impression / brand qualities:** calm, minimalistic, welcoming, contemporary
- **Layout and imagery:**
  - Use generic images
  - Will be replaced later with photos of the teacher and the studio
- **Reference websites or screenshots:**
  - Use color scheme and styles from [breathingroomalameda](https://www.breathingroomalameda.com/)


## Behavior and navigation

- **Navigation behavior:**  links to page sections at the top (all single page)
- **External services or integrations:** none

## Responsive and accessibility requirements

- **Devices / viewport expectations:** support mobile and desktop
- **Browser support:** all modern browsers must be supported

## Technical and deployment constraints

- The current site is a static HTML page hosted at `respire.co.nz` (see `CNAME`).
- **Allowed technologies/dependencies:** mainly plain HTML/CSS/JavaScript but use anything that GiHub Pages support
- **Deployment or hosting requirements:** Hosted using GitHub Pages
- **Files or configuration that must remain unchanged:** none
- Put all of the additional source files to src dir (if any)

