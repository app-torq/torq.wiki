# Vehicle catalog

The vehicle form can fill in make, model, generation and technical data from a catalog that ships with torq. It covers cars and, since v1.8.0, motorcycles. Lookups never leave your server and need no API key. Every field also accepts your own text, so unlisted vehicles, imports and engine swaps can always be saved.

```mermaid
flowchart LR
    H["HSN / TSN\n(fields 2.1 & 2.2)"] --> HM["Fills make & model"]
    C["Car cascade"] --> C1["Make → Model → Chassis code → Engine"]
    C1 --> CD["Fills engine code, power,\ndisplacement & fuel"]
    M["Motorcycle cascade"] --> M1["Make → Model → Version"]
    M1 --> MD["Fills displacement,\npower & fuel"]
```

## HSN/TSN quick-fill

Type the manufacturer and type key from the German registration certificate (Zulassungsbescheinigung Teil I, fields 2.1 and 2.2) to fill make and model. If several variants share a key, torq offers them to pick from. **Undo** reverts the fill. This works for cars and motorcycles alike.

## Make → model → chassis code → engine

The searchable lists cascade: picking an engine fills engine code, power, displacement and fuel type.

- **Model names follow your language**, e.g. "C-Class" in English and "C-Klasse" in German.
- **Generations are chassis codes** where known (W203, S203, E46, Golf IV (1J), Astra H), with body style and production years as extra detail. Covered: Mercedes-Benz, BMW, Volkswagen, Audi, Porsche and Opel. Other makes show the production years.

## Motorcycles: make → model → version

With the vehicle type set to **Motorcycle**, the lists suggest motorcycles only, and cars don't see them. Motorcycles have no generations: the step after the model lists its **versions** with displacement, power and the years they were first registered, e.g. "821 cm³ · 82 kW · 2015–2020". Picking one fills displacement, power and fuel type. See [Motorcycles](Motorcycles).

The motorcycle catalog lists what is registered in the Netherlands, which covers almost every model sold in Europe. Model names are cleaned up (spellings merged, power suffixes such as "(74 KW)" turned into versions), but a few models appear under their type code as registered, e.g. Yamaha "MTN690".

> [!TIP]
> The chassis codes come from a hand-maintained table, [`chassis.txt`](https://github.com/app-torq/torq/blob/main/internal/catalog/catalogsync/chassis.txt), because the data sources only carry production years. Motorcycle name corrections live in [`motorcycles.txt`](https://github.com/app-torq/torq/blob/main/internal/catalog/catalogsync/motorcycles.txt). Corrections and additions are welcome as pull requests.

## Updating the catalog

The catalog is imported into the database on first start and after an upgrade that bundles newer data. Administrators can also refresh it online under **Settings → About & data sources → Update now**: torq downloads the current KBA FZ 6 list, the latest vehicle-makes-models data and the RDW motorcycle data, rebuilds the catalog and swaps it in one transaction. The RDW data is fetched as a summary through RDW's public CSV export (about 50 small requests), never the whole register. Lookups keep working meanwhile; a failed update leaves the previous catalog in place.

An online catalog is kept across restarts until a torq release bundles newer data. Set `TORQ_CATALOG_ONLINE_UPDATES=false` to remove the button and keep torq fully offline.

## Data sources and licenses

| Source | Coverage | License |
|---|---|---|
| **KBA FZ 6** (Kraftfahrt-Bundesamt) | HSN/TSN manufacturer and type keys | Datenlizenz Deutschland – Namensnennung – Version 2.0 |
| **vehicle-makes-models** (gor3a, compiled from autoevolution.com) | Car makes, models, years, engines | Open Database License 1.0 (ODbL 1.0) |
| **RDW Open Data** (Dutch vehicle authority) | Motorcycle makes, models, versions (`Gekentekende_voertuigen` & `brandstof`) | Public Domain |

The combined catalog is distributed under the ODbL 1.0. The exact attributions, retrieval dates and all transformations are in [`NOTICE.md`](https://github.com/app-torq/torq/blob/main/internal/catalog/data/NOTICE.md) and in the app under **Settings → About & data sources**.

> [!NOTE]
> The KBA's SV 4.2 directory, which has kW, cm³ and fuel per HSN/TSN, is published as "all rights reserved" and is therefore not bundled. That is why an HSN/TSN lookup fills make and model only; the technical data comes from the engine list or your own entry.

---
**Related:** [Motorcycles](Motorcycles) · [Spec sheet auto-fill](Spec-Sheet-Auto-Fill) · [Configuration](Configuration)
