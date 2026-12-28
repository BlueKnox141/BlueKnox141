![Niladri Das • Data Analytics. A ginger cat beside a retro computer overlooking Kolkata at night.](assets/night-shift.png)

<p align="center">
  Hi, I’m <strong>Niladri Das</strong>, a third-year CSE student at <strong>Academy of Technology</strong>.<br>
  I’m looking for a <strong>data analytics internship</strong>. Here are two questions I’ve explored with SQL and Python.
</p>

<p align="center">
  <code>SQL</code> &nbsp; <code>Python</code> &nbsp; <code>pandas</code> &nbsp; <code>NumPy</code> &nbsp; <code>Matplotlib</code> &nbsp; <code>scikit-learn</code>
</p>

## Which orders came back most often?

In my [**Mamaearth returns analysis**](https://github.com/BlueKnox141/MamaEarth-Returns-and-Growth-Intelligence-Pipeline), I found five duplicate orders worth **₹2,501.90**. After removing them, cash-on-delivery orders were **about three times as likely** to come back as card orders.

<a href="https://github.com/BlueKnox141/MamaEarth-Returns-and-Growth-Intelligence-Pipeline/blob/main/narrator/findings.json"><img src="assets/returns.svg" width="100%" alt="Return rates across 175 orders. Cash on delivery 44.4% (24 of 54), UPI 18.9% (10 of 53), card 14.7% (10 of 68)."></a>

[Excel dashboard (.xlsx) ↗](https://github.com/BlueKnox141/MamaEarth-Returns-and-Growth-Intelligence-Pipeline/raw/refs/heads/main/dashboard/Returns.xlsx) &nbsp; · &nbsp; [SQL reports ↗](https://github.com/BlueKnox141/MamaEarth-Returns-and-Growth-Intelligence-Pipeline/blob/main/sql/reports.sql) &nbsp; · &nbsp; [Cleaning code ↗](https://github.com/BlueKnox141/MamaEarth-Returns-and-Growth-Intelligence-Pipeline/blob/main/analysis/clean_and_eda.py) &nbsp; · &nbsp; [Charts ↗](https://github.com/BlueKnox141/MamaEarth-Returns-and-Growth-Intelligence-Pipeline/tree/main/visualizations)

## How can 98.34% accuracy miss every fraud case?

In my [**fraud detection project**](https://github.com/BlueKnox141/fraud_detection_project), only **331 of 19,986** simulated payments were fraudulent. Approving everything would score 98.34%. I tested a rule that could also flag payments for review or block them.

<a href="https://github.com/BlueKnox141/fraud_detection_project/blob/main/fraud_detection_project.ipynb"><img src="assets/fraud.svg" width="100%" alt="Outcomes for the 83 fraudulent payments in the test set. The policy blocked 43, sent 18 for review and missed 22."></a>

<details>
<summary><strong>How many legitimate payments did the rule block?</strong></summary>

Of the 106 payments the rule blocked, **63 were legitimate**. Another **450 of the 4,997 test payments** went to manual review. I’d check whether a different threshold could reduce those false alarms without letting more fraud through.

</details>

[Open the notebook with results ↗](https://github.com/BlueKnox141/fraud_detection_project/blob/main/fraud_detection_project.ipynb)

## Other things I’ve built

- [**Student record manager**](https://github.com/BlueKnox141/-Student-Record-Management-System) — A Java and SQLite app that catches duplicate roll numbers even when spacing or capitalisation changes. [All 27 checks passed.](https://github.com/BlueKnox141/-Student-Record-Management-System/blob/main/test-results.txt)
- [**Mini compiler**](https://github.com/BlueKnox141/Compiler-Design) — A Python project that turns regular expressions into a scanner and translates source code into intermediate instructions.

---

<p align="center">
  🎮 &nbsp; When I’m away from the editor, I’m usually playing a game or writing a story.<br>
  <a href="https://github.com/BlueKnox141?tab=repositories"><strong>Browse all my repositories ↗</strong></a>
</p>
