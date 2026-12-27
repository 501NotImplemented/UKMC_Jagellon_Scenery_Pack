# UKMC Jagellon Scenery

Jagellon (Черляни, Cherliany) airfield, Lviv Region, Ukraine, for **X-Plane 12** and **Microsoft Flight Simulator 2024**: the control tower, four arched hangars, the operations building, the hotel and the pipe stacks on the closed part of the runway, modelled for this airfield.

| | |
|---|---|
| Code | UKMC |
| Position | 49.735 N, 23.677 E, 883 ft |
| Runways | 13/31 asphalt, 1201 x 30 m; 13R/31L grass, 1423 x 60 m |
| Stands | A1–A10 on the apron, 1–5 on the grass and by the hangars, 4 at the hangar doors |

Do not use this scenery for real-world navigation.

## About the airfield

Jagellon lies by the village of Cherliany, 5 km south-east of Horodok and 26 km from Lviv, on the site of the former Cherliany (Horodok) air base.

- **Air base.** An airfield was already under construction here in June 1941. After the war it was a Soviet base for fighters and later bombers: the 230th Bomber Aviation Regiment flew the Tu-2, Il-28, Yak-28 and Su-24 from here between 1951 and 1992. The last regiment, the 69th with Su-24M, was disbanded in 2000, and the buildings stood empty for years.
- **Civil airfield.** It was later reopened for private and sport flying, with a flying school and a parachute club, under the name of King Władysław II Jagiełło (Jogaila), who often stayed at his estate in Horodok.

The original runway was about 2.5 km long. Today's runway 13/31 uses 1200 m of it, and the rest is closed.

