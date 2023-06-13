We host everything out of GCP `us-east4`. Relic is on us-east AWS datacenter, so we have pretty awesome latency. 

All the prices are considering datacenter `us-east4`

Firestore pricing:
- $0.099 / GB / month 
- FREE / GB read within Cloud Functions
- $0.033 / 100k reads
- $0.099 / 100k writes 

Storage pricing:
- $0.023 / GB / month 
- $0.02 / GB read within Cloud Functions 
- $0.04 / 100k reads
- $0.5 / 100k writes 

--------------------
Firestore storage https://console.cloud.google.com/appengine/quotadetails?authuser=0&project=coh3-stats-prod







