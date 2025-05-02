## p (autoregressive order)

Identifying the **AR (p)** component:
* Look at the PACF plot.
* If the PACF cuts off after a certain lag (meaning it drops to near zero beyond that lag), that lag is a good estimate for p.
* The ACF will typically decay gradually rather than cutting off

## q (moving average order)

Identifying the **MA (q)** component:

* Look at the ACF plot.
* If the ACF cuts off after a certain lag, that lag is a good estimate for q.
* The PACF will typically decay gradually rather than cutting off.

For an ARMA (p, q) model:

* Both ACF and PACF will decay gradually rather than cutting off at a specific lag.
* You may need to experiment with different values of p and q to find the best fit

These rules help in initial selection, but model validation (e.g., checking residuals, using information criteria like AIC/BIC) is crucial to ensure the best choice.






