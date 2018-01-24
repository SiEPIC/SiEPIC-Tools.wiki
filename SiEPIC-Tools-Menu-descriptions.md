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
- Export the present layout as a netlist, and simulate the circuit. Requires a Laser and detector to be included in the layout.
## Circuit Simulation: Lumerical Interconnect, Monte Carlo
- Same as above, except perform several simulations, taking into account the correlations due to the layout
## Circuit Simulation: Lumerical Interconnect, Update Netlist
- Repeat a simulation after you change the parameters
## Component: show Compact Model in Lumerical Interconnect
- Perform a simulation for the selected component. User chooses which pin to inject light into, and INTERCONNECT will plot the component response versus wavelength for all the ports.

## Component: component FDTD simulations for S-Parameters, create Compact Model

This function does the following:
- reads the file FDTD.xml to configure the fabrication process and simulation parameters
  - one for each technology, located anywhere in the respective "tech" folder. You can edit this file using an external editor to configure the default parameters. If the technology is installed via the Package Manager, note that the file will get over-written the next time the package is updated.
- present a GUI letting the user change the FDTD parameters. Some of the parameters that need more explanation:
  - mode_selection: "1" = TE, "2" = TM, "1,2" = TE and TM.  Presently TM doesn't work correctly.
  - convergence_tests: 1 = True, 0 = False. This performs rapid FDTD simulations with a sweep of the simulation boundary to make sure it is large enough. This is particularly important for sub-wavelength grating devices, where the mode source may be in the strip waveguide and highly confined, but the light propagating in the device has a large mode area (low effective index), hence requires a much larger simulation region.
  - mesh_accuracy: value from 1 to 8. 1 is a fast simulation to verify that everything is working. 3 or 4 is typically sufficiently accurate.
  - Perform-quick-corner-analysis, Perform-final-corner-analysis: not yet implemented

- auto export the layout (as polygons) for the selected device.
- configure FDTD using Component and Pin information; FDTD Ports with correct direction, polarization (single mode, or simulate for multiple modes).
- run a single simulation: user can verify it is working
- perform convergence testing on Z-span
- run sparam simulation, save dat file
- create an INTC element, import S-param data, create an SVG icon from polygon, save the element into the Custom CML
  - once the component is in the INTC library, the user can use it to make circuits, e.g., an interferometer using two splitters.

The S-Parameter file will be an NxNxW matrix, where N = Number of Ports X Number of Modes per port, and W = number of wavelength points (frequency_points_monitor).  Example, YBranch for TE & TM simulation will be a 6x6 matrix. This will take a total of 6 FDTD simulations (injection into each port, and for each polarization).



# Measurement Data

## Fetch measurement data from GitHub

Load measurement data from GitHub, save to disk, and plot

Identify opt_in circuit, using one of:
 - selected opt_in Text objects
 - GUI
    - All - first option
    - Individual - selected

Query GitHub to find measurement data for opt_in label(s)

Get data, one of:
 - All
 - Individual


## Measurement vs Simulation, from opt_in label

Identify opt_in labels, and find the circuit(s) , using one of:
 - selected opt_in Text objects
 - GUI
    - All - first option
    - Individual - selected

Fetch measurement data from GitHub
Run simulation

Plot data together

[![Tools measurement versus simulation](https://img.youtube.com/vi/O8bccXufD90/0.jpg)](http://www.youtube.com/watch?v=O8bccXufD90 "SiEPIC-Tools measurement versus simulation")

<http://www.youtube.com/watch?v=O8bccXufD90>