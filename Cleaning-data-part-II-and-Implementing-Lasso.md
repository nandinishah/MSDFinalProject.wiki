# Cleaning data part II - Old + New steps

### Countries top6: 
Added Thailand, removed USA. 
Final list --- "Iraq","Pakistan","Afghanistan","India","Philippines","Thailand".

### Cleaning columns:
Removed rows with >n/2 NAs.

Removed columns with text.

Removed additional columns using domain knowledge - "eventid","provstate","city","latitude","longitude","specificity","location","summary","targsubtype1","motive","weapdetail","propcomment","scite1","scite2","dbsource","target1","corp1","nkillter","nkillus","nwoundus","nwoundte".

Removed INT columns with NA (-9) data.

Vectorized column "gname" and replaced with "gname.index"

Workaround for columns with NAs: Refer "NAVector" for status of NAs

1. column "natlty": assumed country of incidence

2. asdfkjhsdklfnsd 




