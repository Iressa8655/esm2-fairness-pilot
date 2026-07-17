# ESM-2 reliability pilot

A small pilot for a **fairness and transportability audit of protein and genomic foundation models**.

## Question
Does a protein language model's confidence hold up when the input is out of distribution?

## What this does
Loads the open **ESM-2** model (`facebook/esm2_t12_35M_UR50D`) and compares its confidence and top-1 accuracy on a real, well-conserved protein (ubiquitin) versus a random amino-acid sequence of the same length, by masking each residue in turn and asking the model to predict it.

## Result

| Sequence | Mean confidence | Top-1 accuracy |
|---|---|---|
| Real (ubiquitin) | 0.34 | 0.53 |
| Random | 0.05 | 0.04 |

![result](esm2_pilot_result.png)

## Finding
ESM-2 predicts about half of ubiquitin's residues correctly with reasonable confidence, but on a random sequence of the same length it collapses to near chance (about 1 in 20) with very low confidence. Even this tiny pilot shows the model's confidence and accuracy track how familiar the input is: **a model is most confident where it has been examined least.** This is the failure mode the full audit examines across ESM-2, EVO 2, AlphaFold, ProGen2 and RFdiffusion.

## Run it
Open `esm2_pilot.ipynb` in Google Colab (Runtime → Run all), or locally with `pip install transformers torch`.

## Context
Part of a wider project connecting fairness and biosecurity: the biology a model under-represents is the biology it cannot reliably screen.
