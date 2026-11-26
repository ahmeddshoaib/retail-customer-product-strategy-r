# Retail Customer & Product Strategy in R

This project combines customer value, behavioural segmentation and product-design analysis to identify a target segment and evaluate the attributes of a proposed coffee product.

The public R implementation contains RFM analysis, four-cluster segmentation, conjoint-style regression and PCA using synthetic data. Prospect classification and preference-share simulation belong to the broader academic description, but are not implemented in the published script.

## Commercial problem

A retail product decision has several layers: identify the customers worth serving, understand the attributes they value, position the concept against alternatives and decide how much confidence to place in a simulated preference share. This project connects those layers instead of treating segmentation, conjoint and positioning as unrelated techniques.

## What I built

The public workflow creates customer-level recency, frequency and monetary measures, fits a four-cluster solution, estimates conjoint part-worths and attribute importance, and uses PCA to map product positioning. It exports segment, coefficient, importance and positioning tables. Four clusters are a chosen demonstration setting, not a validated optimum.

## Project evidence

The submitted analysis covered **925 customers** and reported:

- total revenue of **£101,728.60**;
- coffee revenue of **£16,154.17**;
- a four-segment customer solution;
- conjoint importance led by format at **44.5%** and price at **31.1%**;
- a simulated **32.0%** share for the proposed concept.

These are reported academic results, not reproduced totals from the synthetic implementation. In particular, the public script does not reproduce the 32.0% preference-share simulation. The synthetic ratings are generated from predefined attribute effects, so recovering those effects does not establish real consumer preferences.

![Synthetic segment profile](figures/rfm_segment_profile.png)

## Decision flow

```text
transaction history
      |
      v
RFM customer value + four behavioural clusters
      |
      v
target segment definition
      |
      +--> conjoint part-worths and attribute importance
      `--> PCA competitive positioning
      |
      v
evidence-based product, price, channel and promotion choices
```

## Decision interpretation

The analysis separates exploratory customer segments from predictive claims, keeps conjoint coefficients and attribute importance traceable, and treats the simulated market share as a preference scenario rather than a sales forecast. It can identify a plausible target segment and product configuration, but a launch decision would still require concept testing, cost and margin data, distribution feasibility and a controlled market trial.

![Synthetic conjoint importance](figures/conjoint_importance.png)

## Repository guide

| Path | Purpose |
|---|---|
| `R/generate_demo_data.R` | Synthetic transactions, conjoint responses and product profiles |
| `R/run_analysis.R` | RFM, clustering, conjoint-style regression and PCA |
| `outputs/` | Customer and product decision tables |
| `figures/` | Segment and product visuals |
| `tests/validate_results.R` | Grain and reconciliation checks |

## Limitations

RFM clusters describe purchasing patterns; they do not prove future response. Conjoint utilities depend on attribute ranges, design and sample quality. The academic market-share figure is a preference scenario, not a sales forecast or an output of this public implementation. Cluster stability and out-of-sample validation remain development opportunities.

## Author

**Muhammad Ahmed Shoaib**<br>
Retail analytics, customer segmentation and commercial decision support.
