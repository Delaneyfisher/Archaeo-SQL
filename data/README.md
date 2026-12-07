# Example Data

**No raw data is stored in this repository.** The archives belong to their providers and have their own terms of use. To follow along with the example and tutorials, download them yourself, and keep the originals untouched.

## Where to get the three datasets

| Dataset | Where | Citation and licence |
|---|---|---|
| Silchester pre-conquest (Insula IX, Period 0) | Archaeology Data Service (ADS), https://doi.org/10.5284/1046734 | University of Reading (2018) Late Iron Age Calleva: The Pre-Conquest Occupation at Silchester Insula IX [data-set]. |
| Silchester Roman Period (Insula IX, Period 1) | Archaology Data Service (ADS), https://doi.org/10.5284/1076947 | John R. L. Allen, Rowena Banerjea, Catherine Barnett, Edward Besly, Joanna Bird, Kate Clark, Andre Colonese, Samantha R. Cook, H. E. M. Cool, Oliver Craig, Nina Crummy, Emma Durham, Delphine Frémondeau, Claire Ingrem, Mary Lewis, Lisa Lodwick, Alexandre Lucquin, Sara Machin, Gundula Müldner, Matt Phelps, Mark Robinson, Jane Timby (2020) Silchester Insula IX: The Claudio-Neronian Occupation of the Iron Age Oppidum [data-set]. |
| Stanwick, North Yorkshire (Site 9 pottery and animal bone) | Archaology Data Service (ADS), https://doi.org/10.5284/1036100 | Colin Haselgrove (2016) Cartimandua's Capital? The late Iron Age royal site at Stanwick, North Yorkshire, fieldwork and analysis 1981-2011. Digital Appendices [data-set]. York: Archaeology Data Service [distributor] |

## Which data to include

We did not utilize every table from each dataset in our examples. Some tables were clearly not suited to our research question or to cross-site querying and were excluded from our trial runs. The following table lists every table we included from each site's dataset. We recommend using our specified tables if you are following the example tutorials. 

| Site | Tables | Total number |
|---|---|---|
| Silchester pre-conquest (Insula IX, Period 0) | Bird Arrentine Stamps, Cool Blown vessel glass, Crummy Dress Accessories, Timby D443 Hall 2, Timby D578 track, Timby D581 postholes, Timby D585 enclosure 1, Timby Pit Group 10, Crummy Small Finds: Ditch 11631, Crummy Small Finds: Enclosure, Crummy Small Finds: Pit Groups, Crummy Small Finds: Post hole, Crummy Small Finds: Structures 9 and 10, Crummy Small Finds: Trackways, Crummy Small Finds: Wells, Durham Querns: sheet 1, Durham Querns: types, Haselgrove IA Coins: sheet 1, Haselgrove IA Coins: sheet 2, Haselgrove IA Coins: sheet 3, Timby D586 D591 pit groups 11 and 12: sheet 1, Timby D586 D591 pit groups 11 and 12: sheet 2,Timby Pit Group 11: sheet 1, Timby Pit Group 11: sheet 2, Timby Pit Group 11: sheet 3, Timby Pit Group 12: sheet 1, Timby Pit Group 12: sheet 2, Timby Pit Group 12: sheet 3, Timby Pit Group 12: sheet 4, Timby Pit Group 12: sheet 5, Timby Pit Group 13: sheet 1, Timby Pit Group 13: sheet 2, Timby Pit Group 13: sheet 3, Timby Pit Group 13: sheet 4, Timby Pit Group 13: sheet 5, Timby Pit Group 14: sheet 1, Timby Pit Group 14: sheet 2, Timby Pit Group 14: sheet 3, Timby Pit Group 1: sheet 1, Timby Pit Group 1: sheet 2, Timby Pit Group 1: sheet 3, Timby Pit Group 1: sheet 4, Timby Pit Group 2: sheet 1, Timby Pit Group 2: sheet 2, Timby Pit Group 2: sheet 3, Timby Pit Group 2: sheet 4, Timby Pit Group 2: sheet 5, Timby Pit Group 2: sheet 6, Timby Pit Group 3: sheet 1, Timby Pit Group 3: sheet 2, Timby Pit Group 3: sheet 3,  Timby Pit Group 3: sheet 4, Timby Pit Group 4: sheet 1, Timby Pit Group 4: sheet 2, Timby Pit Group 4: sheet 3, Timby Pit Group 4: sheet 4, Timby Pit Group 5: sheet 1, Timby Pit Group 5: sheet 2, Timby Pit Group 5: sheet 3, Timby Pit Group 5: sheet 4, Timby Pit Group 6: sheet 1, Timby Pit Group 6: sheet 2, Timby Pit Group 6: sheet 3, Timby Pit Group 6: sheet 4, Timby Pit Group 6: sheet 5, Timby Pit Group 7: sheet 1, Timby Pit Group 7: sheet 2, Timby Pit Group 7: sheet 3, Timby Pit Group 7: sheet 4, Timby Pit Group 7: sheet 5, Timby Pit Group 8: sheet 1, Timby Pit Group 8: sheet 2, Timby Pit Group 8: sheet 3, Timby Pit Group 8: sheet 4, Timby Pit Group 9: sheet 1, Timby Pit Group 9: sheet 2, Timby Pit Group 9: sheet 3, Timby Pit Group 9: sheet 4, Timby Well 10421: sheet 1, Timby Well 10421: sheet 2, Timby Well 10421: sheet 3, Timby Well 8328: sheet 1, Timby Well 8328: sheet 2, Timby Well 8328: sheet 3 | 85 tables |
| Silchester Roman Period (Insula IX, Period 1) | Table 2, 4, 6, 7, 9-11, 16, 17, 28, 30, 32, 33, 77-84, 103 | 23 tables|
| Stanwick, North Yorkshire (Site 9 pottery and animal bone) | Stanwick_NYorks_Appendix2b_Site9_Pottery_data-BRQ, Stanwick_NYorks_Appendix2b_Site9_Pottery_data-KEY, Stanwick_NYorks_Appendix2b_Site9_Pottery_data-MPM, Stanwick_NYorks_Appendix2b_Site9_Pottery_data-pottery_data, Stanwick_NYorks_Appendix4_Site9_Animal_bone-butchery, Stanwick_NYorks_Appendix4_Site9_Animal_bone-key, Stanwick_NYorks_Appendix4_Site9_Animal_bone-data | 7 tables |

## How to lay out the files

The cleaning notebooks read one zip containing **one folder per dataset**. The folder name becomes part of every table name (`raw_<folder>__<table>`), so keep these names if you want to reproduce the examples exactly:

```
upload.zip
  Pre-Roman Conquest/     85 files (Silchester pre-conquest)
  Roman Period/           23 files (Silchester Roman Period)
  Stanwick/               7 files (Stanwick)
```

Each example notebook can be edited to run on your own datasets. 


