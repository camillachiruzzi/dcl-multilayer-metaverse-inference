# Decentraland Decoded

<p align="center">
  <strong>Multilayer network analysis of spatial proximity, NFT ownership similarity, and external blockchain transactions in Decentraland</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-blue" />
  <img src="https://img.shields.io/badge/NetworkX-Graph%20Analysis-orange" />
  <img src="https://img.shields.io/badge/OpenSea%20API-NFT%20Transactions-purple" />
  <img src="https://img.shields.io/badge/Method-Multilayer%20Networks-green" />
</p>

---

## Overview

This project investigates whether user interactions inside **Decentraland** are associated with measurable patterns in blockchain-based behavior outside the platform.

The analysis combines in-game positional data with NFT transaction data and models users through a **three-layer multilayer network**.

The project was developed for the *Advanced Complex Networks* course at the **University of Pisa**.

> For the complete methodology, statistical validation, and detailed results, see the attached report:  
> **Decentraland Decoded: Multilayer Analysis of Spatial, Similarity and Transactional Networks**

---

## Key Findings

The analysis shows statistically significant structural overlap across all three network layer pairs.

| Relationship | Observed overlap | Null model mean | z-score |
|---|---:|---:|---:|
| Spatial proximity → Wearable similarity | `0.0252` | `0.0101` | `41.22` |
| Wearable similarity → External transactions | `0.141` | `0.058` | `19.12` |
| Spatial proximity → External transactions | `0.113` | `0.049` | `14.95` |

These results suggest that Decentraland interactions are not isolated from broader blockchain behavior. Users who are spatially close, share similar digital assets, or interact economically outside the platform tend to form overlapping network structures more often than expected by chance.

---

## Network Layers

The project represents users as nodes across three interconnected layers.

| Layer | What it captures | Edge meaning |
|---|---|---|
| **Spatial proximity** | In-game co-presence | Two users spent time close to each other in Decentraland |
| **Wearable similarity** | NFT ownership similarity | Two users own similar Decentraland wearables |
| **External transactions** | Out-of-platform blockchain activity | Two users exchanged non-Decentraland-related NFTs |

---

## Research Questions

The analysis focuses on three questions:

1. Are users who spend time close to each other in Decentraland more likely to own similar in-game wearables?
2. Are users with similar wearable ownership profiles more likely to engage in external blockchain transactions?
3. Are users who are spatially close in Decentraland more likely to transact outside the platform?

---

## Data

The project uses two main data sources.

| Data source | Description |
|---|---|
| **Player position data** | User positions in Decentraland recorded at one-minute intervals, including wallet addresses, timestamps, parcel coordinates, and 3D positions |
| **Blockchain transaction data** | NFT sales and transfers collected through the OpenSea API using user wallet addresses |

After preprocessing, the analysis considers:

| Dataset stage | Users |
|---|---:|
| Active Decentraland users after position filtering | `~3,700` |
| Users with at least one blockchain transaction | `~2,600` |

---

## Methodology

The analysis follows a multilayer network modeling pipeline:

<pre>
Raw position data + blockchain transactions
                  │
                  ▼
        Data cleaning and filtering
                  │
                  ▼
       Three-layer network construction
                  │
                  ▼
        Edge filtering and thresholding
                  │
                  ▼
       Edge-overlap and correlation analysis
                  │
                  ▼
        Null model validation and z-tests
</pre>

The primary metric is the **edge-overlap ratio**, which measures the proportion of shared edges between two layers relative to the smaller layer.

Spearman correlation is also computed on common edge weights to evaluate whether relationship intensity is aligned across layers. These results are interpreted more cautiously because edge weights have different meanings in each network.

---

## Tools and Methods

| Category | Tools / Methods |
|---|---|
| Programming | Python |
| Data processing | Pandas, NumPy |
| Network analysis | NetworkX, multilayer network modeling |
| Statistical analysis | SciPy, z-tests, Spearman correlation |
| Visualization | Matplotlib |
| In-game data | Decentraland user position data |
| Blockchain data | OpenSea API, wallet-based NFT transaction data |
| Validation | Null model generation, edge-overlap analysis |

---

## Interpretation

The results indicate that the presence of links across layers is not random.

In particular:

- users who spend time close to each other in Decentraland are more likely to share similar wearable ownership profiles;
- users with similar in-game asset profiles are more likely to be connected through external blockchain transactions;
- users who are spatially close in Decentraland are more likely to also be linked by out-of-game transactions.

Weight-correlation results are weaker and less conclusive, suggesting that the **existence of shared links** across layers is more robust than the correspondence between **edge intensities**.

---

## Limitations

The main limitation concerns the null models used for validation. While they preserve node degree distribution, they may not fully capture other structural properties of the original networks.

Future improvements could account for:

- clustering coefficients;
- community structure;
- parcel-level effects;
- temporal dynamics;
- heterogeneous user activity patterns.

---

## Authors

**Camilla Chiruzzi**  
**Carlo Volpe**  
**Gian Marco Gori**

University of Pisa
