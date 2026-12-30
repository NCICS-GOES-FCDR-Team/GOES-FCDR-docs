# GOES Radiances FCDR

**Draft documentation.** The data set is not yet public; bucket names and a few values are marked `TODO`.

The GOES Radiances FCDR (Fundamental Climate Data Record) is a uniformly calibrated, navigated (geolocated) and
quality-controlled record of the imagers on NOAA's geostationary satellites (GOES), made for climate studies and
reanalysis. Every 30 minutes, each channel of the imager at a GOES position is one NetCDF file on the GOES-R
fixed grid, written with the variables and conventions of the Level-1b radiance files of the GOES-R imager
(ABI). Code written for GOES-R files finds the same variables, units and map projection here, so a time series
can run from the earlier satellites into the GOES-R era on one grid. The instruments differ, and a few things
differ with them: channel numbers, the 4 km grid, the meaning of the time variable, and images that cover only
part of the disk ([section 7](#7-differences-from-goes-r-abi-l1b)).

The files are named `GOES_RADIANCES_CDR`: the name under which NOAA's Climate Data Record program archives the
product.

- **Coverage today** (2026-12): GOES-8 to GOES-15, 1994 to about 2018.
- **Coming next**: the record will soon be extended back in time, to GOES-1 and the satellites before it
  (SMS-1 and SMS-2), and forward to connect with the GOES-R series.

Start with the tutorial notebook, [get-to-know-a-dataset.ipynb](get-to-know-a-dataset.ipynb): it lists the
bucket, opens a file, draws an image and reads a month of data through the store.

![The five channels of one GOES-East time slot and the scan time of each pixel](figures/channels_20150701_1745.png)

*One time slot, five files: GOES-13 at GOES-East, 1 July 2015, 17:45 UTC. The visible channel as reflectance,
the four infrared channels as brightness temperature (panel titles give each file's own `band_wavelength`), and
the minutes after the slot time at which each pixel was scanned (`delta_time`). Drawn by the tutorial notebook.*

Contents: 

1. [Coverage](#1-coverage) 
2. [Layout of the bucket](#2-layout-of-the-bucket)
3. [What a file holds](#3-what-a-file-holds)
4. [Using the values](#4-using-the-values)
5. [Three records and their fills](#5-three-records-and-their-fills)
6. [The store](#6-the-store-one-access-point-along-time)
7. [Differences from GOES-R ABI L1b](#7-differences-from-goes-r-abi-l1b)
8. [Versions, limits, citation](#8-versions-limits-citation-contact)

## 1. Coverage

### Coverage today

| Position (record) | Grid centre | Satellites of record | Years |
|---|---|---|---|
| GOES-East | 75° W | GOES-8, GOES-12, GOES-13 | September 1994 to January 2018 |
| GOES-West | 137° W | GOES-9, GOES-10, GOES-11, GOES-15 | January 1996 to August 2018 |
| GOES-Central | 105° W | GOES-14 | parts of 2011 to 2016 |

The first and last day of each position are listed with the release (`TODO`). GOES-East and GOES-West are
continuous records. GOES-Central holds what a satellite at 105° W took and has long gaps.

- GOES-East ends with GOES-13, which was switched off in January 2018, three weeks after GOES-16, the first of
  the GOES-R series, took over the position.
- GOES-West presently ends in August 2018, although GOES-15 stayed in service after that. The months to the
  hand-over to GOES-17 are to be added.
- **Why 137° W.** The satellites of GOES-West stood at 135° W. The GOES-R satellites at GOES-West stand at
  137° W, and their fixed grid is centred there. The record uses the GOES-R grid so that the two series share
  one grid. Each image is reprojected from the satellite's true position, so a pixel is where the grid says it
  is; the viewing angles are those of a satellite 2° to the east of the grid's centre
  (`satellite_subpoint_lon`).

**Channels of the GOES-8 to GOES-15 Imager.** Channel numbers are this imager's own. They are not GOES-R ABI
band numbers.

| Channel | Central wavelength | Kind | On | Nearest ABI band |
|---|---|---|---|---|
| 1 | 0.65 µm | visible | all | 2 (0.64 µm) |
| 2 | 3.9 µm | shortwave infrared | all | 7 (3.9 µm) |
| 3 | 6.7 µm (GOES-8 to 11), 6.5 µm (GOES-12 to 15) | water vapour | all | 9 (6.9 µm) |
| 4 | 10.7 µm | infrared window | all | 13 (10.3 µm) |
| 5 | 12.0 µm | infrared window | GOES-8 to GOES-11 | 15 (12.3 µm) |
| 6 | 13.3 µm | CO₂ | GOES-12 to GOES-15 | 16 (13.3 µm) |

Each time slot has five files. A satellite has channel 5 or channel 6, never both.

### Coming next

- **1 km visible data**: Presently, all channels are created at 4 km. The FCDR will soon provide a 1 km visible record as well, which matches the original visible resolution at 1 km. 
- **Back in time**: GOES-1 to GOES-7 and the SMS satellites before them. These carried other instruments, with
  other channels and resolutions. They will appear in the same layout with their own channel table here.
- **Forward**: the connection to the GOES-R series (GOES-16 onward). NOAA's GOES-R files have this form already,
  at finer resolution, in their own [bucket](https://registry.opendata.aws/noaa-goes/). How the GOES-R years
  will be offered here (on this 4 km grid and in the store, or by reference to NOAA's files) is not settled
  (`TODO`).
- **IR Calibration**: Presently, the visible channel (ch. 1) uses an updated visible calibration, but the IR channels (ch. 2-6)
  use the operational information. Work is underway to intercalibrate the IR channels between satellites. When this is complete,
  the record will be replaced providing long-term climate stability to the IR channels.

When the record is extended, this section changes. The layout and the variables described below are meant to
stay.

## 2. Layout of the bucket

`TODO`: the bucket's name, its region and the prefix of the store are not final.

```
s3://TODO-BUCKET-NAME/
    GOES-East/
        2015/
            07/
                01/
                    GOES_RADIANCES_CDR_v01r00_East_G13_C01_R4km_d201507010015_c20270115143015.nc
                    GOES_RADIANCES_CDR_v01r00_East_G13_C02_R4km_d201507010015_c20270115143016.nc
                    …                                   five files per 30-minute slot, 48 slots per day
    GOES-West/
    GOES-Central/
    store/                                               the Icechunk store, section 6
```

Folders are `<position>/<year>/<month>/<day>/` in UTC. The day is that of the time slot.

### File name

```
GOES_RADIANCES_CDR_v{NN}r{MM}_{position}_{platform}_C{XX}_R{Z}km_d{YYYYMMDDHHmm}_c{YYYYMMDDHHmmSS}.nc
```

| Field | Meaning | Values today |
|---|---|---|
| `v{NN}r{MM}` | product version: major `NN`, minor release `MM`. `v00…` marks development files that are not part of the record | `v01r00` |
| `{position}` | the record the file belongs to | `East`, `West`, `Central` |
| `{platform}` | the satellite that took the image: `G` for GOES or `S` for SMS, and a two-digit number | `G08` … `G15` |
| `C{XX}` | channel, the instrument's own number | `C01` … `C06` |
| `R{Z}km` | grid resolution - all channels are provided at 4 km | `R4km` (`R1km` is planned for the visible channel) |
| `d{…}` | start of the nominal 30-minute time slot, UTC | |
| `c{…}` | when the file was made, UTC | |

Points that follow from the name:

- **The time in the name is the slot, not the scan.** GOES-East and GOES-Central slots start at :15 and :45,
  GOES-West slots at :00 and :30. The first and last scan times are in `time_bounds` and the
  `time_coverage_start` / `time_coverage_end` attributes; the scan time of each pixel is `t + delta_time`.
- **The position is the record, the platform is the satellite.** For example, `…_East_G10_…` is an image taken by GOES-10
  that fills a gap of the GOES-East record (section 5).
- **Find a file by listing, not by building its name.** The creation time cannot be predicted, and you need not
  know which satellite served the slot. List the day's folder of the position and keep the name that contains
  your channel and slot, for example `_C04_` and `_d201507011745_`. There is one such file. If a slot ever holds
  two files of one channel, the later creation time is the valid one.

### Size

File size follows the area scanned and, for the visible channel, daylight. In July 2015 at GOES-East
(GOES-13) an infrared file is 1.4 to 6.3 MB and a visible file 5 to 26 MB; the five files of a slot are 27 MB
on average. One year of one position is about 87,600 files and 0.5 TB.

## 3. What a file holds

A file is NetCDF-4 (HDF5) with internal compression, chunked 226 × 226 pixels as GOES-R full-disk files are. It
holds one channel on the 2712 × 2712 fixed grid of its position (4 km at the sub-satellite point).

**An image is what the satellite scanned in the slot.** These imagers scanned sectors (the continental United
States, a hemisphere) in most slots and the full disk about every three hours. A file holds every pixel scanned
during its slot and the fill value elsewhere, so most files are partly empty. The global attribute
`source_sector_types` lists the scans a file was made from. Where two scans of a slot cover the same place, the
pixel comes from the larger scan and the smaller one fills only what the larger left empty; `delta_time` is the
time of the scan that supplied the pixel.

### The image variables

| Variable | Type, dimensions | Units | Meaning |
|---|---|---|---|
| `Rad` | int16 read as unsigned, (y, x), packed with `scale_factor` and `add_offset`; fill 65535 | infrared: mW m⁻² sr⁻¹ (cm⁻¹)⁻¹; visible: W m⁻² sr⁻¹ µm⁻¹ | radiance. Infrared: the instrument's 10-bit count, which the packing turns into radiance. Visible: a nominal radiance, the mean of the 4 × 4 samples (1 km) inside the 4 km pixel (section 4) |
| `DQF` | int8 read as unsigned, (y, x); fill 255 | flag | quality of each pixel: 0 good, 1 conditionally usable, 2 unusable, 3 no value (section 4) |
| `delta_time` | int16, (y, x); fill −9999 | seconds | scan time of the pixel relative to `t`; negative where the pixel was scanned before the slot started (fills, section 5). Not in ABI L1b |
| `Rad_min`, `Rad_max` | as `Rad`, 4 km visible files only | W m⁻² sr⁻¹ µm⁻¹ | the smallest and the largest of the 4 × 4 visible samples whose mean is `Rad`. Not in ABI L1b |

### Time and grid

| Variable | Meaning |
|---|---|
| `t` | the start of the nominal 30-minute time slot, seconds since 2000-01-01 12:00:00 UTC (negative before 2000). In ABI files `t` is the mid-point of the scan |
| `time_bounds` | first and last scan time of the image, same units |
| `x`, `y` | fixed-grid scan angles in radians, packed as in ABI files |
| `goes_imager_projection` | the geostationary projection: GRS80 ellipsoid, perspective point height 35,786,023 m, `longitude_of_projection_origin` −75, −137 or −105, sweep axis x |
| `x_image`, `y_image`, `x_image_bounds`, `y_image_bounds`, `geospatial_lat_lon_extent` | centre and extent of the grid, as in ABI files |

### Satellite and position

| Variable | Meaning |
|---|---|
| `platform_number` | GOES satellite number (8 … 15). Not in ABI L1b |
| `nominal_satellite_subpoint_lon`, `nominal_satellite_subpoint_lat`, `nominal_satellite_height` | the satellite's nominal station: −75, −105 or −135° east, 0° north, 35,786.023 km |
| `satellite_subpoint_lon`, `satellite_subpoint_lat` | the sub-satellite point of the navigation applied to this image. Not in ABI L1b |
| `position_served_flag` | the record the file belongs to: 0 GOES-West, 1 GOES-Central, 2 GOES-East. Not in ABI L1b |
| `source_position_flag` | where the satellite was: 0, 1, 2 as above (within 5° of that grid's centre), 3 elsewhere. Not in ABI L1b |
| `remapped_viewpoint_flag` | 1 when the satellite was more than 5° of longitude from the grid's centre, so the image is shown from a viewpoint that is not the satellite's (i.e. the image is reprojected)  (section 5). Not in ABI L1b |
| `substitute_for_platform_number` | **the mark of a fill**: the number of the satellite this image stands in for; missing in every other file. Not in ABI L1b |
| `yaw_flip_flag` | 1 when the spacecraft flew inverted. The image on the grid is upright in either case |

### Calibration

| Variable | Meaning |
|---|---|
| `band_id` | channel number of the instrument (1 … 6), with the attribute `nearest_abi_band` |
| `band_wavelength` | central wavelength of the channel on this satellite, µm |
| `planck_fk1`, `planck_fk2`, `planck_bc1`, `planck_bc2` | constants for brightness temperature, this satellite's own, in ABI's convention. Fill in visible files |
| `esun` | 1600 W m⁻² µm⁻¹ in every visible file: the nominal solar irradiance of the record. Fill in infrared files |
| `kappa0` | π d² / `esun` at the Earth–Sun distance of the day; `kappa0 × Rad` is the reflectance factor. Fill in infrared files |
| `earth_sun_distance_anomaly_in_AU` | Earth–Sun distance d of the day |
| `count_to_radiance_scale`, `count_to_radiance_offset` | visible files: the calibration that took the mean count to `Rad`, so that the count is (`Rad` − offset) / scale and another calibration can be applied. Not in ABI L1b |
| `a_h_NRTH`, `b_h_NRTH` | fill: the place of a later inter-calibration adjustment |

### Statistics and bookkeeping

| Variable | Meaning |
|---|---|
| `valid_pixel_count`, `missing_pixel_count`, `saturated_pixel_count` | pixels flagged good or conditionally usable, flagged no value, and at the top count |
| `min_`, `max_`, `mean_`, `std_dev_radiance_value_of_valid_pixels` | radiance statistics of the good and conditionally usable pixels |
| `repaired_scan_line_time_count` | scan lines whose time stamp was damaged in the source and was repaired from the neighbouring lines. Not in ABI L1b |
| `algorithm_dynamic_input_data_container`, `processing_parm_version_container`, `algorithm_product_version_container` | attribute-only variables naming the source images, the navigation table, the calibration tables and the software version |

### Present for compatibility, always fill

ABI L1b has 48 variables and all 48 are in every file, so that a reader expecting one finds it. These hold the
fill value because the earlier satellites did not report the quantity: `undersaturated_pixel_count`,
`focal_plane_temperature_threshold_exceeded_count`, `maximum_focal_plane_temperature`,
`focal_plane_temperature_threshold_increasing`, `focal_plane_temperature_threshold_decreasing`,
`percent_uncorrectable_L0_errors`, `t_star_look`, `band_wavelength_star_look`, `star_id`,
`channel_integration_time`, `channel_gain_field`.

### Global attributes worth knowing

| Attribute | Meaning |
|---|---|
| `platform_ID`, `orbital_slot` | satellite (`G13`) and position in the words ABI files use (`GOES-East`, `GOES-West`; ABI has no word for Central, and a GOES-Central file says `GOES-Storage`) |
| `product_version`, `code_version` | version of the record and of the software |
| `time_coverage_start`, `time_coverage_end` | first and last scan time |
| `source_filenames`, `source_sector_types`, `number_of_source_files` | the source scans of the file and their kind (`FULL_DISK`, `CONUS`, …) |
| `navigation_correction`, `navigation_correction_table` | the version and table of the navigation applied |
| `dqf_source`, `dqf_mapping` | where the quality flags come from |
| `position_served`, `substitute_for` | present only in a fill (section 5): the record it fills and the satellite it stands in for, as text |

## 4. Using the values

Libraries that follow the NetCDF conventions (xarray, netCDF4-python, satpy) apply the packing and the unsigned
attribute themselves and return radiance with fill as missing.

### Infrared: brightness temperature

```python
import numpy as np
T = (ds.planck_fk2 / np.log(ds.planck_fk1 / ds.Rad + 1) - ds.planck_bc1) / ds.planck_bc2      # kelvin
```

This is ABI's formula. Where `Rad` is zero or negative (space) it has no value: use `ds.Rad.where(ds.Rad > 0)`.
`Rad:valid_brightness_temperature_range` gives the range over which the calibration is defined (180 to 340 K;
205 to 340 K at 3.9 µm). Below it, in space and at the edge of the Earth's disk (the limb), the formula
extrapolates.

**Where the calibration is.** The infrared detectors of these imagers were operationally calibrated continuously against an
on-board black body and views of space, and the satellites' ground system broadcast the result as 10-bit
counts in which one fixed straight line per channel turns a count into radiance. That line is the file's
`scale_factor` and `add_offset`; it is the same for every satellite and all time, and the record stores the
broadcast count unchanged. So infrared `Rad` is a calibrated radiance in the band of the instrument that
measured it. What differs between satellites is the band itself (its exact wavelengths), and that is what the
Planck constants carry: take them from the file (or, in the store, from the same time step), never from another
satellite's file. Brightness temperatures of two satellites are then comparable up to the small differences
between their bands.

A future version of the FCDR will incorporate an adjusted infrared calibration to provide climate stability of the IR record.

### Visible: reflectance factor

```python
reflectance = ds.kappa0 * ds.Rad            # reflectance factor: 0 … 1 and above
```

The result is the reflectance factor: the radiance relative to that of a perfectly white surface lit by the
Sun from straight overhead. It is not divided by the cosine of the solar zenith angle, so it falls towards
sunrise and sunset.

The visible detectors of these imagers had no on-board calibration and darkened by tens of percent over a
satellite's life. The record applies a calibration that follows each instrument through time (that of NOAA's
PATMOS-x cloud climate record, derived from comparisons with well-calibrated instruments), then
expresses the result as a radiance for one fixed solar irradiance, `esun` = 1600 W m⁻² µm⁻¹. So `Rad` of the
visible channel is a **nominal radiance**: the reflectance factor computed from it is the calibrated one, and
the radiance itself differs by a few percent from the radiance in each instrument's own band.

The visible channel was measured at 1 km. `Rad` is the mean of the 4 × 4 samples that share an infrared pixel,
so visible and infrared pixels coincide. `Rad_min` and `Rad_max` keep the darkest and the brightest of the 16
samples, which says how uniform the pixel was.

There is no solar constant in the files for the 3.9 µm channel (ABI's files have none either).

### Quality flags

| `DQF` | Name in the file | Use |
|---|---|---|
| 0 | `good_pixel_qf` | use |
| 1 | `conditionally_usable_pixel_qf` | probably sound: a pixel beside a defect, a small offset of a scan line, a visible pixel averaged from fewer than 16 samples or containing a saturated one |
| 2 | `out_of_range_pixel_qf` | do not use: a transmission error, a corrupted line. The name is ABI's; here the flag means unusable for any reason |
| 3 | `no_value_pixel_qf` | scanned, but no measurement came through |
| 4 | `focal_plane_temperature_threshold_exceeded_qf` | never set |
| fill | | not scanned in this slot |

The flags come from an automated detection of image anomalies (bad scan lines, bit errors, missing blocks) run
on every source image and graded pixel by pixel. A count at the top of the range (1023) is flagged 1 in the
visible and 3.9 µm channels, where a very bright or hot target can truly reach it, and 2 in the other infrared
channels. A visible pixel takes the worst flag of its 16 samples.

### Pixels beyond the edge of the Earth

Where the scan reached past the edge of the Earth's disk (the limb), the measurements of space are kept in `Rad`
with their flag, as in NOAA's reprocessed GOES-R ABI L1b files. Mask them with the projection if you want the
Earth only: the notebook shows how.

### Scan time and solar angles

A full disk took about 26 minutes to scan. For solar zenith angles or for matching other observations use
`t + delta_time`, not the slot time.

### Navigation

Navigation is the assignment of a place on the Earth to each sample of the scan. Satellite manoeuvres and other operational
changes sometimes caused the navigation to be 
off by several kilometres and at times by much more. It was derived again for the whole record by matching
landmarks and coastlines against clear-sky reference images from GOES-R ABI, and is applied before the image is
put on the ABI grid. In an independent check against coastlines over two full years (GOES-8 1995 and GOES-9 1996),
the corrected navigation places 96 % of images within one 4 km infrared pixel of the coastline, against about 60
% for the navigation broadcast with the images; the median distance falls from about 0.9 to 0.3 pixel. Over the
whole record, a landmark measurement left out of the solution is reproduced to a median of 0.15 to 0.25 pixel,
depending on the satellite. Images for which no correction could be measured keep the navigation that was
broadcast with the image; the attribute `navigation_correction` says which was applied.

The value of a grid pixel is the nearest scanned sample. Nothing is interpolated, so an infrared value is
always a count the instrument reported.

## 5. Three records and their fills

A user of a climate record asks for GOES-East through a span of years and should not need to know which
satellite was on station. The files are therefore organised by **position**:

- **GOES-East** and **GOES-West** are continuous records. Each has a satellite of record: the one NOAA
  operated at the position at the time. If it took no image in a time slot (an outage, the nights around
  the equinoxes when the instrument was kept off to avoid directly sensing the Sun), the slot is filled from another GOES satellite, the
  nearest in longitude first, remapped to the record's grid. A slot is filled only when the satellite of record
  has nothing in it.
- **GOES-Central** (105° W) holds only the images of a satellite that was at 105° W. Nothing is remapped to it.

**The test for a fill is `substitute_for_platform_number`**: it holds the number of the satellite of record in
a fill and is missing in every other file. A fill also has the global attributes `position_served` and
`substitute_for`, and its file name carries the other satellite (`…_East_G10_…` in a year when GOES-8 was the
satellite of record).

**`remapped_viewpoint_flag` answers another question**: was the satellite more than 5° of longitude from the
centre of this grid when it took the image? That is set for every fill. It is also set when a
satellite of record served its position from elsewhere (GOES-8 at 90° W before it reached 75° W in February
1995); those files are not fills. The two position flags say the same in more detail: `position_served_flag`
is the record, `source_position_flag` where the satellite was.

![The GOES-East grid as its own satellite fills it, and in slots filled from GOES-Central and from GOES-West](figures/fills_goes_east.png)

*Three channel-4 files of the GOES-East record, each drawn as it is in the file. Left: a slot taken by the
satellite of record (GOES-13). Centre: a slot filled from GOES-Central while GOES-13 was out of service (GOES-14
at 105° W, 26 September 2012); 93 % of the grid's Earth pixels hold a value. Right: a slot filled from GOES-West
on a night when GOES-8 was kept off the Sun, in the eclipse season around the March equinox (GOES-10 at 135° W,
1 March 1999); 68 % hold a value. The three are different days. A fill holds the part of the Earth the other
satellite saw, placed where the grid says it is; the rest of the disk is empty.*

What to know about a fill:

- It shows the Earth from the other satellite's viewpoint, resampled to this grid. Viewing angles and cloud
  parallax are those of `satellite_subpoint_lon`, not of the grid's centre.
- It covers only the part of the disk both positions see, and it has no space pixels.
- Its time slot is the record's. GOES-West images start at :00 and :30 and GOES-East slots at :15 and :45. A
  GOES-West image that started at 06:00 fills the GOES-East slot of 06:15, so its pixels were scanned from about
  15 minutes before the slot time: `delta_time` is negative for them, and `time_bounds` starts before `t`.
- The Planck constants in the file are those of the satellite that took the image.

For a series seen from one viewpoint only, select `remapped_viewpoint_flag == 0`; this leaves out the fills
and the off-station months alike.

## 6. The store: one access point along time

Reading one pixel through a year from the files means opening 17,520 of them. The **store** removes that step.
It is an [Icechunk](https://icechunk.io) repository (a transactional form of Zarr) that holds no pixel data, only
the address of every compressed chunk inside the NetCDF files. A request through the store fetches the chunks
it needs and nothing else.

```
store/
    goes-east/                    one group per position
        t (t)                     every 30-minute slot of the record, a regular axis
        x, y, goes_imager_projection
        Rad_C01 … Rad_C06 (t, y, x)       DQF_Cxx, delta_time_Cxx, Rad_min_C01, Rad_max_C01
        present_C01 … present_C06 (t)     1 where the slot holds the channel
        planck_fk1_C04 (t), esun_C01 (t), platform_number (t), satellite_subpoint_lon (t), …
                                  every other variable of the files, along time
        provenance/               what differs from file to file: file names, checksums, versions
    goes-west/
    goes-central/
```

```python
import icechunk, xarray as xr

storage = icechunk.s3_storage(bucket="TODO-BUCKET-NAME", prefix="store", region="us-east-1", anonymous=True)
follow = icechunk.containers_credentials({"s3://TODO-BUCKET-NAME/": icechunk.s3_anonymous_credentials()})
repo = icechunk.Repository.open(storage, authorize_virtual_chunk_access=follow)
east = xr.open_zarr(repo.readonly_session("main").store, group="goes-east", consolidated=False, chunks=None,
                    decode_timedelta=False)

point = east.Rad_C04.sel(t=slice("2015-07-01", "2015-07-31")).isel(y=900, x=1200).load()
```

- **Open with `chunks=None`.** The time axis has several hundred thousand steps; with dask chunks xarray plans
  every chunk of it before reading. To use dask, select the time span first and chunk the selection.
- **The satellite is a variable.** `platform_number(t)` says who took each slot, and the Planck constants are
  arrays along time, so a change of satellite is handled by ordinary broadcasting.
- **A slot without data reads as missing.** `present_Cxx` is 1 where the slot has a file of the channel and 0
  where it has none. Channels 5 and 6 sit side by side, each present while its satellites served.
- `decode_timedelta=False` keeps `delta_time_Cxx` as seconds.
- **Values are those of the files**, bit for bit. The `provenance` group gives the file behind every slot and
  channel (`source_url_C04`) with its checksum.
- A single full image costs the same either way. The store pays off for a small region or a point through many
  slots: measured in development, one point through a year took about 30 seconds through the store and about
  30 minutes by downloading the files.

### Two examples from the tutorial notebook

Both read July 2015 of GOES-East through the store, from a machine in the bucket's AWS region.

![Brightness temperature at 10.7 µm over Miami, every 30 minutes of July 2015](figures/miami_july2015.png)

*One pixel through a month: the 1,488 slots of July 2015 over Miami, read in 2 to 3 seconds. The dips are cloud
tops passing over the city; the pixel is colder than 235 K in 43 slots, on 13 of the 31 days.*

![Daily cycle of deep convection over Florida and the adjacent Atlantic, July 2015](figures/daily_cycle_july2015.png)

*A region through a month: the share of each box colder than 235 K by local solar time, read in about 15
seconds. Over the Florida peninsula deep convection peaks between 16 and 17 h at 29 % of the box; over the
Atlantic box it stays below 6 %.*

## 7. Differences from GOES-R ABI L1b

The variables, units, packing and projection are ABI L1b's, so code written for ABI files runs on these with
little change. Check it against this list first:

| | GOES-R ABI L1b | GOES FCDR |
|---|---|---|
| Channel numbers | ABI bands 1 … 16 | the instrument's own (1 … 6 for GOES-8 to 15); `band_id:nearest_abi_band` names the closest ABI band; `band_wavelength` is always right |
| Grid | 0.5, 1 or 2 km | 4 km on the same fixed grid: one pixel covers 2 × 2 pixels of ABI's 2 km grid |
| GOES-West grid centre | 137° W | 137° W, although the satellites stood at 135° W |
| Visible | radiance in the instrument's band | nominal radiance for `esun` = 1600; mean of 4 × 4 samples |
| `t` | mid-point of the scan | start of the nominal time slot |
| Fill of `Rad` | top of the bit depth | 65535, because the top count (1023) is a valid, saturated value |
| Coverage of a file | the scene named in the file | whatever was scanned in the slot |
| File name | `OR_ABI-L1b-RadF-M6C13_G16_s…` | section 2 |
| Extra variables | | `delta_time`, `Rad_min`, `Rad_max`, the position flags, `satellite_subpoint_lon/lat`, `platform_number`, `count_to_radiance_*`, `repaired_scan_line_time_count` |

### Reading with satpy

[satpy](https://satpy.readthedocs.io)'s `abi_l1b` reader takes the band from the file name, where `C01`–`C16`
mean ABI bands, so it cannot be pointed at these files directly. The folder [satpy/](satpy/) holds a reader
configuration that uses satpy's own ABI file handler with the right names and bands:

```python
import os, glob
os.environ["SATPY_CONFIG_PATH"] = "/path/to/GOES-FCDR-docs/satpy"
from satpy import Scene

scn = Scene(reader="goes_fcdr", filenames=glob.glob("GOES_RADIANCES_CDR_*_d201507011745_*.nc"))
scn.load(["C01", "C04"])                    # reflectance (%) and brightness temperature (K)
```

Two limits of a configuration-only reader: `platform_name` is empty (the file's `platform_ID` is right), and
satpy offers its ABI composite recipes, which refer to ABI band numbers and do not apply.

## 8. Versions, limits, citation, contact

**Versions.** The product version is in every file name and in the `product_version` attribute. A new minor
release (`r01`) replaces files of the same major version; a major version is a reprocessing of the record.
An earlier release is not expected to stay in the bucket once a new one replaces it (`TODO`: to be
confirmed).

**Known limits.**

- Most slots are sectors, not full disks; coverage of a given place depends on the scan schedule of the day.
- GOES-Central is discontinuous.
- The IR radiance calibration is operational (section 4) - not yet climate-quality.
- Fills are seen from another longitude (section 5).
- Some gaps remain where no satellite scanned or no data survive, mostly in the 1990s.

**Sources.** The record is made from the archived GVAR imager data of NOAA (as McIDAS AREA files, public at
`s3://noaa-goes-area`), completed in 2026 with scans from the archive of the Space Science and Engineering
Center, University of Wisconsin–Madison.

**Citation and licence.** `TODO`: the DOI, the citation and the licence text are to be assigned.

**Contact.** Questions, problems and results: the [issue page](https://github.com/NCICS-GOES-FCDR-Team/GOES-FCDR-docs/issues) of the
GitHub repository.

**This repository** is kept at <https://gitlab.cicsnc.org/kknapp/goes-fcdr-docs>, with a copy at
<https://github.com/NCICS-GOES-FCDR-Team/GOES-FCDR-docs>.

*GOES FCDR project: NOAA National Centers for Environmental Information (NCEI) and the North Carolina Institute
for Climate Studies (NCICS), North Carolina State University.*
