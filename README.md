# em-training — Extended Matrix training paths

The training paths of [Extended Matrix](https://www.extendedmatrix.org) for
**EMStudio**: each path is one `.emtraining` package that EMStudio opens
(Help ▸ «Open a training path…», or Doors ▸ «Training paths…» from this
catalogue). The lessons are written and kept by EM Academy; this repository
publishes them.

- `catalogo.json` — the catalogue EMStudio reads, from the branch `main`:
  for each path its title (it, en), the EM version, the number of lessons,
  the address of its package and the package's `sha256`. EMStudio checks
  the `sha256` after downloading and says so when it does not match.
- The packages are the **assets of a release** tagged `training-YYYY-MM-DD`
  (never «latest»: a release that carries one path does not break the
  others, whose entries keep pointing at their own release). `dist/` is
  where they are built and is not committed.

## What a package carries

The path, its lessons (the steps, the starting graph, the images) and a
manifest. **No solution travels in the package.** In the steps «represent»
and «question» the expected facts are **fingerprints** (salted hashes of the
fact in the canonical form of s3Dgraphy) and the lesson's feedback is sealed
with a key made from the fact that makes it appear.

This is a brake for whoever peeks, **not a defence**: whoever knows the
names of the units — they are written in the step's text — can guess a
fingerprint in a moment. The real check is the test for the badge, which is
corrected outside EMStudio and whose solutions are not here.

## Licence

The lessons, the paths, their graphs and images are released under
**CC BY 4.0** (`LICENSE`). The image of lesson L04 is a crop of figure B01 of
the Extended Matrix manual, itself CC BY 4.0.

---

## In italiano

I percorsi di training di Extended Matrix per **EMStudio**: un percorso è un
pacchetto `.emtraining` che EMStudio apre (Aiuto ▸ «Apri percorso di
training…», o Porte ▸ «Percorsi di training…» da questo catalogo). Le lezioni
le scrive e le tiene EM Academy; qui si pubblicano.

- `catalogo.json` è il catalogo che EMStudio legge dal ramo `main`; per ogni
  percorso porta l'indirizzo del pacchetto e il suo `sha256`, che EMStudio
  verifica dopo lo scaricamento.
- I pacchetti sono gli **allegati della release** `training-AAAA-MM-GG`
  (mai «latest»: una release con un percorso solo non rompe gli altri).

Nel pacchetto **non c'è la soluzione**. Nei passi «rappresenta» e «domanda» i
fatti attesi sono **impronte** e i riscontri viaggiano chiusi. È **un freno a
chi sbircia, non una difesa**: chi conosce i nomi delle unità, scritti nella
consegna, indovina un'impronta in un attimo. La verifica vera è la prova per
il badge, corretta fuori da EMStudio.

Licenza: CC BY 4.0.
