Resource-Aware Meta-Learning for Efficient Forecasting Model Selection
Author: Mohammad Sharique
Document: Full Research Proposal (PDF)
Status: Under Review
Keywords: Time-Series Forecasting, Meta-Learning, AutoML, Model Selection, Resource Optimization, Concept Drift, Dynamic Environments

**Overview**
This repository contains the research proposal titled:
“Resource-Aware Meta-Learning for Efficient Forecasting Model Selection in Dynamic Time-Series Environments.”
Modern forecasting systems face two major problems:
Too many models — ARIMA, ETS, LSTM, GRU, TCN, Transformers, etc.
Too many resource constraints — limited CPU/GPU, memory, latency, power usage.
Most AutoML and meta-learning systems focus only on accuracy, ignoring latency, memory, energy, and dynamic changes in data.
This proposal introduces a resource-aware, adaptive, and interpretable Meta-Learning Framework that selects the best forecasting model in real time, considering both predictive accuracy and system constraints.

**Research Motivation**
Real-world forecasting environments—such as supply chains, IoT devices, smart grids, finance, and healthcare—require:
Fast predictions
Low-memory models
Energy-efficient computation
Ability to adapt to changing data (concept drift)
However:
Deep models are accurate but computationally heavy.
AutoML tools are slow and resource-intensive.
Current meta-learning methods ignore efficiency metrics.
This gap motivates the development of a unified framework that is:
 Accuracy-driven
 Resource-aware
 Adaptable to data drift
 Interpretable

**Key Literature Foundations**
The proposal builds on research in:
Meta-learning for model selection (FFORMPP, Meta-learning frameworks)
Automatic forecasting (AutoForecast, AutoAI-TS)
Efficient deep learning (MnasNet)
Interpretable forecasting (TFT, N-BEATS)
The proposal highlights that almost all existing studies optimize only accuracy and fail to address latency, memory, and computational cost simultaneously. 
Research_Proposal_Sharique

**Research Objectives**
  Develop a resource-conscious meta-learning algorithm 
  Design dynamic adaptation mechanisms to handle Concept drift, Seasonal shifts, and Structural changes in data
  Integrate interpretability into the model-selection process.
  Empirically validate the framework on M3, M4, and synthetic datasets. 

**Proposed Methodology**
  1. Data Collection & Preprocessing
  Use M3, M4, and synthetic datasets.
  Handle missing values, scaling, structural breaks.
    2. Feature Extraction
  Statistical, spectral, entropy, volatility measures using TSFRESH/Kats.
    3. Model Pool Construction
  Includes:
  ARIMA, ETS, TBATS
  Random Forest, XGBoost
  LSTM, GRU, TCN, N-BEATS
  TFT
  Accuracy & resource usage are recorded.
    4. Meta-Learning Module
  Input features:
  Time-series meta-features
  Past model performances
  Resource metrics
  Possible meta-learners:
     Gradient Boosting
     Random Forest
     Neural meta-learners
    5. Resource-Aware Decision Engine
  Uses multi-objective optimization and Pareto-front filtering to select the optimal model.
    6. Dynamic Adaptation
  Drift detection
  Incremental updates of the meta-learner
    7. Evaluation
  Benchmarked against:
    AutoML
    FFORMA
    Heuristics
    valuated on:
       Accuracy
       Latency
       Memory
       Scalability
       Drift robustness

**Expected Contributions**
A resource-aware meta-learning framework for forecasting.
A dynamic, drift-aware model selection mechanism.
An interpretable system for practical, real-time decision-making.
A new benchmark meta-dataset combining:
  Model performance
  Time-series features
  Resource usage metrics



Contact

Mohammad Sharique
Assistant Professor, JETGI
Email: mohammad.sharique555@gmail.com
Research Area: AI for Demand Forecasting
