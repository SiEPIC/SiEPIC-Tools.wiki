# SiEPIC-Tool issues in KLayout 0.24.10:
* pya.Technology only introduced in 0.25. SiEPIC.utils.get_technology() needs to know the selected technology. "lv.active_cellview().technology" crashes in KLayout 0.24.10 when loading a GDS file containing PCells which call get_technology() (technology not defined yet?). Hence hardcoded technology_name = 'EBeam' if version is < 0.25.
