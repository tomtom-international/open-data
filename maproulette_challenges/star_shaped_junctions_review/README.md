\# Star-Shaped Junctions Review



> \*\*Owner:\*\* canunen-tomtom | \*\*Status:\*\* Published | \*\*Last updated:\*\* 2026-12-01



\## Challenge at a glance



| | |

|---|---|

| \*\*Issue\*\* | Junctions where the carriageways of a dual carriageway meet at one shared node, forming a star or X |

| \*\*What we ask\*\* | Check each junction against imagery. Redraw it if it doesn't match the ground, or confirm it's correct |

| \*\*Data source\*\* | TomTom map data derived from OpenStreetMap (OSM). Each task points to an OSM node |

| \*\*Changeset hashtag\*\* | `#tomtom` |

| \*\*Challenges\*\* | See the \[release log](#release-log) |

| \*\*Main TomTom OSM documentation\*\* | \[Organised Editing/Activities/TomTom (OSM Wiki)](https://wiki.openstreetmap.org/wiki/Organised\_Editing/Activities/TomTom#Map\_Data\_Improvements) |



\## Why this challenge matters



On a dual carriageway, each direction of travel has its own one-way road, usually separated by a median. When both carriageways meet at a single shared node, the map shows a star where the real junction looks different. Routing engines can then allow turns and U-turns that aren't possible on the ground.



Each fix makes OSM more accurate and more usable for everyone who builds on it.



\## How the tasks were created



\- \*\*Source:\*\* TomTom map data derived from OSM. We flag nodes where the one-way carriageways of a dual carriageway (`dual\_carriageway=yes`) meet at a single point.

\- \*\*What we leave out:\*\* mini roundabouts, turning circles, carriageway crossovers (for example at road works) and triangle medians, which look like stars in the data but are mapped correctly.

\- \*\*How we check:\*\* while creating the challenge, we review the results and fix obvious errors in our detection. Where the data alone can't tell, we leave the task for mappers who know the area. Some tasks may already be fixed or correct as mapped. Use \*\*Already fixed\*\* or \*\*Not an issue\*\* for those.

\- \*\*Your edits:\*\* a task only points to a location. Please base your edit on imagery, street-level photos or your local knowledge.



<details>

<summary>Detection rules in brief</summary>



\- Four to eight one-way ways at the node are dual carriageways.

\- They pair into "sides": two ways of the same `highway` type, one in and one out, at most 40° apart.

\- Two sides face each other at 180° ± 30°, measured about 50 m from the node.

\- Other ways at the node, such as cross streets and paths, are allowed.

\- Star types: \*\*2-sided\*\* (one dual carriageway through one node), \*\*3-sided\*\* (a dual-carriageway side road joins a dual carriageway), \*\*4-sided\*\* (two dual carriageways cross).



</details>



\## What each fix looks like



Simplified schematics for right-hand traffic. For left-hand traffic, mirror them.



\*\*H-shaped junction.\*\* Each carriageway gets its own node, and the crossing road continues across the median.



!\[H-shaped junction: before and after](images/fix-h-junction.png)



\*\*#-shaped junction.\*\* Each carriageway meets the others at its own node.



!\[#-shaped junction: before and after](images/fix-hash-junction.png)



<details>

<summary>Other fix types</summary>



\*\*Separate one-way carriageways.\*\* No cross road at the node: the carriageways continue as separate one-way ways.



!\[Separate one-way carriageways: before and after](images/fix-separate-carriageways.png)



\*\*Realignment.\*\* Move the geometry to match the imagery, then split the junction node per carriageway.



!\[Realignment: before and after](images/fix-realignment.png)



\*\*Single carriageway.\*\* No physical median: merge the carriageways into one two-way road.



!\[Single carriageway: before and after](images/fix-single-carriageway.png)



\*\*Roundabout.\*\* Replace the node with a roundabout ring.



!\[Roundabout: before and after](images/fix-roundabout.png)



\*\*Redundant links.\*\* Remove extra links and adjust the lane tags.



!\[Redundant links removed: before and after](images/fix-remove-redundant-links.png)



</details>



\## Examples



TBA



\## Changeset comment



Use a short, descriptive comment, for example `Modified star-shaped junction`. Retain the default hashtags in the changeset comment, including `#tomtom`.



\## Release log



| Date | Country / region | Type | Tasks | MapRoulette challenge | Announcement |

|---|---|---|---|---|---|

| TBD | TBD | New | TBD | TBD | TBD |



\## Related documentation and contact



\- \[TomTom OSM Map Data Improvements (OSM Wiki)](https://wiki.openstreetmap.org/wiki/Organised\_Editing/Activities/TomTom#Map\_Data\_Improvements)

\- \[TomTom organised editing activities and other challenges (GitHub)](https://github.com/tomtom-international/open-data/issues)

\- OSM Wiki: \[Dual carriageway](https://wiki.openstreetmap.org/wiki/Dual\_carriageway), \[Junctions: dual carriageway intersections](https://wiki.openstreetmap.org/wiki/Junctions#Dual\_carriageway\_intersections)

\- Questions or feedback: a comment on the MapRoulette challenge, local community forums, or \[OSM@tomtom.com](mailto:OSM@tomtom.com)



