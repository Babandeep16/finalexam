# CSCN 8000 — Customer Segmentation for E-commerce Personalization

This project clusters customers of a multi-category e-commerce store to enable **personalized marketing**.

- **Dataset:** Kaggle – *E-commerce Behavior Data from Multi-category Store*  
  https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store
- **Goal:** Build an end-to-end pipeline: **load → clean/engineer → EDA → scale/PCA → pick K → cluster → interpret → actions → export**.

---

##  Results Snapshot (from Oct–Nov run)

- **Events loaded:** **109,950,743**
  - `view`: **104,335,509** (94.89%)
  - `cart`: **3,955,446** (3.60%)
  - `purchase`: **1,659,788** (1.51%)
- **Users (rows in feature table):** **5,316,649**
- **Features:** **31** → **PCA:** **21 comps** (explained variance **~0.9198**)
- **Chosen K:** **5** (Elbow + Silhouette (sampled) + CH/DB)
- **Cluster sizes**
  - **C0**: 1,570,384 (29.53%) — *Occasional / One-and-done*  
  - **C1**: 1,045,332 (19.66%) — *Occasional / One-and-done*  
  - **C2**: 2,340,292 (44.02%) — *High-Price Browsers*  
  - **C3**:   91,701 (1.72%)  — *High-Value Loyalists*  
  - **C4**:  268,940 (5.06%)  — *Efficient Converters*

### Segment one-liners & actions
- **High-Price Browsers (C2):** Tech-leaning interest; low follow-through → *Financing/EMI, comparison guides, trust badges, price-watch, bundles*.  
- **Occasional / One-and-done (C0,C1):** Low value/dormant (C1 more recent) → *Win-back, first-purchase incentives, discovery emails, “buy again” flows*.  
- **Efficient Converters (C4):** Decent conversion, moderate value → *Personalized recs, threshold nudges, checkout add-ons*.  
- **High-Value Loyalists (C3):** Very recent, very high spend → *VIP perks, early access, concierge, warranties; avoid blanket discounts*.

---

##  What’s Included

- **Notebook**:  end-to-end analysis with markdown commentary (loading → EDA → features → PCA → K-selection → clustering → profiles → actions).
- **`data`**
- **`README.md`**: this file.

---

##  Requirements

- Python 3.9+  
- `pandas`, `numpy`, `scikit-learn`, `matplotlib`

Install:
```bash
pip install -q pandas numpy scikit-learn matplotlib
