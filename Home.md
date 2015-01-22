This wiki will augment the (to be posted!) PDF documentation files. Pages will be provided for the core [distributed-mcs framework](distributed-mcs-framework) Python package (core-mcs) and derivative packages customizes to support the GTAP and GCAM models.

# Distributed-MCS Framework
## Software Requirements
## Model setup
### GTAP/GEMPACK
### Compiling GCAM

## Core-MCS
This package provides features common to all customized packages based on the framework, such as handling of configuration files, logging, command-line parsing, Latin Hypercube sampling, running Monte Carlo simulations on Linux cluster, and so on.

## GTAP-MCS
GTAP-MCS customizes Core-MCS to add features unique to the GTAP environment, such as setting up the GTAP run-time environment for each Monte Carlo Trial, handling GEMPACK header archives (i.e., "HAR" files), generating GTAP input files (i.e., default.prm), parsing set definitions, etc.

## ILUC-MCS
This package customizes GTAP-MCS to add support for the Agro-ecological Zone Emission Factor (AEZ-EF) model, which calculates CO2e emissions associated with land use changes resulting from biofuel shocks.

## GCAM-MCS
GCAM-MCS customizes Core-MCS to add features unique to the GCAM environment, such as such as setting up the GCAM run-time environment for each Monte Carlo Trial, defining random variables, handling XML configuration files, XML database queries, etc.
