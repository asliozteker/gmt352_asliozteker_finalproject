# Accessible Pedestrian Network and Sidewalk Barrier Management GIS for Amsterdam

**Course:** GMT 352 - Geographical Information Systems (Final Project)  
**Name/Surname:** Aslı Özteker  
**Institution:** Hacettepe University, Faculty of Engineering, Department of Geomatics Engineering  
**Instructor:** Dr. Berk Anbaroğlu  
**Study Area:** Amsterdam, Netherlands

---

## 1. Problem Definition and UN SDG Linkage

Sidewalks connect residents to public transport stops, schools, health centers, and parks. For wheelchair users, older adults, and persons with mobility or visual impairments, a missing curb ramp, severely uneven brick surface, or sidewalk obstacle can break the continuity of a pedestrian route. In Amsterdam, historic narrow streets, brick paving, tram corridors, and dense street furniture make maintaining accessible sidewalks a continuous geospatial challenge.

Traditional municipal field audits are reliable but expensive to repeat across an entire city, while crowdsourced street-view auditing platforms like Project Sidewalk gather large volumes of geo-located observations quickly but introduce labeling noise and subjective severity ratings. This project designs a geospatial engineering process that links crowdsourced sidewalk barrier data (Project Sidewalk Amsterdam) with municipal field verification and repair tracking in a PostgreSQL/PostGIS database.

### UN SDG and Indicator Linkage
- **Goal:** SDG 11 - Sustainable Cities and Communities.
- **Target 11.7:** Provide universal access to safe, inclusive, and accessible green and public spaces, particularly for persons with disabilities.
- **Primary Indicator:** SDG Indicator 11.7.1 - Average share of the built-up area of cities that is open space for public use for all, by sex, age and persons with disabilities (streets and pedestrian corridors are included in public open space under UN-Habitat methodology).
- **Secondary Indicator:** SDG Indicator 11.2.1 (convenient access to public transport for persons with disabilities), evaluated through barrier proximity around transit stops.

Using PostGIS spatial operations (`ST_Length`, `ST_DWithin`), the system supports Indicator 11.7.1 measurement by computing barrier-free street length ratios, neighborhood barrier densities per kilometer, and unobstructed pedestrian approaches around public destinations.

---

## 2. Scopus Literature Review

- **Selected Paper:** Saha, M., Saugstad, M., Maddali, H. T., Zeng, A., Holland, R., Bower, S., Dash, A., Chen, S., Li, A., Hara, K., & Froehlich, J. E. (2019). *Project Sidewalk: A Web-based Crowdsourcing Tool for Collecting Sidewalk Accessibility Data at Scale*. Proceedings of the 2019 CHI Conference on Human Factors in Computing Systems (CHI '19), ACM. DOI: `10.1145/3290605.3300292` (Scopus indexed).
- **Design Integration:** Because individual raw labeling accuracy averaged 71.7% (SD = 13.0%) with false positives and occlusions, raw reports are filtered via majority voting (`agree_count`, `disagree_count`) and mandatory municipal field verification (`MaintenanceTicket`). The database adopts the paper's five barrier categories and 1-5 severity scale while adding an inspector-calibrated `priority_level` to reduce user rating subjectivity.

---

## 3. Legal and Ethical Considerations

- **Legal:** Aligned with UN CRPD (Article 9), the European Accessibility Act (EU 2019/882), and GDPR (EU 2016/679). Under GDPR Article 9, no personal disability profiles, medical data, or home addresses are collected; users are stored pseudonymously. Open data reuse follows CC0 1.0 (Project Sidewalk) and ODbL (OpenStreetMap).
- **Ethical:** Separates unverified crowd reports from field-verified municipal records to avoid directing disabled pedestrians onto impassable routes, and tracks street `audit_count` to identify under-audited neighborhoods and avoid spatial bias.

---

## 4. Requirements Ready - I

Detailed initial functional requirements (`FR-01` to `FR-05`) and non-functional requirements (`NFR-01` to `NFR-04`) are documented in [docs/w1_problem_sdg_legal_ethics.md](docs/w1_problem_sdg_legal_ethics.md).
