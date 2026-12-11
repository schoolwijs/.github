# Schoolwijs

Vlaams, Europees gehost oefen- en app-platform voor scholen: [schoolwijs.be](https://www.schoolwijs.be).

## Hoe een app-repo heet

Deze afspraak staat alleen hier. Andere documenten verwijzen ernaar en nemen ze niet over.

`app-<jaar>-<vak>-<naam>`, in kleine letters, cijfers en koppeltekens. Jaar en vak komen uit `schoolwijs.json`:

- **jaar**: het jongste jaar in `grades`. Lager onderwijs `1`–`6` wordt `l1`–`l6`, secundair `s1`–`s6` blijft. Op naam
  gesorteerd staan de apps zo van jong naar oud.
- **vak**: het eerste vak in `subjects`.
- **naam**: een korte naam voor de app.
- **topics**: `schoolwijs-app`, het vak en elk jaar uit `grades`. Wie zoekt op `topic:s5`, vindt ook een app die
  vroeger begint.

> **Tip: haal jaar en vak uit de onderwijsdoelen.** Zoek de doelen die de app oefent op in de kennisbank
> (`Onderwijsdoelen Vlaanderen/`) of op [onderwijsdoelen.be](https://onderwijsdoelen.be). Het leerjaar of de graad van
> die doelen bepaalt `grades`. In het secundair staan de doelen per graad, dus neem je beide jaren: `s1`–`s2`, `s3`–`s4`
> of `s5`–`s6`. Het vak of het wetenschapsdomein van die doelen bepaalt `subjects`.

| Repo | `grades` | `subjects` |
|---|---|---|
| `app-l2-wiskunde-tafeltrainer` | `2`, `3`, `4` | `wiskunde` |
| `app-l5-economie-kosmokoers` | `5`, `6`, `s1` … `s6` | `economie` |
| `app-s3-fysica-newton` | `s3`, `s4` | `fysica` |

- Heeft `schoolwijs.json` varianten (`variants`)? Dan is de repo één bundle met meer apps. Maak geen repo per variant.
  - Een variant zonder eigen `grades` of `subjects` krijgt die van de bundle.
  - **jaar**: het jongste jaar in de `grades` van alle varianten samen.
  - **vak**: het eerste vak in de `subjects` van de eerste variant.
  - **topics**: `schoolwijs-app`, het vak en elk jaar uit de `grades` van alle varianten.

  Een Kaartquiz met eerst de variant Provincies (`4`, `aardrijkskunde`) en dan EU-landen (`5`, `6`) heet zo
  `app-l4-aardrijkskunde-kaartquiz`.
- De `id` in `schoolwijs.json` staat los van de repo-naam. Hij is de slug op het platform en verandert nooit nadat de
  app gepubliceerd is. Dat geldt ook voor de `id` van elke variant.
- Verandert het jongste jaar of het eerste vak? Hernoem dan de repo en zet de topics juist. GitHub stuurt de oude naam
  door.

## Apps in `schoolwijs/apps`

De apps van het team staan samen in [`schoolwijs/apps`](https://github.com/schoolwijs/apps): de Hero Apps en de apps
die vroeger een eigen repo hadden. Zo'n app staat in `apps/<id>/`, met `<id>` de `id` uit haar `schoolwijs.json`. De
regel hierboven geldt voor een app met een eigen repo.
