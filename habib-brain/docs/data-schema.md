# Data Schema Reference

## trades.json

```json
{
  "trade_id": "T-2025-0115-001",
  "pair": "BTCUSDT",
  "direction": "long",
  "final_r": 1.5,
  "session": "london",
  "setup_type": "4H OB reclaim",
  "tier": 2,
  "timestamp": "2025-01-15T09:32:00Z",
  "self_eval": "good_decision",
  "factor_event_ids": ["FE-001", "FE-002"]
}
```

## factor-events.json

```json
{
  "id": "FE-2025-0115-001",
  "trade_id": "T-2025-0115-001",
  "category": "BIA",
  "factor_text": "4h ob reclaim",
  "post_trade_eval": "mattered_correct",
  "trade_outcome_r": 1.5,
  "linked_hypotheses": ["HYP-001"]
}
```

## observations.json

```json
{
  "id": "OBS-2025-0115-001",
  "hypothesis_id": "HYP-001",
  "trade_id": "T-2025-0115-001",
  "category_role": "BIA",
  "post_trade_eval": "mattered_correct",
  "outcome_r": 1.5,
  "outcome_type": "win"
}
```

## Categories

| Code | Has Eval |
|------|----------|
| SET | No |
| BIA | Yes |
| REA | No |
| REAV | Yes |
| TRG | No |
| PEF | Yes |
| OBS | No |
| MGT | Yes |
| PSY | No |
| CTX | No |
| DEV | Yes |

## Eval Labels

- mattered_correct / mattered_incorrect / did_not_matter
- decision_good / decision_bad / neutral
- ended_up_good / ended_up_bad
