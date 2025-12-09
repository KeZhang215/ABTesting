# ABTesting
A/B Testing project
*   A comprehensive A/B testing framework was successfully implemented and applied to eight numerical features: 'Spend [USD]', '# of Impressions', 'Reach', '# of Website Clicks', '# of Searches', '# of View Content', '# of Add to Cart', and '# of Purchase'.
*   For each analyzed feature, the process included:
    *   Calculation and display of descriptive statistics for both Group A and Group B.
    *   Generation of comparative visualizations, including histograms with Kernel Density Estimates (KDEs) and box plots.
    *   Execution of Shapiro-Wilk tests to assess the normality of data distribution for each group.
    *   Conditional application of Levene's test for homogeneity of variances, performed if both groups were found to be normally distributed.
    *   Selection and execution of the appropriate statistical test (Independent Samples t-test for normally distributed data with or without equal variances, or Mann-Whitney U test for non-normally distributed data) to compare Group A and Group B.
