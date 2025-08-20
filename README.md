 AI Food Nutrition Estimator

Tagline: Snap a meal → get calories, macros, and health tips.

End‑to‑end project for building nutrition artifacts from the Food‑101 Nutritional Information dataset, analyzing coverage, visualizing a classes × nutrients heatmap, and generating a one‑day diet plan + meal analysis.

 What you’ll build

Cleaned nutrition lookup for Food‑101 classes

Saved artifacts: PKL / H5 / YAML / JSON

Coverage chart (how complete each nutrient column is)

Heatmap: classes × nutrients (column‑normalized) → Heatmap.png

Fiber table and Top high‑fiber foods chart

One‑day diet plan (servings per meal, totals, tips)

Optional meal breakdown from free‑text (e.g., 2 chapati and 150g dal)

 Folder layout (Windows)
C:\Users\sagni\Downloads\AI Food Nutrition Estimator\
│
├─ archive\
│   └─ nutrition.csv                 # Kaggle Food-101 Nutritional Information
│
├─ food101_nutrition.pkl             # lookup + meta (built)
├─ food101_nutrition.h5              # arrays (built)
├─ food101_nutrition.yaml            # run/config (built)
├─ food101_nutrition.json            # cleaned table (built)
│
├─ Accuracy.png                      # coverage chart (built)
├─ Heatmap.png                       # classes × nutrients heatmap (built)
│
├─ results\
│   ├─ fiber_table.csv               # all foods + fiber metrics
│   ├─ diet_plan.csv|json|yaml       # 1‑day plan
│   ├─ DietChart.png                 # per‑meal calories & fiber
│   ├─ TopFiberFoods.png             # top fiber‑dense foods
│   └─ meal_breakdown.csv            # optional, if MEAL_TEXT provided

 Prerequisites
pip install pandas numpy h5py pyyaml matplotlib

1) Build artifacts from nutrition.csv

Notebook cell (you already ran this earlier): it loads
C:\Users\sagni\Downloads\AI Food Nutrition Estimator\archive\nutrition.csv,
standardizes columns, aggregates per Food‑101 class, and saves:

food101_nutrition.pkl

food101_nutrition.h5

food101_nutrition.yaml

food101_nutrition.json

If you need the exact cell again, say “artifact builder” and I’ll paste it.

2) Create Accuracy.png & Heatmap.png

Run the diagnostics cell (previously provided). It reads food101_nutrition.json and writes:

Accuracy.png – “accuracy‑like” coverage (non‑missing %) per nutrient

Heatmap.png – Classes × Nutrients (0–1 normalized per nutrient)

Result preview

The heatmap is column‑normalized so kcal / g / mg columns are comparable visually.

3) Prediction, diet chart, fiber table, and plan

Use the “results + diet plan” cell you ran last:

Fiber table → results/fiber_table.csv

Diet plan → results/diet_plan.(csv|json|yaml)

Diet chart → results/DietChart.png

Top fiber foods → results/TopFiberFoods.png

Optional meal breakdown from free‑text (e.g., 2 chapati and 150g dal, 1 cup rice)
→ results/meal_breakdown.csv

Change basis if needed

If your CSV values are per‑100g, set at the top of the cell:

BASIS = "per_100g"
DEFAULT_SERVING_G = 100


If your CSV is per‑serving, keep:

BASIS = "per_serving"

 Example (free‑text → meal analysis)
items = parse_free_text("2 chapati and 150g dal, 1 cup rice")
result = predict_meal(items)
save_outputs(result)  # writes JSON/YAML/CSV under results/


You’ll get per‑item nutrients, totals, and tips like:

“Protein seems low — add a protein source…”

“Carbs dominate — add fiber/protein…”

“High sodium — reduce salty sides/sauces.”

 Diet plan defaults (editable)

Daily kcal target: 2000

Fiber target: 30 g

Protein target: 75 g

Meal split: Breakfast 25%, Lunch 35%, Snack 10%, Dinner 30%

Change these at the top of the cell:

DAILY_KCAL_TARGET  = 2000
DAILY_FIBER_TARGET = 30
DAILY_PROT_TARGET  = 75
MEAL_SPLIT = {
    "Breakfast": 0.25,
    "Lunch":     0.35,
    "Snack":     0.10,
    "Dinner":    0.30
}

 Notes & tips

Aliases: The code includes a small ALIASES map (e.g., chapati → naan, dal → chili) to approximate Food‑101 classes. Extend this to better match your cuisine.

Heuristics: When BASIS="per_100g", “1 serving/cup/piece” is treated as DEFAULT_SERVING_G grams (100 g by default).

Quality: Coverage chart helps you spot sparse nutrients; consider filling or dropping low‑coverage columns before modeling.

 Data source

Food‑101 Nutritional Information (Kaggle) — Nutrient breakdown per Food‑101 class.
Place as archive\nutrition.csv. Please respect the dataset’s license/terms.
Author

SAGNIK PATRA
