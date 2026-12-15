# Week 1 - Problem Definition, UN SDG Linkage, Literature Review, Legal/Ethical Aspects, and Requirements I

**Course:** GMT 352 - Geographical Information Systems (Final Project)  
**Name/Surname:** Aslı Özteker  
**Institution:** Hacettepe University, Faculty of Engineering, Department of Geomatics Engineering  
**Instructor:** Dr. Berk Anbaroğlu  
**Study Area:** Amsterdam, Netherlands

---

## 1. Problem Definition

Sidewalks form the basic pedestrian network connecting residents to public transport stops, schools, health facilities, parks, and daily services. For persons with disabilities, older adults, and wheelchair users, even a single missing curb ramp, severely damaged brick pavement, or blocked walkway can make a street segment unusable.

In Amsterdam, narrow historic streets, brick paving, tram lines, parked bicycles, and street furniture create frequent physical accessibility problems. Municipal field inspections provide reliable ground truth, but manual citywide surveys are slow and expensive to keep current. On the other hand, crowdsourced auditing platforms such as Project Sidewalk collect thousands of geo-located barrier observations at low cost, yet raw crowd data contains false positives, visual occlusions, and subjective severity ratings. Because of these limitations, unverified crowd reports cannot be sent directly to repair crews.

This project designs a geospatial engineering workflow that connects crowdsourced sidewalk accessibility data (based on Project Sidewalk Amsterdam) with a structured municipal verification and maintenance process inside a spatial database. The system tracks street segments, public destinations, reported barriers, community validation votes, and maintenance tickets to support both routine repair prioritization and neighborhood-level accessibility evaluation.

---

## 2. UN Sustainable Development Goals (UN SDG) and Indicator Linkage

### Primary Goal and Indicator
- **Goal:** SDG 11 - Make cities and human settlements inclusive, safe, resilient and sustainable.
- **Target 11.7:** By 2030, provide universal access to safe, inclusive and accessible green and public spaces, in particular for women and children, older persons and persons with disabilities.
- **Primary Indicator:** SDG Indicator 11.7.1 - Average share of the built-up area of cities that is open space for public use for all, by sex, age and persons with disabilities.

Under the UN-Habitat methodology for Indicator 11.7.1, public open space includes both open public areas (parks, squares, and plazas) and land allocated to streets and pedestrian corridors. Measuring street area alone does not show whether pedestrians with disabilities can actually use those spaces. Physical passability and barrier conditions along pedestrian corridors must also be evaluated.

### Secondary Supporting Indicator
- **Indicator 11.2.1:** Proportion of population that has convenient access to public transport, by sex, age and persons with disabilities. Since the database links sidewalk barriers to nearby public destinations, including public transit stops, spatial proximity analysis can identify whether walking approaches around stops are barrier-free.

### Contribution to Measuring SDG Indicator 11.7.1
The designed GIS database supports quantitative, repeatable metrics for Indicator 11.7.1:
1. **Barrier-Free Street Share:** Calculates the percentage of audited street length (`ST_Length`) in Amsterdam and in each neighborhood that has no unresolved high-severity barriers (`severity >= 4`).
2. **Barrier Density per Kilometer:** Aggregates verified barriers (`NoCurbRamp`, `Obstacle`, `SurfaceProblem`, `NoSidewalk`) per kilometer of audited street network to highlight neighborhoods with the highest accessibility deficits.
3. **Accessible Approaches Around Public Destinations:** Uses spatial buffer analysis (`ST_DWithin`, e.g. 150 m) around parks, transit stops, healthcare centers, and schools to measure how many public destinations have unobstructed nearby sidewalks.
4. **Remediation Tracking:** Tracks how resolved maintenance tickets reduce high-severity barriers over time, giving urban planners measurable progress records for SDG reporting.

---

## 3. Scopus Literature Review and Design Integration

