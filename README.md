# Efficient Machine Learning Pipeline for HC vs Non-HC Diagnosis (AIBL)

An R pipeline that separates **healthy controls (HC)** from participants with **mild cognitive impairment or Alzheimer's disease (Non-HC)** using baseline clinical, cognitive, genetic and laboratory data from the **AIBL Study of Ageing**.

The main question: can a **small set of clinical measures** diagnose as accurately as the full feature set, so diagnosis becomes cheaper?

## Key results

- **Random Forest with only 5 features** reached **94.1% test accuracy and AUC 0.986**, the best AUC of all models.
- All six models (full and reduced) reached **AUC > 0.96** on the held-out test set.
- Models trained on 5 selected features performed **as well as or slightly better than** models trained on all 27 features. Fewer measurements means lower diagnostic cost.
- The most informative features were consistent across methods: **CDGLOBAL** (Clinical Dementia Rating), **LIMMTOTAL** (logical memory, immediate recall) and **MMSCORE** (Mini-Mental State Examination).

| Model | Features | Test accuracy | AUC |
|---|---|---|---|
| Logistic Regression | all 27 | 0.935 | 0.979 |
| Random Forest (500 trees) | all 27 | 0.941 | 0.981 |
| SVM (RBF kernel) | all 27 | 0.935 | 0.966 |
| Logistic Regression | top 5 (LR coefficients) | **0.947** | 0.971 |
| **Random Forest** | **top 5 (Gini importance)** | 0.941 | **0.986** |
| SVM (RBF kernel) | top 5 (Gini importance) | 0.941 | 0.971 |

*Held-out stratified test set of 170 participants (20%). Models were trained with 10-fold cross-validation on the remaining 80%.*

| All features | Reduced feature sets |
|---|---|
| ![ROC full models](assets/roc_full_models.png) | ![ROC reduced models](assets/roc_reduced_models.png) |

## Pipeline

1. **Data integration:** merged 8 AIBL baseline files (demographics, medical history, APOE genotype, laboratory tests, CDR, MMSE, neuropsychological battery, diagnosis) on `RID`, `VISCODE` and `SITEID`, keeping baseline visits only. The result is 858 participants: 609 HC and 249 Non-HC.
2. **Data validation and cleaning:**
   - replaced AIBL missing-value codes (`-4`) with NA, and checked for other codes (`-1`, `999`)
   - corrected an implausible exam date (year 3013 → 2013) by checking it against a related date field
   - derived age at examination from date of birth and exam date
   - dropped identifiers and date fields
   - removed one variable with more than 35% missing values (`MH16SMOK`) and imputed the rest with the median
3. **Exploratory analysis:** class distribution, boxplots of every variable by class, age density, correlation matrix and PCA.
4. **Multicollinearity:** removed features with |r| > 0.80 (`LDELTOTAL`, `HMT3`).
5. **Modelling:** stratified 80/20 split, z-score scaling fitted on the training set only, and 10-fold cross-validation for Logistic Regression, Random Forest and an RBF SVM.
6. **Feature selection:** top 5 features by Logistic Regression coefficient importance and by Random Forest Gini importance. The models were then retrained on the reduced sets.
7. **Evaluation:** accuracy, confusion matrices, ROC curves and AUC (pROC).

| PCA of the cleaned data | Correlation matrix |
|---|---|
| ![PCA](assets/pca.png) | ![Correlation matrix](assets/correlation_matrix.png) |

## Data access

The AIBL data is **access-controlled** and is **not included** in this repository. You can request access through the [AIBL study](https://aibl.csiro.au) and the LONI Image & Data Archive. Place the eight baseline CSV files (`aibl_*_01-Jun-2018.csv`) in a folder called `Data-Set/` next to the R Markdown file.

## Run it

```r
install.packages(c("dplyr", "tidyverse", "caret", "psych", "ggplot2", "ggfortify",
                   "pROC", "corrplot", "e1071", "randomForest"))
rmarkdown::render("aibl_classification.Rmd")
```

## Tech stack

R · tidyverse (dplyr, tidyr, ggplot2) · caret · randomForest · e1071 (SVM) · pROC · corrplot · psych · ggfortify · R Markdown

## Limitations

- **Clinical scores drive the results.** CDR and MMSE are part of how dementia is clinically diagnosed, so they are naturally very predictive. A harder and more useful next step is to predict diagnosis without them, from biomarkers, genetics and blood tests only.
- The study used only AIBL baseline data from one cohort, so it may not generalise to other populations. External validation on ADNI or OASIS would be the next step.
- The class imbalance (about 2.4:1) was moderate, so no resampling was applied.

## Author

**Mojgan Khalifeh**, MSc Data Science, Ulster University. Built for COM736 Data Validation and Visualisation (2026).

## References

1. Z. Rezaie and Y. Banad, "Machine learning applications in Alzheimer's disease research," *International Journal of Data Science and Analytics*, vol. 20, pp. 3169–3203, 2024.
2. H. Alshamlan et al., "Improving Alzheimer's Disease Prediction with Different Machine Learning Approaches and Feature Selection Techniques," *Diagnostics*, vol. 14, no. 19, p. 2237, 2024.
3. Y. Dubey et al., "Efficient Explainable Models for Alzheimer's Disease Classification with Feature Selection and Data Balancing Approach Using Ensemble Learning," *Diagnostics*, vol. 14, no. 24, p. 2770, 2024.
4. Australian Imaging, Biomarkers and Lifestyle (AIBL) Study of Ageing, CSIRO and The Florey Institute of Neuroscience and Mental Health.
