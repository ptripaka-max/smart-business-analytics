# Smart Business Analytics

A Streamlit dashboard for exploring small-business sales exports. It calculates revenue, cost of goods, gross profit, and gross margin, then shows how those metrics vary by period, product, and category.

This public portfolio repository contains the dashboard and its analytics library. The standalone AI Skill has a separate release candidate. Agensi compatibility has yet to be verified.

[Open the live Streamlit dashboard](https://smart-business-analytics-daqwekyyyywj2wcwmejt6z.streamlit.app)

## Features

- Import CSV and XLSX sales exports. Legacy XLS requires an optional `xlrd` installation.
- Validate the data before calculations.
- Calculate revenue, cost of goods, gross profit, and gross margin.
- Filter by date range and product category; compare core metrics with the preceding period.
- Show monthly performance and product/category profitability.
- Flag unusually high or low daily revenue using a documented statistical rule.
- Provide recommendations linked to the displayed calculations.
- Run safely with deterministic synthetic demo data — no customer data is included.

## Quick start

```bash
git clone https://github.com/ptripaka-max/smart-business-analytics.git
cd smart-business-analytics
python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install dependencies and start the dashboard:

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

The app opens at `http://localhost:8501`. Select **Demo data** to explore it immediately.

## Input schema

The app needs one row per sales line. The required fields are:

| Column | Description | Example |
| --- | --- | --- |
| `date` | Date of the sale | `2025-01-31` |
| `product` | Product or service name | `Wireless Mouse` |
| `quantity` | Units sold; must be greater than zero | `2` |
| `unit_price` | Selling price per unit | `29.99` |
| `unit_cost` | Direct cost per unit | `12.50` |

`category` is optional and defaults to `Uncategorized`.

For convenience, common aliases are recognised: `sale_date`, `order_date`, `item`, `qty`, `units_sold`, `price`, `selling_price`, `cost`, and `cost_price`.

### Example CSV

```csv
date,product,category,quantity,unit_price,unit_cost
2025-01-31,Wireless Mouse,Electronics,2,23.00,11.00
2025-01-31,Notebook Set,Stationery,5,12.00,4.00
```

## How the analysis works

For every sales row:

- **Revenue** = `quantity × unit_price`
- **Cost of goods** = `quantity × unit_cost`
- **Gross profit** = `revenue − cost of goods`
- **Gross margin** = `gross profit ÷ revenue × 100`

Anomaly detection groups revenue by observed date and flags days at least **two population standard deviations** from the selected period's mean. It requires at least seven observed dates with varying revenue. Dates absent from the input are skipped. Use each flag as a starting point for investigation.

Recommendations are rules based on the same data visible in the dashboard: loss-making products, low overall margin, and unusually low sales days. They are intentionally explainable and do not make financial decisions.

## Tests

```bash
python -m pytest -q tests
```

The test suite covers column mapping, validation, financial formulas, date filtering, anomaly detection, recommendations, and reproducible demo data. GitHub Actions runs it on every push and pull request.

## Project structure

`app.py` handles uploads, filtering, charts, and dashboard presentation. The analytics module uses pandas and NumPy for input validation, calculations, aggregations, and recommendations. The public tests exercise the library independently of Streamlit.

```text
.
├── app.py                         # Streamlit interface
├── smart_business_analytics/
│   └── analytics.py               # Validation and analysis functions
├── tests/
│   └── test_analytics.py
└── .github/workflows/tests.yml    # Continuous integration
```

## Privacy and limitations

- Keep customer exports, credentials, and Streamlit secrets local. Use the built-in synthetic demo when sharing screenshots or reproducing issues publicly.
- The dashboard uses the supplied direct unit cost to calculate gross profit. Account for rent, salaries, tax, refunds, marketing, and other overhead separately.
- Validate the inputs and use professional accounting advice before taking material business decisions.

## License

Released under the [MIT License](LICENSE).
