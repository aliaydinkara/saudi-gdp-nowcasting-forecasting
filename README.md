# Saudi Arabia GDP Nowcasting and Forecasting

**How much can monthly economic indicators tell us about quarterly GDP growth in an oil-dependent economy?**

Simon Desmet, Ali Aydin Karamustafa and Manuel Seick  
*Barcelona School of Economics · 2026 · MATLAB*

This project estimates a mixed-frequency dynamic factor model using the Kalman filter. It combines quarterly GDP with monthly economic indicators from January 2015 to June 2026, comparing headline GDP with an extension focused on non-oil GDP.

[**Read the full research report (PDF)**](saudi-gdp-nowcasting.pdf)

## Tracking economic activity

| Headline GDP | Non-oil GDP |
| :---: | :---: |
| ![Estimated factor and observed headline GDP growth](figures/headline-gdp-factor.png) | ![Estimated factor and observed non-oil GDP growth](figures/non-oil-gdp-factor.png) |
| Factor correlation: **0.53** | Factor correlation: **0.68** |

*Blue lines show the estimated factors; red markers show observed quarterly GDP growth. Grey shading marks the COVID period.*

The non-oil specification incorporates financial and business sentiment indicators and exhibits stronger contemporaneous co-movement with its target. The two specifications capture the sharp contraction and subsequent recovery around 2020.

## Methodological notes

Forecasts are generated using OLS to link the estimated factor to GDP growth rather than directly through the state-space transition equation. The original plots compare a continuous factor line with quarterly GDP observations on separate scales and should be interpreted qualitatively. The reported correlations describe in-sample fit for different target series, rather than demonstrating out-of-sample forecasting accuracy.
