# SmartFlame

**Interactive campus fire safety and evacuation simulation**

SmartFlame is an independently conceived and developed student project at Beijing Normal–Hong Kong Baptist University (BNBU). It explores how an interactive, game-style web simulation can improve students' understanding of evacuation choices in a library setting.

## Live demonstration

[Open SmartFlame](https://ttsanmonn.github.io/SmartFlame/)

## Features

- Interactive selection of a starting location and randomized simulated fire scenario.
- SVG visualization generated from embedded JSON geometry.
- Animated comparison of illustrative evacuation routes.
- Feedback-driven demo ranking that updates using user ratings.
- Responsive, self-contained interface built with HTML, CSS and JavaScript.

## Project development and user research

The project originated from an independently developed concept. Its digital floor geometry was adapted from a paper map provided by the university's Learning Resource Center (LRC). More than 100 students provided feedback during the project; the underlying research responses are not included in this repository.

## Technical architecture

The complete frontend is contained in `index.html`. Scenario generation, map rendering, mock route comparison and feedback scoring run in the browser. New demo feedback is stored locally using `localStorage`, so it is specific to the visitor's browser and is not centrally collected or shared.

To run locally, open `index.html` in a modern browser. No installation or backend is required.

## Scope and limitations

This is an educational proof of concept, not an official university emergency system or a certified fire protection tool. The current release covers a single floor and uses mock coordinate-based routes rather than a validated live evacuation algorithm. Ratings demonstrate the feedback workflow; they do not establish route safety. The map is illustrative and may not reflect current building conditions.

**In a real emergency, follow official emergency instructions and signage, not this simulation.**

## Future development

Potential next steps include a validated routing backend, more comprehensive scenario testing, privacy-preserving aggregation of research feedback, accessibility improvements, and evaluation with institutional stakeholders.

## Attribution

Student-built project. Reference geometry: the school's Learning Resource Center paper map. No official institutional endorsement or operational deployment is implied.
