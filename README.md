# Rec-Def: Recommendation-Based Defence for Privacy in Federated Learning

**Rec-Def** is a recommendation-driven privacy defence for Federated Learning (FL).  
It *tests* client models against privacy attacks (e.g., **Time-based Inference Attack – TIA**, and **iDLG / Deep Leakage from Gradients**) and then **recommends defence settings** for clients. Clients implement **SAP** (Split-gradient And Perturbation) noise-masking locally, which obscures gradients while preserving model utility.

> **Original work (please cite):**  
> Sandeepa, C., Siniarski, B., Wang, S. and Liyanage, M., 2023. *Rec-Def: A recommendation-based defence mechanism for privacy preservation in federated learning systems.* IEEE Transactions on Consumer Electronics.

---

## 📂 Repository Layout

```text
Rec_Def/
├─ defences/
│  ├─ SAP_with_MIA.ipynb                   # SAP defence against membership inference (via TIA) 
│  └─ SAP_with_reconstruction_attacks.ipynb# SAP defence against data reconstruction (iDLG / DLG)
│
├─ TIA_attacks/
│  ├─ TIA_mnist.ipynb                      # Time Inference Attack on MNIST
│  ├─ TIA_multi_model_analysis.ipynb       # Cross-model TIA experiments / ablations
│  └─ TIA_nsl_kdd.ipynb                    # TIA on NSL-KDD (IDS use case)
│
└─ readme.md
```

## What’s Inside

### Attacks
- **Time-based Inference Attack (TIA):** infers membership/state changes over rounds using an attack model (optionally with GAN-generated data) to track temporal patterns.  
- **iDLG / DLG (Deep Leakage from Gradients):** reconstructs inputs from shared gradients (reconstruction privacy breach).  

### Defence
- **SAP (Split-gradient And Perturbation):**
  - Adds **zero-mean noise masks** to local gradient updates (or split-gradients) so noise cancels across rounds.  
  - Preserves model utility better than naïve Differential Privacy.  
- **Recommendation Loop:**  
  - Aggregator runs attacks → checks attack success vs a threshold → **recommends** SAP parameters (or blocks model release if privacy isn’t met).  
