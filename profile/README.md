# PyFinder-Dev

PyFinder listens for EMSC earthquake alerts, collects seismic observations
and runs [FinDer](https://docs.gempa.de/sed-eew/current/apps/scfinder.html).
A separate ShakeMap service produces maps from the selected solution.
You can also replay selected events.

## Install PyFinder and ShakeMap

Follow the [Mac and Linux guide](https://github.com/pyfinder-dev/pyfinder-deploy)
to download the three repositories and prepare Python.
Already have the VS30 or topography grids? [Reuse your local files](https://github.com/pyfinder-dev/pyfinder-deploy/blob/master/docs/data-preparation.md#use-files-you-already-have)
to avoid downloading up to 860 MB. In `pyfinder-deploy`,
run **`make install`** to start ShakeMap and check the connection.
PyFinder stays offline until you run **`make start`**, review pending work
and confirm live processing.

| Repository | What it provides |
| --- | --- |
| [pyfinder-deploy](https://github.com/pyfinder-dev/pyfinder-deploy) | Installation, shared storage, startup and shutdown |
| [pyfinder](https://github.com/pyfinder-dev/pyfinder) | Event scheduling, FinDer execution, playback and email alerts |
| [shakemap-docker](https://github.com/pyfinder-dev/shakemap-docker) | ShakeMap calculation service, REST API and host command line |

The `pyfinder-docker` container runs PyFinder and includes
[paramws-clients](https://github.com/pyfinder-dev/paramws-clients)
to request observations.

## History

PyFinder began in the [DT-GEO project](https://dtgeo.eu) and continues
independently. The [original DTC-E6 repository](https://github.com/DT-Geo-SED-ETHZ/DTC-E6)
preserves that work.

## Future roadmap

- Development of additional parametric web services to extend the capabilities of PyFinder.
- Implementation of direct bindings to the FinDer library to improve performance and usability.
- Continued enhancement of Docker support for easier deployment and scalability.

## License

[PyFinder’s MIT license](https://github.com/pyfinder-dev/pyfinder/blob/master/LICENSE)
covers the wrapper. FinDer is closed source and licensed separately.
