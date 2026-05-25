# Decentraland Decoded

**Multilayer network analysis of spatial proximity, NFT ownership similarity, and external blockchain transactions in Decentraland.**

This repository contains the project developed for the *Advanced Complex Networks* course at the University of Pisa.

The work investigates whether user interactions inside Decentraland are associated with measurable patterns in blockchain-based behavior outside the platform. The analysis combines in-game positional data with NFT transaction data and models users through a three-layer multilayer network.

For the complete methodology, statistical validation, and detailed results, see the attached report:

**Decentraland Decoded: Multilayer Analysis of Spatial, Similarity and Transactional Networks**

## Project Overview

The project studies Decentraland as a complex networked environment where virtual proximity, digital asset ownership, and blockchain transactions may be interconnected.

Three network layers are constructed:

| Layer | Description |
|---|---|
| Spatial proximity | Connects users who spent time close to each other in Decentraland |
| Wearable similarity | Connects users with similar Decentraland wearable ownership profiles |
| External transactions | Connects users involved in blockchain transactions outside Decentraland-related assets |

The goal is to evaluate whether connections observed in one layer are more likely to appear in another layer than expected by chance.

## Research Questions

The analysis focuses on three main questions:

1. Are users who spend time close to each other in Decentraland more likely to own similar in-game wearables?
2. Are users with similar wearable ownership profiles more likely to engage in external blockchain transactions?
3. Are users who are spatially close in Decentraland more likely to transact outside the platform?

## Data

The project uses two main data sources:

- **Player position data**  
  Records user positions in Decentraland at one-minute intervals, including wallet addresses, timestamps, parcel coordinates, and 3D positions.

- **Blockchain transaction data**  
  Collected through the OpenSea API using user wallet addresses. The dataset includes NFT sales and transfers, collection metadata, transaction timestamps, prices, and involved addresses.

After preprocessing, the analysis considers approximately:

| Dataset stage | Users |
|---|---:|
| Active Decentraland users after position filtering | ~3,700 |
| Users with at least one blockchain transaction | ~2,600 |

## Methodology

The analysis is based on multilayer network modeling and statistical validation.

The main steps are:

1. preprocess Decentraland position records and blockchain transactions;
2. construct three network layers representing proximity, similarity, and transactions;
3. apply filtering and thresholding to retain meaningful edges;
4. compute edge-overlap ratios between layers;
5. compare observed values against randomized null models;
6. evaluate statistical significance using z-tests.

The primary metric is the **edge-overlap ratio**, which measures the proportion of shared edges between two layers relative to the smaller layer.

Spearman correlation is also used to evaluate whether edge weights are aligned across layers, although these results are interpreted more cautiously due to the different semantics of weights in each network.

## Tools and Methods

- Python
- Pandas, NumPy
- NetworkX
- SciPy
- Matplotlib
- OpenSea API
- Multilayer network analysis
- Null model generation
- Edge-overlap analysis
- Statistical hypothesis testing

## Main Results

The observed edge-overlap ratios are consistently higher than those produced by the corresponding null models.

| Relationship | Observed overlap | Null model mean | z-score |
|---|---:|---:|---:|
| Spatial proximity → Wearable similarity | 0.0252 | 0.0101 | 41.22 |
| Wearable similarity → External transactions | 0.141 | 0.058 | 19.12 |
| Spatial proximity → External transactions | 0.113 | 0.049 | 14.95 |

These results indicate statistically significant structural overlap across all three layer pairs.

In practical terms, the analysis suggests that:

- users who spend time close to each other in Decentraland are more likely to share similar wearable ownership profiles;
- users with similar in-game asset profiles are more likely to be connected through external blockchain transactions;
- users who are spatially close in Decentraland are more likely to also be linked by out-of-game transactions.

Weight-correlation results are weaker and less conclusive, suggesting that the presence of shared links across layers is more robust than the relationship between edge intensities.

## Conclusions

The results provide evidence that Decentraland activity is connected to broader blockchain behavior. Spatial proximity, NFT ownership similarity, and external transactions are not independent layers, but show statistically significant structural overlap.

The findings support the use of multilayer network analysis to study social and economic dynamics in virtual environments.

## Limitations

The main limitation concerns the null models used for validation. While they preserve node degree distribution, they may not fully capture other structural properties of the original networks, such as clustering, community structure, or parcel-level effects.

Future work could improve the validation framework by developing more constrained null models and by explicitly modeling temporal and spatial factors.

## Authors

- Camilla Chiruzzi
- Carlo Volpe
- Gian Marco Gori

University of Pisa
