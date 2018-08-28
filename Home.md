###  Welcome to the SeismicVelocityAnalysis wiki!
Seismic has velocity data in various formats, some are simple ASCII flat files of time vs stacking velocities, others have segy volumes of either stacking velocities or migrated velocities. 

The current approach is to analyse these velocities for the sole purpose of using them in depth conversion. The concept is based on converting whatever seismic velocities are in to time depth pairs at the specified locations. The time-depth pairs are then fitted by quadratic functions resulting in three coefficients per location. By mapping these coefficients, i.e. gridding these coefficients over the whole area of interest we end up with 3 grids, each representing a coefficient of the quadratic.
