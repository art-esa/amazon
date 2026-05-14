14/05/2026

v1

Artemis Vrettou



The file contains:



Lat, Lon, ht\_wgs84, ht\_ortho, beam\_id, time\_stamp\_UTC, time\_stamp, slope\_cross, slope\_error, slope\_along, body\_type, body\_id, transect\_length, source\_file.



Lat: Transect latitude

Lon: Transect longitude

ht\_wgs84: Mean geodetic height of the transect with respect to the WGS84 ellipsoid, determined as the mean of all filtered short segment height values in the transect. 

ht\_ortho: Mean orthometric height of the transect with respect to the EGM2008 geoid, determined as the mean of all filtered short segment height values in the transect. 

beam\_id: Laser beam identifier: gt1r, gt1l, gt2r, gt2l, gt3r, gt3l

time\_stamp\_UTC: mean time of the pass for the transect

time\_stamp: seconds since 01-01-2028

slope\_cross: Along-track slope of the observed transect in the direction of crossing, determined by linear fit of all filtered ATL13 short segment orthometric height values in the transect. 

slope\_error: Root mean squared error of the linear fit of filtered orthometric short segment heights along the observed transect. 

slope\_along: Mean ATL13 along track water body surface slope, as 

reported per short segment ID per water body. 

body\_type: self-explanatory --Type of Inland Water Body, where 1=Lake, 2=Known Reservoir, 3=(Reserved for future use), 4=Ephemeral Water, 5=River, 6=Estuary or Bay, 7=Coastal Water, 8=Reserved, 9=Reserved 

body\_id: Identifying signature of an individual inland water body. Each body of water is represented by a unique numeric value. 

transect\_length: Length of the transect, determined as the distance from the first filtered observed reference photon in the water body to the final filtered observed photon in the body. 

source\_file: self-explanatory



### Notes

1. slope cross and slope along can be misleading titles - to be completely honest i'm not sure I understand what I read and in the sake of time I haven't gotten into the ATBD as much for the slope
2. I haven't done any specific filtering (with regards to the water body type), so that I don't leave out sth that can potentially be useful, but I have included body type and the definition of the flags, so you can do it if you want it. 



### Unknown words - Definitions

Inland Water Body: An ATL13/22 inland water body is defined as a contiguous continental water body of the following types: lakes and reservoirs greater than about 0.1km2, rivers greater than about 50-100m wide, transitional water including estuaries and bays, and a near-shore 7km buffer.  In aggregate, the number of water bodies defined above is globally about 1.5 million.  In ATL13/22,  each water body is defined by a unique ID using publicly available masks and datasets.  The project endeavors to include the most accurate and updated mask available, which also serves the advantage of being consistent with evelopments within future missions such as the Surface Water Ocean Topography (SWOT) mission. 



Transect: ATL13/22 water bodies are identified by a set of polygons in shape-file format.  An ICESat-2 transect is any portion of an ICESat-2 beam crossing over a single water body that is interrupted by land, say due to islands, bays, or peninsulas.  An ICESat-2 crossing with no land interruptions would have a single transect.  An ICESat-2 crossing with a single island would have two transects.  It is possible that an island interrupting one beam is not in the path of another beam.  Therefore, each of the six ICESat-2 beams may have a different number and/or location of transects on that particular crossing. 

For ATL13/22 non-land portion of the coastal buffer shapes that abut the adjacent ocean or river, and for the upstream and downstream sides of the river reaches shape that abut another reach, there is no land on the sides.  In these cases, the transect is defined as the distance between the shape edge and the land. 



(Short) Segment: Groups of 75 photons for rivers, 100 photons for all other water bodies



photon<segment<transect

