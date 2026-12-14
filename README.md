# Analyzing Meteorite Mass, Discovery Methods, and Temporal Patterns in NASA’s Meteorite Landing Dataset

**Team:** The Meteorites  
**Contributors:** Ethan Mallon, Ezhar Zahid, Devon Tremeau  
**Course:** ENGR 315 - Data Project

## Objective and Motivation

This project analyzes NASA’s Meteorite Landings dataset to investigate differences in recorded meteorite mass by discovery status, the relationship between recorded year and mass, and changes in the number of recorded observed falls over time.

The goal is to use descriptive statistics, inferential statistical tests, and clear visualizations to answer the questions below. Results describe the records available in the dataset; they do not by themselves establish causal relationships or measure every meteorite that reaches Earth.

## Dataset

- **Name:** Meteorite Landings
- **Publisher:** NASA Open Data Portal; dataset credited to the Meteoritical Society and collected by Javier de la Torre.
- **Catalog page:** https://data.nasa.gov/dataset/meteorite-landings
- **CSV download:** https://data.nasa.gov/docs/legacy/meteorite_landings/Meteorite_Landings.csv
- **Data.gov listing:** https://catalog.data.gov/dataset/meteorite-landings
- **Key fields:** meteorite name/ID, classification (`recclass`), mass in grams (`mass` or `mass (g)`), discovery status (`fall`), recorded year (`year`), and coordinates (`reclat`, `reclong`).
- **Access date:** Record the date the team downloads the data when finalizing the report.

The repository includes a local copy of the dataset (`Meteorite_Landings.csv` in the project root). The script uses that file by default, so running the analysis does not require internet access. It also checks the `Data/` folder for `Meteorite_Landings.csv`. If no local copy is found, it attempts to download the CSV from the official NASA URL. A different local CSV can be supplied with `--input`. Column names are normalized to support common versions of the dataset.

## Research Questions

### RQ1 — Mass by discovery status
**Question:** Does the average mass of meteorites differ significantly between observed falls and meteorites discovered after landing?

- **Variables:** mass (grams; numeric), fall status (`Fell` or `Found`; categorical).
- **Expected answer form:** group sample sizes, means, medians, spread, mean difference (`Fell − Found`), 95% confidence interval, Welch t-statistic, degrees of freedom, and p-value.
- **Potential benefit:** Helps assess whether recorded meteorites with observed falls have a different mass distribution from meteorites discovered afterward.
- **Hypotheses:** H₀: population mean mass is equal for `Fell` and `Found`. H₁: population mean masses differ.
- **Significance level:** α = 0.05.

### RQ2 — Recorded year and mass
**Question:** Is there a statistically significant relationship between the year a meteorite landed (or was found, for `Found` records) and its mass?

- **Variables:** year (numeric/discrete), mass (grams; numeric).
- **Expected answer form:** Pearson correlation and p-value, Spearman correlation as a robustness check, sample size, and confidence interval for Pearson’s correlation where computable.
- **Potential benefit:** Checks for an association in the historical records and can reveal whether recording or recovery patterns deserve further investigation.
- **Hypotheses:** H₀: no linear association between recorded year and mass. H₁: a linear association exists.
- **Significance level:** α = 0.05.
- **Interpretive caution:** The `year` field is the year of the fall for `Fell` records but may be the discovery year for `Found` records. This is not necessarily a uniform measure of the actual impact year.

### RQ3 — Recorded observed falls over time
**Question:** Has the number of meteorites classified as `Fell` changed significantly over time?

- **Variables:** year (numeric/discrete), count of `Fell` records per year (count).
- **Expected answer form:** annual counts, fitted trend, incidence-rate ratio per year, 95% confidence interval, model p-value, and a dispersion diagnostic.
- **Potential benefit:** Shows whether the dataset’s recorded number of observed falls has changed over time.
- **Hypotheses:** H₀: no temporal trend in expected recorded fall counts. H₁: the expected recorded counts change over time.
- **Significance level:** α = 0.05.
- **Interpretive caution:** Counts reflect observation, documentation, collection, and reporting as well as actual events. They are not a direct count of all meteorites reaching Earth.

## Introduction and Context

