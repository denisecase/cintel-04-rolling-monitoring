# Rolling Monitoring of System Metrics

Continuous Intelligence | Project 04 | Example Report

## Example Project

### Overview

This project investigates how rolling statistics
can reveal patterns in system behavior over time.

Individual measurements may fluctuate.
Rolling analysis provides a way to examine
recent behavior while reducing short-term variation.

### Data

The example dataset contains 15 time-ordered observations
collected at five-minute intervals.

Each observation includes:

- Timestamp.
- Number of requests.
- Number of errors.
- Total latency in milliseconds.

[View Example Dataset](https://github.com/denisecase/cintel-04-rolling-monitoring/blob/main/data/system_metrics_timeseries.csv)

### Methods

The pipeline sorts observations by timestamp
and computes rolling averages using a window
of three observations.

Rolling averages are calculated for:

- Requests.
- Errors.
- Total latency.

Each completed window summarizes the current
observation and the two preceding observations.

The first two rows have no rolling average
because the full window is not yet available.

### Results

The rolling metrics show several changes in activity.

| Time  | Rolling Requests | Rolling Errors |
| ----- | ---------------: | -------------: |
| 08:10 |           135.00 |           3.00 |
| 08:25 |           171.67 |           6.00 |
| 08:50 |           145.00 |           2.33 |
| 09:10 |           198.33 |           7.67 |

[View Rolling Monitoring Results](https://github.com/denisecase/cintel-04-rolling-monitoring/blob/main/artifacts/rolling_metrics.csv)

### Interpretation

The rolling averages reveal periods of increasing
activity, declining activity, and renewed growth.

Toward the end of the observation period,
request counts and error counts both increase.

This suggests that growing workload may coincide
with additional errors, although the data
does not establish a causal relationship.

### Limitations

Rolling averages smooth short-term variation,
but may delay detection of sudden changes.

The example uses a fixed three-observation window.
Different window sizes may reveal different patterns.

The pipeline does not yet classify anomalies
or issue monitoring alerts.

### Conclusion

Rolling monitoring adds a temporal perspective
to system analysis.

It provides a foundation for identifying developing
patterns and determining when further investigation
may be useful.

## Perform Initial Technical Modification

Be specific.
Plan an experiment and use the sections below to communicate it.
This is a small change to see if we can change something
mostly safe and still keep the application running:

### Changed

Replace this with a description of what you changed.

### Why

Replace this with a description of why you chose that.

### Predicted

Replace this with a description of what you expected would happen.

### What Happened

Replace this with a description of what you observed after making the change.
Did it match your prediction?
Briefly explain.

## Custom Project

Complete the sections that fit this project.
Leave the others for later.

### System and Question

Replace this with the system you are monitoring and your question.

### Data

Replace this with a description of your observations.

### Signals

Replace this with the signals you calculated and why they are useful.

### Detection Rules

Replace this with your thresholds and why they are reasonable.

### Change Over Time

Replace this with your rolling windows or baseline comparison.

### Assessment

Replace this with what the evidence says about the system.

### Limitations

Replace this with what your approach could miss.

## Documentation Index

- **Home** - this landing page
- [**Project Instructions**](project-instructions.md)
- [**Glossary**](glossary.md)
- [**API**](api.md)
- [**Reactive App**](./app/index.html)

## Project Links

- [GitHub Repository](https://github.com/denisecase/cintel-04-rolling-monitoring)
- [Example Pipeline](https://github.com/denisecase/cintel-04-rolling-monitoring/blob/main/src/cintel/rolling_monitor.py)
- [Results and Artifacts](https://github.com/denisecase/cintel-04-rolling-monitoring/tree/main/artifacts)

## Project Resources

- [Project Instructions](project-instructions.md)
- [EPIC Workflows](https://professional-analytics.github.io/epic/)
- [Professional Python Project Explainer](https://pup-pack.github.io/professional-python-project-explainer/).
- [Suggested Datasets](https://denisecase.github.io/pro-analytics-02/reference/datasets/cintel/)
