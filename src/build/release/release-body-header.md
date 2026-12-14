Notable improvements in this Release.

- `unit:MO` (month) now means the mean Julian month, as UCUM, UN/CEFACT Rec 20 and IEC 62720 define it, instead of the synodic month. The conversion multipliers of units built on it have changed
- Corrected misspelled quantity kind names (e.g. `RadiantEmmitance` → `RadiantExitance`) and unit symbols, and deprecated duplicates (e.g. `unit:MilLength` → `unit:MIL_Length`). Thanks to @mgberg
- Corrected the dimension vectors of the macroscopic cross-section quantity kinds (L⁻¹, not L²) and of `quantitykind:ThermalInertia` (now thermal effusivity, √(λρc_p)). Thanks to @lpupi for pointing out the former and @mgberg for fixing the latter
- Added `quantitykind:Absorbance` (decadic absorbance), distinct from `quantitykind:Absorptance`; the misnamed `quantitykind:TransmittanceDensity` is deprecated in its favour. Thanks to Gernot Rossi for pointing this out
- Fixed UCUM and Rec 20 codes that described the wrong unit (e.g. `unit:KiloCubicFT` was off by 10⁶)
- New meteorological quantity kinds, such as the mixing line slope and saturation vapour pressure slope used in contrail forecasting. Thanks to @miki4iaml

See the CHANGELOG for details.
