# DhakaMart 2024: Delivery & Customer Satisfaction

Final project for **AI-Assisted Data Analysis with Python & Jupyter Notebook** (University of Dhaka, IIT).

**Live dashboard:** https://kazimuntashirfahad.github.io/dhakamart-dashboard/

## What's inside
| File | Purpose |
|---|---|
| `index.html` | Interactive dashboard (GitHub Pages home page) |
| `Kazi_Muntashir_Fahad.ipynb` | Full analysis notebook (cleaning, EDA, model) |
| `requirements.txt` | Python packages to re-run the notebook |

## Key findings
- Delivery time is the main driver of ratings (r = −0.74); tipping point ≈ 6 days.
- Khulna, Rajshahi, Barishal and Rangpur: 29% of orders, 75% of 1–2★ ratings.
- Logistic regression predicts positive ratings with 78% accuracy (baseline 55%).

## Re-run the notebook
Place `dhakamart_orders_2024.csv` (provided by the course) next to the notebook, then:
```
pip install -r requirements.txt
jupyter notebook Kazi_Muntashir_Fahad.ipynb
```
Note: the dataset is not included in this repo (course material).
