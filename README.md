# Stock Forecasting with Twitter Sentiment

MSc Data Analytics project combining distributed data preparation, financial time-series forecasting, tweet sentiment, streaming, and database benchmarking.

## Project question

Can Twitter sentiment improve equity forecasting, and how do classical SARIMAX models compare with LSTM networks under rolling-origin evaluation?

## Data and methods

- Five equities: Alibaba (BABA), Netflix (NFLX), Pfizer (PFE), Tesla (TSLA), and TSMC (TSM).
- PySpark pipeline for price and tweet preparation.
- Daily sentiment features produced from tweet text with TextBlob.
- SARIMAX and LSTM evaluated at 1-, 3-, and 7-day horizons.
- Rolling-origin validation prevents future observations leaking into training.
- Spark Streaming prototype for near-real-time sentiment processing.
- YCSB comparison of MySQL and MongoDB under update-heavy and read-heavy workloads.

## Key results

- SARIMAX outperformed LSTM in all **15 ticker-horizon comparisons**.
- At the 1-day horizon, PFE RMSE was **0.85 vs 2.24**, TSM was **2.03 vs 13.43**, and TSLA was **7.56 vs 44.99** for SARIMAX versus LSTM.
- Sentiment coverage varied substantially by ticker and date, limiting its reliability as a universal predictor.
- MongoDB delivered higher throughput in the reported YCSB workloads; results are preserved in [`results/ycsb_benchmark.csv`](results/ycsb_benchmark.csv).

## Repository structure

```text
forecasting_analysis.ipynb   Forecasting, sentiment analysis, and evaluation
pyspark_data_pipeline.ipynb  Distributed data preparation with PySpark/HDFS
streaming_demo.ipynb         Spark Streaming sentiment prototype
data_spark/                   Processed inputs used by the main analysis
results/                      Reported benchmark outputs
requirements.txt              Python dependencies
```

## Run the forecasting analysis

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab forecasting_analysis.ipynb
```

The processed CSV files required by `forecasting_analysis.ipynb` are included. The PySpark and streaming notebooks additionally require Java, Spark, and Hadoop/HDFS; `streaming_demo.ipynb` expects a local socket source on port `9999`.

## Limitations

This is an academic comparison, not a trading system. The study covers a historical 2020 window, tweet volume is uneven, and transaction costs or execution constraints are not modelled. The YCSB CSV records the coursework benchmark results; infrastructure scripts for reproducing that database benchmark are not included.
