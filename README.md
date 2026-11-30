# The Guardian's "100 Best Novels of All Time" (2026) in Context

Data for two forthcoming papers on the Guardian's 2026 list of the 100 best novels: the experts' ballots behind it, the Guardian readers' top 100 (2026), and Robert McCrum's 100 greatest novels (The Observer, 2003).

## `data/`

| File | Content |
|---|---|
| `2026-guardian-experts-ballots.json` | The ballots of the 172 experts: one top ten per voter, with each work's rank in the final top 100 (`list_rank`). |
| `2026-guardian-experts-voters.tsv` | The 172 voters: Guardian role flags, Wikidata ID, gender, Wikipedia sitelinks and QRank. |
| `2026-guardian-experts-network.graphml` | Bipartite network of voters and the 673 works they voted for (one edge per vote), with work metadata on the nodes. |
| `2026-guardian-readers-100.tsv` | The Guardian readers' top 100 (2026), with work and author identifiers. |
| `2003-observer-100.tsv` | Robert McCrum's 100 greatest novels (The Observer, 2003), with work and author identifiers. |
| `works-metadata.tsv` | All 713 works across the three sources, with Goodreads ratings, Wikipedia sitelinks and QRank for works and authors. |
| `codebook.tsv` | Description of every column and key used in the files above. |

All files join on Wikidata IDs (`work_qid`, `author_qid`, `voter_qid`).

Not included: The Guardian also published texts written by the voters: short introductions to their ballots and comments on individual novels. These texts are protected by copyright and are therefore not part of this dataset.

## `notebooks/`

Jupyter notebooks that reproduce the analyses and figures of the two papers from the data in `data/`. They run in the browser via Colab or Binder, or locally with the packages in `requirements.txt`. The notebooks were revised with the assistance of Claude Opus 5.5 (Anthropic).

| Notebook | Paper | Run |
|---|---|---|
| `kanon_durch_abstimmung.ipynb` | DHd2027 (German) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/temporal-communities/guardian/blob/main/notebooks/kanon_durch_abstimmung.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/temporal-communities/guardian/HEAD?labpath=notebooks%2Fkanon_durch_abstimmung.ipynb) |
| `the_best_100_novels_of_all_time.ipynb` | DH2027 (English) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/temporal-communities/guardian/blob/main/notebooks/the_best_100_novels_of_all_time.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/temporal-communities/guardian/HEAD?labpath=notebooks%2Fthe_best_100_novels_of_all_time.ipynb) |

### Running the notebooks locally

Requires Python 3.12 or later (needed for NetworkX 3.7) and Git.

```bash
git clone https://github.com/temporal-communities/guardian.git
cd guardian
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt jupyterlab
jupyter lab
```

## Credits

The dataset was compiled, reconciled with Wikidata and enriched by
Frank Fischer ([ORCID](https://orcid.org/0000-0003-2419-6629)),
Ashley Lau ([ORCID](https://orcid.org/0009-0002-9499-3981)),
Marc Altmann ([ORCID](https://orcid.org/0009-0007-3464-046X)),
Jonah Lubin ([ORCID](https://orcid.org/0009-0000-7900-1994)) and
Laura Untner ([ORCID](https://orcid.org/0000-0002-9649-0870)).

To cite the dataset, use GitHub's "Cite this repository" button (see `CITATION.cff`).
