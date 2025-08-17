GENERAL INFORMATION
Title of Dataset: Insect flower visitors at Northeast solar facilities: evaluating forest and local characteristics 
- Date of data collections: field season one is from 2023-06 to 2023-09 and field season two is from 2024-05 to 2024-08.
- Geographic location of data collection: Massachusetts and New York
- Funding source that supported the collection of the data: United States Department of Energy 
Author/Principal Investigator Information
	Name: Laura Figueroa
	ORCID: https://orcid.org/0000-0003-0655-8278 
	Institution: University of Massachusetts Amherst (assistant professor)
	Email: llf44@umass.edu

Author/Co-investigator Information
	Name: Grace Shiffrin 
	ORCID: https://orcid.org/0009-0000-4881-4589 
	Institution: University of Massachusetts Amherst (graduate student at time of research)
	Email: gmshiffrin@ gmail.com or gshiffrin@umass.edu

DATA & FILE OVERVIEW
File List: <list all files (or folders, as appropriate for dataset organization) contained in the dataset, with a brief description>
- "Diff_btwn_datasets.csv": Total number of observations per year and survey type
- "Flower_origin.csv": Proportion of flower taxa documented to each of the 3 origins
- "Flower_taxa.csv": Proportion of flower taxa documented to either genus or species
- "Flowers_all.csv": Long and wide list of all flowers documented in this study with their quadrat/transect and taxonomic info
- "Fvh_QFS1.csv": Tallest vegetation height per quadrat in 2023
- "Fvh_QFS2.csv": Tallest vegetation height per quadrat in 2024
- "Insect_order_count.csv": Number of observations for each insect order in the study
- "Insect_all.csv":  Long list of all insects documented in this study with their quadrat/transect
- "Interaction_long.csv":  Long list of all flowers and the insects observed touching them in this study with the flowers associated origin info
- "ModelQ_flwdf.csv": Data frame that has all the data for each factor that was run in the quadrat flower models
- "ModelT_flwdf.csv": Data frame that has all the data for each factor that was run in the transect flower models
- "ModelQ_inswdf.csv": Data frame that has all the data for each factor that was run in the quadrat insect models
- "ModelT_insdf.csv": Data frame that has all the data for each factor that was run in the transect insect models
- "Origin_per_flw_ins3.csv": Proportion and count of each flower and insect taxonomic categories in this study
- "Seedmix_fig5df.csv": Data frame that was created to illustrate the seed mix establishment results and was used to make figure 5A
- "SEMdf.csv": table that was created to use in the SEM and has all the five variables that were run in that analysis
- "Site_level_results.csv": table that has all the site level results including total insects observed per site, the richness calculations per site and the proportion of native plant taxa
- "Tot_Ivis_per_flw.csv": Long data frame that has a row per plant taxa and describes the total number of insect visits and the proportion of the total visits per plant in the study

Relationship between files, if important: 
- All csv's in this folder were created in R, in the file titled GS_analysis, these tables were created when the file was run and they were saved in this folder.
- The purpose of this folder is to be a place holder so I can call these data frames back into the file later, THUS these csv's are not fully cleaned or polished products and these tables do not stand own their own and to understand them they must be contextualized!!!!!!!!!!!!!!!!!
 These tables are all from the analysis of the data and are original to this research

METHODOLOGICAL INFORMATION
Description of methods used for collection/generation of data: 
- all field data was collected following systematic quadrat and transect surveys
- see publication to read the details of the full methodology 
Methods for processing the data: 
- All data was manipulated, reformatted, calculated and analyzed in R
