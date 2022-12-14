Depending on the science observation, an observation method is selected from the available observation types.
The most standard observation type is to _`track`_ a target during observation, but a number of _`scan`_ type observation that is used to move across a target rather than remain on it is also available.

## Standard observation types

### Tracking a target
Stay on target for the duration of the observation by tracking the target in time.
Observation input requires a _`target`_ specified as a _`katpoint.Target`_ object, as well as the _`duration`_ to track the target in seconds.
The system assumes tracking of targets as the default observation type and thus the _`type`_ keyword is optional for these target specifications:
`- name=track_1934, radec=19:39:25.03 -63:42:45.63, tags=target, duration=30.0`
or
`- name=track_1934, radec=19:39:25.03 -63:42:45.63, tags=target, duration=30.0, type=track`


### Performing a drift scan
Track a constant point in front of the target on the expected trajectory, allowing the object to _`drift`_ over the observation point. This generally results in a map of the observed beam pattern.
Similar to the _`track`_ observation, a _`target`_ and _`duration`_ is required as input to this observation type.
The target coordinate given should be the target/point of interest, the system will use the duration of the drift scan to calculate a fixed horizontal position in front of the target that will position the target crossing approximately halve way through the scan.
It should be noted that since the telescope continues to point to the same place, no delay tracking updates will be applied during the time of the drift observation.
An example definition of a drift scan
`name=drift_1934, radec=19:39:25.03 -63:42:45.63, tags=target, duration=60.0, type=drift_scan`


### Performing a reference pointing scan
Perform a collection of offset pointings on the nearest pointing calibrator.
Obtain interferometric gain solutions from the calibration pipeline.
Fit primary beams to the gains and calculate pointing offsets from them.
Store pointing offsets in telstate for access in subsequent target tracks.
Similar to the _`track`_ observation function, a _`target`_ and _`duration`_ is required as input to this observation type.

Apart from the target label, the Reference Pointing feature accepts two additional input parameters, namely:

`extent` - Maximum distance of each pointing offset from the target, in degrees (`default=1.0`).

`num_pointings` - Number of offset pointings to be performed for the gain calculations (`default=3`).

An example definition of a reference pointing scan:
```
reference_pointing_scan:
  extent: 1.0
  num_pointings: 3
observation_loop:(see wiki for target options)
  - LST: 0:00-23:50
    target_list:
      - name=1934-638, radec=19:39:25.03 -63:42:45.63, tags=pointingcal, duration=120.0, type=reference_pointing_scan
```


## Specialised scan observation types
Scanning across a target requires a projection correction in order to achieve the expected outcome.
The forward projections transform spherical coordinates into planar coordinates.

| Projection | Tag | Description |
| --- | --- | --- |
| orthographic  | SIN  | An orthographic projection projecting the celestial sphere onto a tangent plane, but the centre of projection is infinitely distant from the tangent plane. |
| gnomonic  | TAN | A geometric projection of the celestial sphere onto a tangent plane from a centre of projection at the centre of the sphere. Displays all great circles  on the sphere as straight lines in the projection, resulting in any straight line segment showing the shortest route between the segment's two endpoints. |
| zenithal-equidistant  | ARC  | A useful application for this type of projection is a polar projection which shows all meridians (lines of longitude) as straight, with distances from the pole represented correctly.  |
| stereographic  | STG  | Projects a sphere onto a plane.  |
| plate-carree  | CAR  | The projection maps meridians to vertical straight lines of constant spacing (for meridional intervals of constant spacing), and circles of latitude to horizontal straight lines of constant spacing (for constant intervals of parallels).  |


### Performing a scan
Scans across a target: The scan starts at an offset, in degrees, from the target and ends at an offset, in degrees. These offsets are calculated in a projected coordinate system.
The only required input parameter is the _`target`_ as _`katpoint.Target`_ object and _`duration`_, with the _`duration`_ specifying the minimum duration of the scan across the target in seconds.
The following optional parameters are also available:
* _`start`_ : Initial scan position as (x, y) offset in degrees
* _`end `_ : Final scan position as (x, y) offset in degrees
* _`projection`_ : Name of projection in which to perform
Example of defining a target scan:
```
scan:
  start: -3.0,0.0
  end: 3.0,0.0
  projection: zenithal-equidistant
observation_loop:
  - LST: 18:00
    target_list:
       - name=scan_target, azel=50.26731 43.70517, tags=target, duration=30.0, type=scan
```



### Performing a raster scan
A series of equidistant scans across a target performed by scanning in either azimuth or elevation.
The default is to `scan` in azimuth and `step` in elevation, leading to a series of horizontal scans.
Required input parameters for a raster scan observation are:
* _`target`_ as _`katpoint.Target`_ object
* _`duration`_ : Minimum duration of the raster scan across target, in seconds
* _`num_scans`_ : Number of scans across target

The following optional parameters are available:
* _`scan_duration`_ : Minimum duration of each scan across target, in seconds
* _`scan_extent`_ : Angular distance of scan along scanning coordinate, in degrees
* _`scan_spacing`_ : Separation between each consecutive scan in degrees
* _`scan_in_azimuth`_ : True if scanning in azimuth, while elevation remains fixed; False if scanning in elevation and stepping in azimuth instead
* _`projection`_ : Name of projection in which to perform

An example of defining a raster scan:
```
raster_scan:
  num_scans: 3
  scan_extent: 6.0
  scan_spacing: 0.5
  scan_in_azimuth: True
  projection: plate-carree
observation_loop:
  - LST: 18:00
    target_list:
       - name=raster_scan_target, azel=50.26731 43.70517, tags=target, duration=90.0, type=raster_scan
```
