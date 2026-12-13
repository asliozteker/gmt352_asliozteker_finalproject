# Week 2 - Mini-World, Stakeholders, Requirements II, ER Model, and UML Diagrams

**Course:** GMT 352 - Geographical Information Systems (Final Project)  
**Name/Surname:** Aslı Özteker  
**Institution:** Hacettepe University, Faculty of Engineering, Department of Geomatics Engineering  
**Instructor:** Dr. Berk Anbaroğlu  
**Study Area:** Amsterdam, Netherlands

---

## 1. Mini-World Definition

The mini-world of this system covers pedestrian sidewalk accessibility and barrier maintenance across Amsterdam, Netherlands. It models how physical sidewalk conditions affect everyday mobility for persons with disabilities and how crowdsourced street-level observations are converted into verified municipal maintenance actions and urban accessibility indicators.

### In-Scope
- **Pedestrian Street Network (`StreetSegment`):** Street segments across Amsterdam neighborhoods with `LineString` geometries, segment lengths, street classifications, elevation grades, and audit counts.
- **Public Destinations (`PublicDestination`):** Community facilities such as public transport stops, healthcare facilities, schools, parks, libraries, and grocery stores linked to their nearest street segments.
- **Sidewalk Accessibility Barriers (`AccessibilityBarrier`):** Geo-located point observations classified using the five Project Sidewalk categories (`CurbRamp`, `NoCurbRamp`, `Obstacle`, `SurfaceProblem`, `NoSidewalk`), 1-5 severity ratings, descriptive tags, and community validation votes (`agree_count`, `disagree_count`).
- **Users and Municipal Maintenance Workflow (`SystemUser`, `MaintenanceTicket`):** Role-based interactions covering barrier reporting, community validation, on-site municipal inspection, repair scheduling, post-repair verification, and neighborhood SDG 11.7.1 reporting.

### Out-of-Scope
- Real-time turn-by-turn GPS navigation and mobile routing engines.
- Indoor accessibility mapping of private residences or commercial interiors.
- Storage of personal medical profiles, individual disability records, or citizen home addresses (excluded for GDPR compliance).

---

## 2. Stakeholders and Actors

| Actor / Stakeholder | Role Type | How They Use the System | Main Value / Output |
| :--- | :--- | :--- | :--- |
| **Citizen / Volunteer** *(sub-actor of Registered User)* | Primary User | Submits new barrier reports with coordinates, barrier type, and 1-5 severity; votes (`agree` or `disagree`) on existing barriers; queries accessible streets and nearby public destinations. | Reliable information on barrier-free pedestrian approaches to transit, parks, and daily services; direct channel to report obstacles. |
| **Accessibility Advocate** *(sub-actor of Registered User)* | Stakeholder / User | Audits and validates reported barriers; exports neighborhood accessibility summaries and SDG 11.7.1 reports. | Evidence-based neighborhood metrics to highlight underserved districts and monitor municipal progress. |
| **Municipal Field Inspector** | Primary Municipal User | Reviews high-severity or disputed barrier records; conducts on-site verification; rejects false positives; opens and updates `MaintenanceTicket` priorities and repair statuses until closed. | Prioritized inspection queue filtered by crowd consensus, avoiding wasted field trips on false alarms. |
| **Urban Planner / GIS Analyst** | Analytical User | Evaluates neighborhood barrier density per kilometer, severe barrier proximity to public destinations, and barrier-free street ratios for SDG Indicator 11.7.1 reporting. | Spatial evidence for infrastructure budgeting, spatial equity review, and SDG reporting. |
| **System Administrator** | Technical Maintainer | Synchronizes open sidewalk and place datasets (Project Sidewalk / OpenStreetMap), checks geometry validity, and manages anonymized user roles. | Consistent spatial database compliant with CC0/ODbL licensing and GDPR. |

---

## 3. Core Use Cases

