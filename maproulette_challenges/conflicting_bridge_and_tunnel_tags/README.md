# Conflicting Bridge and Tunnel Tags

> **Owner:** canunen-tomtom | **Status:** Published | **Last updated:** 2026-12-01

## Challenge at a glance

| | |
|---|---|
| **Issue** | Crossings where both the upper way is tagged as a bridge and the lower way is tagged as a tunnel |
| **What we ask** | Check each crossing against imagery. Keep the structure that is real and remove the conflicting tag from the other way. If the lower way is only covered, not a tunnel, remove the tunnel tag and consider `covered=yes`. Or confirm the crossing is correct |
| **Data source** | OpenStreetMap (OSM) data analyzed by TomTom. Each task points to an OSM location |
| **Changeset hashtag** | `#tomtom` |
| **Challenges** | See the [release log](#release-log) |
| **Main TomTom OSM documentation** | [Organised Editing/Activities/TomTom (OSM Wiki)](https://wiki.openstreetmap.org/wiki/Organised_Editing/Activities/TomTom#Map_Data_Improvements) |

## Why this challenge matters

At a grade-separated crossing, OSM expects only one structure to be tagged: the tunnel on the lower way, or the bridge on the upper way, but not both ([Key:tunnel](https://wiki.openstreetmap.org/wiki/Key:tunnel)). When both are tagged, the data contradicts itself, may not match the real crossing, and can confuse routing and navigation.

Each fix makes OSM more consistent and more usable for everyone who builds on it.

## How the tasks were created

- **Source:** we analyzed OSM data to find short tunnels that cross a bridge in the same place. Each task marks one such crossing.
- **Which tag is wrong:** we don't assume it. Sometimes the bridge is real, sometimes the tunnel is, so each case needs a look at the ground.
- **How we check:** while creating the challenge, we review the results and fix obvious errors in our detection. Where the data alone can't tell, we leave the task for mappers who know the area. Some tasks may already be fixed or correct as mapped. Use **Already fixed** or **Not an issue** for those.
- **Your edits:** a task only points to a location. Please base your edit on imagery, street-level photos or your local knowledge.

<details>
<summary>Detection rules in brief</summary>

- A tunnel way shorter than 50 m crosses one or more bridge ways.
- One task represents one tunnel way, even if it crosses several bridges.
- Both ways carry a structure tag (`tunnel=*` and `bridge=*`) at the same crossing.

</details>

## What each fix looks like

Keep the structure that is real and remove the other tag together with its layer value. If the lower way is only covered and not enclosed like a tunnel, remove the tunnel tag and consider `covered=yes` instead.

**Tunnel is correct.** The lower way is long and runs through earth. Remove the bridge tag and its layer value (usually `layer=1`) from the upper way.

![Tunnel is correct: remove the bridge tag](images/fix-remove-bridge-tag.svg)

**Bridge is correct.** The lower way is short and the upper way rests on pillars, beams or abutments. Remove the tunnel tag and its layer value (usually `layer=-1`) from the lower way.

![Bridge is correct: remove the tunnel tag](images/fix-remove-tunnel-tag.svg)

**Covered, not a tunnel.** The lower way only passes beneath the upper way and is open on at least one side, so it isn't enclosed like a tunnel. Remove the tunnel tag and consider [`covered=yes`](https://wiki.openstreetmap.org/wiki/Tag:covered%3Dyes) instead (see also [Key:covered](https://wiki.openstreetmap.org/wiki/Key:covered)).

![Covered, not a tunnel: remove the tunnel tag](images/fix-covered-not-tunnel.svg)

Also make sure the remaining bridge or tunnel covers only the part of the road that is actually on the structure. Split the way where the structure starts and ends if needed.

## Examples

TBA

## Changeset comment

Use a short, descriptive comment that says which tag you removed, for example `Removed conflicting bridge tag` or `Removed conflicting tunnel tag`. Retain the default hashtags in the changeset comment, including `#tomtom`.

## Release log

| Date | Country / region | Type | Tasks | MapRoulette challenge | Announcement |
|---|---|---|---|---|---|
| TBD | TBD | New | TBD | TBD | TBD |

## Related documentation and contact

- [TomTom OSM Map Data Improvements (OSM Wiki)](https://wiki.openstreetmap.org/wiki/Organised_Editing/Activities/TomTom#Map_Data_Improvements)
- [TomTom organised editing activities and other challenges (GitHub)](https://github.com/tomtom-international/open-data/issues)
- OSM Wiki: [Key:tunnel](https://wiki.openstreetmap.org/wiki/Key:tunnel), [Key:bridge](https://wiki.openstreetmap.org/wiki/Key:bridge), [Key:layer](https://wiki.openstreetmap.org/wiki/Key:layer), [Key:covered](https://wiki.openstreetmap.org/wiki/Key:covered)
- Questions or feedback: a comment on the MapRoulette challenge, local community forums, or [OSM@tomtom.com](mailto:OSM@tomtom.com)
