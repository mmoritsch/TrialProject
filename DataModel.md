Data Model
7.1 Park Polygon Entity

Attributes:

park_id (string, unique identifier)

name (string)

geometry (GeoJSON Polygon or MultiPolygon)

area (float, in hectares or acres)

ecological_score (float, 0–1 normalized)

amenities_count (integer)

amenities_density (float, optional, normalized)

accessibility_score (float, 0–1 normalized)

equity_index (float, 0–1 normalized)

custom_attributes (JSON object for extensibility)

7.2 User Weight Entity

Attributes:

user_id (string, optional, for saved sessions)

weight_area (float)

weight_ecology (float)

weight_amenities (float)

weight_accessibility (float)

weight_equity (float)

timestamp (datetime)

7.3 Computed Score Entity

Attributes:

park_id (string)

user_id (string, optional)

composite_score (float)

attribute_contributions (JSON object mapping attribute names to weighted contributions)

timestamp (datetime)

7.4 Legend / Color Scale Entity

Attributes:

min_score (float)

max_score (float)

color_ramp (array of color hex values)

midpoint (optional float for diverging scale)

7.5 Relationships

One-to-many between User Weight and Computed Score (each user weighting generates scores for all parks)

One-to-one between Park Polygon and Computed Score for a given user session

Legend / Color Scale derived dynamically from Computed Score dataset

7.6 Data Storage Considerations

Spatial data stored as GeoJSON or in a spatial database (e.g., PostGIS)

Attribute data normalized and joined with geometries for fast client-side calculation

User weights may be stored in browser session or backend depending on requirement for persistence

Computed scores can be calculated client-side for interactivity, or server-side for larger datasets

8. Data Assumptions and Constraints

Park boundaries and attributes are assumed to be pre-validated

Attribute definitions and units must remain stable or be versioned

Missing data handling must be defined (e.g., zero-fill, exclusion, or user warning)
