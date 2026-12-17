# Third-party software and data

SmartPhylo itself is released under AGPL-3.0-or-later (see LICENSE).
SmartPhylo Build runs these programs as separate commands; it does not modify them.
SmartPhylo is not affiliated with or endorsed by Nextstrain.

| Component | Licence | Source |
|---|---|---|
| Nextstrain Augur | AGPL-3.0 | https://github.com/nextstrain/augur |
| TreeTime | MIT | https://github.com/neherlab/treetime |
| MAFFT | BSD | https://mafft.cbrc.jp/alignment/software/ |
| IQ-TREE 2/3 | GPL-2.0 | https://github.com/iqtree/iqtree2 |
| FastTree | GPL-2.0 | http://www.microbesonline.org/fasttree/ |
| SeqKit | MIT | https://github.com/shenwei356/seqkit |
| EPA-ng | AGPL-3.0 | https://github.com/pierrebarbera/epa-ng |
| gappa | GPL-3.0 | https://github.com/lczech/gappa |
| trimAl | GPL-3.0 | https://github.com/inab/trimal |
| UShER | MIT | https://github.com/yatisht/usher |
| faToVcf (UCSC Kent tools) | Command-line tools are MIT in kent-core; the full kent tree is free for personal, academic and non-profit use, and commercial use needs a licence from UCSC — see https://genome.ucsc.edu/license/ | https://github.com/ucscGenomeBrowser/kent-core |
| Qt for Python (PySide6) | LGPL-3.0 | https://www.qt.io/qt-for-python |

## SmartPhylo View

- `view/SmartPhylo.html` (SmartPhylo View): offline tree viewer, part of this project; copied into installers.

## Icons

- `smartphylo_build/assets/icons/`: original SmartPhylo icons drawn by `tools/make_icons.py`.

## Bundled data (`smartphylo_build/data/`)

- `world_places.tsv`, `countries.tsv` and the coordinates of 75 Thai provinces in `thailand_provinces.tsv`:
  from `defaults/lat_longs.tsv` in https://github.com/nextstrain/ncov (MIT licence).
- Coordinates of Chumphon and Phichit: town coordinates from Wikipedia.
- Region and health-region groupings and Thai names: compiled for this project.

## Test data

CI downloads the Nextstrain Zika tutorial (https://github.com/nextstrain/zika-tutorial) at test time;
it is not stored in this repository.
