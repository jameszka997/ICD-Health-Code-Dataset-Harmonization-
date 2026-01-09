# ICD-Health-Code-Dataset-Harmonization-

## Project Description
The project involved comparing research dataset of `International Classification of Diseases` codes or ICD-8/9/10 codes used internationally and within Sweden, that were used historically, for a dataset of primarily X-chromosome related autoimmune diseases at the Nestor Lab, Linköping University.

*This project documents the data processing steps, analytical workflows, and descriptive characteristics of the dataset, along with exploratory findings. It is not intended to present definitive scientific or clinical conclusions. The underlying interpretive work and final conclusions were generated at a research laboratory with which I am no longer affiliated, and I do not have access to or share that original work here, in order to respect institutional ownership and confidentiality.*

## Workflow
The project involved researching and compiling the resources for the ICD-8/9/10 code databases and lists for the Internationally used codes and systems used in Sweden. 
*for supplemental information about ICD codes, see at the bottom of the page*

The project involved identifying resources for each database, compiling them all together in one larger database, and constructing a database that showcases which codes are present, different or absent in the internati

The dataset consisted of roughly ~200 entries from ICD-8/9/10 codes used within Sweden, thus the primary goal was to find the corresponding codes and classification of diseases within the International ICD systems. 
Once the databases were compiled, and the corresponding entries were found for everyone of them, any discrepancies were identified so it could be accounted for.

The project relied primarily on Microsoft Excel functions and workflows, as well as publicly available databases by the Swedish Health Ministry and WHO.

Tools utilized included pivot tables, XLOOKUP(), inserting appropriate macros and hyperlinks to ICD excel datasets within the database to ensure data traceability and double-checking in case it is necessary.


## Results
This cross-referenced database found that some codes had markedly different coding formats utilized to designate the same diseases, or same designation may not have included further subcategorization that would have given more accurate information about the stage or details of diagnosis.

Some instances occurred where there was no code which was found within the Swedish dataset that was corresponding to any entry within the International ICD codes.

Based on the experience and observations during database comparison and harmonization, most issues have occurred with ICD-8 codes, this was attributed to ICD-8 codes not being as harmonized going back that far between countries, compared to the international harmonization that is present today with more recent iterations of ICD codes.





## Supplemental information about ICD codes

Explanation of ICD-10 code, as example:
![S-1024x538](https://github.com/user-attachments/assets/6038d580-4902-41da-8615-18f589ee5ce5)



---

Timeframes for the use of ICD-8/9/10 disease classification systems

|ICD revision |	Sweden – main use in national inpatient/patient registers	| International / WHO “in effect” and typical use |	
|--|--|--|
|ICD‑8	|Sweden used ICD‑8 for inpatient diagnoses from 1969 to 1986 (with 1968 as a transition year where ICD‑7 and ICD‑8 overlapped).​|	WHO 8th revision came into effect on 1 Jan 1968, following adoption in 1966; many countries began using ICD‑8 around 1968 for mortality and morbidity statistics.​	|
|ICD‑9	|Sweden used ICD‑9 for inpatient diagnoses from 1987 to 1996 in the National Inpatient/Patient Register.​ |	WHO 9th revision came into effect on 1 Jan 1979 after adoption in 1976.​ Many countries used ICD‑9 (or adaptations like ICD‑9‑CM) for mortality and morbidity from around 1979 through the 1990s or 2000s, depending on when they switched to ICD‑10.​ |
|ICD‑10	| Sweden introduced ICD‑10‑SE for national registers from diagnosis year 1997; the county of Skåne continued ICD‑9 in 1997 and switched to ICD‑10‑SE in 1998.​ ICD‑10‑SE has remained mandatory for reporting to Socialstyrelsen’s health data registers, with updates such as KSH97 and later revisions. |​	WHO 10th revision was adopted in 1990 and came into effect in Member States on 1 Jan 1993.​ Countries implemented ICD‑10 over a wide range of years (mid‑1990s through 2010s), often first for mortality statistics, then for morbidity and reimbursement.​ |
