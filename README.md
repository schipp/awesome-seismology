# Awesome Seismology [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Earthquakes, Earth's structure, and related methodology.

## Contents

- [Array seismology](#array-seismology)
- [Earthquake bulletins/catalogues](#earthquake-bulletinscatalogues)
- [Earthquake detection and location](#earthquake-detection-and-location)
- [Educational resources](#educational-resources)
- [Fault mechanics and rupture dynamics](#fault-mechanics-and-rupture-dynamics)
- [Fibre optic sensing](#fibre-optic-sensing)
- [Imaging](#imaging)
- [Interdisciplinary resources](#interdisciplinary-resources)
- [Inversion \& inference](#inversion--inference)
- [Machine learning](#machine-learning)
- [Marine seismology](#marine-seismology)
- [Observatory software](#observatory-software)
- [Raytracing](#raytracing)
- [Seismic data access](#seismic-data-access)
- [Seismic data handling](#seismic-data-handling)
- [Seismic hazard](#seismic-hazard)
- [Seismic interferometry and ambient noise](#seismic-interferometry-and-ambient-noise)
- [Source parameter estimation](#source-parameter-estimation)
- [Statistical seismology](#statistical-seismology)
- [Synthetic seismograms](#synthetic-seismograms)

## Array seismology

- [acoular](https://www.acoular.org) - Acoustic testing and source mapping software. ![python](assets/python.png)
- [B3AM](https://github.com/katrinloer/B3AM) & [B3Ampy](https://github.com/cl-finger/B3Ampy) - Toolbox for easy and fast beamforming analysis of three-component array data. ![matlab](assets/matlab.png) ![python](assets/python.png)
- [beampower](https://github.com/ebeauce/beampower) - Beamforming (or backprojection) of seismic signal for event detection and location. ![python](assets/python.png)
- [covseisnet](https://github.com/leonard-seydoux/covseisnet) - Array covariance matrix analysis. ![python](assets/python.png)
- [fast_beamforming](https://github.com/schipp/fast_beamforming) - Fast and efficient beamforming in Python. ![python](assets/python.png)
- [TwistPy](https://twistpy.org) - Toolbox for wavefield inertial sensing techniques. ![python](assets/python.png)

## Earthquake bulletins/catalogues

- [AFAD](https://deprem.afad.gov.tr/last-earthquakes?lang=1) - Bulletin of the Disaster and Emergency Management Authority, Türkiye.
- [BGR](https://www.szgrf.bgr.de) - Bulletin of the Federal Institute for Geosciences and Natural Resources, Germany.
- [CSN](https://www.csn.uchile.cl/sismologia/) - Bulletin of the Centro Sismológico Nacional, Universidad de Chile.
- [CWA](https://scweb.cwa.gov.tw/en-us/earthquake/data) - Bulletin of the Central Weather Administration Seismological Center, Taiwan.
- [Earthquakes Canada](https://earthquakescanada.nrcan.gc.ca/recent/index-en.php) - Bulletin of the Geological Survey of Canada, Canada.
- [EMSC](https://emsc-csem.org) - Bulletin of the Euro-Mediterranean Seismological Centre.
- [GEOFON](https://geofon.gfz-potsdam.de) - Bulletin of the GeoForschungsZentrum Potsdam, Germany.
- [GeoNet](https://www.geonet.org.nz/earthquake) - Bulletin of GeoNet, New Zealand.
- [Geoscience Australia](https://earthquakes.ga.gov.au) - Bulletin of Geoscience Australia, Australia.
- [Geosphere Austria](https://beta.geosphere.at/de/karten/aktuelle-erdbeben#tab=tablemode) - Bulletin of the Geosphere Austria.
- [Global CMT](https://www.globalcmt.org) - Bulletin of the Global Centroid-Moment-Tensor (CMT) Project.
- [IGN](https://www.ign.es/web/en/ign/portal/sis-catalogo-terremotos) - Bulletin of the Instituto Geografico Nacional, Spain.
- [IMO](https://en.vedur.is/earthquakes-and-volcanism/earthquakes/) - Bulletin of the Icelandic Met Office, Iceland.
- [INGV](https://www.ingv.it/en/resources-and-services/environment-earthquakes-and-volcanoes/newsletters) - Bulletin of the Instituto Nazionale Di Geofisicia e Vulcanologia, Italy.
- [ISC](https://www.isc.ac.uk/iscbulletin/) - Bulletin of the International Seismological Centre, UK.
- [ISC-EHB](https://www.isc.ac.uk/isc-ehb/) - Relocated subset of the ISC Bulletin using the EHB algorithm, the reference for global seismicity studies.
- [JMA](https://www.data.jma.go.jp/multi/quake/index.html?lang=en) - Bulletin of the Japan Meteorological Agency, Japan.
- [KOERI](http://www.koeri.boun.edu.tr/scripts/lst0.asp) - Bulletin of the Kandilli Observatory and Earthquake Research Institute, Boğaziçi University, Türkiye.
- [NCEDC](https://ncedc.org/ncedc/catalog-search.html) - Bulletin of the Northern California Earthquake Data Center, USA.
- [NOAA NCEI](https://www.ngdc.noaa.gov/hazel/view/hazards/earthquake/search) - Significant earthquake catalogue of the National Centers for Environmental Information, USA.
- [ROB](http://seismology.be/en) - Bulletin of the Royal Observatory of Belgium.
- [SCEDC](https://scedc.caltech.edu/eq-catalogs/index.html) - Bulletin of the Southern California Earthquake Data Center, USA.
- [SED](http://www.seismo.ethz.ch/en/home/) - Bulletin of the Swiss Seismological Service, Switzerland.
- [USGS](https://earthquake.usgs.gov/earthquakes/map/) - Bulletin of the US Geological Survey, USA.

## Earthquake detection and location

- [EQTransformer](https://github.com/smousavi05/EQTransformer) - AI-based earthquake signal detector and phase picker. ![python](assets/python.png)
- [PhaseNet](https://github.com/AI4EPS/PhaseNet) - Deep-neural-network-based seismic arrival time picking method. ![python](assets/python.png)
- [OBSTransformer](https://github.com/alirezaniki/OBSTransformer) - A Deep Learning Seismic Phase Picker for OBS Data. ![python](assets/python.png)
- [GaMMA](https://github.com/AI4EPS/GaMMA) - Gaussian Mixture Model Associator. ![python](assets/python.png)
- [PyOcto](https://github.com/yetinam/pyocto) - High-throughput seismic phase associator. ![python](assets/python.png)
- [QuakeMigrate](https://github.com/QuakeMigrate/QuakeMigrate) - Python package for automatic earthquake detection and location using waveform migration and stacking. ![python](assets/python.png)
- [BPMF](https://github.com/ebeauce/Seismic_BPMF) - Earthquake detection and location with GPU-accelerated processing. ![python](assets/python.png)
- [Qseek](https://github.com/pyrocko/qseek) - Data-driven earthquake detection, localisation and characterisation in large data sets. ![python](assets/python.png)
- [EQcorrscan](https://github.com/eqcorrscan/EQcorrscan) - Template matching and repeated-earthquake detection. ![python](assets/python.png)
- [NonLinLoc](https://github.com/alomax/NonLinLoc) - Non-Linear earthquake localization. ![c](assets/c.png)
- [GrowClust3D](https://github.com/dttrugman/GrowClust3D.jl) - Relative relocation of earthquake hypocenters based on waveform cross-correlation data. ![julia](assets/julia.png)
- [HypoDD](https://www.ldeo.columbia.edu/~felixw/hypoDD.html) - Double-difference earthquake location algorithm ![fortran](assets/fortran.png)
- [Simul2023](https://zenodo.org/records/10695070) - Inversion of earthquake data for 3-D velocity and hypocenters or 3-D Q. ![fortran](assets/fortran.png)
- [VELEST](https://seg.ethz.ch/software/velest.html) & [PyVelest](https://github.com/saeedsltm/PyVelest) - Simultaneous inversion of earthquake hypocenters and a minimum 1D velocity model. ![fortran](assets/fortran.png) ![python](assets/python.png)
- [QuakeStop](https://github.com/1fakhri/quakestop) - Earthquake early-warning safe-stop prototype for a metro line: STA/LTA triggers and a 2-of-3 station vote, validated on 73 replayed SCEDC/NCEDC/GEOFON events. ![c](assets/c.png)

## Educational resources

- [EarthScope in class](https://www.iris.edu/hq/inclass) - Classroom activities, visualisations and data-driven lesson plans for teaching seismology.
- [seismo-live](https://seismo-live.github.io) - Live jupyter notebooks for seismology. ![python](assets/python.png)

## Fault mechanics and rupture dynamics

- [PyQuake3D](https://github.com/Computational-Geophysics/PyQuake3D) - A Python tool for 3-D earthquake sequence simulations of seismic and aseismic slip. ![python](assets/python.png)
- [PyLith](https://github.com/geodynamics/pylith) - Finite-element simulations of dynamic and quasi-static crustal deformation, primarily earthquakes and volcanoes. ![python](assets/python.png)
- [QDYN](https://github.com/ydluo-c/qdyn) - A quasi-dynamic earthquake simulator. ![matlab](assets/matlab.png) ![python](assets/python.png)
- [SeisSol](https://seissol.org) - Software package for simulating wave propagation and dynamic rupture. ![cpp](assets/cpp.png)

## Fibre optic sensing

- [awesome-das](https://github.com/DAS-RCN/awesome-das) - Curated list of awesome resources for Distributed Acoustic Sensing (DAS).
- [DASCore](https://dascore.netlify.app) - Python library for distributed fiber optic sensing. ![python](assets/python.png)
- [DASPack](https://github.com/asleix/daspack) - Controlled data compression for Distributed Acoustic Sensing. ![python](assets/python.png)
- [dastools](https://git.gfz-potsdam.de/javier/dastools) - Tools to work with data generated by DAS systems. ![python](assets/python.png)
- [Lightguide](https://github.com/pyrocko/lightguide) - Package for handling, filtering and modelling Distributed Acoustic Sensing (DAS) data. ![python](assets/python.png)
- [Xdas](https://github.com/xdas-dev/xdas) - Python library for managing, processing and visualizing Distributed Acoustic Sensing (DAS) data. ![python](assets/python.png)

## Imaging

- [FLEXWIN](https://geodynamics.org/resources/flexwin) & [Pyflex](https://github.com/adjtomo/pyflex) - Automates the time-window selection problem for seismologists. ![fortran](assets/fortran.png) ![python](assets/python.png)
- [MSNoise-Tomo](https://github.com/ThomasLecocq/msnoise-tomo) - Plugin to the MSNoise framework for 2D tomography. ![python](assets/python.png)
- [Pyatoa](https://github.com/adjtomo/pyatoa) - Python's Adjoint Tomography Operations Assistant. ![python](assets/python.png)
- [PyGLImER](https://github.com/PyGLImER/PyGLImER) - Workflow to create a global database for Ps and Sp receiver function imaging. ![python](assets/python.png)
- [SeisFlows](https://github.com/adjtomo/seisflows) - Waveform inversion package that tackles the problems of seismic wavefield simulation, full waveform inversion, seismic migration, and adjoint tomography. ![python](assets/python.png)
- [SeisLib](https://github.com/fmagrini/seislib) - Python package that allows for obtaining seismic images of the sub-surface. ![python](assets/python.png)
- [swspy](https://github.com/TomSHudson/swspy/) - Python package for performing shear wave splitting in an automated manner. ![python](assets/python.png)

## Interdisciplinary resources

- [EPOS Platform](https://www.ics-c.epos-eu.org) - A multi-disciplinary open platform for integrated access
to Solid Earth science datasets.

## Inversion & inference

- [BayesBay](https://github.com/fmagrini/bayes-bay) - Generalised trans-dimensional and hierarchical Bayesian inference. ![python](assets/python.png)
- [GeoBED](https://github.com/dominik-strutz/GeoBED) - Optimal experimental design tailored to geoscientific applications. ![python](assets/python.png)
- [pyGIMLi](https://www.pygimli.org) - Multi-method modelling and inversion in geophysics. ![python](assets/python.png)

## Machine learning

- [DeepDenoiser](https://github.com/AI4EPS/DeepDenoiser) - Seismic signal denoising and decomposition using deep neural networks. ![python](assets/python.png)
- [EQS-Denoiser](https://github.com/niko-d/EarthquakeSeismogramDenoiser) - Earthquake seismogram denoiser. ![python](assets/python.png)
- [SeisBench](https://github.com/seisbench/seisbench) - Python toolbox for machine learning in seismology. ![python](assets/python.png)
- [scatseisnet](https://github.com/scatseisnet/scatseisnet) - Transform time series into scattering coefficients with a scattering network. ![python](assets/python.png)

## Marine seismology

- [obsinfo](https://gitlab.com/resif/smm/obsinfo) - A system for creating FDSN-standard data and metadata for
ocean bottom seismometers. ![python](assets/python.png)
- [OBSTools](https://github.com/nfsi-canada/OBStools) - Processing broadband ocean-bottom seismic data. ![python](assets/python.png)
- [OCloC (OBS Clock Correction)](https://ocloc.readthedocs.io/en/latest/index.html) - Detect and correct timing errors when using passive seismic records. ![python](assets/python.png)

## Observatory software

- [Antelope](https://brtt.com) - Real time Earth monitoring for a dynamic world.
- [Earthworm](https://gitlab.com/seismic-software/earthworm/) - Waveform and automatic earthquake processing software. ![c](assets/c.png)
- [SEISAN](https://seisan.info) - Earthquake analysis software. ![fortran](assets/fortran.png)
- [SeisComP](https://www.seiscomp.de) - Seismological software for data acquisition, processing, distribution and interactive analysis. ![cpp](assets/cpp.png)

## Raytracing

- [TauP](http://www.seis.sc.edu/taup/) - Seismic travel time calculator. ![java](assets/java.png)
- [Cake (pyrocko)](https://pyrocko.org/docs/current/apps/cake/) - 1D travel-time and ray-path computations. ![python](assets/python.png)
- [eikonalfm](https://github.com/kevinganster/eikonalfm) - Factorised Fast Marching Method in 2D and 3D for Python. ![python](assets/python.png)
- [scikit-fmm](https://github.com/scikit-fmm/scikit-fmm) - Fast Marching Method for Python. ![python](assets/python.png)
- [pykonal](https://github.com/malcolmw/pykonal) - Fast Marching Method in cartesian or spherical coordinates in 2 or 3 dimensions. ![python](assets/python.png)

## Seismic data access

- [EarthScope](https://ds.iris.edu/ds/nodes/dmc/data/) (formerly IRIS) - Waveform and event data access, US based.
- [EIDA (ORFEUS)](https://orfeus-eu.org/data/eida/) - Waveform and event data access, EU based.
- [FDSN network codes](https://www.fdsn.org/networks/) - List of all seismic network codes assigned by the FDSN.
- [PyWEED](https://github.com/iris-edu/pyweed) - An application for retrieving event-based seismic data. ![python](assets/python.png)
- [STEAD](https://github.com/smousavi05/STEAD) - STanford EArthquake Dataset (STEAD):A Global Data Set of Seismic Signals for AI.

## Seismic data handling

- [ObsPy](https://github.com/obspy/obspy/wiki/) - Python framework for processing seismological data. ![python](assets/python.png)
- [Pyrocko](https://pyrocko.org) - Open source seismology toolbox and library. ![python](assets/python.png)
- [SAC](https://ds.iris.edu/ds/nodes/dmc/software/downloads/sac/) - The classic interactive waveform analysis program for research seismologists.
- [SeisGo](https://github.com/xtyangpsp/SeisGo) - Ready-to-go Python toolbox for seismic data analysis. ![python](assets/python.png)
- [SeisKit.jl](https://github.com/JuliaEarth/SeisKit.jl) - Fast IO operations with SEG-Y files and other basic utilities for working with seismic data. ![julia](assets/julia.png)
- [Seismic Unix](https://github.com/JohnWStockwellJr/SeisUnix) - Seismic processing, research, and educational software package.
- [Seis.jl](https://github.com/anowacki/Seis.jl) - Open, fast and flexible framework for analysing seismic data in Julia. ![julia](assets/julia.png)
- [Vectorizing Legacy Seismograms](https://github.com/RDePlaen/VectorizationTools) - Tools & references for handling scanned legacy (analogue) seismograms.
- [Yasmine](https://github.com/iris-edu/yasmine-stationxml-editor) - Yet Another Station Metadata INformation Editor to create and edit geophysical station metadata information in FDSN stationXML format.

## Seismic hazard

- [Geopsy](https://www.geopsy.org) - Tools for ambient vibration analysis and site characterisation, including HVSR.
- [nshmp-haz](https://code.usgs.gov/ghsc/nshmp/nshmp-haz) - U.S. Geological Survey (USGS) National Seismic Hazard Model Project (NSHMP) codes for performing probabilistic seismic hazard (PSHA) and related analyses. ![java](assets/java.png)
- [OpenQuake Engine](https://github.com/gem/oq-engine) - Open source software that provides calculation and assessment of seismic hazard, risk and decision-making tools. ![python](assets/python.png)
- [strata](https://github.com/arkottke/strata) & [pystrata](https://github.com/arkottke/pystrata) - Site response program featuring simulated profiles, random vibration theory, and a graphical user interface. ![cpp](assets/cpp.png) ![python](assets/python.png)

## Seismic interferometry and ambient noise

- [MSNoise](http://www.msnoise.org) - Python package for monitoring using ambient seismic noise. ![python](assets/python.png)
- [NoisePy](https://github.com/noisepy/NoisePy) - Fast and easy computation of ambient noise cross-correlation functions. ![python](assets/python.png)
- [noisi](https://github.com/lermert/noisi) - Ambient noise cross-correlation modeling and inversion. ![python](assets/python.png)
- [SANS](https://sans.ethz.ch) - Seismic ambient noise source maps.
- [SeisNoise.jl](https://github.com/JuliaSeismo/SeisNoise.jl) - Fast and easy ambient noise cross-correlation. ![julia](assets/julia.png)
- [SeisMIC](https://github.com/PeterMakus/SeisMIC) - Seismological monitoring using interferometric concepts. ![python](assets/python.png)
- [WMSAN](https://github.com/lystom/WMSAN) - Wave model sources of ambient noise. ![python](assets/python.png)

## Source parameter estimation

- [Grond (pyrocko)](https://pyrocko.org/grond) - Probabilistic source optimization. ![python](assets/python.png)
- [BEAT (pyrocko)](https://pyrocko.org/beat) - Bayesian Earthquake Analysis Tool. ![python](assets/python.png)
- [focmec](https://seiscode.iris.washington.edu/projects/focmec) - Package for determining and displaying earthquake focal mechanisms.
- [SKHASH](https://code.usgs.gov/esc/SKHASH) - Earthquake focal mechanism inversions. ![python](assets/python.png)

## Statistical seismology

- [ETAS](https://github.com/jalilian/ETAS) - Fitting the space-time epidemic-type aftershock sequence (ETAS) model to earthquake data. ![r](assets/r.png)
- [pyCSEP](https://github.com/cseptesting/pycsep) - Build and evaluate their earthquake forecasts. ![python](assets/python.png)
- [SeismoStats](https://github.com/swiss-seismological-service/SeismoStats) - A Python package for seismicity analysis. ![python](assets/python.png)

## Synthetic seismograms

- [AxiSEM](https://github.com/geodynamics/axisem) - Axially symmetric Spectral Element Method (2.5D). ![fortran](assets/fortran.png)
- [AxiSEM3D](https://github.com/AxiSEMunity/AxiSEM3D) - Axially symmetric Spectral Element Method (3D). ![cpp](assets/cpp.png)
- [Axitra](https://github.com/coutanto/axitra) - Seismograms in 3D plane layered medium. ![fortran](assets/fortran.png) ![python](assets/python.png)
- [Computer Programs in Seismology](https://github.com/rbherrmann/ComputerProgramsSeismology) - Package of programs for making synthetic seismograms.
- [disba](https://github.com/keurfonluu/disba) - Surface wave dispersion modeling. ![python](assets/python.png)
- [ELM2D-DAS](https://git.dias.ie/seismology/elm2d-das) - Simulate DAS strain records using Discrete Particle Schemes. ![python](assets/python.png)
- [Fomosto (pyrocko)](https://pyrocko.org/docs/current/apps/fomosto/) - Calculate and manage Green's function databases. ![python](assets/python.png)
- [instaseis](https://instaseis.net) - Instant global seismograms based on a broadband waveform database. ![python](assets/python.png)
- [Mineos](https://github.com/geodynamics/mineos) - Compute synthetic seismograms in a spherically symmetric non-rotating Earth by summing normal modes. ![fortran](assets/fortran.png)
- [PyFK](https://github.com/ziyixi/pyfk) - Python port of FK used to calculate the Green's function and the synthetic waveforms for the 1D Earth model. ![python](assets/python.png)
- [SPECFEM](https://specfem.org) - Open-source spectral-element method software codes for computational seismology. ![fortran](assets/fortran.png) ![c](assets/c.png)
- [SW4](https://github.com/geodynamics/sw4) - Seismic waves, 4th order accuracy. ![fortran](assets/fortran.png) ![cpp](assets/cpp.png)
