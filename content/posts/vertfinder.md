---
title: "Vertfinder: Finding runnable climbs in OpenStreetMap data"
date: 2026-11-24T19:10:47Z
draft: true
description: "How Vertfinder turns OpenStreetMap ways and Viewfinder Panoramas elevation data into a searchable map of runnable climbs: way chaining, steep-core selection, Strava's GAP model and place names."
---

**TL;DR**

- [Vertfinder](https://www.vertfinder.run) is a map of runnable climbs you can filter by gradient, distance and estimated ascent time.
- Climbs come from [OpenStreetMap](https://www.openstreetmap.org/about) ways, with elevation from [Viewfinder Panoramas](https://viewfinderpanoramas.org/dem1d.html).
- Connected ways are chained, sampled against the elevation model, and trimmed to their steep core.
- The pipeline is open source: [vertfinder-pipeline](https://github.com/james-o-johnstone/vertfinder-pipeline).

## The problem

Whilst reading "Run Faster from the 5K to the Marathon" by Brad Hudson and Matt Fitzgerald, a problem struck me. One workout they recommend year-round is 8–10-second hill sprints on a 6–8% grade. How do you find the perfect nearby hill for hill sprints? I used online mapping tools and manually calculated the gradient of various hills near me.

Another book I was reading, "Training for the Uphill Athlete" by Steve House, Scott Johnston and Kílian Jornet, suggests 10-minute hill repeats at a runnable 8% grade. How can I find a nearby hill long enough to run up for 10 minutes at a given pace? Using online mapping tools again, I looked for hills in the area, estimated the pace I would run at, and tried to find one I could run up for the required time.

What I wanted was a way to view all the nearby hills on a map, with the ability to filter by gradient, distance and ascent time.

## Why not just buy a treadmill?

I started working on this on and off towards the start of the year, leaning heavily on LLMs to help me research and plan. The total I spent on LLMs is far less than the price of a treadmill.

## Data

Thanks to projects like [OSM](https://www.openstreetmap.org/about), it is incredibly easy to build software that requires maps. With LLMs, specialist knowledge of mapping software barely seems required. Several projects that do something similar to Vertfinder have appeared recently, e.g. [hill-finder.com](https://hill-finder.com/), [hillism.com](https://hillism.com/) and [vertmatch.run](https://vertmatch.run/), but none of them scratched my particular itch, so I built my own.

This post documents how I generate and categorise the climbs in OSM data using freely available elevation data, which may be useful for other projects to build on.

### Geofabrik

For each region, the first step is to download the OSM data from Geofabrik. I started with [Bristol](https://download.geofabrik.de/europe/united-kingdom/england/bristol/index.html), as that is where I wanted to find hills for my workouts.

### Way chaining

OSM has [ways](https://wiki.openstreetmap.org/wiki/Way), which represent linear features on the ground such as roads and trails.

After sourcing the OSM data, the first processing step is to extract all runnable ways, e.g. non-private roads and trails (see [`HIGHWAY_TYPES`](https://github.com/james-o-johnstone/vertfinder-pipeline/blob/2e0265c3ca0774adc500a315650124db14bf3966/src/vertfinder_pipeline/process.py#L55) for the full list).

These runnable ways are stored in a SQLite [`GraphStore`](https://github.com/james-o-johnstone/vertfinder-pipeline/blob/2e0265c3ca0774adc500a315650124db14bf3966/src/vertfinder_pipeline/disk_graph.py#L31), along with the latitude and longitude of every node in them, for elevation lookups later.

In OSM, a way has a way ID and an ordered list of node IDs, e.g.:

```
Way 10: nodes = [A, B, C, D]

A ─── B ─── C ─── D
└─┬─┘ └─┬─┘ └─┬─┘
(A,B) (B,C) (C,D)   ← the edges
```

Connected ways are identified by shared node IDs:

```
 INPUT
    Way 10 (path): [A, B, C, D]
    Way 20 (path): [B, C, E]

                        E
                       ╱
            A ─── B ══ C ─── D
                  └──┘
```

Connected ways need to be chained, because a single OSM way doesn't necessarily correspond to a full runnable climb. In the example above, the climb could be A→B→C→E, where C→E keeps gaining elevation and C→D levels off or goes downhill. In that case we want to detect A→B→C→E as the climb.

The final chained ways are stored in a `chains` table in SQLite, with the node IDs that make up each chain.

### Choosing an elevation model

I compared Copernicus GLO-30 and [Viewfinder Panoramas' 1 arcsecond data](https://viewfinderpanoramas.org/dem1d.html), put together by Jonathan de Ferranti, and wrote an [audit skill](https://github.com/james-o-johnstone/vertfinder-pipeline/blob/2e0265c3ca0774adc500a315650124db14bf3966/.claude/skills/auditing-climb-quality/SKILL.md) to compare climb quality between pipeline runs.

Copernicus GLO-30 includes trees and buildings, which produced false gradients on climbs in cities and woods. I noticed this when spot-checking various climbs in Paris against Street View. Rue de Maubeuge was the worst one I found: Copernicus had the first 100 m at 12%, when it's actually closer to 2%.

![Elevation profile of Rue de Maubeuge, Paris. Copernicus climbs about 28 m over 559 m, while Viewfinder and the IGN LiDAR reference both climb about 15 m and track each other closely.](/images/vertfinder/rue-de-maubeuge.svg)

To check this wasn't just a few bad streets, I also tried FABDEM and GEDTM30, and compared all four models against LiDAR data (Environment Agency in Bristol, IGN in Paris) on 35 routes in Bristol and 30 in Paris. Viewfinder was much closer than the others, and beat Copernicus on 64 of the 65 routes. Average gradient error over 100 m, in percentage points:

| Region  | Copernicus | FABDEM | GEDTM30 | Viewfinder |
|---------|-----------:|-------:|--------:|-----------:|
| Bristol | 1.85       | 2.15   | 1.65    | 0.57       |
| Paris   | 3.56       | 2.11   | 3.44    | 0.59       |

Worth noting here that Viewfinder is resampled national LiDAR data, so that explains why it matches well. It fixes the problem of trees and buildings messing with the real elevation data.

Copernicus remains an option for regions Viewfinder's 1 arcsecond data doesn't cover. The pipeline lets each region use a different elevation model. Long term it would be good to use 1 m LiDAR data wherever it exists, as it's the most accurate, but not every region has it.

### Sampling the elevation model

For each chain in `chains`, the elevation model is sampled at each node's latitude and longitude and written to a separate `heights` table.

With heights in place, each chain is [split wherever it changes direction](https://github.com/james-o-johnstone/vertfinder-pipeline/blob/2e0265c3ca0774adc500a315650124db14bf3966/src/vertfinder_pipeline/process.py#L199), i.e. where it goes up and then back down (or the reverse) by at least 5 m. Each uphill part is then a candidate climb.

### Selecting the steep core of a climb

Some climbs have a long flat section at the start or end, which isn't useful for Vertfinder. E.g.:

```
  elevation
     │              ╭──── flat top (trimmed)
     │          ╭───╯
     │       ╭──╯   ← steep core (kept)
     │ ──────╯
     │ flat approach (trimmed)
     └──────────────────────── distance
```

The next step is to [walk through each node in the climb](https://github.com/james-o-johnstone/vertfinder-pipeline/blob/2e0265c3ca0774adc500a315650124db14bf3966/src/vertfinder_pipeline/process.py#L327) and calculate how much it has climbed since the start.

Each node is scored by how much more it has climbed than a steady 3%:

```
score(node) = elevation gained since the start − 3% × distance from the start
```

Stretches steeper than 3% make the score rise, and flatter stretches make it fall. I chose 3% by eye, by checking where the trimmed climbs started and ended on hills local to me.

After scoring all nodes, the stretch with the biggest score gain is kept. Any remaining parts either become climbs of their own, if they pass the global filter below, or are dropped.

To reduce noise, a climb must be at least 200 m long with an average gradient of at least 5%. Climbs made only of steps are the exception: they need 5% and at least 20 m of gain instead of 200 m.

### GAP model

Each climb gets a grade-adjusted distance from an approximation of the [GAP model published by Strava](https://medium.com/strava-engineering/an-improved-gap-model-8b07ae8886c3). Each segment's distance is multiplied by an effort factor for its gradient, read off Strava's curve, giving the flat distance that would take the same effort. Dividing that by your flat pace gives an estimated ascent time, so Vertfinder can find a hill that will take me 10 minutes to run up at a given pace.

### Naming the nearest settlement

As a final piece of housekeeping, I add metadata to the climbs to make it easier to tell where they are.

With just the OSM names, climbs are either unnamed or named after the road, e.g. (illustrative example):

| way_id | name      | highway | dist_m | avg_grad |
|--------|-----------|---------|--------|----------|
| 101    | Lime Lane | footway | 450    | 14%      |
| 205    | —         | footway | 320    | 9%       |
| 317    | —         | track   | 610    | 7%       |

Instead, I take the midpoint of each climb and look up three things:

- **locality**: the nearest OSM [place](https://wiki.openstreetmap.org/wiki/Key:place) within 10 km, weighted by type so that a nearby suburb beats a city centre further away.
- **area**: the smallest named park, wood, nature reserve or protected area containing the midpoint.
- **route**: a walking, running or cycling route relation the climb is part of.

These go in a `climb_places` table:

| way_id | locality     | area        | route          |
|--------|--------------|-------------|----------------|
| 101    | Abbots Leigh | Leigh Woods | —              |
| 205    | Clifton      | —           | —              |
| 317    | Wrington     | —           | Limestone Link |

Vertfinder uses these to name unnamed climbs, e.g. "Footpath in Leigh Woods".

## Pipeline

To automate the steps above, Claude initially chained a load of Python scripts together, but I switched to [Snakemake](https://snakemake.readthedocs.io/en/stable/) to standardise things before release.

To scale beyond Bristol, each OSM region from Geofabrik is downloaded and processed separately, then combined into a single SQLite database at the end.

The [workflow](https://github.com/james-o-johnstone/vertfinder-pipeline/tree/2e0265c3ca0774adc500a315650124db14bf3966/workflow) runs these steps, each a thin rule calling a function in [`stages.py`](https://github.com/james-o-johnstone/vertfinder-pipeline/blob/2e0265c3ca0774adc500a315650124db14bf3966/src/vertfinder_pipeline/stages.py):

1. **download**: fetch each region's OSM extract from Geofabrik.
2. **graph**: extract runnable ways into the `GraphStore` and chain connected ways.
3. **elevations**: sample the elevation model at every node into the `heights` table.
4. **database**: split chains at direction changes, select steep cores, apply the 200 m / 5% filter, compute GAP distance and write the region's `climbs.db`.
5. **way_geojson** and **pmtiles**: export the climbs as GeoJSON and build map tiles with tippecanoe.
6. **merge**: combine the regional databases into one.
7. **places**: add `climb_places` to the merged database.

Each stage's code is hashed, so changing the climb rules reruns only the stages that depend on them.

## What's next

More regions. Next up is Budapest, along with a batch of other European cities. Each new region is mostly a config change: point the pipeline at the Geofabrik extract and an elevation model, and it does the rest.

The other thing I'm hoping for is help from other runners. No elevation model is perfect and OSM has its gaps, so some climbs will be wrong: too steep, too flat, cut off in the wrong place or missing altogether. Every climb on [Vertfinder](https://www.vertfinder.run) has a rating and a "Report a problem" button. If you spot a climb that's off, please report it. Those reports are the best way I have of finding errors in the pipeline and fixing them.
