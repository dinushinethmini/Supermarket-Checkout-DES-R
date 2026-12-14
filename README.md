# Discrete-Event Simulation of a Multi-Counter Supermarket Checkout System

Statistical simulation coursework mini-project (STA3113, University of Peradeniya) implementing a **Discrete-Event Simulation (DES)** of a four-counter supermarket checkout queueing system in base R.

## Model Specification

- **Operating hours:** 8:00 AM -- 9:00 PM (780 minutes); customers arriving before closing complete shopping and checkout.
- **Arrivals:** Homogeneous Poisson process ($\lambda = 5$ customers/minute, Exponential inter-arrival times).
- **Shopping duration:** $\text{Log-Normal}(\mu = 0, \sigma = 0.5)$.
- **Checkout queues:** 4 parallel counters with shortest-queue routing and heterogeneous Exponential service rates ($\mu_1 = 1/2.5$, $\mu_2 = 1/3.0$, $\mu_3 = 1/3.5$, $\mu_4 = 1/4.0$ customers/minute).
- **Performance metrics:** Average waiting time per counter, total time in system, cashier utilisation, and total customers served.

## Repository Contents

- `Supermarket_Checkout_DES.Rmd` -- Full R Markdown implementation of the discrete-event simulation, event-list scheduler, plots, and discussion.
- `Supermarket_Checkout_DES_Report.pdf` -- Rendered report with plots and summary output.

## Running the Code

Open `Supermarket_Checkout_DES.Rmd` in RStudio (base R + `rmarkdown` only; no external datasets required) and click **Knit**.
