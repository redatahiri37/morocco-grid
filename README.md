# morocco-grid — archived

> **This repository is no longer maintained.**
> The Morocco map now lives at **[energy.wattu.org](https://energy.wattu.org/#country=morocco)**
> ([source](https://github.com/redatahiri37/morocco-energy-digital-map)).
> It is the single, checked source for Moroccan plants, grid and digital
> infrastructure. Open issues and corrections there, not here.

*Version française plus bas.*

## Why it was archived

Two repositories kept their own hand-typed list of Moroccan power plants, and
the two drifted apart. On a plant-by-plant check against the WRI Global Power
Plant Database, OpenStreetMap and Wikipedia, both lists had errors. Those in this
repository's `data/morocco/power-plants.geojson`:

| Plant | Problem here |
|---|---|
| Akhfennir wind | placed about 140 km from the wind farm, split in two 100 MW phases (197 MW in all) |
| Hassan I dam | placed about 180 km from the dam |
| Idriss I dam | placed about 70 km away |
| Tahaddart | placed about 40 km away |
| Taza wind | 150 MW; the farm has 27 turbines, 87 MW |
| Nador West Med coal | no such plant is built or planned |
| Hassan II pumped storage | no such project found |

The energy map had its own errors (its Taza point sat near Ouezzane, 200 km
off); they were fixed in the same pass.

Rather than fix two lists, one was kept: the energy map, where every plant
carries a source and, where one exists, a WRI identifier that CI checks for
capacity, position and fuel.

## What moved to the energy map

The plants this list had and the energy map lacked were ported in
[morocco-energy-digital-map#117](https://github.com/redatahiri37/morocco-energy-digital-map/pull/117),
each one checked first:

- wind: Akhfennir, Amogdoul, Foum El Oued, Haouma, Khalladi, Tanger I, Midelt, Aftissat;
- coal: Jerada;
- hydro: Allal Al Fassi and Hassan I dams;
- Taza wind, corrected on the energy map (position and capacity).

Not ported, because no verified position was found: Noor Laâyoune and Noor
Boujdour solar, Boujdour wind, and the planned Tiskrad, Jbel Lahdid, Tanger II,
Noor Atlas and Sebkhate Tah. They can be added to the energy map once a
source gives their location.

## What stays here

The code and data are kept read-only for the record. `ENGINEERING.md` still
describes the integrity checks written for this repository; the same ideas run
in the energy map's CI. Do not reuse `data/morocco/*.geojson` without checking
it against the energy map first.

---

## Version française

> **Ce dépôt n'est plus maintenu.** La carte du Maroc se trouve désormais sur
> **[energy.wattu.org](https://energy.wattu.org/fr/#country=morocco)**
> ([code source](https://github.com/redatahiri37/morocco-energy-digital-map)),
> qui est la source unique et vérifiée pour les centrales, le réseau et les
> infrastructures numériques du Maroc. Signalez les erreurs là-bas.

Les deux dépôts tenaient chacun leur liste de centrales, et ces listes avaient
divergé. Vérifiée centrale par centrale (base WRI, OpenStreetMap, Wikipédia),
celle d'ici contenait des positions fausses (Akhfennir à environ 140 km,
barrage Hassan Ier à 180 km, Idriss Ier à 70 km, Tahaddart à 40 km), une
puissance fausse pour Taza (150 MW au lieu de 87) et deux centrales qui
n'existent pas (charbon de Nador West Med, STEP Hassan II). Les centrales
manquantes sur la carte énergie y ont été ajoutées après vérification ; les
autres attendent une position fiable. Les données de ce dépôt restent
consultables mais ne doivent pas être réutilisées sans contrôle.
