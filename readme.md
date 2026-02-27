# Kula Mahjong AI

## Phases

| Phase | Description |
|-------|-------------|
| **Data** | Tokenizer, embeddings, dataset pipeline |
| **A. Mahjong Logic** | Zero-parameter game rules, used by DFE/GSB |
| **B. Model Core** | Forward pass components |
| **C. Belief** | FVBE + BSE |
| **D. Training** | BC / VLOG / RL + preprocessing |
| **E. Search** | DifficultyGate + Depth-1 POMCP |
| **F. Inference** | KV cache + mjai bridge + bot |

## Data

- `kula/data/tokenizer.py`
- `kula/model/embed.py`
- `kula/data/dataset.py`

## A. Mahjong Logic

- `kula/mahjong/hand.py`
- `kula/mahjong/defense.py`
- `kula/mahjong/score.py`
- `kula/mahjong/engine.py`

## B. Model Core

- `kula/model/dfe.py`
- `kula/model/gsb.py`
- `kula/model/trunk.py`
- `kula/model/tiles.py`
- `kula/model/heads.py`
- `kula/model/mask.py`
- `kula/model/model.py`
- `kula/model/defaults.py`
- `kula/config.py`

## C. Belief

- `kula/model/fvbe.py`
- `kula/model/bse.py`

## D. Training

- `kula/training/loss.py`
- `kula/training/bc.py`
- `kula/training/vlog.py`
- `kula/training/rl.py`
- `scripts/prep.py`
- `scripts/train.py`

## E. Search

- `kula/search/difficulty_gate.py`
- `kula/search/belief_search.py`

## F. Inference

- `kula/inference/engine.py`
- `kula/inference/mjai_bridge.py`
- `scripts/bot.py`

## Dependency Graph

```
Data ─────────────────┐
                      v
Mahjong Engine --> Model Core --> Full Model
                      ^              |
Belief ───────────────┘              |
                                     v
                              Training
                                     |
                            ┌────────┴────────┐
                            v                 v
                    E. Search (post-RL)   F. Inference
```

## Priority

1. Data preprocessing — `scripts/prep.py` -> .npz shards
2. Phase 1 BC — progressive oracle masking + VLOG
3. Phase 2 RL — self-play PPO
4. E. Search — DifficultyGate + POMCP
5. F. Inference — engine + mjai + bot
