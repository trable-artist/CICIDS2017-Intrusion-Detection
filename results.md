# Experimental Results

I evaluated all three models on the same test set containing
375,925 network flows, including 64,034 attack flows.

## Overall Performance

| Metric | Model A | Model B | Model C |
|---|---:|---:|---:|
| Accuracy | 97.73% | 98.05% | 97.86% |
| Precision | 91.95% | 94.78% | 93.17% |
| Recall | 95.01% | 93.73% | 94.33% |
| F1-score | 93.45% | 94.25% | 93.75% |
| False Positive Rate | 1.71% | 1.06% | 1.42% |
| Detected Attacks | 60,840 | 60,019 | 60,405 |
| Missed Attacks | 3,194 | 4,015 | 3,629 |
| False Alarms | 5,328 | 3,307 | 4,426 |

## Detection Rate by Attack Type

| Attack Type | Model A | Model B | Model C |
|---|---:|---:|---:|
| DoS Hulk | 92.22% | 94.69% | 92.29% |
| DDoS | 98.21% | 98.41% | 98.18% |
| PortScan | 96.94% | 90.30% | 93.88% |
| DoS GoldenEye | 95.40% | 92.81% | 95.46% |
| FTP-Patator | 98.31% | 64.04% | 98.20% |
| DoS Slowloris | 94.42% | 91.56% | 92.43% |
| DoS Slowhttptest | 93.37% | 92.86% | 92.47% |
| SSH-Patator | 91.30% | 91.30% | 91.30% |
| Bot | 43.02% | 69.43% | 43.02% |
| Web Brute Force | 90.45% | 4.55% | 90.00% |
| XSS | 93.88% | 2.04% | 92.86% |

## Model A

Model A achieved the highest recall of 95.01% and detected
the largest number of attacks.

It performed particularly well on PortScan (96.94%),
XSS (93.88%) and Web Brute Force (90.45%).

However, it also produced the highest number of false
alarms, incorrectly classifying 5,328 normal flows as attacks.

## Model B

Model B achieved the highest accuracy, precision and
F1-score while producing the fewest false alarms.

It also performed better than the other models on Bot
traffic, detecting 69.43% of these flows.

However, it detected only 2 out of 98 XSS flows and
10 out of 220 Web Brute Force flows.

These results show how high overall accuracy can hide
poor performance on less frequent attack types.

## Model C

Model C achieved a recall of 94.33% and a precision
of 93.17%.

It detected 92.86% of XSS flows, 90.00% of Web Brute
Force flows and 93.88% of PortScan flows.

Compared with Model A, it produced 902 fewer false
alarms while missing 435 additional attack flows.

## Limitations

Infiltration, SQL Injection and Heartbleed had only
5, 3 and 1 samples in the test set, respectively.
All three models missed these attacks. The small sample
sizes make it difficult to draw reliable conclusions
about their detection rates.

The models perform binary classification. The original
attack labels were used to evaluate detection rates
for individual attack types.

Earlier test results influenced the choice of training
settings, so an independent dataset would be needed
to confirm these findings.

## Conclusion

For this project, I would choose Model C because it
maintained a detection rate of at least 90% for 10 out
of the 11 evaluated attack types while producing fewer
false alarms than Model A.

Although Model B achieved the highest overall F1-score,
its low detection rates for XSS and Web Brute Force
made it less suitable for my objective.

The experiment showed me why it is important to
evaluate intrusion detection models across individual
attack types alongside their overall performance.
