# Schoolwijs

Vlaams, Europees gehost oefen- en app-platform voor scholen: [schoolwijs.be](https://www.schoolwijs.be).

## Hoe een app-repo heet

Deze afspraak staat alleen hier. Andere documenten verwijzen ernaar en nemen ze niet over.

`app-<naam>`, in kleine letters, cijfers en koppeltekens. `<naam>` is een korte naam voor de app, of voor de bundle als de app
varianten krijgt.

- De naam bevat geen leerjaar of vak. Die staan in `schoolwijs.json` en in de topics.
- De `id` in `schoolwijs.json` staat los van de naam van de repo. Hij is de slug op het platform en verandert nooit nadat
  de app gepubliceerd is. De naam van de repo kan wel veranderen: GitHub stuurt de oude naam door.
- Hernoem je een repo die een vertrouwde bron is? Dan staat de oude naam nog in Schoolwijs. Vraag een migratie in
  `schoolwijs/platform` die de bron en de bundle de nieuwe naam geeft (zie `029_tafeltrainer_repo_renamed.sql`).
- Heeft `schoolwijs.json` varianten (`variants`)? Dan is de repo één bundle met meer apps. Maak geen repo per variant.
- **topics**: `schoolwijs-app`, het eerste vak in `subjects` en elk jaar uit `grades`. Bij een bundle zijn dat het eerste
  vak van de eerste variant en de jaren van alle varianten samen. Wie zoekt op `topic:s5`, vindt ook een app die vroeger
  begint.

| Repo | `id` |
|---|---|
| `app-rekentrainer` | `rekentrainer` |

## Waar begin je?

Deze afspraak staat alleen hier. Andere documenten verwijzen ernaar en nemen ze niet over.

- [`template-app`](https://github.com/schoolwijs/template-app) is het **hero-sjabloon**. De demo-app toont elke
  mogelijkheid van een Schoolwijs-app, en toont ze goed. Wie een nieuwe app maakt, vertrekt hier.
- [`app-rekentrainer`](https://github.com/schoolwijs/app-rekentrainer) is de **uitgewerkte Hero App**, de Tafeltrainer met
  haar varianten: een afgewerkte app met tests, README en release. Wie wil zien hoe een afgewerkte app eruitziet, kijkt
  hier. Ze is gebouwd op de motor van het sjabloon. Ze staat naast het sjabloon als voorbeeld, dus ze houdt haar eigen
  repo en verhuist niet naar `schoolwijs/apps`.

## Apps in `schoolwijs/apps`

De apps van het team staan samen in [`schoolwijs/apps`](https://github.com/schoolwijs/apps): de Hero Apps en de apps
die vroeger een eigen repo hadden. Enkel de Tafeltrainer blijft apart (zie hierboven). Zo'n app staat in `apps/<id>/`, met `<id>` de `id` uit haar `schoolwijs.json`. De
regel hierboven geldt voor een app met een eigen repo.
