Playing Deep Sky revolves around various reports. For example, when viewing a [[Planet]] page, player is presented with information that has been gathered over time and aggregated to form a report. Various information has date information attached to them, indicating when the information was last updated.

It is possible (and very likely even, depending on the viewed thing) that information isn't up to date, correct or complete. For example, when a new star is dicovered, initially only name and location is known. As time progresses and more observations are done, luminosity class and spectral types are eventually revealed.

# Database

Each entity being reported has own database table for reports. For example `Planet` table holds data about planets and `PlanetReport` table holds reports of planets. Each report is linked to `Faction` table, indicating which faction has access to the report.

Data that may be missing is represented with `Maybe`, so in `Planet` gravity is represented as `gravity Double` and in `PlanetReport` as `gravity Double Maybe`.

# Report creation

Collated report (report that aggregates one or more incomplete reports) has to have several type class instances. `ReportTransform` is used to transform content of single database row into a collated report (`PlanetReport`to `CollatedPlanetReport`). Combining two reports about same entity is monoidal operation, so `Semigroup` and `Monoid` instances are needed for the collated report. In order to be able to process list of reports concerning several entities (for example, all planets of a star system), `Grouped` instance is used. Reports are sent to client as JSON, which requires `ToJSON` instance.