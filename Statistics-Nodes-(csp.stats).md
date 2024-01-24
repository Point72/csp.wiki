This page contains the documentation for the `csp.stats`  libary. The
`stats`  library contains functions to calculate statistics on time
series data over rolling windows.

# API Reference

1.  **Base Statistics**
    1.  **`count`**: counts the number of data ticks within a given interval
    2.  **`unique`**: counts the number of unique values within a given interval
    3.  **`sum`**: rolling sum of values within a given interval
    4.  **`prod`**: rolling product of values within a given interval
    5.  **`first`**: the earliest value still within the interval
    6.  **`last`**: the last value of the interval
    7.  **`mean`**: the mean of values within the interval
    8.  **`gmean`**:  the geometric mean of values within the interval

2.  **Order Statistics**
    1.  **`max`**: the maximum value within the interval
    2.  **`min`**: the minimum value within the interval
    3.  **`median`**: the median value within the interval
    4.  **`quantile`**: the quantile value within the interval
    5.  **`argmax`**: the time at which the maximum interval value ticked
    6.  **`argmin`**: the time at which the minimum interval value ticked
    7.  **`rank`**: the time series rank of the most recent tick in the interval

3.  **Moment-Based Statistics**
    1.  **`var`**: variance of the time series within the interval
    2.  **`stddev`**: standard deviation within the interval
    3.  **`sem`**: standard error within the interval
    4.  **`cov`**: covariance between two in-sequence time series within the interval
    5.  **`corr`**: correlation between two in-sequence time series within the interval
    6.  **`skew`**: skewness of the time series within the interval
    7.  **`kurt`**: kurtosis (or excess kurtosis) of the time series within the interval

4.  **Exponential Moving Statistics**
    1.  **`ema`**: exponential moving average, with numerous different variations available
    2.  **`ema_var`**: exponential moving variance 
    3.  **`ema_std`**: exponential moving standard deviation
    4.  **`ema_cov`**: exponential moving covariance between two in-sequence time series

5.  **NumPy Specific Statistics**
    1.  **`cov_matrix`**: covariance matrix between *N* time-series (in a NumPy array) over a rolling time interval
    2.  **`corr_matrix`**: normalized correlation matrix between *N* time-series (in a NumPy array) a rolling time interval
    3.  **`list_to_numpy`**: converts a listbasket of time-series into a NumPy array
    4.  **`numpy_to_list`**: converts a NumPy array time-series into a listbasket 

6.  **Cross-Sectional Statistics**
    1.  **`cross_sectional`**: receive all data within the current window for a cross-sectional calculation


# **Getting started**

## **Introduction**

The `csp.stats`  library provides rolling window calculations on time
series data in csp. The goal of the library is to provide a uniform,
robust interface for statistical calculations in csp. Each computation
is a `csp.graph`  which consists of one or more nodes that perform a
given computation. Users can treat these graphs as a "black box" with
specified inputs and outputs as provided in the API reference. Example
statistics graphs for *mean* and *standard deviation* are provided below
to give a rough idea of how the graphs work.