The dataset contains catalogued meteorite landings and associated attributes. The `fall` field distinguishes meteorites whose falls were observed (`Fell`) from those discovered after landing (`Found`). Mass is strongly right-skewed in many meteorite datasets, so the analysis will inspect distributions and use log-scaled plots where appropriate. Statistical tests will be interpreted alongside effect sizes, uncertainty, sample sizes, data quality, and limitations.

## Implementation Details: Methods, Metrics, Tools, and Plots

### Shared data preparation

1. Download the official CSV or accept a local CSV file.
2. Normalize column names and map common aliases to `mass`, `fall`, and `year`.
3. Convert mass and year to numeric values; treat invalid/nonpositive mass and invalid/missing year as missing for analyses that require them.
4. Standardize `fall` values by trimming whitespace and normalizing capitalization. Keep only `Fell` and `Found` for RQ1.
5. Report input row count, valid/missing counts for key fields, and the number of records retained by each analysis.
6. Do not silently remove extreme but valid masses. Inspect skew and outliers; use a logarithmic axis for visualization when needed.
7. Save all result tables and figures to `outputs/` so the analysis is reproducible.

### RQ1 method — Welch two-sample t-test

**Preparation:** Keep rows with valid positive mass and a recognized `Fell`/`Found` status.

**Metrics:**
- Sample size per group
- Mean, median, standard deviation, and interquartile range by group
- Difference in means (`Fell − Found`)
- 95% confidence interval for the mean difference
- Welch t-statistic, degrees of freedom, and two-sided p-value

**Tools/packages:** `pandas` for cleaning/group summaries; `numpy` for calculations; `scipy.stats.ttest_ind` for Welch’s test; `matplotlib`/`seaborn` for plots.

**Plots:** Boxplot on a log-scaled mass axis, plus a histogram or ECDF to show skew and overlap. A log axis is for visualization only; the primary test compares means on the original gram scale.

**Decision:** Compare p-value with α = 0.05. Report effect size and confidence interval, not only statistical significance. Because mass is highly skewed and may contain extreme values, describe the sensitivity of the mean to outliers; do not claim that the t-test proves causation.

### RQ2 method — year and mass association

**Preparation:** We Kept rows with valid year and positive mass. We Inspected year range and unusual values before we interpreted trends. 

**Metrics:**
- Number of paired observations
- Pearson correlation coefficient and p-value (primary test of linear association)
- Spearman rank correlation and p-value (robustness check for monotonic association)
- 95% confidence interval for Pearson’s r where computable

**Tools/packages:** `pandas`, `numpy`, `scipy.stats.pearsonr` and `scipy.stats.spearmanr`, `matplotlib`/`seaborn`.

**Plots:** Scatterplot of recorded year versus mass with a logarithmic mass axis; optionally add a trend line. Also inspect year and mass distributions.

**Decision:** Use α = 0.05. Report correlation magnitude, direction, uncertainty, and p-value. Association does not imply causation. Importantly, the year field has different meanings for `Fell` and `Found` records, which can complicate interpretation.

### RQ3 method — annual count trend

**Preparation:** Filter to `fall == "Fell"` and valid years. Convert years to integer calendar years, count records per year, and create a continuous annual sequence over the observed year range so years with no recorded `Fell` rows appear as zero counts. This is a count of records, not proof that no meteorites fell in those years.

**Metrics:**
- Annual recorded `Fell` count
- Poisson regression year coefficient and p-value
- Incidence-rate ratio (IRR) per year and 95% confidence interval
- Pearson dispersion statistic (Pearson χ² / residual degrees of freedom)
- Negative binomial regression as a backup if the Poisson model is overdispersed and the fit is available

**Tools/packages:** `pandas`, `numpy`, `statsmodels` for Poisson and negative binomial GLMs, and `matplotlib`/`seaborn`.

**Plots:** Annual count time series and fitted expected-count trend. A long time range can be hard to read; the report may include a second plot aggregating counts by decade as a descriptive view, while the inferential model remains based on annual counts.

**Decision:** We will use α = 0.05. Report IRR and its confidence interval. If IRR is above 1, the fitted expected recorded count increases per year; below 1, it decreases. We will discuss historical changes in observation, cataloguing, and reporting.

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── docs/
│   └── phase_plan.md
├── src/
│   └── analyze.py
└── outputs/
    ├── figures/
    └── tables/
