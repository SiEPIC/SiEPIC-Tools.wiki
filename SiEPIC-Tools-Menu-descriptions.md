# SiEPIC Initialization

# Waveguides

## Waveguide from Path
## Waveguide to Path
## Measure Wavelength Length Difference
## Measure Waveguide Length
## Reside Waveguide
## Heal Waveguides


# Layout

## Snap Components
## Delete Extra Top Cells
## Compute Areas
## Automated Coordinate Extraction
## Automated A* Routing

# Example Layouts
Examples of scripted layout implementation.

# Verification

## Text and netlist generation
## Remote Calibre DRC
## Connectivity Layout Check

# Simulation

## Setup Lumerical INTERCONNECT and CML

- Configure the system path environment variable so that KLayout can find Lumerical tools (requires a restart of KLayout)
- Run Lumerical INTERCONNECT tool to check it works
- Load the Lumerical Python API
- Install the Compact Model Library (CML) for the presently active Technology
- Get a list of all components in the CMLs so that KLayout can perform verification checks later

## Check component compact models and parameters
- Check if all components in the present layout have associated Compact Models in Lumerical INTERCONNECT. Do this before running a simulation.

## Circuit Simulation: Lumerical Interconnect
## Circuit Simulation: Lumerical Interconnect, Monte Carlo
## Circuit Simulation: Lumerical Interconnect, Update Netlist
## Component: show Conmpact Model in Lumerical Interconnect


