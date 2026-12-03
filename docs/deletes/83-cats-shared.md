# Deletion of schemas in schemas/data_catalogue/shared/

We accidentally used "shared" instead of "_shared" and this
page documents removal process. A CI job that runs on PRs will
stop this occurring again.

There are two steps. Step 2 has confirmed those schemas
highlighted in step 1 have not been used so can be deleted.

## Step 1, delete in repo and workout what needs finding

The following $id must not appear in any database with data
validated against it.

* "/data_catalogue/i08/generic_scan/1.0.0"
* "/data_catalogue/i08-1/generic_scan/1.0.0"
* "/data_catalogue/i14/mapping_scan/2.0.0"

The above can can be worked out via the `npm run check` which
signals and `npm run build-all` which says which contains
the $id to be looked for. Like below.

### In this case.

```
git rm -r schemas/data_catalogue/shared/
rm 'schemas/data_catalogue/shared/imaging/sample_common/1.0.0.json'
rm 'schemas/data_catalogue/shared/imaging/sample_common/current.json'
rm 'schemas/data_catalogue/shared/imaging/scan_common/1.0.0.json'
rm 'schemas/data_catalogue/shared/imaging/scan_common/current.json'

# These schemas have new releases so remove old version.
rm 'schemas/data_catalogue/i08/generic_scan/1.0.0.json'
rm 'schemas/data_catalogue/i08-1/generic_scan/1.0.0.json'
rm 'schemas/data_catalogue/i14/mapping_scan/2.0.0.json
```

### Result of check
```
1) Schema Repository Structure in ./schemas/
       Schema with title data_catalogue/i08/generic_scan
         current version 1.0.0 must be equal to materialized latest version 1.0.0:
     
  2) Schema Repository Structure in ./schemas/
       Schema with title data_catalogue/i08-1/generic_scan
         current version 1.0.0 must be equal to materialized latest version 1.0.0:

  3) Schema Repository Structure in ./schemas/
       Schema with title data_catalogue/i14/mapping_scan
         current version 2.0.0 must be equal to materialized latest version 2.0.0:

```

### Result of build-all

```
[2026-11-25 15:02:49.985 +0000]: Failed dereferencing schema with $id /data_catalogue/i08/generic_scan/1.0.0 {"title":"data_catalogue/i08/generic_scan","$id":"/data_catalogue/i08/generic_scan/1.0.0","$schema":"http://json-schema.org/draft-07/schema#","description":"Generic scan on I08","type":"object","additionalProperties":false,"properties":{"scan_common":{"$ref":"/data_catalogue/shared/imaging/scan_common/1.0.0.json"},"sample_common":{"$ref":"/data_catalogue/shared/imaging/

[2026-11-25 15:02:49.985 +0000]: Failed dereferencing schema with $id /data_catalogue/i08-1/generic_scan/1.0.0 {"title":"data_catalogue/i08-1/generic_scan","$id":"/data_catalogue/i08-1/generic_scan/1.0.0","$schema":"http://json-schema.org/draft-07/schema#","description":"Generic scan on I08-1","type":"object","additionalProperties":false,"properties":{"scan_common":{"$ref":"/data_catalogue/shared/imaging/scan_common/1.0.0.json"},"sample_common":{"$ref":"/data_catalogue/shared/imaging/sample_common/1.0.0.json"}

[2026-11-25 15:02:49.985 +0000]: Failed dereferencing schema with $id /data_catalogue/i14/mapping_scan/2.0.0 {"title":"data_catalogue/i14/mapping_scan","$id":"/data_catalogue/i14/mapping_scan/2.0.0","$schema":"http://json-schema.org/draft-07/schema#","description":"Mapping scan on I14","type":"object","additionalProperties":false,"properties":{"scan_common":{"$ref":"/data_catalogue/shared/imaging/scan_common/1.0.0.json"},"sample_common":{"$ref":"/data_catalogue/shared/imaging/sample_common/1.0.0.json"},"scan_parameters":{"title":"Scan Parameters",

```
## Step 2 - find schema usage in relevant systems 

### Production

```text
count |                                                            location                                                            
-------+--------------------------------------------------------------------------------------------------------------------------------
  1419 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/main/schemas/data_catalogue/b18/energy_scan/1.0.1.json
  7901 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/main/schemas/data_catalogue/b18/energy_scan/3.0.0.json
  2600 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/main/schemas/data_catalogue/b18/energy_scan/4.0.0.json
(3 rows)

  ```

### Staging
  ```text
   count |                                                                                     location                                                                                      
-------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
     3 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/78ec113a537aed640e69cd23efb36fb740158c16/schemas/data_catalogue/b18/energy_scan/3.0.1-test-highlight.json
     6 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/BA/ulims-750-ingest-service-to-use-json-schema-mapping/schemas/data_catalogue/b18/energy_scan/1.0.1.json
     4 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/main/nexus_to_json_mappers/i07MetadataMap.1.0.json
  2954 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/main/schemas/data_catalogue/b18/energy_scan/1.0.1.json
  3579 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/main/schemas/data_catalogue/b18/energy_scan/3.0.0.json
  7966 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/main/schemas/data_catalogue/b18/energy_scan/4.0.0.json
 12997 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/main/schemas/data_catalogue/b18/energy_scan/5.0.0.json
     2 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/main/schemas/data_catalogue/i07/diamond_scan/1.0.0.json
   320 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/main/schemas/data_catalogue/i14/dummy_scan/0.0.1.json
   128 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/main/schemas/data_catalogue/i14/mapping_scan/1.0.0.json
     2 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/refs/heads/jmbw/chart-data-example/schemas/data_catalogue/b18/alignment_scan/1.0.1-chart-test.1.json
     6 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/refs/heads/jmbw/chart-data-example/schemas/data_catalogue/b18/alignment_scan/1.0.1-chart-test.2.json
     1 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/refs/heads/jmbw/chart-data-example/schemas/data_catalogue/b18/alignment_scan/1.0.1-chart-test.3.json
     5 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/refs/heads/jmbw/display-and-chart/schemas/data_catalogue/b18/energy_scan/4.0.0.json
     2 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/refs/heads/ks/b18-schemas/schemas/data_catalogue/b18/alignment_scan/1.0.0.json
     2 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/refs/heads/ks/b18-schemas/schemas/data_catalogue/b18/energy_scan/1.0.0.json
     2 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/refs/heads/main/schemas/data_catalogue/b18/alignment_scan/1.0.0.json
     4 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/refs/heads/main/schemas/data_catalogue/b18/energy_scan/1.0.0.json
   156 | https://raw.githubusercontent.com/DiamondLightSource/ulims-json-schemas/refs/heads/main/schemas/examples/basic/1.0.0.json
(19 rows)

  ```