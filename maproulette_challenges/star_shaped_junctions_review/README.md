# Star-Shaped Junctions Review

> **Owner:** canunen-tomtom | **Status:** Published | **Last updated:** 2026-12-16

## Challenge at a glance

| | |
|---|---|
| **Issue** | Junctions where the carriageways of a dual carriageway meet at one shared node, forming a star or X |
| **What we ask** | Check each junction against imagery. Redraw it if it doesn't match the ground, or confirm it's correct |
| **Data source** | TomTom map data derived from OpenStreetMap (OSM). Each task points to an OSM node |
| **Changeset hashtag** | `#tomtom` |
| **Challenges** | See the [release log](#release-log) |
| **Main TomTom OSM documentation** | [Organised Editing/Activities/TomTom (OSM Wiki)](https://wiki.openstreetmap.org/wiki/Organised_Editing/Activities/TomTom#Map_Data_Improvements) |

## Why this challenge matters

On a dual carriageway, each direction of travel has its own one-way road, usually separated by a median. When both carriageways meet at a single shared node, the map shows a star where the real junction looks different. Routing engines can then allow turns and U-turns that aren't possible on the ground.

Each fix makes OSM more accurate and more usable for everyone who builds on it.

## How the tasks were created

- **Source:** TomTom map data derived from OSM. We flag nodes where the one-way carriageways of a dual carriageway (`dual_carriageway=yes`) meet at a single point.
- **What we leave out:** mini roundabouts, turning circles, carriageway crossovers (for example at road works), triangle medians, pencil tips and single-point urban interchanges. They can look like stars in the data but are valid ways to map a junction. See [Valid cases: keep them as mapped](#valid-cases-keep-them-as-mapped).
- **How we check:** while creating the challenge, we review the results and fix obvious errors in our detection. Where the data alone can't tell, we leave the task for mappers who know the area. Some tasks may already be fixed or correct as mapped. Use **Already fixed** or **Not an issue** for those, and leave valid junctions as they are.
- **Your edits:** a task only points to a location. Please base your edit on imagery, street-level photos or your local knowledge.

<details>
<summary>Detection rules in brief</summary>

- Four to eight one-way ways at the node are tagged `dual_carriageway=yes`.
- They pair into "sides": two ways of the same `highway` type, one in and one out, at most 40° apart.
- Two sides face each other at 180° ± 30°, measured about 50 m from the node.
- Other ways at the node, such as cross streets and paths, are allowed.
- Pencil tips and single-point urban interchanges are excluded from the tasks.
- Star types: **2-sided** (one dual carriageway through one node), **3-sided** (a dual-carriageway side road joins a dual carriageway), **4-sided** (two dual carriageways cross).

</details>

## What each fix looks like

Simplified schematics for right-hand traffic. For left-hand traffic, mirror them.

**H-shaped junction.** Each carriageway gets its own node, and the crossing road continues across the median.

![H-shaped junction: before and after](images/fix-h-junction.png)

**#-shaped junction.** Each carriageway meets the others at its own node.

![#-shaped junction: before and after](images/fix-hash-junction.png)

<details>
<summary>Other fix types</summary>

**Separate one-way carriageways.** No cross road at the node: the carriageways continue as separate one-way ways.

![Separate one-way carriageways: before and after](images/fix-separate-carriageways.png)

**Realignment.** Move the geometry to match the imagery, then split the junction node per carriageway.

![Realignment: before and after](images/fix-realignment.png)

**Single carriageway.** No physical median: merge the carriageways into one two-way road.

![Single carriageway: before and after](images/fix-single-carriageway.png)

**Roundabout.** Replace the node with a roundabout ring.

![Roundabout: before and after](images/fix-roundabout.png)

**Redundant links.** Remove extra links and adjust the lane tags.

![Redundant links removed: before and after](images/fix-remove-redundant-links.png)

</details>

## Valid cases: keep them as mapped

Some junctions look like a star at first glance but are valid. We exclude them from the tasks. If you come across one anyway, **keep it as it is and don't change its layout.** Select **Not an issue**.

**Pencil tip.** Where a divided road meets a cross street, the two carriageways can come together in a tapered point, and the road is undivided on the other side. Mappers use this as a recognized way to map such a junction. It's valid when the tip ends at the cross street. A tip that extends past the junction isn't suggested, because it maps carriageways that don't exist. It isn't a strict rule, but if you come across an extended tip, please change it to the recognized form, with the tip ending at the cross street. [Community discussion](https://community.openstreetmap.org/t/pencil-tip-intersections/1512).

![Pencil tip: valid when it ends at the cross street, not suggested when extended past it](images/valid-pencil-tip.png)

**Single-point urban interchange (SPUI).** The ramps of a freeway meet the cross street at one signalized intersection, instead of at two separate ones as on a diamond interchange. There's no ideal way to model a SPUI, and a popular method puts an X inside the divided intersection. See [Single-point urban interchange (Wikipedia)](https://en.wikipedia.org/wiki/Single-point_urban_interchange) and [Complex junctions (OSM Wiki, United States tags)](https://wiki.openstreetmap.org/wiki/United_States/Tags#Complex_junctions).

![Single-point urban interchange: looks like a star, valid as mapped](images/valid-spui.png)

If you're unsure whether a junction is one of these, leave the task or skip it.

## Examples

TBA

## Changeset comment

Use a short, descriptive comment, for example `Modified star-shaped junction`. Retain the default hashtags in the changeset comment, including `#tomtom`.

## Release log

| Date | Country / region | Type | Tasks | MapRoulette challenge | Announcement |
|---|---|---|---|---|---|
| TBD | TBD | New | TBD | TBD | TBD |

## Related documentation and contact

- [TomTom OSM Map Data Improvements (OSM Wiki)](https://wiki.openstreetmap.org/wiki/Organised_Editing/Activities/TomTom#Map_Data_Improvements)
- [TomTom organised editing activities and other challenges (GitHub)](https://github.com/tomtom-international/open-data/issues)
- [Community review of this challenge (OSM Community Forum)](https://community.openstreetmap.org/t/tomtom-maproulette-challenges-december-2026-community-review/151454)
- OSM Wiki: [Dual carriageway](https://wiki.openstreetmap.org/wiki/Dual_carriageway), [Junctions: dual carriageway intersections](https://wiki.openstreetmap.org/wiki/Junctions#Dual_carriageway_intersections)
- Questions or feedback: a comment on the MapRoulette challenge, local community forums, or [OSM@tomtom.com](mailto:OSM@tomtom.com)
