# SmartFlame

**From physical spaces to AI-ready indoor maps — an exploratory campus safety and indoor navigation project.**

[Launch the live simulation →](https://ttsanmonn.github.io/SmartFlame/)

SmartFlame began in May 2026 as a university programming project at Beijing Normal–Hong Kong Baptist University (BNBU) and developed into a business investment-pitch concept. The project asks a deceptively simple question: **how can we represent a real building as structured digital data so that intelligent systems can reason about it and help people make better decisions?**

The current public release is an educational first-floor library evacuation simulation. It demonstrates indoor map digitization, visual scenario comparison and a feedback workflow. It is not a certified emergency system, a live indoor positioning service or a deployed commercial product.

## At a glance

| Milestone | Evidence |
| --- | --- |
| Academic origin | EBIS3033 — Programming for Business Applications, five-member group project, May 2026 |
| Original technical prototype | React, Python/FastAPI, JSON graph data, graph-based risk modeling and A*-style route search |
| Technical verification | 23 pytest cases passed in the coursework implementation, as documented in the final report |
| Product exploration | Investment competition pitch, May 2026; proposed indoor safety and everyday navigation service |
| User research | 103 valid responses to the SmartFlame product survey |
| Public demonstration | Standalone HTML/CSS/JavaScript prototype, deployed on GitHub Pages in December 2026 |

## 1. Motivation: exploring Physical AI

The initial inspiration was Physical AI: connecting the physical world with intelligent computational systems. Rather than treating AI as a conversational tool alone, SmartFlame explores how a real environment can be translated into an explicit, quantifiable representation that software can process and analyze.

A paper floor plan is useful for a human reader, but a computer needs more than an image. It needs machine-readable geometry, meaningful locations, valid connections, and restrictions before it can evaluate possible movement through a building. Conventional outdoor navigation may also become unreliable or unavailable inside complex multi-floor buildings, where locating the correct floor and understanding vertical connections are separate challenges.

Fire safety was chosen as a practical demonstration of this gap. A static shortest-path assumption does not account for changing conditions. An educational simulation can help users visualize why different scenarios may require different choices, while preserving the authority of official emergency instructions.

This project is an early exploration inspired by Physical AI, not an autonomous physical AI system or a real-time digital twin.

## 2. The hardest part: converting a paper map into structured spatial data

The reference floor plan came from a paper map provided by BNBU's Learning Resource Center (LRC). Initially, the project initiator attempted to convert the map into an editable digital representation with AI assistance. The result exposed a practical limitation: a recognizable generated image is not necessarily a geometrically accurate map.

Some lines, landmarks and coordinate positions were unclear or blurred. Automatic interpretation could not reliably distinguish meaningful spatial features or preserve their precise relationships. As a result, the map needed manual refinement: identifying and annotating important points, checking boundaries and relationships, and translating them into structured JSON geometry.

    Paper floor plan
            ↓
    AI-assisted interpretation
            ↓
    Human annotation and geometric refinement
            ↓
    Structured JSON spatial representation
            ↓
    Scenario logic and visual route comparison
            ↓
    User feedback and future iteration

The key lesson is that the quality of downstream reasoning depends on the quality of upstream spatial data. Even a sophisticated routing algorithm cannot compensate for inaccurate geometry or invalid connectivity. Human review remains essential when source maps are ambiguous, particularly for safety-related applications.

This experience helped explain why creating reliable indoor navigation is difficult to scale: each building requires accurate, maintained spatial information; multiple floors add another layer of complexity. AI may assist the conversion process, but accuracy must be verified rather than assumed.

## 3. Academic development: the technical prototype

SmartFlame originated as a five-person group project for EBIS3033. The coursework implementation focused on transforming a realistic business decision-support problem into a testable web application.

| Component | Coursework implementation |
| --- | --- |
| Data layer | JSON floor-map data with graph nodes, edges and related map metadata |
| Backend | Python and FastAPI endpoints for floor data, scenario generation and route calculation |
| Risk model | Graph-based risk propagation with blocked nodes and risk penalties, using a breadth-first-search-style process |
| Route search | A*-style search comparing valid graph paths and risk-adjusted route costs |
| Frontend | React-based interactive map and route visualization |
| Testing | 23 pytest cases covering graph loading, adjacency construction, simulated risk mapping and route search |

The academic prototype separated visual representation from computational logic. Its test suite verified specified software behaviors, not the safety of routes in real emergencies. Its graph data was manually prepared and its risk model was deliberately simplified; it did not simulate actual smoke, heat, crowd behavior or live sensor measurements.

AI supported brainstorming, data-structure design, debugging and visual design, but the team reviewed, adjusted and tested the output rather than accepting it unquestioningly.

## 4. What is included in this repository

The publicly hosted version is a self-contained browser demonstration, not the original React/FastAPI codebase. It prioritizes ease of access and visualization.

- **Interactive scenario:** choose a starting location and generate a simulated fire scenario.
- **Digital map:** render embedded JSON geometry as an SVG visualization.
- **Route comparison:** display and animate illustrative coordinate-based routes, including alternative choices.
- **Feedback:** collect demonstration ratings and comments and re-rank routes using a simplified local scoring rule.
- **Static deployment:** run directly in a modern web browser without a server or installation.

| Feature | Coursework prototype | Current public demo |
| --- | --- | --- |
| Map representation | JSON graph and floor-map data | Embedded JSON geometry and SVG |
| Route calculation | Backend graph search with simulated risk cost | Mock coordinate routes and local demo rankings |
| Frontend | React | HTML, CSS and JavaScript |
| Coverage | Multiple floor datasets; no validated cross-floor navigation | First floor only |
| Feedback | Browser-local ratings/comments | Browser-local ratings/comments with demo ranking adjustment |

To try it, use the [live demo](https://ttsanmonn.github.io/SmartFlame/) or open `index.html` locally. Data entered in the live demo stays in that browser using `localStorage`; it is not pooled or uploaded to a central database. The 103 survey responses below were collected separately.

## 5. User research: 103 valid responses

The SmartFlame product survey explored prototype usability, perceived value, potential indoor navigation applications and adoption preferences. The following aggregate results are from the project's questionnaire report on Wenjuanxing (问卷星), reviewed in December 2026.

### Prototype experience

| Survey finding | Respondents | Share |
| --- | ---: | ---: |
| Rated operation smoothness 4 or 5 out of 5 | 73/103 | 70.87% |
| Described the route animation as very clear or mostly clear | 84/103 | 81.55% |
| Said richer voice or visual prompts were very necessary | 44/103 | 42.72% |
| Selected animation smoothness as a particularly impressive aspect | 75/103 | 72.82% |
| Selected route-planning logic as particularly impressive | 67/103 | 65.05% |

### Potential applications and adoption

| Survey finding | Respondents | Share |
| --- | ---: | ---: |
| Identified hospitals as a useful location for digital indoor navigation | 75/103 | 72.82% |
| Identified large shopping malls or complexes as useful | 61/103 | 59.22% |
| Identified tourist attractions or exhibition venues as useful | 60/103 | 58.25% |
| Were very willing to use an embedded mall navigation mini-program | 45/103 | 43.69% |
| Would use it depending on attractive incentives | 39/103 | 37.86% |
| Rated collection of digital building-model information 4 or 5 out of 5 for necessity, in a hypothetical decision-maker role | 66/103 | 64.08% |

When asked about the biggest consideration for integrating a safety-navigation plugin into a building system, 40 respondents (38.83%) selected installation and data-maintenance costs, and 31 (30.10%) selected system stability and compliance. These results reinforce the importance of building-data quality and maintainability as potential adoption barriers.

*Interpretation:* These are descriptive findings from a student pilot, not a representative market sample, a demonstration of actual emergency effectiveness, or proof of willingness to pay. Questions about impressive features and useful locations allowed multiple selections, so their percentages can exceed 100% in total. All reported questions had 103 valid responses. Individual responses, contact details and the protected survey-access code are not published.

## 6. Investment pitching: from safety simulator to indoor navigation service

After the coursework, SmartFlame was presented as an investment-pitch concept. The business proposal extended the original technical exploration in two directions: emergency preparedness and everyday indoor navigation. The idea was to make a future tool available inside familiar, frequently used platforms rather than require users to install and remember a separate emergency-only app.

The proposed **B2B2C** model would serve building operators — such as campuses, shopping malls and office complexes — while end users access navigation through an embedded interface. Potential revenue streams include initial map-digitization/setup fees, recurring SaaS fees, optional modules, and potential sensor-integration and maintenance services.

The pitch also considered safety check-ins, privacy-conscious notifications, management dashboards, sensor connectivity and platform integration. These are proposed future capabilities, not features of the current prototype or confirmed commercial partnerships. The business case explored cost drivers including spatial-data acquisition, engineering, pilot testing, compliance, infrastructure and platform integration; no revenue, investment secured or commercial adoption is claimed.

## 7. Next steps and lessons learned

1. **Improve mapping quality:** develop reproducible AI-assisted digitization with human verification, ideally incorporating authorized CAD/BIM data where available.
2. **Validate navigation logic:** reconnect and extend the routing backend, model multi-floor connectivity, and test invalid or unavailable routes systematically.
3. **Explore reliable indoor localization:** evaluate suitable positioning approaches and their uncertainty in complex environments.
4. **Improve usability:** test clearer visual/audio guidance and collect anonymized, consent-based feedback across users.
5. **Explore practical integration:** investigate embedded navigation, sensor interfaces and institutional pilots, subject to permission, privacy, validation and applicable safety requirements.

The principal takeaway is that building an AI-enabled physical-world application requires far more than generating an attractive interface. Reliable data, verifiable spatial relationships, human oversight, testing and realistic deployment assumptions matter as much as the algorithm itself.

## 8. Credits and project status

**Project originator and repository owner:** [@ttsanmonn](https://github.com/ttsanmonn), who initiated the concept, contributed to the academic project, manually refined the spatial representation and carried the concept forward into investment pitching and public demo publication.

**Academic work:** Developed with the five-person SmartFlame course team at BNBU. The original coursework report and presentation document the academic implementation; the investment-pitch script, deck and planning notes document the separate product vision. The LRC paper floor plan informed the digital geometry. No university endorsement or institutional deployment is implied.

**Safety disclaimer:** This is a simulation for learning and product exploration. The current map is illustrative and not verified against present building conditions. The displayed routes are not certified evacuation instructions. In a real emergency, follow official emergency instructions, signage and authorized personnel.
