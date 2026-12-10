# SpaceX Falcon 9 First Stage Landing Prediction

IBM Data Science Capstone Project predicting whether the Falcon 9 first stage will land successfully to estimate launch costs ($62M for reused boosters vs. $165M+ for expendable launches).

## Repository Structure
- `01_spacex_data_collection_api.ipynb`: Data ingestion and feature extraction via SpaceX v4 REST API.
- `02_spacex_web_scraping.ipynb`: Historical Falcon 9 launch data scraping from Wikipedia using BeautifulSoup.
- `03_spacex_data_wrangling.ipynb`: Exploratory data cleaning, missing value handling, and binary `Class` target encoding.
- `04_spacex_eda_sql.ipynb`: Exploratory data analysis using SQLite (`SPACEXTBL`) and SQL queries.
- `05_spacex_eda_dataviz.ipynb`: Statistical visualizations (Matplotlib/Seaborn) and One-Hot Encoding (`80` features).
- `06_spacex_folium_maps.ipynb`: Interactive geospatial proximity analysis using Folium (`MarkerCluster`, Haversine distance).
- `07_spacex_dash_app.py`: Interactive real-time web dashboard built with Plotly Dash (port `8050`).
- `08_spacex_ml_prediction.ipynb`: Classification modeling and hyperparameter tuning (`LogisticRegression`, `SVC`, `DecisionTreeClassifier`, `KNeighborsClassifier`).

## Key Results
- **Overall Landing Success Rate:** 66.67% (60/90 Falcon 9 launches)
- **Best Launch Site:** `KSC LC-39A` (76.9% internal success rate; 41.7% of all successful landings)
- **Optimal Payload Range:** 3,000–4,000 kg (75.0% success rate)
- **Model Test Accuracy:** 83.33% across tuned Logistic Regression, SVM, Decision Tree, and KNN classifiers
