---
title: "A First Look at Time Series Foundation Models"
description: "What models like Chronos, TimesFM and Moirai are, and the questions I want answered before trusting them with retail demand."
tags: [forecasting, foundation-models]
math: true
---

*Sample post: replace or delete this file once you publish your first real article.*

For most of my career, forecasting has meant fitting a model **per problem**: ETS or ARIMA for a
handful of series, gradient-boosted trees with lag features for thousands. Time series foundation
models (TSFMs) promise something different: one large model, pretrained on a huge corpus of series,
that forecasts a new series **zero-shot**, with no training on your data.

## The landscape

| Model | From | Notable idea |
|---|---|---|
| Chronos / Chronos-Bolt | Amazon | Tokenizes scaled values and reuses a language-model architecture |
| TimesFM | Google | Decoder-only transformer over patches of the series |
| Moirai | Salesforce | Any-variate attention, trained on the large LOTSA corpus |

## Trying one in a few lines

```python
import pandas as pd
import torch
from chronos import BaseChronosPipeline

pipeline = BaseChronosPipeline.from_pretrained(
    "amazon/chronos-bolt-small", device_map="cpu", torch_dtype=torch.float32
)

df = pd.read_csv("weekly_sales.csv")          # one series, column "units"
quantiles, mean = pipeline.predict_quantiles(
    context=torch.tensor(df["units"].values),
    prediction_length=8,
    quantile_levels=[0.1, 0.5, 0.9],
)
```

## How I plan to evaluate them

Replenishment decisions depend on the **tails** of the forecast distribution, not just the mean, so
I'll compare models on the pinball (quantile) loss as well as point accuracy:

$$
L_\tau(y, \hat{q}_\tau) =
\begin{cases}
\tau \,(y - \hat{q}_\tau) & \text{if } y \ge \hat{q}_\tau \\
(1 - \tau)(\hat{q}_\tau - y) & \text{otherwise}
\end{cases}
$$

Questions I want to answer in upcoming posts:

1. How do zero-shot TSFMs compare with a tuned LightGBM baseline on intermittent retail demand?
2. Does fine-tuning close the gap, and at what cost?
3. Can covariates such as promotions, holidays and price be used effectively?

More soon.
