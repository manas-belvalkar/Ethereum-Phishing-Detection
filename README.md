# Ethereum Phishing Detection

Finding scam and phishing wallets on Ethereum using the graph of money transfers.

> Status: work in progress. No results yet.

## Goal

Give each wallet a risk score from 0 (looks safe) to 1 (looks like a scam).

## Planned work

- Models: LightGBM, node2vec + LightGBM, GCN, GraphSAGE, GAT
- Optional: DGI, GNNExplainer
- Tests: later-months time split; 5%, 10% and 20% noisy training labels
- Measures: PR-AUC, scam-class F1, top-100 recall
- Demo: Streamlit app
