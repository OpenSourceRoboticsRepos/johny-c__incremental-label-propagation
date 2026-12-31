# CLAUDE.md

Incremental Label Propagation (ILP), Chiotellis et al., IROS 2018: semi-supervised classification of a
stream in which few samples have labels. Pure Python (numpy, scipy, scikit-learn), CPU only, no ROS.

## Layout
- `ilp/algo/incremental_label_prop.py`: the learner (`fit_incremental`, `_propagate_single`, `predict`).
- `ilp/algo/knn_sl_graph.py`, `knn_sl_subgraph.py`: the k-nn graph, four subgraphs (ll, lu, ul, uu).
- `ilp/experiments/*.py` with `cfg/*.yml`: the experiments of the paper. `ilp/helpers/`: data, splits, statistics.
- `data/kitti_features.zip`: 16000 training and 9090 test samples.

## Docker (replication files)
- `docker build -t ilp . && docker run --rm ilp` runs `docker/demo.sh`: Table II (KITTI) on one split, PASS/FAIL.
- `docker/run_experiment.py`: runs the upstream experiment classes with light statistics (`--help`).
- `docker/check_results.py`: k-nn and offline label propagation by independent code.
- `docker/fetch_mnist.sh <dir>`: MNIST from a mirror that works; mount on `/opt/ilp/data/mnist`.
- `/opt/ilp` = upstream code unmodified. `/opt/ilp_fix1`, `/opt/ilp_fix12` = copies with `docker/fix*.patch`;
  select with `-e PYTHONPATH=/opt/ilp_fix12`.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/johny-c__incremental-label-propagation:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/johny-c__incremental-label-propagation:demo osrr/johny-c__incremental-label-propagation:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).

## Known defects of the upstream code
- `knn_sl_graph.py:157`: distances to unlabelled nodes are computed from `X_labeled`.
- `knn_sl_subgraph.py:76-101`: `append_row` does not set `radii`, so nodes added online never get new neighbours.
- `incremental_label_prop.py:134`: the result of the offline propagation on the burn-in set is discarded.
- `data_fetcher.py:123-136`: the bundled zip is not where the code looks, and would unpack one folder too deep.
- `data_fetcher.py:153`: the MNIST address is dead.
- Old libraries needed: `sklearn.externals.six`, `yaml.load` without a loader. No requirements file.
