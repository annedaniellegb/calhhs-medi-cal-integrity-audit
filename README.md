# calhhs-medi-cal-integrity-audit
a governance-first, postgresql based audit schema designed to flag potential **medi-cal fraud, waste, and abuse (fwa)** billing anomalies while enforcing **calhhs data de-identification guidelines** and forensic- grade data provenance 
# scope and alignment
**target alignment:** san diego county hhsa / 
hhs- oig program integrity and oversight workflows 
**governance standards:** references california health and human services (calhhs) 'chhsdata' dataplaybook & de-identification guidelines, plus hipaa safe harbor principles
**architecture:** cloud-warehouse-ready relational schema (**postgresql**, compatible with **snowflake** and **bigquery**)
bigquery**)
## key audit checks included
**duplicate claim detection:** flags identical beneficiary, provider, service date, and procedure code entries
**unbundling & upcoding flags:** identifies anomalous billing frequencies and high-severity cpt/hcpcs code clusters
**chain-of-custody audit log:** tracks immutable ingestion timestamps, source dataset versions, and reviewer sign-offs
