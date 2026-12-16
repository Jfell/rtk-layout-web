# RTK Layout (web prototype)

Single-page layout and stakeout prototype for Safari on iPhone/iPad, companion to
[rtk-layout-ios](https://github.com/Jfell/rtk-layout-ios). One file, no build step.

- **Record points** averaged over N fixes, pole height taken off the elevation, shown in Oregon
  State Plane North/South or Oregon Lambert (international feet, NAD83(2011)).
- **Import a DXF plan** (ASCII; LINE, LWPOLYLINE, POLYLINE, POINT, INSERT, CIRCLE, ARC, TEXT).
  Plans in State Plane are used directly; local plans are aligned by matching two plan corners to
  two recorded points (for example two property pins). The alignment reports plan vs measured
  distance as a check.
- **Stake out** any plan corner or recorded point: distance plus north/south and east/west offsets
  in feet and inches, green "ON MARK" inside the tolerance (default 1 in).
- Stakeout works in ground distances: State Plane is scaled by the combined (grid × elevation)
  factor at the site, so the numbers match a tape. Exports stay in State Plane.
- **Satellite imagery** under the plan (SAT button cycles off / USGS / Esri). USGS is public
  domain; Esri World Imagery is sharper (to about 1 ft) but its terms limit use to personal and
  development work without an ArcGIS account. Tiles are warped through State Plane so they line
  up with grid north. Imagery is only good to a few feet, so it's for orientation, not layout.
- **Export** PNEZD CSV and GeoJSON. Everything is kept in the browser's local storage.
- **Simulator**: tap the map to walk there, with RTK fix, float or phone-GPS noise. Plan ›
  Load demo plan gives a house footprint to try.

Phone GPS only (about ±10 ft). Safari can't reach the RTK receiver over Bluetooth, so field
accuracy needs the iOS app.

The projection is the same Lambert conformal conic math as gnss-kit's `Projection` module and
matches PROJ to under 0.1 mm.

## Hosting

GitHub Pages from `main` / root, like ag-guidance-web. Location and wake lock need HTTPS.
