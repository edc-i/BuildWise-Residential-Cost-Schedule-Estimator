# BuildWise: Residential Cost and Schedule Estimator (Group1 Capstone Project)

BuildWise is a Python and Streamlit capstone application that demonstrates an early-planning workflow for Philippine residential construction projects. Users enter project details to view a preliminary cost estimate, a typical component breakdown, an illustrative Critical Path Method (CPM) schedule, and a plain-language explanation.

> [!IMPORTANT]
> BuildWise uses a synthetic, benchmark-calibrated dataset of 806 projects. The schedule is based on an illustrative Work Breakdown Structure (WBS) template scaled to the predicted duration. Results are for educational and preliminary planning use only. They are not real-market quotations, contractor bids, engineering advice, or project approvals.

## Features

- **Cost estimation:** A scikit-learn Ridge regression pipeline estimates log cost per square meter in PHP. The app converts this estimate to a total project cost and presents an approximate 80% range based on cross-validation percentiles.
- **Duration estimation:** A Gradient Boosting Regressor estimates log project duration in weeks and provides an approximate 80% range based on cross-validation percentiles.
- **Project configuration:** Choose a single-detached house, townhouse, or duplex, along with scope, structure type, storey count, floor area, finish tier, and province. The app validates inputs and can flag combinations outside the training distribution.
- **Component breakdown:** The estimated total is distributed across eight categories using typical shares by finish tier and project scope. This is a deterministic allocation, not a project-specific bill of quantities.
- **Illustrative schedule:** A 16-activity WBS template is adjusted to the selected project scope and estimated duration. The Plotly chart highlights critical-path activities and activities with float.
- **Plain-language explanation:** The app can use Anthropic Claude Haiku to explain the results. A numeric verification guardrail checks figures in the generated explanation. If the API is unavailable or no key is configured, the app uses a deterministic Python summary.

## Project inputs

- **Project Type:** Single-Detached House, Townhouse, or Duplex
- **Project Scope:** Select the type of work being estimated
- **Structure Type:** Select the structural system
- **Number of Storeys:** 1 to 9
- **Floor Area:** Enter the project floor area in square meters. Supported bounds depend on the selected project type; the Duplex range is 47.4 to 100,000 sqm.
- **Finish Tier:** Low-Cost, Mid-Range, or High-End
- **Province:** Select the project location

## Models and outputs

The cost model predicts log cost per square meter. The duration model predicts log duration in weeks. Both pipelines are trained and evaluated using the synthetic benchmark dataset. The app reports cross-validation error bands derived from the model evaluation; these ranges do not establish accuracy for real construction projects.

The component breakdown uses average shares associated with the selected finish tier and scope. The CPM schedule is a reusable template, not a contractor-approved or site-specific construction plan.

## Repository structure

```text
BuildWise-Capstone/
├── app.py                              # Streamlit entry point, theme, and session state
├── ui_form.py                          # Project form and input validation
├── app_logic.py                        # Prediction wrapper and dashboard data contract
├── ai_explainer.py                     # Claude integration and deterministic fallback
├── dashboard.py                        # KPI cards, breakdown table/chart, schedule, and summary
├── buildwise_core.py                   # Validation, model inference, cost shares, and CPM logic
├── buildwise_model_card.json           # Model metadata, bounds, and evaluation metrics
├── buildwise_cost_model.joblib         # Trained cost-per-square-meter pipeline
├── buildwise_duration_model.joblib     # Trained duration pipeline
├── buildwise_component_shares.csv      # Component-share lookup by tier and scope
├── Additional_Data.xlsx                # Illustrative WBS schedule template
├── residential_projects.csv            # Synthetic benchmark-calibrated training data
├── BuildWise_EDA.ipynb                 # Exploratory analysis and leakage audit
├── group1_capstone_pipeline_ML.ipynb   # Model training and evaluation
├── requirements.txt                    # Python dependencies
└── test_stage*.py                      # Automated checks
```

## Run locally

These commands are for Windows PowerShell.

1. Clone the repository and open its folder:

   ```powershell
   git clone https://github.com/paulealecmagne/BuildWise-Capstone.git
   cd BuildWise-Capstone
   ```

2. Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

4. Start the app:

   ```powershell
   streamlit run app.py
   ```

5. Open `http://localhost:8501` in your browser.

To enable live AI explanations locally, set `ANTHROPIC_API_KEY` in your environment before starting the app. Without it, BuildWise uses the deterministic summary. Never commit API keys or other secrets to the repository.

## Optional checks

Run the available checks from the repository root:

```powershell
python test_stage1.py
python test_stage4.py
python test_stage5.py
```

## Deployment

BuildWise can be deployed using a Streamlit-compatible hosting service. Configure the repository and `app.py` as the app entry point, and store `ANTHROPIC_API_KEY` in the host's secrets settings if live AI explanations are needed. Do not place the key in source code or commit it to GitHub.

## Limitations

- The training data is synthetic and benchmark-calibrated; real-project accuracy has not been validated.
- The cost breakdown uses typical component shares by finish tier and scope. It is not itemized by project quantities, materials, or labor quotations.
- The schedule is illustrative and does not include site-specific constraints, contractor resources, permitting, weather, or other real-project dependencies.
- The AI explanation is a presentation layer for the model outputs. Users should review the underlying assumptions and limitations.

## Disclaimer

BuildWise was developed for academic demonstration as part of a Python for Data & AI capstone. Its estimates and schedules should not be used as formal construction quotations, engineering sign-offs, or commitments. Consult qualified Philippine construction professionals and current local information before making project decisions.

## Repository

[View the BuildWise-Capstone repository](https://github.com/paulealecmagne/BuildWise-Capstone)
