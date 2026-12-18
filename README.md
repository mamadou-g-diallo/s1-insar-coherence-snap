# Sentinel-1 InSAR coherence in batch with ESA SNAP

Batch computation of interferometric coherence over a Sentinel-1 SLC time series, with ESA SNAP
`gpt` graphs driven by a small Python launcher. Two variants: VV only, and dual polarisation VV + VH
(with a VH/VV coherence ratio computed afterwards).

## Quick look

Check the pairs and the `gpt` commands before running SNAP (three SLC products here, so two
consecutive pairs; messages are in French, paths shortened):

```console
$ python3 run_coherence_batch_vv.py --input-dir slc/ --output-dir out/ \
      --burst-first 3 --burst-last 6 --dry-run
3 produits SLC triés par date, 2 paires consécutives à traiter.
  [dry-run] gpt .../coherence_graph_vv.xml -J-Xms8G -J-Xmx16G -PInputFile1=slc/S1A_IW_SLC__1SDV_20230830T182520_...zip -PInputFile2=slc/S1A_IW_SLC__1SDV_20230911T182520_...zip -PBurstFirst=3 -PBurstLast=6 -POutputFile=out/Coherence_VV_20230830_20230911.tif
  [dry-run] gpt .../coherence_graph_vv.xml -J-Xms8G -J-Xmx16G -PInputFile1=slc/S1A_IW_SLC__1SDV_20230911T182520_...zip -PInputFile2=slc/S1A_IW_SLC__1SDV_20230923T182521_...zip -PBurstFirst=3 -PBurstLast=6 -POutputFile=out/Coherence_VV_20230911_20230923.tif

Terminé, aucune erreur.
```

## Origin and credit

