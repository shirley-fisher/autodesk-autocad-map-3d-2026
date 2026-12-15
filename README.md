<h1 align="center">Autodesk Autocad Map 3D 2026 - GIS Drafting and Spatial Data Platform on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-44cc11?style=flat" alt="Release 2026"></p>

<p align="center"><i>Autodesk Autocad Map 3D 2026 - GIS CAD platform, spatial queries, coordinate system transforms, FDO data connections, map drafting</i></p>

<p align="center"><img src="./assets/cover.png" alt="Autodesk Autocad Map 3D 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Open the Setup Guide</h2>

<p align="center">
  <a href="https://shirley-fisher.github.io/autodesk-autocad-map-3d-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added support for attaching OGC API Features endpoints through the FDO Data Connect palette, with paging for large feature collections.
* Improved coordinate system transformation speed by caching datum grids between drawing sessions in the MAPCSLIBRARY search path.
* Fixed a crash in the Map 3D Bulk Copy tool when the target feature class used a different coordinate system than the source layer.
* Updated the SQLite/SpatiaLite FDO provider to 5.1, resolving geometry read failures on databases created with newer SpatiaLite builds.
* Removed the legacy SDF 2 reader from the Data Connect list; SDF 3 remains available and existing SDF 2 drawings can still be opened.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2025-11-18 | OGC API Features paging, transform cache, Bulk Copy crash fix |
| 2026.2 | 2025-10-07 | SpatiaLite provider 5.1, layer filter performance, PDF underlay fix |
| 2026.1.2 | 2025-08-26 | SDF 2 reader removed, Oracle FDO reconnect fix, ribbon layout tweaks |
| 2026.1.1 | 2025-06-30 | Topology query fixes, CS library search path, startup time reduction |
| 2026.0.1 | 2025-04-15 | General maintenance, survey import fixes, license checkout recovery |

## Core features

* Connect to spatial data through FDO providers including Oracle, SQL Server, PostGIS, Shapefile, SDF, and raster formats.
* Run spatial queries across attached layers with the Map 3D Query Builder and save query definitions to a drawing.
* Transform and reproject drawing and layer data using the MAPCSLIBRARY coordinate system definitions.
* Edit feature attributes and geometry directly with the Feature Edit commands while keeping CAD drafting tools available.
* Build and analyze network and polygon topologies for connectivity, overlap, and gap checks.
* Publish map books and plot tiles to PDF and DWF with the Map 3D Publish dialog.
* Import survey points, LiDAR point clouds, and DEM surfaces for terrain and surface work.
* Classify drawing objects into feature classes with object classification definitions that survive export to FDO stores.

## Migration from previous versions

Drawings and templates from 2025 and earlier open in 2026 with the same DWG format, but the SDF 2 reader has been removed and OGC WFS layer definitions now live in the newer FDO connection format. Custom coordinate system entries copied into the old user profile folder are no longer read; they must be placed in the MAPCSLIBRARY path, and any topology or query definitions stored in .mdb workspaces should be exported to the current format before opening.

Back up your 2025 profile folder and any custom CSD files, then run the new installer and migrate the previous release settings using the Migrate Custom Settings utility on the Start menu. After migration, re-check your FDO connection list, verify the MAPCSLIBRARY path in Options, and reattach OGC endpoints once to regenerate their connection definitions.

## FAQ
​
### How do I move my coordinate system definitions from the 2025 release?

Copy your custom CSD files into the folder listed under MAPCSLIBRARY, then restart the application and confirm the systems appear in the Coordinate System Library dialog.

### Why is my OGC WFS layer missing after opening an older drawing?

The connection definition used the previous format, so reattach the endpoint from the FDO Data Connect palette and save the drawing to store the updated definition.

### Can I still open drawings that reference SDF 2 feature classes?
​
The drawing opens and CAD geometry displays, but the SDF 2 attachment cannot be edited. Export the layer to SDF 3 or another FDO provider and reattach it.

### Where are topology and query definitions stored now?

They are stored inside the drawing or the attached workspace file. Use the Map 3D Workspace tools to export definitions before moving a project to another machine.

## Notes

Autodesk, AutoCAD, and Map 3D are trademarks or registered trademarks of Autodesk, Inc. in the United States and other countries. This page is an independent release-notes summary and is not affiliated with or endorsed by Autodesk.

<!-- m:9dcdf6c4c5 -->

