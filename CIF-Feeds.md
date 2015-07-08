CIF has the ability to generate Threat Intelligence "feeds" from the it's database of ingested and normalized threats. Minimum characteristics of a CIF feed are:

1. Filtered by observable type (IPv4, FQDN, URL, IPv6, EMAIL)
1. De-duplicated or aggregated by observable
1. Some whitelisting data-sets applied

Even with those minimum characteristics we would expect that people would apply additional filters like confidence (-c), type (--tags) and time period (--last-day, --firsttime).  




