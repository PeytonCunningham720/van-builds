# 🚐 Custom Camper Van Conversions

Off-grid camper vans I've designed and built from start to finish. Each build has its own folder with a section-by-section write-up and photos: living space, kitchen, bed, garage, electrical, plumbing, heat, exterior, and cab.

## Builds

| | Build | Wheelbase | Battery | Solar | Water | Heat |
|---|---|---|---|---|---|---|
| <a href="./ram-promaster-159/"><img src="./ram-promaster-159/Exterior/main.jpg" width="220" alt="Ram ProMaster 159"></a> | **[Ram ProMaster](./ram-promaster-159/)** | 159" | 300Ah LiFePO4 | 400W | 39 gal | Espar |
| <a href="./mercedes-sprinter-144/"><img src="./mercedes-sprinter-144/Exterior/main.jpg" width="220" alt="Mercedes Sprinter 144"></a> | **[2019 Mercedes-Benz Sprinter 2500](./mercedes-sprinter-144/)** | 144" | 300Ah LiFePO4 | 390W | 35 gal | Espar Diesel |

## What Goes Into Every Build

- **Electrical:** full Victron ecosystem (LiFePO4, inverter/charger, SmartSolar MPPT, Orion DC-DC, Cerbo GX monitoring), 30A shore power
- **Heat & insulation:** Espar diesel heat, Thinsulate, radiant barrier, sound deadening
- **Kitchen:** propane cooktop with solenoid shutoff, 12V compressor fridge, Baltic birch cabinetry
- **Water:** wheel-well fresh tank, pump and accumulator, freeze protection
- **Connectivity:** Starlink Mini wired into the 12V system

## Adding a New Build

1. Copy [`_template/`](./_template/) to a new folder named `make-model-wheelbase` (for example `ford-transit-148`). If you build the same model twice, add the year: `ram-promaster-159-2025`.
2. Put photos in each section folder and name the lead photo `main.jpg`.
3. Fill in the folder's `README.md`.
4. Add a row to the **Builds** table above.