```

The bundled dataset is included in the repository. Additional CSVs placed in `data/` and generated outputs are not committed by default. The script writes derived tables and plots into `outputs/`.

## How to Run

Python 3.10 or newer is recommended.

```bash
# 1. Clone the repository
git clone <YOUR_GITHUB_REPO_URL>
cd <YOUR_REPO_FOLDER>

# 2. Create and activate a virtual environment (recommended)
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
source .venv/bin/activate

# 3. Install packages
python -m pip install -r requirements.txt

# 4. Run using the bundled local CSV (no download required)
python src/analyze.py

# Optionally, use a different local dataset file
python src/analyze.py --input data/Meteorite_Landings.csv
```

The script creates CSV tables in `outputs/tables/` and PNG figures in `outputs/figures/`. It prints a concise statistical summary to the terminal. Review the data-quality report and generated output before using results in the report.

## Results (Answers to the Questions)

> ## Phase 2: Results and Statistical Analysis

### Research Question 1: Does Average Meteorite Mass Differ Between Observed Falls and Found Meteorites?

To determine whether meteorite mass differs between observed falls (`Fell`) and meteorites discovered after landing (`Found`), we conducted a Welch two-sample t-test using a significance level of α = 0.05.

#### Results

| Metric | Fell | Found |
|---|---:|---:|
| Sample size | 1,075 | 44,491 |
| Mean mass (g) | 47,070.72 | 12,467.24 |

The mean mass difference (`Fell - Found`) was **34,603.47 grams**. However, the 95% confidence interval for this difference ranged from **-8,636.26 g to 77,843.20 g**.

| Statistical measure | Result |
|---|---:|
| Welch t-statistic | 1.5702 |
| Degrees of freedom | 1,107.18 |
| p-value | 0.11665 |
| Significance level (α) | 0.05 |
| Statistically significant? | No |

![Figure 1 - Relationship of Mass and Fall Status](Figure1.png)

#### Interpretation

Although the average recorded mass of meteorites classified as `Fell` was greater than that of meteorites classified as `Found`, the difference was not statistically significant (p = 0.11665). Because the p-value exceeds the 0.05 significance threshold and the confidence interval includes zero, we fail to reject the null hypothesis.

**Conclusion:** We did not find sufficient statistical evidence that average meteorite mass differs between observed falls and found meteorites.

---

### Research Question 2: Is There a Statistically Significant Relationship Between Recorded Year and Meteorite Mass?

We examined the relationship between the recorded year of a meteorite's fall or discovery and its recorded mass. The analysis included **45,291 observations** and used Pearson and Spearman correlation tests.

#### Results

| Statistical measure | Result |
|---|---:|
| Sample size | 45,291 |
| Pearson correlation (r) | -0.12087 |
| Approximate 95% CI for Pearson r | [-0.12994, -0.11179] |
| Pearson p-value | 5.57 × 10⁻¹⁴⁷ |
| Spearman correlation (ρ) | -0.00097 |
| Spearman p-value | 0.83728 |
| Significance level (α) | 0.05 |

![Figure 2 - Mass Distribution and Fall Status](Figure2.png)

#### Interpretation

The Pearson correlation indicates a weak negative linear relationship between recorded year and meteorite mass (r = -0.12087). This relationship was statistically significant, with a p-value substantially below 0.05.

However, the Spearman correlation was approximately zero (ρ = -0.00097) and was not statistically significant (p = 0.83728).

These results suggest that the relationship detected by Pearson correlation is weak and may not represent a consistent monotonic relationship across the data. The large sample size also means that even a relatively small correlation can produce a very small p-value.

**Conclusion:** Pearson correlation identified a statistically significant but weak negative linear association between recorded year and meteorite mass. Spearman correlation did not identify a significant monotonic association. Therefore, the evidence for a meaningful general relationship between year and mass is limited.

---

### Research Question 3: Has the Number of Meteorites Classified as Fell Changed Significantly Over Time?

To investigate temporal patterns in recorded meteorite falls, we analyzed annual counts of meteorites classified as `Fell` from 860 through 2013. A Poisson regression model was initially considered, but the observed dispersion exceeded the threshold of 1.5. Therefore, a negative binomial generalized linear model was used to account for overdispersion.

#### Results

| Statistical measure | Result |
|---|---:|
| Model used | Negative binomial GLM |
| Number of years analyzed | 1,154 |
| First recorded year | 860 |
| Last recorded year | 2013 |
| Poisson Pearson dispersion | 10.4656 |
| Year coefficient | 0.011985 |
| Incidence rate ratio (IRR) per year | 1.01206 |
| 95% CI for IRR | [1.01097, 1.01315] |
| p-value for year trend | 2.43 × 10⁻¹⁰⁵ |
| Significance level (α) | 0.05 |

![Figure 3 - Year vs Mass](Figure3.png)

#### Interpretation

The negative binomial regression identified a statistically significant positive temporal trend in recorded `Fell` counts (p = 2.43 × 10⁻¹⁰⁵).

The incidence rate ratio of 1.01206 indicates that the expected recorded count increased by approximately **1.21% per year**, according to the fitted model.

## Conclusions

### Mass by Discovery Status (RQ1)
Although observed falls (`Fell`, n = 1,075) exhibited a higher sample mean mass (47,070.72 g) than post-impact discoveries (`Found`, n = 44,491, mean = 12,467.24 g)—a raw difference of 34,603.48 g—Welch’s two-sample t-test found no statistically significant difference between the two groups (t(1,107.18) = 1.5702, p = 0.11665 > α = 0.05). Consequently, we fail to reject the null hypothesis. Because meteorite masses span several orders of magnitude and exhibit severe positive skewness, sample means are heavily influenced by rare, ultra-massive outliers, which inflates variance and prevents the observed difference from reaching statistical significance.

### Recorded Year and Mass Association (RQ2)
Across n = 45,291 paired records, Pearson’s correlation indicated a statistically significant but weak negative linear relationship between recorded year and mass (r = -0.12087, 95% CI [-0.12994, -0.11179], p = 5.57 × 10⁻¹⁴⁷). However, Spearman’s rank correlation yielded a near-zero, non-significant monotonic association (ρ = -0.00097, p = 0.83728). This divergence demonstrates that the linear Pearson signal is driven by extreme mass values in earlier historical records rather than a consistent monotonic shift in meteorite mass over time. Furthermore, because the year variable mixes impact dates (`Fell`) with discovery dates (`Found`), recorded year does not meaningfully explain variations in catalogued mass.

### Temporal Trend in Observed Falls (RQ3)
Modeling annual `Fell` counts across 1,154 calendar years (860–2013) revealed substantial overdispersion under a standard Poisson model (dispersion = 10.4656). Using a Negative Binomial GLM to account for this overdispersion, the year coefficient (β = 0.011985, p = 2.43 × 10⁻¹⁰⁵) produced an annual incidence-rate ratio (IRR) of 1.0126 (95% CI [1.01097, 1.01315]). This represents a statistically significant increase of roughly 1.26% per year in recorded observed falls over the catalogued timeline.

### Limitations and Future Work
Ultimately, these findings characterize patterns in human observation, recovery, and historical documentation rather than the physical flux of extraterrestrial material reaching Earth. The upward trend in recorded `Fell` counts and the skewed mass distributions heavily reflect global population growth, standardized scientific cataloguing, and modern recovery expeditions (such as systematic searches in Antarctica and hot deserts) rather than changes in astronomical impact rates. Future analyses could separate `Fell` and `Found` cohorts when modeling temporal mass trends or incorporate geographic coordinates (`reclat`, `reclong`) and meteorite classifications (`recclass`) to control for regional collection biases.

## Individual Reflections

### Devon Tremeau

#### Process & Results
Working through the NASA Meteorite Landings project from setting initial questions in Phase 0 to running the final statistical code in Python (pandas, scipy.stats, statsmodels) was helpful because each stage forced us to check our assumptions. Early on, it was easy to view the dataset as a complete physical record of meteorite impacts, rather than a catalog shaped by human observation and recovery efforts. Creating a shared data pipeline, which involved standardizing columns, handling mass and year values without dropping valid extreme outliers, and keeping track of exact row counts per question, made our final findings easier to verify.

Several results surprised me along the way:

##### Large mean differences without statistical significance (RQ1): 
Although observed Fell meteorites had a higher sample mean mass (47,070.72g, n=1,075) than Found meteorites (12,467.24g, n=44,491), Welch's two-sample t-test resulted in t=1.5702 and p=0.11665 (=0.05). Extreme mass outliers and high variance increased the standard error, making a difference of roughly 34.6kg in means statistically non-significant. This showed that group differences should not be judged by simple averages alone.

##### Parametric vs. non-parametric disagreement (RQ2): 
Across n=45,291 records, Pearson correlation showed a weak negative linear trend (r=-0.12087, p=5.5710-147), while Spearman rank correlation was essentially zero (=-0.00097, p=0.83728). That gap showed that the apparent negative trend was pulled by historical high-mass outliers rather than a consistent monotonic shift in meteorite mass over time.

##### Overdispersion in count data (RQ3): 
Modeling annual Fell counts across 1,154 years (860–2013) required switching from a standard Poisson GLM to a Negative Binomial GLM because the Poisson-Pearson dispersion statistic was 10.4656. The resulting annual Incidence Rate Ratio (IRR=1.0126, ~1.26% annual increase, p=2.4310-105) reinforced that statistical significance in historical records reflects growing human observation and cataloging rather than a physical change in meteor impacts.

If I did this project again, I would separate Fell and Found records earlier in RQ2. The "year" variable refers to the observed impact year for Fell meteorites, but it refers to the discovery year for Found meteorites. I would also include geographic coordinates (reclat, reclong) or recclass categories to account for regional search biases, such as concentrated searches in Antarctica.

#### Growth Throughout the Project

Comparing my work from the start of the semester to now, my ability to select and explain statistical methods has improved. At the beginning of the course, I tended to run a single default test and accept a small p-value as the complete result. Now, I examine skewness, check whether assumptions like independence hold, check parametric tests alongside non-parametric alternatives, and consider whether statistical significance reflects a meaningful physical difference.
My work habits also improved over the semester. Rather than doing ad-hoc calculations right before a deadline, structuring a reproducible workflow with clear data-validation checks, consistent outputs, and division of responsibilities across the team made debugging and presentation prep much smoother.

#### Instructor Feedback
One addition that could help is an intermediate check focused on initial data exploration (such as checking skewness, outliers, and overdispersion) before teams finalize their statistical models.


### Ethan Mallon

#### How do you feel about the process? What surprised you along the way? What did you learn about the questions asked, the data, and this approach to answering those questions? If you had to do it again, what would you do differently?
I feel this process was an appropriate test of skills that produced some interesting results. Honestly, the most surprising thing was the realization that, based on the results of the varying tests, most of our questions showed a complete lack of correlation or causation between the relevant data to the point it could be argued if they were even worth asking. From our project we learned that mass has no bearing on whether a meteorite gets discovered before it falls or not, which in hindsight is to be expected as it is more likely for the physical size, material composition, and/or astrological location to affect this metric than the weight. Additionally we found no significant relation between the year a meteorite fell and it's mass. Again this makes sense as the year a meteorite falls is a matter of place and time and while the mass would effect the gravitic pull on the meteor the variation would be insufficient to significantly affect when the meteorite falls. Finally, the third question which related to the number of fallen meteors over time did show correlation, however this correlation could easily be explained as improvements in data collection and meteor tracking over time rather than more meteors hitting the Earth. Despite these results, I do feel our methods of collecting them was among the best ways to do so, and even if the results were uninteresting it is important to prove that when it comes to data processing. This method of answering those did just that by using analytical methods to prove the now obvious results in a way that cannot be easily discredited. If we were to repeat the project I would aim to use different, more interesting questions with a higher likelihood of producing results that show some unexpected relationship or lack thereof rather than those that from their very asking invite the question: "why are you even asking this?". In short, while I believe it's important from a data processing perspective to check all datasets for possible relation, from a project perspective our inquiries were not likely to invoke audience interest for the data.


#### You have come a long way since the start of this assignment, and even more, since the start of the course. Reflect on your growth so far. How does this make you feel? Do you feel better about your skills? How about your study/work habits? Have they improved (or not) over the semester? What feedback do you have for the instructors on this assignment and the lectures/labs/assignments we provided to prepare you for this?
I feel satisfied. I still do not believe myself to be particularly skilled in python but I am now confident in my ability to read and understand what is going in a set of code and find the resources to produce an intended result. I had some experience with python in other classes but nothing like this class where I was given a task, no template, and expected to produce a specific result. This was not something I could do beforehand and certainly not successfully so my skills have definitely improved. In regards to my habits I'd say there's been improvements - mainly in regards to my work methods. Unlike many classes I've taken, it really feels like each cumulative assignment builds upon the last and incorporates the homework's into them. This resulted in me paying extra attention to those homework's and working to ensure I fully understood them, not just enough to complete them but to use what I learnt. In other words, I got into the habit of actually paying attention to what each assignment is trying to teach rather than just forgetting it the second it was turned in. The only feedback I have is in regards to the cumulative assignments and that is simply to make them available sooner. In my experience, the Canvas page for a cumulative assignment opening less than week before the due date made them much more stressful than they needed to be and caused them to essentially be schedule wrecking balls as it was difficult to predict how much time would be needed to complete them while trying to balance the workload of other classes. Everything else about the class I feel was conducive to learning.

### Ezhar Zahid

#### How do you feel about the process? What surprised you along the way? What did you learn about the questions asked, the data, and this approach to answering those questions? If you had to do it again, what would you do differently?
I think the process in which the assignment was organized was very structured. I really enjoyed getting to choose the topic, and then discuss why it's something that should be researched further. The process of coming up with the questions was another interesting process because we had to sit down and think through how we want to tackle the questions, what they mean in comparison to our data, and much more. The surprising part was coming up with strategies and methods to answer each question. We had to work through a few different discussions to finally land on graphs and charts that could represent our data. I learnt that there isn't really a strong correlation between meteorites falling and years as they go along. There is a slight negative linear correlation of **r = -0.12**, but because **rho is essentially 0,** and **has a p-value = 0.83**, there isn't any strong correlation between year and meteorites. If this project could be done again, I think I'd add a map of the world and then plot all of the coordinates that the meteorites have landed, on top of that map. I would be amazing to see a visual of all the meteorites as they've landed.



#### You have come a long way since the start of this assignment, and even more, since the start of the course. Reflect on your growth so far. How does this make you feel? Do you feel better about your skills? How about your study/work habits? Have they improved (or not) over the semester? What feedback do you have for the instructors on this assignment and the lectures/labs/assignments we provided to prepare you for this?
I believe that my coding skills have sharpened since the start of the semester. I better understand what a question is asking, and then being able to write a program to answer and investigate that question. I feel like I am better prepared to tackle such problems compared to before. My skills can also be used to teach others, especially since I work with youth and most of them focus on STEM based projects. This should be able to help me assist them in completing their projects. My study habits are still lacking in progress. I believe that other methods can be pursued to better assist me in understanding my progress and workload. One thing the professors can change are the slides. they aren't as engaging compared to the modern aspect of presentations. they should be better animated. Even utilizing AI to animate and compile them is a good practice. This can help students stay engaged and better participate in classes.



## Action Items

- [x] Create the GitHub repository and push these files.\n- [ ] Confirm or adjust task ownership in `docs/team_work_split.md`.
- [ ] Confirm the course-approved dataset version and record the download/access date.
- [x] Run `python src/analyze.py` and inspect all generated tables and figures.
- [ ] Review potentially erroneous years and document any justified exclusions before final results.
- [ ] Check the `Fell`/`Found` categories and missing values in the downloaded file.
- [ ] Review RQ1’s extreme mass values and discuss the limits of mean-based comparisons.
- [ ] Check RQ3 model diagnostics; use negative binomial regression if Poisson overdispersion is material.
- [ ] Have a second teammate independently review each method and interpretation.
- [ ] Add screenshots/code excerpts if required by the instructor.
- [ ] Write evidence-based results and conclusions after analysis.
- [ ] Prepare final presentation/report and cite the dataset and statistical tools.

**Known risks/issues:** mass is likely highly right-skewed; some rows may have missing/invalid values; the year field has different meanings for `Fell` versus `Found`; observed annual counts depend on reporting and historical documentation; extreme or implausible year values should be investigated rather than silently accepted.

## References / Source Files

1. NASA Open Data Portal, *Meteorite Landings*. https://data.nasa.gov/dataset/meteorite-landings
2. Data.gov, *Meteorite Landings*. https://catalog.data.gov/dataset/meteorite-landings
3. SciPy documentation, `scipy.stats.ttest_ind`, `pearsonr`, and `spearmanr`. https://docs.scipy.org/doc/scipy/
4. pandas documentation. https://pandas.pydata.org/docs/
5. statsmodels documentation, generalized linear models and count models. https://www.statsmodels.org/stable/glm.html
6. Matplotlib documentation. https://matplotlib.org/stable/
7. Seaborn documentation. https://seaborn.pydata.org/
