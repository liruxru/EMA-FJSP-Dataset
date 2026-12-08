# EFJSP-TL benchmark instances

Thirty instances for the energy-aware flexible job-shop scheduling problem with tool
life (EFJSP-TL), covering ten benchmark structures (MK01 to MK10) at three levels of
tool availability (L, M, H).

## Layout

```
instances/
├── MK01-L.json
├── MK01-L.witness.json
├── ...
├── MK10-H.json
├── MK10-H.witness.json
└── HASHES.json
```

Each instance is a JSON document describing the jobs, the machine alternatives, the
tool alternatives, transport times and loading/unloading times. The paired
`.witness.json` file stores one feasible schedule (`os`, `ms`, `ts`) that is used as a
feasibility fallback by the random-initialisation variant of the algorithm.

## Levels

| Level | Meaning |
|-------|---------|
| L | few tools, tool life binds strongly |
| M | intermediate tool availability |
| H | many tools, tool life is loose |

## Integrity

```bash
python - <<'PY'
import hashlib, json, pathlib
root = pathlib.Path('instances')
hashes = json.loads((root / 'HASHES.json').read_text())
for name, digest in hashes.items():
    assert hashlib.sha256((root / name).read_bytes()).hexdigest() == digest, name
print('all instances verified')
PY
```

## Usage

The code repository expects this folder at `data/instances/`:

```bash
git clone <code-repository> EMA-FJSP-TL
git clone <dataset-repository> EMA-FJSP-Dataset
mkdir -p EMA-FJSP-TL/data
ln -s ../../EMA-FJSP-Dataset/instances EMA-FJSP-TL/data/instances
```

## Citation

Please cite the accompanying paper when using these instances.
