# Cleaning data part II: Old + New steps

### Countries top6: 
1) Added Thailand, removed USA. 
Final list --- "Iraq","Pakistan","Afghanistan","India","Philippines","Thailand".

### Cleaning columns:
1) Removed rows with >n/2 NAs.

2) Removed columns with text.

3) Removed additional columns using domain knowledge - "eventid","provstate","city","latitude","longitude","specificity","location","summary","targsubtype1","motive","weapdetail","propcomment","scite1","scite2","dbsource","target1","corp1","nkillter","nkillus","nwoundus","nwoundte".

4) Removed INT columns with NA (-9) data.

5) Vectorized column "gname" and replaced with "gname.index"

6) Workaround for columns with NAs: Refer "NAVector" for status of NAs

a. column "natlty": assumed country of incidence

b. asdfkjhsdklfnsd 




