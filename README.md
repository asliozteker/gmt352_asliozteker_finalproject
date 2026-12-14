# Accessible Pedestrian Network and Sidewalk Barrier Management GIS for Amsterdam

**Course:** GMT 352 - Geographical Information Systems (Final Project)  
**Name/Surname:** Aslı Özteker  
**Institution:** Hacettepe University, Faculty of Engineering, Department of Geomatics Engineering  
**Instructor:** Dr. Berk Anbaroğlu  
**Study Area:** Amsterdam, Netherlands

---

## Completed Milestones (Week 1 and Week 2)

| Milestone | Due Date | Status | Scope |
| :--- | :--- | :--- | :--- |
| **Week 1** | 8 December | Completed | Active GitHub repository, problem definition, UN SDG 11.7.1 linkage, Scopus literature review, legal/ethical considerations, Requirements I |
| **Week 2** | 15 December | Completed | Mini-world, stakeholders and actors, use cases, Requirements II, ER diagram (5 entities), and 3 supporting UML diagrams |

### Repository Layout
```text
.
├── README.md
├── docs/
│   ├── w1_problem_sdg_legal_ethics.md
│   └── w2_requirements_and_design.md
└── diagrams/
    ├── er_diagram.png
    ├── use_case_diagram.png
    ├── state_machine_diagram.png
    └── sequence_diagram.png
```

---

## 1. Problem Definition and UN SDG Linkage

Sidewalks connect residents to public transport stops, schools, health centers, and parks. For wheelchair users, older adults, and persons with mobility or visual impairments, even a single missing curb ramp, severely damaged brick pavement, or sidewalk obstacle can interrupt an entire walking route. In Amsterdam, narrow historic streets, brick paving, tram corridors, and dense street furniture make maintaining accessible pedestrian infrastructure an ongoing geospatial problem.

Municipal field audits produce accurate ground records, but repeating manual inspections across an entire city is slow and costly. Crowdsourced street-view auditing platforms such as Project Sidewalk collect large volumes of geo-located barrier data rapidly, yet raw crowd labels contain false positives, visual occlusions, and subjective severity ratings. This project designs a geospatial engineering process that connects crowdsourced sidewalk accessibility observations (Project Sidewalk Amsterdam) with a structured municipal field verification and repair workflow inside a PostgreSQL/PostGIS database.

### UN Sustainable Development Goals and Indicator Linkage
- **Goal:** SDG 11 - Sustainable Cities and Communities.
- **Target 11.7:** Provide universal access to safe, inclusive, and accessible green and public spaces, particularly for persons with disabilities.
- **Primary Indicator:** SDG Indicator 11.7.1 - Average share of the built-up area of cities that is open space for public use for all, by sex, age and persons with disabilities. Under the UN-Habitat methodology, streets and pedestrian corridors are core components of public open space.
- **Secondary Supporting Indicator:** SDG Indicator 11.2.1 (convenient access to public transport for persons with disabilities), supported by evaluating sidewalk barriers around nearby public transit stops.

**Contribution to Measuring Indicator 11.7.1:** Using spatial operations (`ST_Length`, `ST_DWithin`), the designed database supports measuring (1) the proportion of audited street length free of unresolved severe barriers (`severity >= 4`), (2) neighborhood-level barrier density per kilometer, and (3) barrier-free pedestrian approaches around key public destinations (parks, transit stops, healthcare facilities, and schools).

---

## 2. Scopus Literature Integration

