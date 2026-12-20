# hall-neural-operator

Paper 3 of the three ML-skills papers: *Learning the orbital Hall response: a neural-operator surrogate
for high-throughput orbitronics screening.* Learns spin and orbital Hall conductivity spectra
sigma(E_F) from Wannier-level inputs. Target: npj Computational Materials, December 2027.

Planned contents:

| folder | contents |
|---|---|
| `candidates/` | candidate structure list from Materials Project and C2DB |
| `pipeline/` | wannagent + GPU OHC/SHC runs on Ibex and Shaheen, quality checks, failures logged to `$MLSTORE` |
| `dataset/` | export of the training set (HDF5) for release with the paper |
| `models/` | PyTorch MLP baseline, DeepONet, FNO, symmetry constraints, deep ensembles |
| `screen/` | screening of 3,000–5,000 candidates and the verification runs |
| `figures/` | one script per figure, reading only from `$MLSTORE` |

Private until the preprint.

## Setup

The shared environment and results store live in
[bayes-barrier-transport/common](https://github.com/Gokaran-Shukla/bayes-barrier-transport/tree/main/common):

```bash
conda env create -f ../bayes-barrier-transport/common/environment.yml   # or download the file
conda activate mlpapers
pip install "git+https://github.com/Gokaran-Shukla/bayes-barrier-transport#subdirectory=common/mlstore"
export MLSTORE=/ibex/user/shuklagn/mlstore
```

## Author

**Gokaran Shukla** — computational condensed matter physicist

[GitHub](https://github.com/Gokaran-Shukla) · [Website](https://gokaran-shukla.github.io) · [Google Scholar](https://scholar.google.com/citations?user=ChR9ktYAAAAJ) · [ORCID](https://orcid.org/0000-0001-9332-3332)
