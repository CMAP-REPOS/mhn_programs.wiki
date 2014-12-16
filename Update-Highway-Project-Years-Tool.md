This tool updates the completion years of projects to be included in Conformity analyses. The final completion year file is received from the TIP division after all project changes have been processed.

Parameters (pre-requisites for running this script):

1. A CSV file containing TIPIDs & completion years of codable Conformed projects (default: import/year.csv)
2. A CSV file containing TIPIDs & completion years of codable Required Exempt Tested projects (default: import/required.csv)
3. A CSV file containing TIPIDs of Conformed or Required Exempt Tested projects deemed uncodable (default: import/no_code.csv)
4. A current version of the [Master Rail Network (MRN)](https://github.com/CMAP-REPOS/mrn_programs) geodatabase

Output files, if errors encountered:

1. output/early_transit_scenarios.csv: projects whose completion years in year.csv or required.csv are later than one or more of the scenarios specified in the MHN **bus_future**, MRN **future** or MRN **people_mover** tables.
2. output/in_year_not_mhn.txt: projects listed in year.csv or required.csv (excluding those in no_code.csv) that are either not coded in the **hwyproj** feature class or do not have a valid completion year
3. output/in_mhn_not_year.txt: projects coded in the **hwyproj** feature class with valid completion years that are not listed in year.csv or required.csv

Finalizing the completion years is usually an iterative process.