- **Selected Paper:** Saha, M., Saugstad, M., Maddali, H. T., Zeng, A., Holland, R., Bower, S., Dash, A., Chen, S., Li, A., Hara, K., & Froehlich, J. E. (2019). *Project Sidewalk: A Web-based Crowdsourcing Tool for Collecting Sidewalk Accessibility Data at Scale*. Proceedings of the 2019 CHI Conference on Human Factors in Computing Systems (CHI '19), ACM. DOI: `10.1145/3290605.3300292` (Indexed in Scopus).

**How the findings are utilized in the design:**
1. **Individual raw labeling accuracy (71.7%, SD = 13.0%) and false positives:** Volunteers sometimes confuse shadows, utility covers, or driveways with sidewalk barriers. Raw reports are therefore never sent directly to repair crews; the schema includes `validation_status` on `AccessibilityBarrier` and a municipal `FieldVerification` stage (with a `Rejected` state) in `MaintenanceTicket`.
2. **Majority voting improves reliability:** `AccessibilityBarrier` stores `agree_count` and `disagree_count` attributes so community consensus (`agree_count > disagree_count OR severity >= 4`) filters noise before field inspections are prioritized.
3. **Standardized taxonomy and 1-5 severity subjectivity:** `AccessibilityBarrier` adopts the five barrier categories (`CurbRamp`, `NoCurbRamp`, `Obstacle`, `SurfaceProblem`, `NoSidewalk`) and a 1-5 `severity` scale, while `MaintenanceTicket` adds an inspector-calibrated `priority_level` (`Low`, `Medium`, `High`, `Critical`) to compensate for subjective crowd ratings.

Full Week 1 analysis is available in [docs/w1_problem_sdg_legal_ethics.md](docs/w1_problem_sdg_legal_ethics.md).

---

## 3. Legal and Ethical Considerations

- **Legal Framework:** Grounded in the UN Convention on the Rights of Persons with Disabilities (UN CRPD, Article 9, ratified by the Netherlands), the European Accessibility Act (Directive (EU) 2019/882), and GDPR (Regulation (EU) 2016/679). Under GDPR Article 9 (special category health and disability data), the database stores no personal disability profiles, medical records, or citizen home addresses; `SystemUser` contains only pseudonymous identifiers and role labels. Open data reuse follows CC0 1.0 (Project Sidewalk) and ODbL (OpenStreetMap contributors).
- **Ethical Principles:**
  - *Safety and Reliability:* Unverified crowd observations are kept distinct from field-verified municipal records so disabled pedestrians are not guided onto impassable streets.
  - *Spatial Equity:* Tracking `audit_count` per street segment allows planners to identify under-audited peripheral neighborhoods and avoid biased maintenance spending.

---

## 4. Mini-World, Stakeholders, and Requirements (I and II)

- **Mini-World:** Represents Amsterdam's audited pedestrian street segments, nearby public destinations (transit stops, healthcare centers, schools, parks, libraries, groceries), geo-located sidewalk accessibility barriers, community validation votes, and municipal inspection/repair tickets. Real-time GPS turn-by-turn navigation, indoor mapping, and personal medical records are out of scope.
- **Stakeholders and Actors:**
  - **Citizen / Volunteer** *(Registered User)*: Submits barrier reports, votes on existing reports, and queries accessible streets and public destinations.
  - **Accessibility Advocate** *(Registered User)*: Participates in barrier auditing and exports public neighborhood SDG 11.7.1 summaries.
  - **Municipal Field Inspector**: Conducts on-site verification, rejects false positives, calibrates repair priority, and tracks `MaintenanceTicket` progress until resolved.
  - **Urban Planner / GIS Analyst**: Analyzes neighborhood barrier density, destination proximity gaps, and SDG Indicator 11.7.1 metrics.
  - **System Administrator**: Synchronizes open sidewalk and place layers and manages user roles.
- **Requirements Summary (I and II):** Spatial geometries stored in `EPSG:4326` (`LineString` and `Point`) with metric evaluation in `EPSG:28992` / `geography`, automatic bounds checking and nearest-street snapping, five-category barrier taxonomy with 1-5 severity constraints, majority-vote triage, strict ticket lifecycle states, spatial (`GIST`) and key (`B-Tree`) indexing, and GDPR-compliant pseudonymous user storage.

Full Week 2 specifications, use-case descriptions, and the data dictionary are documented in [docs/w2_requirements_and_design.md](docs/w2_requirements_and_design.md).

---

## 5. System Design Diagrams

### 5.1 Entity-Relationship (ER) Diagram
Five normalized core entities (`StreetSegment`, `PublicDestination`, `AccessibilityBarrier`, `SystemUser`, `MaintenanceTicket`) with primary keys, foreign keys, PostGIS geometry types, and Crow's Foot cardinalities.

![ER Diagram - Amsterdam Sidewalk Accessibility](diagrams/er_diagram.png)

### 5.2 Use-Case Diagram
Captures functional scope within the `Amsterdam Sidewalk Accessibility GIS` boundary, including actor generalization, use-case generalization, `<<Include>>`, and `<<Extend>>` with extension points.

![Use-Case Diagram - Amsterdam Sidewalk Accessibility](diagrams/use_case_diagram.png)

### 5.3 State-Machine Diagram
Models the `MaintenanceTicket` lifecycle from initial triage and field verification through the nested `InRepair` composite state (`CrewAssigned`, `WorkInProgress`, `PostRepairCheck`) to `Resolved` or `Rejected`.

![State-Machine Diagram - MaintenanceTicket Lifecycle](diagrams/state_machine_diagram.png)

### 5.4 Sequence Diagram
Illustrates the time-ordered interaction for the *Submit and Validate Sidewalk Barrier* use case, including input validation, spatial snapping in `:SpatialDB`, and conditional branching (`alt` fragment).

![Sequence Diagram - Submit and Validate Sidewalk Barrier](diagrams/sequence_diagram.png)
