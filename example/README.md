# Example month

`MZS_MRR_2020-11_5min.nc` is November 2020 of the MRR-2 record at Mario
Zucchelli Station, taken unchanged from version 1.1.0 of the published
archive:

> Roversi, G., Bracci, A., and Baldini, L.: Vertically pointing doppler radar
> profiles (24 GHz Metek MRR-2) at Mario Zucchelli Station (Terra Nova Bay,
> Antarctica), aggregated to 5min, monthly netCDF archive, Zenodo, version
> 1.1.0, https://doi.org/10.5281/zenodo.25020486, 2026.

It is here so that both scripts run as soon as the package is unpacked. The
month carries 4561 five-minute steps at 53 % coverage, of which 310 contain
hydrometeors. It is one month of a four-year record and its shares are not the
published statistics: virga is 39.7 % of the bearing profiles here against
36.1 % over the four years, and the accumulation excess at the simulated
heights is much larger than over the record, because a single intense event
weighs heavily on one month.

Version 1.1.0 of the archive also carries `snowreach_class`, the class that
`snowreach.classify` gives each step with its defaults, and `W_tilt`, the
correction of the Doppler velocity for the tilt of the beam. The package reads
only `Ze` and `height`, so the two variables change nothing here.

Point the scripts at the full archive to reproduce the numbers of the paper.
The README at the top level says how.
