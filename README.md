# Solar Cell Modelling in MATLAB

A MATLAB model of a photovoltaic cell based on the **single-diode equivalent circuit**, covering parameter extraction from datasheet points and I–V behaviour as temperature and irradiance change.

## Method

- **Photocurrent:** scales the short-circuit current with irradiance and temperature (`IrradianceCurrent.m`).
- **Diode saturation current:** found at standard test conditions from the open-circuit voltage (`ReverseCurrentSTC.m`), then corrected for temperature using the band-gap voltage (`ReverseCurrent.m`).
- **Implicit I–V equation:** solved for the cell current with the **Newton–Raphson method** (`currentNewton.m`).
- **Parameter extraction:** `modelDesigner.m` searches the diode ideality factor, series resistance and shunt resistance so that the model matches three datasheet points: short-circuit current, open-circuit voltage and the maximum power point.

The live script `SolarCellproj.mlx` ties these steps together and plots the resulting curves.

## Files

| File | Purpose |
|---|---|
| `SolarCellproj.mlx` | Main live script |
| `modelDesigner.m` | Fits the ideality factor, Rs and Rsh to datasheet points |
| `currentNewton.m` | Newton–Raphson solver for the cell current |
| `IrradianceCurrent.m` | Light-generated current against temperature and irradiance |
| `ReverseCurrentSTC.m`, `ReverseCurrent.m` | Diode saturation current at STC and at temperature |

Run `SolarCellproj.mlx` in MATLAB.
