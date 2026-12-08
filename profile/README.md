# Schoolwijs

Vlaams, Europees gehost oefen- en app-platform voor scholen: [schoolwijs.be](https://www.schoolwijs.be).

## Hoe onze repositories heten

Deze afspraak staat alleen hier. Andere documenten verwijzen ernaar en nemen ze niet over.

De naam van een repo zegt wat erin zit. De naam van de org herhalen we niet. Namen bestaan uit kleine letters, cijfers
en koppeltekens.

| Soort | Patroon | Voorbeeld | Topic |
|---|---|---|---|
| App | `app-<jaar>-<vak>-<naam>` | `app-s3-fysica-newton` | `schoolwijs-app` |
| Platform | `platform` | `platform` | `schoolwijs-platform` |
| Deterministische engine | `engine-<naam>` | `engine-maaltafels` | `schoolwijs-engine` |
| Content pack | `content-<naam>` | `content-woordenlijsten-fr` | `schoolwijs-content` |
| Sjabloon | `template-<soort>` | `template-app` | — |
| AI-skill | `skill-<naam>` | `skill-deploy-to-schoolwijs` | — |
| Org-profiel | `.github` | dit profiel | — |

### Apps

`app-<jaar>-<vak>-<naam>`. Jaar en vak komen uit `schoolwijs.json`:

- **jaar**: het jongste jaar in `grades`. Lager onderwijs `1`–`6` wordt `l1`–`l6`, secundair `s1`–`s6` blijft. Op naam
  gesorteerd staan de apps zo van jong naar oud.
- **vak**: het eerste vak in `subjects`.
- **naam**: een korte naam voor de app.
- **topics**: `schoolwijs-app`, het vak en elk jaar uit `grades`. Wie zoekt op `topic:s5`, vindt ook een app die
  vroeger begint.

| Repo | `grades` | `subjects` |
|---|---|---|
| `app-l2-wiskunde-tafeltrainer` | `2`, `3`, `4` | `wiskunde` |
| `app-l5-economie-kosmokoers` | `5`, `6`, `s1` … `s6` | `economie` |
| `app-s3-fysica-newton` | `s3`, `s4` | `fysica` |

- De `id` in `schoolwijs.json` staat los van de repo-naam. Hij is de slug op het platform en verandert nooit nadat de
  app gepubliceerd is.
- Verandert het jongste jaar of het eerste vak? Hernoem dan de repo en zet de topics juist. GitHub stuurt de oude naam
  door.
