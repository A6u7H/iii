# README

## Setup environment

```bash
# (optional) create & activate virtual env managed by uv
uv venv
source .venv/bin/activate

# install project dependencies from pyproject/uv.lock
uv sync

# install PyG extensions matching your Torch/CUDA
# NOTE: URL here targets torch==2.7.0 with CUDA 12.8 wheels.
uv pip install   pyg_lib torch_scatter torch_sparse torch_cluster torch_spline_conv   -f https://data.pyg.org/whl/torch-2.7.0+cu128.html

---

## Preprocess data

### training
```bash
uv run python data_preprocess.py   --input_dir /data/scenario/data   --output_dir /data/waymo_preprocessed   --split training

uv run python data_preprocess.py   --input_dir /data/scenario/data   --output_dir /data/waymo_preprocessed   --split training   --generate_meta_infos
```

### validating
```bash
uv run python data_preprocess.py   --input_dir /data/scenario/data   --output_dir /data/waymo_preprocessed   --split validating

uv run python data_preprocess.py   --input_dir /data/scenario/data   --output_dir /data/waymo_preprocessed   --split validating   --generate_meta_infos
```

---

## Training

```bash
uv run python run.py --training
```

---

## Collect metrics

```bash
uv run python infgen/metrics/compute_metrics.py --dump_log --log_dir /data/waymo_preprocessed/ --no_batch
```

---

### Notes
- Ensure `/data/scenario/data` is mounted/accessible and follows the expected directory structure.
- Preprocessing writes to `/data/waymo_preprocessed`; the metrics script reads logs from the same path.
- If you run on a cluster, remember to request adequate CPU/IO for preprocessing and a GPU for training.