### Selected Scopus-Indexed Paper
- **Title:** Project Sidewalk: A Web-based Crowdsourcing Tool for Collecting Sidewalk Accessibility Data at Scale
- **Authors:** Manaswi Saha, Michael Saugstad, Hanuma Teja Maddali, Aileen Zeng, Ryan Holland, Steven Bower, Aditya Dash, Sage Chen, Anthony Li, Kotaro Hara, and Jon E. Froehlich
- **Venue:** Proceedings of the 2019 CHI Conference on Human Factors in Computing Systems (CHI '19), ACM, 2019 (Indexed in Scopus)
- **Scopus Link:** [View on Scopus (DOI: 10.1145/3290605.3300292)](https://www.scopus.com/results/results.uri?s=DOI%2810.1145%2F3290605.3300292%29)
- **DOI:** [https://doi.org/10.1145/3290605.3300292](https://doi.org/10.1145/3290605.3300292)

### Summary of the Paper
Saha et al. (2019) developed and evaluated Project Sidewalk, a web-based crowdsourcing platform that allows volunteers and crowdworkers to inspect city sidewalks remotely through street-level imagery. The platform defines five primary label categories (`CurbRamp`, `NoCurbRamp`, `Obstacle`, `SurfaceProblem`, and `NoSidewalk`) together with a 1-5 severity rating scale. In a large-scale deployment evaluation, the authors examined individual labeling accuracy, common causes of labeling errors, and the effect of majority voting on overall data quality.

### How the Paper's Findings Are Used in Our Design

| Empirical Finding (Saha et al., 2019) | Integration into System and Database Design |
| :--- | :--- |
| Individual raw labeling accuracy averaged 71.7% (SD = 13.0%), with false positives (such as shadows or utility covers mistaken for surface problems, or driveways mistaken for curb ramps) and false negatives from occlusions (parked cars or trees). | Raw citizen reports are not dispatched directly to repair crews. The database includes a `validation_status` field on `AccessibilityBarrier` and a mandatory `FieldVerification` stage (with a `Rejected` end state) in `MaintenanceTicket` to filter false positives. |
| Combining multiple independent judgments through majority voting substantially improved labeling reliability toward map-ready quality. | `AccessibilityBarrier` explicitly stores `agree_count` and `disagree_count` values. Triage rules (`agree_count > disagree_count OR severity >= 4`) prioritize community-supported barriers while flagging disputed items for verification. |
| The five standardized barrier categories and 1-5 severity scale capture passability well, but individual severity ratings vary subjectively across users. | `AccessibilityBarrier` enforces the exact five-category `barrier_type` taxonomy and a 1-5 `severity` constraint. To reduce subjectivity in repair scheduling, `MaintenanceTicket` introduces an inspector-calibrated `priority_level` (`Low`, `Medium`, `High`, `Critical`). |
| Paid crowdworkers and volunteers achieved comparable raw accuracy (~70%) when supported by structured auditing rules. | `SystemUser` stores anonymized user roles and a `reputation_score` attribute so administrators and planners can monitor contribution quality without holding personal identity data. |

---

## 4. Legal and Ethical Considerations

### Legal Framework
1. **Disability Rights and Accessibility Regulations:**
   - **UN Convention on the Rights of Persons with Disabilities (UN CRPD):** Ratified by the Netherlands in 2016. Article 9 requires public authorities to ensure equal access to the physical environment, public spaces, and transportation.
   - **European Accessibility Act (Directive (EU) 2019/882) and Dutch Municipal Guidelines:** Establish accessibility obligations for public infrastructure and public-facing digital services.
2. **Data Protection and Privacy (GDPR - Regulation (EU) 2016/679):**
   - Because Amsterdam is within the European Union, data handling must comply with the General Data Protection Regulation (GDPR).
   - **Special Category Data (Article 9):** Personal health and disability status are protected sensitive data. The system does not store any personal medical profiles, disability diagnoses, home addresses, or continuous GPS trajectories. `SystemUser` stores only pseudonymous usernames and functional role labels.
   - **Street Photo Privacy:** Any optional photo evidence uploaded by users must obscure recognizable faces and vehicle license plates before publication.
3. **Open Data Licensing:**
   - Project Sidewalk open datasets are published under the **CC0 1.0 Universal** public domain dedication, allowing open reuse with academic attribution to Saha et al. (2019).
   - Street network and public place geometries originating from OpenStreetMap follow the **Open Database License (ODbL)**, which requires attribution (`OpenStreetMap contributors`).

### Ethical Considerations
1. **User Safety and Reliability:** Presenting unverified or outdated accessibility records as confirmed facts can direct wheelchair users onto impassable or unsafe streets. Separating `Pending`, `CommunityVerified`, `FieldConfirmed`, and `Rejected` statuses and tracking timestamps (`reported_at`, `verified_at`, `resolved_at`) keeps data reliability visible to users.
2. **Spatial Equity and Crowdsourcing Bias:** Volunteer auditing often concentrates in central or high-traffic districts while leaving peripheral neighborhoods under-audited. Recording `audit_count` per street segment allows urban planners to detect coverage gaps and avoid unequal maintenance allocation.
3. **Public Transparency:** Aggregated neighborhood accessibility metrics and SDG 11.7.1 summaries are structured so citizens and accessibility advocacy groups can review repair progress openly.

---

## 5. Requirements Ready - I (Initial Baseline Requirements)

### Initial Functional Requirements
- **FR-01 (Spatial Storage):** The system shall store geo-referenced street segments (`LineString`), accessibility barriers (`Point`), and public destinations (`Point`) for Amsterdam in WGS 84 (`EPSG:4326`).
- **FR-02 (Barrier Reporting and Validation):** Registered users shall be able to submit new barriers using the five Project Sidewalk categories and a 1-5 severity rating, and vote (`agree` or `disagree`) on existing barrier records.
- **FR-03 (Spatial Validation):** Every submitted barrier shall be checked against Amsterdam boundaries and linked to its nearest street segment.
- **FR-04 (Field Verification and Maintenance):** Municipal field inspectors shall be able to verify reported barriers on-site, reject false positives, assign calibrated priority levels, and update maintenance tickets until resolved.
- **FR-05 (Accessibility and SDG Reporting):** Urban planners shall be able to evaluate neighborhood barrier density, severe barriers near public destinations, and street-level metrics for SDG Indicator 11.7.1.

### Initial Non-Functional Requirements
- **NFR-01 (Privacy by Design):** No personal health, disability, or home address fields shall be stored in the database (GDPR compliance).
- **NFR-02 (Data Traceability):** Every barrier and ticket record shall keep validation counts and timestamps to separate crowdsourced observations from field-verified municipal records.
- **NFR-03 (Open Geospatial Interoperability):** Spatial tables shall follow OGC Simple Features standards (PostgreSQL/PostGIS, GeoJSON, CSV) for compatibility with Project Sidewalk and QGIS.
- **NFR-04 (Maintainability and Scalability):** The schema shall be normalized and indexed to support city-scale pedestrian networks and ongoing municipal updates.
