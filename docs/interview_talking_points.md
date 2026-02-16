# Interview Talking Points - Singapore Auto GLM Ratemaking

## Question 1: Why is GLM appropriate for insurance ratemaking?

**Concise Answer (2-3 sentences):**

"GLMs are the industry standard for insurance ratemaking because they naturally handle non-normal response distributions like claim counts (Poisson/Negative Binomial) and incorporate exposure through offset terms. The log-link function ensures predicted frequencies are always positive and allows for multiplicative rating factors, which aligns with how actuaries think about risk relativities. Additionally, GLMs provide interpretable coefficients with statistical significance testing, making them defensible to regulators and stakeholders."

**Extended Answer (if prompted):**

GLMs offer several key advantages for ratemaking:

1. **Distributional Flexibility:** Claim counts follow Poisson or Negative Binomial distributions, not normal distributions. GLMs accommodate this through the exponential family framework.

2. **Natural Offset Handling:** Insurance policies have varying exposure (e.g., 0.5 years vs 1.0 years). The offset term log(exposure) properly adjusts for this, estimating frequency per unit exposure rather than raw counts.

3. **Multiplicative Structure:** The log-link means that coefficient effects are multiplicative (exp(β)), which matches actuarial intuition. For example, "drivers aged 25-30 have 1.2× the baseline frequency."

4. **Interpretability:** Coefficients represent the percentage change in expected frequency, making results easy to communicate to non-technical stakeholders and regulators.

5. **Statistical Rigor:** GLMs provide hypothesis tests, confidence intervals, and goodness-of-fit metrics for model validation and regulatory defense.

In my project, I used Poisson initially but detected overdispersion (variance > mean), so I switched to Negative Binomial which better captured the excess variability in the data.

---

## Question 2: Why does exposure as offset matter?

**Concise Answer (2-3 sentences):**

"Using exposure as an offset is critical because policies have different time periods at risk - some for 6 months, others for a full year. Without the offset, the model would incorrectly predict that longer-exposed policies have more claims simply due to time, not risk characteristics. The offset shifts the model from predicting claim counts to predicting claim frequency (claims per unit exposure), which is the actuarially relevant quantity for pricing."

**Extended Answer (if prompted):**

The offset methodology solves a fundamental problem in insurance data:

**The Problem:**
- Policy A: 0.5 years exposure, 0 claims
- Policy B: 1.0 years exposure, 1 claim
- Naively, Policy B looks riskier, but they might have identical risk profiles - Policy B just had more time to generate claims.

**The Solution:**
Instead of modeling: `E[Claims] = f(risk factors)`

We model: `E[Claims] = Exposure × f(risk factors)`

Which becomes: `log(E[Claims]) = log(Exposure) + Xβ`

**Why This Matters:**

1. **Fair Comparison:** Policies with different exposure are now comparable on a frequency (claims/year) basis

2. **Correct Predictions:** When pricing a new policy, we multiply the predicted frequency by the policy's actual exposure period

3. **Actuarial Soundness:** Frequency is the natural unit for ratemaking - we price on "claims per year," not "total claims"

4. **Coefficient Interpretation:** With proper offset, coefficients represent the effect on frequency, independent of exposure

In my analysis, every policy had varying exposure (ranging from X.XX to X.XX years). Using log(Exp_weights) as the offset ensured my model estimated true frequency relativities, not exposure artifacts.

**Common Mistake to Avoid:**
Never include exposure as a regular predictor - it must be an offset with coefficient fixed at 1.0. Otherwise, the model might learn incorrect relationships.

---

## Question 3: How did you handle overdispersion?

**Concise Answer (2-3 sentences):**

"I first fit a Poisson GLM, then calculated the dispersion parameter (Pearson χ²/degrees of freedom), which was X.XX - well above 1.0, indicating overdispersion. This means the variance in claim counts exceeded what Poisson assumes (variance = mean). I addressed this by fitting a Negative Binomial GLM, which adds a dispersion parameter to accommodate extra variance, and confirmed it was superior via AIC/BIC comparison and improved residual diagnostics."

**Extended Answer (if prompted):**

