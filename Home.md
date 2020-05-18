Welcome to the PredictRiskScores wiki!

## Demographic Variables 
### Age
The risk prediction equations were developed from a cohort of people aged 30 to 74 years. Additional analyses indicate that the sex-specific risk equations performed adequately in those aged 75-79 years. People aged 18-29 years or 80 years and older, are outside the range used to derive the equation, and therefore risk will be even more of an approximation. The function will calculate ages 18-29 as 30; and ages 80-110 as 79. All other age inputs are invalid and will return NA. 

### Ethnicity
The co-efficients for ethnicity apply only to the following groups: European, Maori, Pacific, Indian, and (non-Indian) Asian. To obtain a risk estimate, ensure that the ethnicity input is either labelled or encoded using one of the values listed below (see values). All other inputs are invalid and will return NA. 

### Socioeconomic Deprivation
The scale for socioeconomic deprivation is derived from the New Zealand Index of Deprivation; a small area-based measure that combines census data relating to income, home ownership, employment, qualifications, family structure, housing, access to transport and communications. The equations require NZDep to be categorised as quintiles, with 1 being the least deprived and 5 being the most deprived.

## Exclusions

### For Primary Prevention:

People who meet the following conditions are not eligible for the risk score:

**History of CVD**
* MI / IHD / PTCA / CABG / stroke / TIA / PVD in PREDICT, OR
* Any prior hospitalisation of antianginal medication (including stroke, TIA, cardiac, cerebral, and peripheral vascular procedures), OR
* Any prior hospitalisation of haemorrhagic stroke, OR
* Angina in PREDICT, OR
* Any prior hospitalisation for angina, OR
* Dispensing of at least one antianginal medication on at lease 3 occasions in the last 5 years (they dont need to be consecutive)

**Other Ethnicity**
* Ethnicity is MELAA, Other, or Not Stated

**Type 1 Diabetes**
* Type 1 diabetes recorded in primary care

**Out of Range Age**
* Aged < 30 or >74 at time of index assessment

**Poor Renal Function**
* History of renal dialysis or transplantation
*Confirmed severe CKD < 30 eGFR 

**History of Heart failure**
* Any dispensing of loop diurectics in the last 6 months, OR
* Any prior hospitalisation of heart failure, OR
* Dispensing of at least one loop diuretic on at least 3 occasions in the last 5 years (they do not need to be consecutive), OR
* Dispensing of Metolazone in the last 6 months

## Further Data Information:
<a href = "https://wiki.auckland.ac.nz/display/VIEW/VIEW-PREDICT+Primary+Care+Model">Primary care model input variables</a>