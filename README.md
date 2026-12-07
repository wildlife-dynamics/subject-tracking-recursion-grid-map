# Subject Tracking Recursion Grid Map

Shows **where animals return to most often**. The workflow lays a square grid over an EarthRanger
subject group's GPS tracks and scores every cell by how many times the tracks pass through it
(recursion, from Ecoscope's EcoGraph `weight` metric). Cells are binned into five natural-breaks
classes and coloured from pale yellow (rarely visited) to dark red (frequently revisited) on an
interactive map — one view per subject, or one view for the whole group.

Typical uses: finding waterholes, mineral licks, resting and feeding sites, and other places an
animal keeps coming back to.

## What it does

1. **Fetch and clean fixes** from the chosen subject group and time range; drop fixes at known bad
   coordinates (0,0), (1,1), (180,90).
2. **Build trajectory segments** and filter out implausible ones (length / duration / speed limits).
3. **Group** into one view for the whole group, or one per subject name.
4. **Revisits grid**: lay a grid (cell size = *Grid Size*, default 2000 m, or *Auto* = mean step
   length) over each view's tracks and count how many times the tracks pass through each cell.
5. **Classify and colour**: five natural-breaks classes, `YlOrRd` colour map, labelled in visits.
6. **Dashboard**: one map per view, with the grid as a GeoParquet download.

## Outputs

- **Dashboard** with a **Map** widget (a selector switches views when grouped by subject).
- **Files** in the results folder (`ECOSCOPE_WORKFLOWS_RESULTS`): one revisits-grid GeoParquet
  per view (`value` = visits per cell, polygon `geometry`), one map HTML per view, and the cleaned
  relocations and trajectory segments as GeoParquet.

## Configuration

| Field | Description | Default |
|---|---|---|
| Workflow Name / Description | Shown on the dashboard. | — |
| Data Source | EarthRanger connection. | — |
| Time Range | Period to analyse. | — |
| Group Data | Leave empty for one view, or Category → Subject Name for one view per subject. | All |
| Subject Group | EarthRanger subject group (dropdown). | — |
| Grid Size Determination | Cell size in metres (500–100000), or Auto. | 2000 m |

## Requirements

- Access to an **EarthRanger** data source, set up as a connection.

## Development

```bash
./dev/recompile.sh --install          # first compile (new lock file)
./dev/recompile.sh --update           # later compiles (bumps VERSION.yaml)
pixi run --manifest-path pixi.toml bash dev/pytest-cli.sh subject_tracking_recursion_grid_map --all
```

The test cases replay a recorded Sample EarthRanger response (`dev/mock-io/`, Kruger Collars,
June 2025), so they run offline and in CI.
