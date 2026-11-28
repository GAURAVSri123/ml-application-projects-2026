# Changes made in response to Problem 73 publication feedback

1. SARIMA order selection is restricted to training data; the 2024 holdout is not used to choose the order.
2. Added 12 one-step rolling-origin forecasts for 2023, with SARIMA re-selection at each origin, mean error and standard deviations. The short window, COVID recovery effect and estimation warnings are disclosed.
3. Reported selected Ridge alpha, k-NN k/weights, polynomial degree and time-series CV RMSE.
4. Added month-level 2024 error analysis and representative country examples for each K=3 cluster.
5. Added feature-set comparison and distinguished retrospective event flags from forecast-ready features.
6. Added data dictionary, missingness checks, source URL and access date; no unsupported licence claim is made.
7. Added success criterion, SDG context, metric equations and expanded references.
8. Corrected ADF sign, year formatting, figure numbering and declarations; GitHub URL moved to Code Availability.
9. Added requirements.txt and reproduction instructions.

Remaining caveats: verify exact reuse terms for the source tables; expand recent tourism-demand forecasting references to meet the reviewer's suggested minimum of eight recent studies; execute a fresh-clone run on the target Windows environment; independently verify similarity and references. The rolling validation is one 12-month window, not several independent years.


Fresh-run status: An end-to-end notebook execution was attempted from the prepared submission source directory but exceeded the 300-second execution limit in this environment. Treat the fresh-clone run as not yet passed; rerun locally in a clean Windows environment before final submission.
