# SiEPIC-Tool issues in KLayout 0.24.10:
* pya.Technology only introduced in 0.25. SiEPIC.utils.get_technology() needs to know the selected technology. Hence hardcoded default technology_name = 'EBeam' if version is < 0.25.