| ID | Use-Case Name | Primary Actor(s) | Summary of Workflow and Spatial Logic |
| :--- | :--- | :--- | :--- |
| **UC-01** | Submit New Barrier Report *(specializes Audit Sidewalk Barrier)* | Citizen / Volunteer | User submits `(lat, lon)`, `barrier_type`, and `severity (1-5)`. The system includes spatial bounds checking and snaps the point to the nearest `StreetSegment`. Optionally extends with photo and tag details. |
| **UC-02** | Vote on Existing Barrier *(specializes Audit Sidewalk Barrier)* | Citizen / Volunteer, Accessibility Advocate | User reviews a reported barrier and submits `agree` or `disagree`, updating consensus counters and `validation_status` based on the majority-voting findings in Saha et al. (2019). |
| **UC-03** | Query Accessible Streets and Public Destinations | Citizen / Volunteer | User queries nearby `PublicDestination` records (transit stops, health centers, schools, parks) and checks whether unresolved severe barriers (`severity >= 4`) exist within 150 m. |
| **UC-04** | Conduct Field Verification | Municipal Field Inspector | Inspector reviews a triaged `MaintenanceTicket` (includes `Manage Maintenance Ticket`), verifies the barrier on-site, calibrates `priority_level`, or marks it `Rejected` if it is a false positive. |
| **UC-05** | Update Repair Status | Municipal Field Inspector | Inspector updates ticket progression through `CrewAssigned`, `WorkInProgress`, `PostRepairCheck`, and `Resolved` (includes `Manage Maintenance Ticket`), logging `verified_at` and `resolved_at` timestamps. |
| **UC-06** | Analyze Neighborhood Accessibility | Urban Planner / GIS Analyst | Planner aggregates barrier counts, severity distributions, and barrier-free street lengths by `neighborhood_name`. Optionally extends to `Export SDG 11.7.1 Report`. |
| **UC-07** | Sync Sidewalk Data and Manage User Roles | System Administrator | Administrator imports or refreshes Amsterdam open geospatial layers, validates `EPSG:4326` geometries, and manages anonymized user roles. |

---

## 4. Requirements Ready - II (Detailed System and Spatial Requirements)

Expanding the Week 1 baseline, the refined Week 2 requirements specify concrete data, spatial, and behavioral rules:

### Functional Requirements
- **FR-01 (Spatial Network and Destination Management):** Store Amsterdam `StreetSegment` records as `GEOMETRY(LineString, 4326)` with metric lengths (`length_m`) and elevation grades (`grade_pct`), and `PublicDestination` records as `GEOMETRY(Point, 4326)` linked by foreign key to their nearest `street_id`.
- **FR-02 (Standardized Barrier Taxonomy):** Restrict `AccessibilityBarrier.barrier_type` to the five Project Sidewalk classes (`CurbRamp`, `NoCurbRamp`, `Obstacle`, `SurfaceProblem`, `NoSidewalk`) and constrain `severity` to integer values between 1 and 5.
- **FR-03 (Spatial Bounds Check and Street Snapping):** When a new barrier is submitted, verify that the coordinates lie within Amsterdam's geographic extent and associate the point with the nearest `StreetSegment`. Out-of-bounds or invalid inputs must return an error without modifying the database.
- **FR-04 (Majority-Vote Validation Tracking):** Store `agree_count` and `disagree_count` on every barrier and track `validation_status` (`Pending`, `CommunityVerified`, `Disputed`, `FieldConfirmed`, `Rejected`) to address the 71.7% raw individual accuracy reported by Saha et al. (2019).
- **FR-05 (Inspection Triage Rule):** Route barriers meeting `agree_count > disagree_count OR severity >= 4` to municipal `FieldVerification` through `MaintenanceTicket`.
- **FR-06 (Maintenance Lifecycle Enforcement):** Enforce valid `MaintenanceTicket` state transitions (`Open` -> `FieldVerification` -> `Rejected` or `InRepair` [`CrewAssigned` -> `WorkInProgress` -> `PostRepairCheck`] -> `Resolved`) and record `created_at`, `verified_at`, and `resolved_at`.
- **FR-07 (Destination Proximity Querying):** Support spatial buffer queries (`ST_DWithin`) to locate unresolved high-severity barriers within walking proximity of transit stops, health centers, schools, and parks.
- **FR-08 (SDG Indicator 11.7.1 Aggregation):** Compute neighborhood-level and city-level barrier-free street length ratios (`ST_Length`) and barrier densities per kilometer to support Indicator 11.7.1 reporting.

### Non-Functional Requirements
- **NFR-01 (GDPR Compliance):** Store no personal disability profiles, email addresses, or residential locations in `SystemUser`; all contributor identifiers remain pseudonymous.
- **NFR-02 (Coordinate Reference System and Metric Accuracy):** Store vector geometries in WGS 84 (`EPSG:4326`) for GeoJSON compatibility and cast to `geography` or project to `EPSG:28992` (Amersfoort / RD New) for metric distance and length computations.
- **NFR-03 (Spatial and Relational Indexing):** Index all spatial geometry columns (`GIST`) and foreign key columns (`B-Tree`) for responsive spatial joins and proximity queries.
- **NFR-04 (Referential and Domain Integrity):** Enforce primary keys, foreign keys, `NOT NULL` constraints, valid enumerations, and chronological timestamp checks (`resolved_at >= verified_at >= created_at`).
- **NFR-05 (Schema Normalization and Scalability):** Keep the schema normalized in 3NF across five core operational and spatial entities, storing administrative neighborhood names (`neighborhood_name`) as indexed attributes so neighborhood aggregations remain fast and clean without tiny static lookup tables.
- **NFR-06 (Open Data Attribution):** Include CC0 1.0 (Project Sidewalk) and ODbL (`OpenStreetMap contributors`) attribution in exported spatial summaries and SDG reports.

