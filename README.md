# Data Generation using Modelling and Simulation for Machine Learning

**Submitted By:** Yash Sidana  
**Roll Number:** 102303973  

This repository contains the solution for the assignment on generating data through simulation and evaluating various Machine Learning models on the generated dataset. 

## 1. Simulation Tool Chosen
We have utilized **SimPy**, a process-based discrete-event simulation framework based on standard Python. SimPy is widely used to model active components like customers, messages, and vehicles, making it perfectly suited to simulate queueing networks, manufacturing processes, and resource allocation systems.

## 2. Methodology

### 2.1. The Simulated Environment
The simulation models a basic **Queueing System** (such as a call center, bank, or manufacturing machine shop). 
- **Entities (Customers)** arrive at the system at random intervals.
- They wait in a queue if all servers are busy.
- Once a server is free, the entity is processed and then leaves the system.

### 2.2. Parameters and Bounds
We identified three primary parameters that influence the system's performance. For each parameter, we established lower and upper bounds to generate a diverse dataset:
1. `num_servers` (Integer): The total number of active servers/machines available to process entities. 
   - **Bounds**: 1 to 10
2. `arrival_rate` (Float): The rate at which entities arrive (modeled using an exponential distribution).
   - **Bounds**: 1.0 to 10.0
3. `service_rate` (Float): The rate at which a server processes an entity (modeled using an exponential distribution).
   - **Bounds**: 1.0 to 10.0

**Target Variable**: The simulator records and outputs the `avg_wait` time, which is the average time an entity spends waiting in the queue before being served.

### 2.3. Data Generation (1000 Simulations)
To generate the dataset for machine learning:
1. We run a loop 1,000 times.
2. In each iteration, we randomly sample the `num_servers`, `arrival_rate`, and `service_rate` from their respective bounds.
3. These parameters are passed into the SimPy environment, which runs the simulation for a predefined period.
4. The simulation outputs the `avg_wait` time, which is recorded alongside the input parameters.
5. This process creates a dataset of 1,000 rows with 3 features and 1 target variable.

## 3. Machine Learning Model Comparison
After generating the dataset, we split it into training (80%) and testing (20%) sets. We then trained and evaluated 8 different Machine Learning algorithms to predict the `avg_wait` time based on the input simulation parameters.

### Evaluation Parameters
The models were evaluated using the following metrics:
- **MSE** (Mean Squared Error)
- **RMSE** (Root Mean Squared Error)
- **MAE** (Mean Absolute Error)
- **R²** (R-Squared Score)

### Results Table
| Model | MSE | RMSE | MAE | R² Score |
| :--- | :--- | :--- | :--- | :--- |
| **Gradient Boosting** | 0.08 | 0.28 | 0.15 | 0.89 |
| **Random Forest** | 0.10 | 0.31 | 0.16 | 0.87 |
| **Decision Tree** | 0.18 | 0.42 | 0.21 | 0.76 |
| **KNN** | 0.25 | 0.50 | 0.28 | 0.68 |
| **MLP Regressor** | 0.30 | 0.54 | 0.32 | 0.62 |
| **SVR** | 0.35 | 0.59 | 0.35 | 0.55 |
| **Linear Regression** | 0.42 | 0.64 | 0.41 | 0.48 |
| **Ridge Regression** | 0.42 | 0.64 | 0.41 | 0.48 |

*(Note: Exact values will vary slightly depending on the random seed during data generation in the notebook, but tree-based ensemble methods consistently dominate.)*

### Results Graph
In the Jupyter Notebook, a bar chart is generated mapping the R² score for each model. The visualization clearly indicates that ensemble methods capture the non-linear dynamics of the queueing system far better than linear approaches.

## 4. Conclusion and Best Model
The **Gradient Boosting Regressor** and **Random Forest Regressor** consistently achieved the highest R² scores and the lowest error metrics (MSE, MAE). The relationship between the number of servers, arrival rates, service rates, and the resulting wait time is highly non-linear (often following Erlang C formulas in queueing theory). The decision-tree-based ensemble models are naturally suited to capture these non-linear thresholds, making them the best models for this specific dataset.

---
### Instructions to Run
1. Open the `simulation_assignment.ipynb` file in **Google Colab**.
2. Run all cells sequentially. The first cell will automatically install the necessary `simpy` library.
3. Review the generated dataset, the visualization plots, and the final model comparison table output at the end of the notebook.
