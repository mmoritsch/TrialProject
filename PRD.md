# Product Requirements Document (PRD)

## 1. Overview

### 1.1 Product Name (Working Title)

Interactive Park Prioritization Map

### 1.2 Purpose

The product is an interactive, web-based map that visualizes park polygons using color-coding driven by user-defined importance weights. Users input numeric values representing how important different park attributes are to them (e.g., size, ecological value, amenities, accessibility), and the map dynamically updates to reflect a composite score for each park. The goal is to support exploration, comparison, and decision-making rather than definitive ranking.

### 1.3 Target Users

* Urban planners and park managers
* Conservation and land-use professionals
* Community advocates and nonprofit organizations
* Researchers and analysts
* Informed members of the public interested in park prioritization

### 1.4 Key User Value

* Enables transparent, user-driven prioritization of parks
* Makes tradeoffs between park attributes explicit
* Provides immediate visual feedback via map color changes
* Lowers the barrier to exploratory spatial analysis

---

## 2. Problem Statement

Park value is multi-dimensional and subjective. Existing maps typically show single attributes (e.g., acreage, designation) or fixed composite indices that obscure underlying assumptions. Users lack tools to easily express their own priorities and see how those priorities affect spatial patterns across parks.

This product addresses that gap by allowing users to define their own weighting scheme and instantly visualize the resulting prioritization.

---

## 3. Goals and Non-Goals

### 3.1 Goals

* Allow users to input numeric weights for multiple park attributes
* Compute a composite score for each park polygon in real time or near–real time
* Display parks on a map using a clear, interpretable color scale
* Ensure the methodology is understandable and transparent to users

### 3.2 Non-Goals

* Providing an authoritative or normative ranking of parks
* Supporting parcel-level editing or data creation
* Performing advanced statistical or predictive modeling
* Replacing professional planning or regulatory tools

---

## 4. Functional Requirements

### 4.1 Map Display

* Display polygon features representing parks
* Base map options (e.g., light, dark, satellite) are optional but recommended
* Polygons must be clearly visible and selectable
* Map should support pan and zoom

### 4.2 Park Attributes

Each park polygon will have a predefined set of attributes, for example:

* Area (e.g., hectares or acres)
* Ecological or habitat value score
* Number or density of amenities
* Accessibility (e.g., proximity to population, transit)
* Equity or service-gap indicator

Attributes may be:

* Pre-normalized (0–1 or 0–100), or
* Normalized client-side prior to scoring

### 4.3 User Input: Importance Weights

* Users can enter numeric weights for each attribute
* Inputs may be sliders, numeric text fields, or both
* Weight ranges should be clearly defined (e.g., 0–10 or 0–100)
* Default weights must be provided
* Input validation is required (e.g., no NaNs, reasonable bounds)

Optional enhancements:

* Locking total weight to a fixed sum (e.g., 100)
* Preset weighting profiles (e.g., “Ecology-focused,” “Access-focused”)

### 4.4 Scoring Logic

* For each park, compute a composite score:

  Composite Score = Σ (normalized attribute value × user-defined weight)

* Scores should update whenever user inputs change

* The scoring formula must be documented and visible to users (e.g., via tooltip or info panel)

### 4.5 Color Mapping

* Map composite scores to a color scale
* Color scale options may include:

  * Sequential (low to high)
  * Diverging (if a meaningful midpoint exists)
* Color ramps must be colorblind-friendly
* Legend must update dynamically to reflect the current scoring range

### 4.6 Interactivity

* Hover or click on a park polygon to show:

  * Park name
  * Raw attribute values
  * Composite score
  * Contribution of each attribute (optional but recommended)

---

## 5. User Experience Requirements

### 5.1 Layout

* Map occupies the majority of the screen
* Controls panel for weights is clearly separated from the map
* Legend is visible without obstructing map content

### 5.2 Usability

* Users should understand how to use the tool without external documentation
* Changes to weights should result in immediate or near-immediate map updates
* Tooltips or inline help should explain attributes and scoring

### 5.3 Accessibility

* Comply with WCAG 2.1 AA where feasible
* Ensure sufficient color contrast
* Support keyboard navigation for controls

---

## 6. Technical Requirements

### 6.1 Frontend

* Web-based, modern browser support
* Use Next.js as the frontend framework
* Mapping library (e.g., Mapbox GL JS, Leaflet, OpenLayers) integrated within Next.js
* Reactive UI components for sliders, inputs, and map interactions

### 6.2 Data Handling

* Park polygons and attributes loaded from static files or API
* Attribute normalization performed consistently
* Client-side computation preferred for responsiveness, unless dataset size requires server-side processing

### 6.3 Performance

* Initial map load under acceptable web performance thresholds
* Weight changes should update visualization within ~200 ms for typical datasets

### 6.4 Scalability

* Should handle hundreds to a few thousand polygons without degradation
* Architecture should allow adding new attributes in the future

---

## 7. Data Assumptions and Constraints

* Park boundaries and attributes are assumed to be pre-validated
* Attribute definitions and units must remain stable or be versioned
* Missing data handling must be defined (e.g., zero-fill, exclusion, or user warning)

---

## 8. Risks and Mitigations

| Risk                                         | Impact | Mitigation                                              |
| -------------------------------------------- | ------ | ------------------------------------------------------- |
| Users misinterpret scores as objective truth | High   | Prominent disclaimers and methodology explanation       |
| Poor color choices obscure differences       | Medium | Use tested, accessible color ramps                      |
| Attribute correlations distort results       | Medium | Document limitations; allow users to inspect components |
| Performance issues with large datasets       | Medium | Simplify geometries; consider server-side tiling        |

---

## 9. Success Metrics

* Users can successfully adjust weights and see map updates without assistance
* Time to first meaningful interaction < 2 minutes
* Positive qualitative feedback on clarity and transparency
* Repeat usage by target professional users

---

## 10. Future Enhancements (Out of Scope for v1)

* Saving and sharing weighting configurations
* Exporting maps or ranked lists
* Comparing multiple weighting scenarios side-by-side
* Time-series or scenario-based attributes
* Integration with external planning or GIS tools