---

## 5. Entity-Relationship (ER) Diagram and Data Dictionary

![ER Diagram - Amsterdam Sidewalk Accessibility](../diagrams/er_diagram.png)

The conceptual database schema consists of **five core entities** normalized to 3NF:

| Entity | Primary Key | Foreign Key(s) | Geometry Type | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`StreetSegment`** | `street_id` | - | `LineString (4326)` | Audited pedestrian street segments in Amsterdam with OSM way ID, neighborhood name, street type, length (m), grade (%), and audit count. |
| **`PublicDestination`** | `destination_id` | `street_id` | `Point (4326)` | Key community destinations (transit stops, healthcare centers, schools, parks, libraries, groceries) linked to their nearest street segment. |
| **`AccessibilityBarrier`** | `barrier_id` | `street_id`, `reported_by` | `Point (4326)` | Geo-located sidewalk accessibility features and barriers with type, 1-5 severity, agree/disagree vote counts, validation status, tags, and timestamp. |
| **`SystemUser`** | `user_id` | - | None | Pseudonymous user accounts covering citizens/volunteers, accessibility advocates, municipal field inspectors, urban planners, and administrators. |
| **`MaintenanceTicket`** | `ticket_id` | `barrier_id`, `inspector_id` | None | Municipal verification and repair work orders linked to reported barriers, storing calibrated priority level, ticket status, field notes, and lifecycle timestamps. |

### Relationships and Cardinalities
1. `StreetSegment (1)` **contains** `(0..*) AccessibilityBarrier` - A street segment can have zero barriers (accessible) or many barriers; each barrier belongs to one street segment.
2. `StreetSegment (1)` **serves** `(0..*) PublicDestination` - A street segment can serve zero or many public destinations; each destination is linked to its nearest street segment.
3. `SystemUser (1)` **reports** `(0..*) AccessibilityBarrier` - A user may report zero or many barriers; each barrier record references one primary reporter.
4. `SystemUser (1)` **inspects** `(0..*) MaintenanceTicket` - A municipal field inspector may handle zero or many maintenance tickets; each ticket is assigned to one responsible inspector.
5. `AccessibilityBarrier (1)` **triggers** `(0..*) MaintenanceTicket` - A minor or unconfirmed barrier may have zero tickets, while a recurring defect can generate multiple tickets over time.

---

## 6. Supporting UML Design Diagrams

Three complementary UML diagrams were created to support the conceptual design from functional, behavioral, and interaction perspectives.

### 6.1 Use-Case Diagram

![Use-Case Diagram - Amsterdam Sidewalk Accessibility](../diagrams/use_case_diagram.png)

- **Purpose:** Defines functional requirements and actor responsibilities inside the `Amsterdam Sidewalk Accessibility GIS` system boundary.
- **UML Notation Used:** Actor generalization (`Citizen / Volunteer` and `Accessibility Advocate` generalize to `Registered User`), use-case generalization (`Submit New Barrier Report` and `Vote on Existing Barrier` generalize to `Audit Sidewalk Barrier`), mandatory `<<Include>>` relationships (`Validate Location & Nearest Street`, `Manage Maintenance Ticket`), and optional `<<Extend>>` relationships with explicit `extension points` (`Photo / Tag Details`, `Export SDG Report`).

### 6.2 State-Machine Diagram (`MaintenanceTicket` Lifecycle)

![State-Machine Diagram - MaintenanceTicket Lifecycle](../diagrams/state_machine_diagram.png)

- **Purpose:** Models the complete operational lifecycle of a `MaintenanceTicket`, ensuring crowdsourced barrier observations are verified before repair resources are allocated (based on Saha et al., 2019).
- **UML Notation Used:** Initial and final states, internal `entry /` and `exit /` actions, event triggers with guard conditions (`[agree > disagree OR severity >= 4]`, `[barrierNotFound]`, `[repairRequired]`, `[defectRemains]`, `[accessible == true]`), and a composite state (`InRepair`) containing the nested sub-states `CrewAssigned`, `WorkInProgress`, and `PostRepairCheck`.

### 6.3 Sequence Diagram (Submit and Validate Sidewalk Barrier)

![Sequence Diagram - Submit and Validate Sidewalk Barrier](../diagrams/sequence_diagram.png)

- **Purpose:** Shows the time-ordered interaction between the user, map interface, barrier service, spatial database, and ticket service during barrier submission and validation.
- **UML Notation Used:** Actor and object lifelines (`:WebMapUI`, `:BarrierService`, `:SpatialDB`, `:TicketService`), vertical activation bars, numbered synchronous and return messages (`1:` to `1.4:`), self-calls (`1.1: validateInput()`, `1.3.2: checkSeverityOrConsensus()`), and an `alt` combined fragment separating valid Amsterdam street matches from out-of-bounds or invalid inputs.
