# Schoolwijs

Vlaams, Europees gehost oefen- en app-platform voor scholen: [schoolwijs.be](https://www.schoolwijs.be).

## Hoe een app-repo heet

Deze afspraak staat alleen hier. Andere documenten verwijzen ernaar en nemen ze niet over.

`app-<id>`, in kleine letters, cijfers en koppeltekens. `<id>` is de `id` uit `schoolwijs.json`.

- De `id` is de slug op het platform. Hij verandert nooit nadat de app gepubliceerd is. De naam van de repo hoeft dus
  nooit mee te veranderen met het leerjaar of het vak.
- Heeft `schoolwijs.json` varianten (`variants`)? Dan is de repo één bundle met meer apps. Maak geen repo per variant.
  De `id` van de bundle is dan `<id>`.
- **topics**: `schoolwijs-app`, het eerste vak in `subjects` en elk jaar uit `grades`. Bij een bundle zijn dat het eerste
  vak van de eerste variant en de jaren van alle varianten samen. Wie zoekt op `topic:s5`, vindt ook een app die vroeger
  begint.

| Repo | `id` |
|---|---|
| `app-tafeltrainer` | `tafeltrainer` |

## Waar begin je?

Deze afspraak staat alleen hier. Andere documenten verwijzen ernaar en nemen ze niet over.

- [`template-app`](https://github.com/schoolwijs/template-app) is het **hero-sjabloon**. De demo-app toont elke
  mogelijkheid van een Schoolwijs-app, en toont ze goed. Wie een nieuwe app maakt, vertrekt hier.
- [`app-tafeltrainer`](https://github.com/schoolwijs/app-tafeltrainer) is een **uitgewerkte app**: een volledige app met
  een eigen repo, tests, README en release. Wie wil zien hoe een afgewerkte app eruitziet, kijkt hier. Ze is gebouwd op de
  motor van het sjabloon.

## Apps in `schoolwijs/apps`

De apps van het team staan samen in [`schoolwijs/apps`](https://github.com/schoolwijs/apps): de Hero Apps en de apps
die vroeger een eigen repo hadden. Zo'n app staat in `apps/<id>/`, met `<id>` de `id` uit haar `schoolwijs.json`. De
regel hierboven geldt voor een app met een eigen repo.