**Detection:**
The Poisson distribution assumes variance equals mean (equidispersion). Real insurance data often shows overdispersion where variance > mean due to:
- Unobserved heterogeneity (risk factors not in the model)
- Correlation within groups
- Natural clustering in claims

I tested for this using:
```
Dispersion = Pearson χ² / df_resid = X.XX / XXXX = X.XX
```

A dispersion parameter >1.5 is strong evidence of overdispersion requiring action.

**Why Overdispersion Matters:**
1. **Underestimated Standard Errors:** Poisson with overdispersion produces confidence intervals that are too narrow
2. **Invalid Hypothesis Tests:** P-values are overly optimistic
3. **Poor Predictions:** Model doesn't capture true variability

**My Solution:**
I fit a Negative Binomial GLM, which:
- Adds a dispersion parameter (α) to the Poisson distribution
- Allows variance = mean + α×mean²
- Provides more honest standard errors and better fit

**Model Comparison Results:**
| Metric | Poisson | Negative Binomial |
|--------|---------|-------------------|
| AIC | XXXX | XXXX (better) |
| BIC | XXXX | XXXX (better) |
| Dispersion | X.XX | ~1.0 (corrected) |

The Negative Binomial model was decisively better and became my final model.

**Alternative Approaches Considered:**
- Quasi-Poisson: Adjusts standard errors but doesn't change likelihood
- Zero-Inflated Models: If excess zeros were the issue (they weren't)
- GLM with robust standard errors: Simpler but less efficient

---

## Question 4: What were your key findings and business recommendations?

**Concise Answer (2-3 sentences):**

"The analysis revealed significant risk variation across rating factors: driver age showed a X.XX-fold range in relativities, NCD had a strong negative correlation with frequency, and vehicle age categories demonstrated clear patterns. I recommended implementing the derived class relativities with credibility weighting for low-exposure cells, phasing in large rate changes to minimize policyholder disruption, and adding severity modeling once claim payment data becomes available for complete pure premium calculations."

**Extended Answer (business-focused):**

**Key Findings:**

1. **Driver Age Impact:**
   - Age categories X-X showed highest frequency (X.XX× baseline)
   - Age categories X-X showed lowest frequency (X.XX× baseline)
   - Indicates need for age-based pricing differentiation

2. **NCD Effectiveness:**
   - Each NCD level reduces frequency by X%
   - Validates current discount structure
   - Tool for both pricing and retention

3. **Vehicle Age Patterns:**
   - [Describe pattern found in your analysis]
   - Suggests risk increases/decreases with vehicle age

4. **Model Performance:**
   - Strong out-of-sample correlation (r=0.XX)
   - Good calibration across risk deciles
   - Defensible to regulators

**Business Recommendations:**

**Immediate Actions (0-3 months):**
1. **Implement Indicated Rates:** Use derived relativities, but consider competitive positioning
2. **Credibility Adjustment:** Apply Bühlmann credibility to cells with <50 exposure units
3. **Rate Filing Prep:** Document methodology for regulatory submission
4. **Competitive Analysis:** Compare indicated rates to market to identify opportunities

**Data Improvements:**
1. **Severity Data:** Obtain claim payment amounts to calculate pure premium (frequency × severity)
2. **Additional Variables:** Explore geographic, vehicle make/model, usage patterns
3. **Data Quality:** Validate exposure calculations and claim coding

**Monitoring Plan:**
1. **Quarterly Reviews:** Actual vs expected frequency by rating cell
2. **Loss Ratio Tracking:** Monitor profitability by segment
3. **Annual Refresh:** Refit model with updated data

**Risk Considerations:**
- Anti-selection in high-risk, high-price segments
- Regulatory constraints on certain factors (e.g., gender in some jurisdictions)
- Competitive response to rate changes

---

## Question 5: How would you explain this to a non-technical stakeholder?

**Answer:**

"Think of insurance pricing like cooking with a recipe. We want to charge each customer a fair price based on their specific risk ingredients.

**The Old Way:**
One size fits all - everyone pays the same, regardless of their individual risk.

**The GLM Approach:**
1. **Gather data:** Look at historical claims to see which factors matter (age, vehicle type, claims history)
2. **Build the recipe:** Create a statistical model that learns how each factor affects claim risk
3. **Calculate the price:** For each customer, combine their specific factors to predict their claim frequency

**Example:**
- Base frequency: 5 claims per 100 customers per year
- Age 20-25: 1.5× higher risk → 7.5 claims per 100
- Good claims history (high NCD): 0.8× lower risk → 6 claims per 100
- Final rate reflects this combined risk

**Why This Matters:**
- **Fairness:** Low-risk customers pay less, high-risk pay more
- **Profitability:** We're not underpricing risky segments
- **Competitiveness:** We can offer better rates to lower-risk customers

**What I Delivered:**
- A pricing table showing exactly what to charge different customer types
- Confidence that these prices are based on data, not guesswork
- Documentation that regulators will accept

It's like moving from eyeballing recipes to using precise measurements - more accurate, more defensible, and more profitable."

---

## Question 6: What challenges did you encounter and how did you overcome them?

**Answer:**

**Challenge 1: Overdispersion**
- **Problem:** Initial Poisson model showed variance much greater than mean
- **Impact:** Standard errors were underestimated, leading to overly confident predictions
- **Solution:** Tested dispersion formally (φ=X.XX), fit Negative Binomial alternative, validated via AIC/BIC
- **Result:** More honest uncertainty quantification and better model fit

**Challenge 2: Sparse Cells**
- **Problem:** Some age/vehicle combinations had very few policies (<10 exposure units)
- **Impact:** Unreliable relativity estimates with wide confidence intervals
- **Solution:** Flagged low-credibility cells, recommended Bühlmann credibility weighting
- **Result:** More stable estimates that blend cell-specific data with overall portfolio

**Challenge 3: Absence of Severity Data**
- **Problem:** Dataset lacked individual claim payment amounts
- **Impact:** Could only model frequency, not complete pure premium
- **Solution:** Clearly documented the limitation and provided exact code for severity extension
- **Result:** Transparent communication of model scope and future enhancement path

**Challenge 4: Model Interpretability vs Predictive Power**
- **Trade-off:** Could have used machine learning for marginal accuracy gains
- **Decision:** Stuck with GLM for interpretability and regulatory defensibility
- **Rationale:** In insurance, explainability matters - need to justify rates to regulators and customers
- **Result:** Slightly simpler model that stakeholders can understand and defend

---

## Question 7: How does this demonstrate your value as an actuarial data scientist?

**Answer:**

This project showcases the intersection of three critical skill sets:

**1. Actuarial Expertise:**
- Understanding of ratemaking principles (exposure weighting, relativities, pure premium)
- Knowledge of insurance-specific distributions (Poisson, Negative Binomial)
- Awareness of regulatory and business constraints

**2. Statistical/Data Science Skills:**
- Proper GLM specification and validation
- Hypothesis testing and model diagnostics
- Train-test methodology and out-of-sample validation
- Handling of overdispersion and distributional assumptions

**3. Business Communication:**
- Translating technical results into actionable recommendations
- Creating clear visualizations for stakeholder communication
- Documenting methodology for regulatory review
- Balancing statistical optimality with practical constraints

**Unique Value Proposition:**
Many data scientists can build predictive models, and many actuaries understand insurance pricing, but fewer professionals can bridge both worlds effectively. This project demonstrates:
- Technical rigor that passes actuarial standards
- Coding ability to implement and automate analysis
- Business acumen to translate findings into pricing strategy
- Communication skills to make complex methods accessible

**Concrete Example:**
Rather than just reporting "NCD is significant (p<0.001)," I translated this to "Customers with high NCD have 30% lower frequency, validating our discount structure and suggesting NCD can be used strategically for retention of low-risk customers."

That's the value I bring: technically sound analysis delivered in actionable business language.

---

## Quick Reference: Key Numbers to Remember

- Dataset: **7,483 policies**
- Model type: **Negative Binomial GLM** (selected over Poisson)
- Dispersion: **φ = X.XX** (insert from analysis)
- Relativity range: **X.XX to X.XX** (X.XX-fold variation)
- Test correlation: **r = 0.XX**
- ΔAIC: **XX points** (NB improvement over Poisson)
- Rating factors: **5** (AgeCat, VAgeCat, NCD, Female, VehicleType)
- Figures generated: **8+** publication-quality plots
- Code: **~800 lines** across notebook cells