The SNAP graph and the batch logic come from the **Agricultural SandboxNL** project, which computed
Sentinel-1 interferometric coherence over the Netherlands
([ManuelHuber-Github/Agricultural-SandboxNL](https://github.com/ManuelHuber-Github/Agricultural-SandboxNL),
folder `Sentinel 1 Interferometric Coherence`, GPL-2.0; GitHub author Manuel Huber, ESA-ESTEC).
Its graph `4_CCD_Graph_param_coherence_TIF.xml` and its script
`Calculating_Interferometric_Coherence_Batch_Script_SNAP_Python.py` were the starting point; the
SNAP processing parameters (2 x 10 coherence window, SRTM 3 arc-second DEM, 13.93 m WGS84 output, no
phase-ramp removal) are kept as in the original.

> Kumar, V., Huber, M., Rommen, B. & Steele-Dunne, S. C. (2022). Agricultural SandboxNL: a
> national-scale database of parcel-level processed Sentinel-1 SAR data. *Scientific Data*.
> [doi:10.1038/s41597-022-01474-4](https://doi.org/10.1038/s41597-022-01474-4)

I used that graph and script operationally at Université Mohammed VI Polytechnique (UM6P, Morocco,
Remote Sensing & GIS Engineer, 2023–2025) to map coherence after the **Al Haouz earthquake**
(Morocco, 8 September 2023), at the request of the head of the laboratory. This repository is the
cleaned-up, documented version of that work. Changes from the SandboxNL script and graph:

- portable paths and a command-line interface instead of hard-coded paths;
- the acquisition date is parsed with a regular expression and fails loudly on an unexpected file
  name, instead of reading fixed character positions;
- `gpt` is called with `subprocess.run` and an argument list (return code checked, errors logged)
  instead of `os.system` on a string;
- graph nodes named explicitly, and burst range (`BurstFirst`, `BurstLast`) exposed as parameters
  alongside `InputFile1`, `InputFile2` and `OutputFile`;
- a dual-polarisation VV + VH variant, with a VH/VV coherence ratio computed afterwards.

## Processing chain

```
Read (master + slave)
  -> Apply-Orbit-File (precise orbits, downloaded automatically)
  -> TOPSAR-Split (IW1, IW2, IW3, for both images)
  -> Back-Geocoding (co-registration, SRTM 3 arc-second DEM)
  -> Coherence (2 azimuth x 10 range window, per sub-swath)
  -> TOPSAR-Deburst (per sub-swath)
  -> TOPSAR-Merge (IW1 + IW2 + IW3)
  -> Terrain-Correction (WGS84, ~14 m)
  -> Write (GeoTIFF)
```

All three sub-swaths are processed and merged, so the output covers the full swath width.

<p align="center">
  <img src="schema_InSAR.png" width="900" alt="InSAR processing chain: SNAP GPT graphs and pipeline summary">
</p>

Blocks 1 to 3 of the diagram (split and orbits, co-registration and interferogram, phase filtering)
are what the scripts implement. Block 4 (phase unwrapping with SNAPHU, displacement, geocoding) is
**not implemented here**; see the limitation below.

## Known limitation

The graph computes coherence **without removing the phase ramp** (`subtractFlatEarthPhase=false`,
`subtractTopographicPhase=false`). That is enough for a coherence map (surface change detection),
which is the product this chain was designed to deliver in batch over a whole time series. It is
**not enough to derive line-of-sight displacement** from the phase: that also needs phase
unwrapping (SNAPHU) and the LOS geometric conversion, usually done case by case on the pair of
interest rather than in batch.

Without ramp removal, coherence can also be slightly underestimated over strong relief or long
baselines, where geometric decorrelation is mixed with true temporal decorrelation. This matters for
the Atlas mountains, much less for flat terrain.

## Requirements

- [ESA SNAP](https://step.esa.int/main/download/snap-download/) with the Sentinel-1 Toolbox, and
  the `gpt` executable on the `PATH` (or passed with `--gpt-path`)
- Internet access on the first run (precise orbits and SRTM DEM are downloaded automatically)
- Python 3; the VV-only launcher has no external dependency, the VV + VH launcher needs `rasterio`
  for the ratio (`pip install -r requirements.txt`)

## Usage

```bash
python3 run_coherence_batch_vv.py \
    --input-dir /path/to/SLC/ \
    --output-dir /path/to/output/ \
    --burst-first 1 --burst-last 9
```

One VV coherence raster is produced for each **consecutive pair** of the date-sorted time series,
the usual strategy for coherence monitoring. Runs are resumable: a pair whose output already exists
is skipped. To check the generated pairs and commands without running SNAP, add `--dry-run`.

Expected SLC file names follow the ESA convention
`S1{A,B,C}_IW_SLC__1S{DV,DH,SV,SH}_YYYYMMDDTHHMMSS_..._....zip` (or `.SAFE`).

### Dual polarisation (VV + VH)

[`coherence_graph_vv_vh.xml`](coherence_graph_vv_vh.xml) and
[`run_coherence_batch_vv_vh.py`](run_coherence_batch_vv_vh.py) compute VV **and** VH coherence in a
single pass (`selectedPolarisations=VV,VH` on the Split, Deburst and Merge nodes); co-registration
does not depend on polarisation, so it is not duplicated.

```bash
python3 run_coherence_batch_vv_vh.py \
    --input-dir /path/to/SLC/ \
    --output-dir /path/to/output/ \
    --burst-first 1 --burst-last 9
```

Output per pair: `Coherence_VV_VH_{d1}_{d2}.tif` (2 bands, VV then VH) and
`Coherence_ratio_VHVV_{d1}_{d2}.tif` (VH/VV ratio, computed in Python with rasterio). VH is more
sensitive to volume scattering (canopy) than VV, so a low ratio points to a loss of volume
coherence. Add `--no-ratio` to keep only the raw SNAP output. SNAP does not guarantee the band
order in every case, so the script prints the band names it reads for each pair.

### Finding the burst range (`--burst-first` / `--burst-last`)

The range depends on the area of interest and must be set again for each new site: open one SLC
product in SNAP Desktop, display the relevant sub-swath and read the burst indices covering the
area in the product information panel, or run `TOPSAR-Split` interactively once.

## Files

| File | Content |
|---|---|
| [`coherence_graph_vv.xml`](coherence_graph_vv.xml) | SNAP GPT graph, VV only |
| [`run_coherence_batch_vv.py`](run_coherence_batch_vv.py) | batch launcher over an SLC time series (VV) |
| [`coherence_graph_vv_vh.xml`](coherence_graph_vv_vh.xml) | dual-polarisation VV + VH graph (same parameters) |
| [`run_coherence_batch_vv_vh.py`](run_coherence_batch_vv_vh.py) | matching launcher, with the VH/VV ratio |
| [`schema_InSAR.png`](schema_InSAR.png) | diagram of the chain (GPT graphs and summary) |

Code comments and script messages are in French.

## Acknowledgements

The graph and batch logic derive from Agricultural SandboxNL (see Origin and credit). The clean-up of
the launchers (command-line interface, date parsing, error handling, dual-polarisation variant) was
done with the help of an AI coding tool and checked by the author on the Al Haouz data.

## License

GNU General Public License v2.0, see [LICENSE](LICENSE), the licence of the Agricultural SandboxNL
code this work derives from. Sentinel-1 data: Copernicus, European Union / ESA.

## Author

Mamadou Galy Diallo, [github.com/mamadou-g-diallo](https://github.com/mamadou-g-diallo)
