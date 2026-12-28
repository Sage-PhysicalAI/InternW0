# Multi-domain pretraining

## Pretraining domains of the released checkpoint

InternW0 was pretrained on 24 domains, 23 robot domains and the action-free EgoLab
domain, with square-root domain sampling and a 15 fps time convention (Section 3 of the
paper):

| Dataset | Type | Domains | # | Hours | Episodes |
|---|---|---|---:|---:|---:|
| InternData-A1 | Simulated | `interndata/franka_panda`, `interndata/franka_robotiq85`, `interndata/genie1`, `interndata/lift2`, `interndata/split_aloha`, `interndata/acone` | 6 | 3,494.3 | 568,194 |
| AgibotWorld | Real | `agibotworld/g1_gripper`, `agibotworld/g1_tactile` | 2 | 2,620.0 | 158,380 |
| RoboCOIN | Real | `robocoin/agibot_g1_profile5`, `robocoin/agibot_g1_profile6`, `robocoin/cobot_magic_profile7`, `robocoin/cobot_magic_profile8`, `robocoin/cobot_magic_profile9`, `robocoin/cobot_magic_profile10`, `robocoin/cobot_magic_profile11`, `robocoin/galbot_g1`, `robocoin/r1lite`, `robocoin/rmc_aida_l`, `robocoin/split_aloha_profile20`, `robocoin/split_aloha_profile21`, `robocoin/tianqin_a2` | 13 | 438.1 | 59,952 |
| Galaxea | Real | `galaxea/r1lite` | 1 | 314.9 | 15,362 |
| EgoLab | Egocentric | video only, no action interface | 1 | 275.4 | 3,192 |
| RoboDojo | Simulated | `robodojo/dual_arx_x5` | 1 | 20.5 | 3,465 |
| **Total** | | **23 robot domains + EgoLab** | **24** | **7,163.2** | **808,545** |

The registry and config in this repository are a smaller runnable example that covers four
InternData-A1 embodiments. They do not reproduce the full pretraining run.

Multi-domain pretraining trains one shared world/action model while routing each
sample through domain-specific action interfaces:

```text
sample.domain_id
  -> action soft prompt row
  -> action encoder row
  -> action decoder/head row
  -> proprio encoder row
```

VideoDiT remains shared and does not receive a domain ID.

## 1. Build the domain registry

```bash
python scripts/build_action_domain_registry.py \
  --roots external/InternData-A1 \
  --output configs/data/domain_banks/internw0_domains.json
```

The registry records:

- ordered domain names;
- native action and proprio fields;
- source FPS and camera keys;
- action semantics;
- trajectory roots.

Domain IDs are positional and must not be reordered without explicit bank
migration.

## 2. Prepare normalization statistics

```bash
export W0_DOMAIN_STATS=assets/domain_data/pretrain_stats.json

python scripts/prepare_domain_statistics.py \
  --registry configs/data/domain_banks/internw0_domains.json \
  --output "$W0_DOMAIN_STATS"
```

Only the training split contributes statistics. The output records the registry
fingerprint and split settings.

## 3. Prepare text embeddings

```bash
export W0_DOMAIN_TEXT_CACHE=assets/domain_data/text_embeds

python scripts/precompute_text_embeds.py \
  --config-name pretrain
```

## 4. Train

Single-node example:

```bash
bash scripts/train_zero2.sh 8 \
  --config-name pretrain \
  output_dir=outputs/pretrain
```

Multi-node example:

```bash
NNODES=8 NODE_RANK=0 MASTER_ADDR=<rank0-ip> MASTER_PORT=29500 \
DEEPSPEED_HOSTFILE=hostfile \
bash scripts/train_zero2.sh 8 --config-name pretrain
```

The task uses:

- `action_horizon=64`;
- `action_chunk_size=16`;
- K=8 action soft prompts;
- DINOv3 B/16 observations;
- IDM video/action training;
- no action history;
- equal domain sampling by default.