Sources, in Ukrainian: Wikipedia on the [airfield](https://uk.wikipedia.org/wiki/%D0%A7%D0%B5%D1%80%D0%BB%D1%8F%D0%BD%D0%B8_%28%D0%B0%D0%B5%D1%80%D0%BE%D0%B4%D1%80%D0%BE%D0%BC%29) and the [air base](https://uk.wikipedia.org/wiki/%D0%A7%D0%B5%D1%80%D0%BB%D1%8F%D0%BD%D0%B8_%28%D0%B0%D0%B2%D1%96%D0%B0%D0%B1%D0%B0%D0%B7%D0%B0%29), the [airfield's own site](http://www.jagellon.com/history-cherlany-airbase), [Radio Svoboda, 2016](https://www.radiosvoboda.org/a/27938653.html). They describe the airfield as it was before 2022.

## Screenshots

![Airfield from the air: apron, hangars, hotel and the lake behind them](docs/overview.jpg)

| | |
|---|---|
| ![Concrete apron with taxi lines and parked aircraft](docs/apron.jpg) | ![Arched hangars and the concrete in front of them](docs/hangars.jpg) |
| ![Operations building, control tower and hangars behind the tent](docs/tower.jpg) | ![Hotel with the parking area](docs/hotel.jpg) |
| ![Runway 13 with the closed part in front of it](docs/runway.jpg) | ![Pipes stacked on the closed part of the runway](docs/pipes.jpg) |
| ![Bell 206 parked at the open hangar](docs/helicopter.jpg) | ![Robin DR400 parked at a hangar](docs/aircraft.jpg) |
| ![Hotel under a street lamp at dusk](docs/night_hotel.jpg) | ![Lamps over the hangar doors at dusk](docs/night_hangars.jpg) |

Taken in X-Plane 12. The surrounding terrain and forests come from other add-ons, and so does the row of aircraft on the apron. The parked aircraft at the hangar is picked by X-Plane from the installed libraries, so yours may be another type.

**Microsoft Flight Simulator 2024**

![Airfield from the air: apron, hangars, hotel and the lake behind them](docs/msfs_overview.jpg)

| | |
|---|---|
| ![Concrete apron with taxi lines and parked aircraft](docs/msfs_apron.jpg) | ![Arched hangars and the concrete in front of them](docs/msfs_hangars.jpg) |
| ![Operations building, control tower and hangars behind the tent](docs/msfs_tower.jpg) | ![Runway 13 with the closed part in front of it](docs/msfs_runway.jpg) |
| ![Pipes stacked on the closed part of the runway](docs/msfs_pipes.jpg) | ![Hotel with the parking area](docs/msfs_hotel.jpg) |
| ![Concrete aircraft shelter](docs/msfs_shelter.jpg) | ![Number of stand A3 on the apron](docs/msfs_stand.jpg) |
| ![Bell 206 parked at the open hangar](docs/msfs_helicopter.jpg) | ![Robin DR400 parked at a hangar](docs/msfs_aircraft.jpg) |
| ![Hotel with lit windows at night](docs/msfs_night_hotel.jpg) | ![Hangars and tower with lit windows at night](docs/msfs_night.jpg) |

Some aircraft in the MSFS pictures are parked there by the simulator and are not part of the package.

## Install

Download the file for your simulator from the [latest release](https://github.com/501NotImplemented/UKMC_Jagellon_Scenery_Pack/releases/latest).

### X-Plane 12

1. Unpack the `Jagellon_Scenery_Pack` folder from `UKMC_Jagellon_XPlane12_<version>.zip` into `X-Plane 12/Custom Scenery`.
2. Install [UA_Airfields_Library](https://github.com/501NotImplemented/UA_Airfields_Library/releases/latest) 1.0.0 or newer (2.1 GB), also into `Custom Scenery`.
3. Restart X-Plane. In `scenery_packs.ini` keep the airfield above simHeaven, orthophotos and meshes.

### MSFS 2024

1. Unpack the `uaairfields-airport-uk61` folder from `UKMC_Jagellon_MSFS2024_<version>.zip` into the `Community` folder.
2. Restart the simulator and look for **UK61** on the map. No libraries are needed.

> **MSFS uses the wrong code for this airfield.** The correct code is **UKMC**, but MSFS 2024 gives it to Korniyivka, a small airfield in Kyiv Region, and lists Jagellon as `UK61`. An add-on cannot rename an airfield whose code is already in the simulator, so the MSFS version keeps `UK61`. In X-Plane 12 the code is UKMC.

If you have an older copy of the folder, replace it completely.

## Differences in the MSFS version

The MSFS version is generated from the X-Plane one, so the layout is the same. Some parts cannot be copied as they are:

| In X-Plane | In MSFS |
|---|---|
| Parked helicopter and aeroplane of the X-Plane library | Bell 206 and Robin DR400 models from FlightGear, see [CREDITS.md](CREDITS.md) |
| Other objects and fences of the standard X-Plane library | Similar objects from UA_Airfields_Library, or simple models made for this package, in the same places |
| Forests, bushes and single trees | MSFS vegetation of a similar kind; the exact trees differ |
| Lights and lit windows of the buildings | MSFS lights at the same points and lit windows, on at night |
| Glass that is lit at night is transparent by day | Dark opaque glass, because MSFS does not light a transparent pane |
| Flat ground under the buildings | The MSFS terrain is uneven here, so since 1.0.1 the package levels it under the hangars, the tower, the operations building, the tent and the hotel |
| Layout drawn over Esri World Imagery | The whole layout is moved 7.7 m west and 3.9 m south to match the MSFS aerial imagery |

Not carried over: the rows of parked cars by the hotel, two rubbish bins, a baggage dolly, one small outbuilding, the ruined building and the worn tracks in the grass. Taxi routes for AI and ATC are included but have not been tested.

## Repository

- `X-Plane 12/Jagellon_Scenery_Pack`: the ready pack with its WED project (`earth.wed.xml`)
- `MSFS 2024/ua-airfields-uk61`: the project for the MSFS 2024 SDK. Build it with `fspackagetool ua-airfields-uk61.xml`; the built package is in the release only.

## Licence

GNU GPL version 3, see [LICENSE](LICENSE), except the third-party parts listed in [CREDITS.md](CREDITS.md).
