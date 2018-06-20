The page gives an overview of the functions in each R file

Files are described in the sequence of data manipulation:

**read_files.R**: import datasets including: beneficiary data, hospitalization data, ICD code table

**Case_selection.R**: ascertain AS cases from in-hospital diagnosis and surgical procedures

**Covariate_diagnostic.R**: After forming nested case-control cohort, ascertain selected covariates with information from in-hospital diagnosis

**clean_pharma.R**: import Prescription data, identifying subcohorts defined by drug use history

**covariate_pharma.R**: ascertain selected covariates with information from prescription data

**confounding_ascertainment.R**: combine information from diagnosis and prescription to ascertain confounders

**EDA_case_control.Rmd**: This provides a general reporting template for the project. The Rmarkdown files contains codes for defining exposure status,descriptive analysis of cases and controls baseline characteristics and finally fitting conditional logistic regression model.

Files for sensitivity analyses:

**AS&death.R, deces_as.R**: This files was written for two sensitivity analyses where outcome was defined as AS and death due to AS or AS and all-cause mortality.

**load_billing_data.R**: import physician (out-patient) records

**AS_bill_selection.R**:This files was written the sensitivity analysis where AS was ascertained from both in-patient and out-patient data

**Competing_risk_as.Rmd**:This provides a general reporting template for the competing risk analysis
