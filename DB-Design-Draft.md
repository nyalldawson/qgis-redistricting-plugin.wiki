
## meshblocks 

Contains mesh block boundaries and various statistics and properties of these mesh blocks. This is a spatial table, containing MultiPolygon features in EPSG:2193.


| Column name   | Type          |  Descriptive name | Valid Values | Index | Description
| ------------- | ------------- | ----------------- | ------------ | ----- | ----------
| meshblock_id     | string(20)    | Mesh Block Code   |              | PK    | Unique mesh block ID, e.g. MB 0847800
| geometry      | geometry(MultiPolygon, 2193)  | Mesh Block boundary |  | Spatial | 
| prev_general_code | int | Previous General Electorate code |  | | Previous General Electorate at last election
| prev_maori_code | int | Previous Maori Electorate code |  | | Previous Maori Electorate at last election
| estimated_pop_general | int | Offline general population | | | Offline rough general population of mesh block
| estimated_pop_maori | int | Offline Maori population | | | Offline rough Maori population of mesh block
| offshore | boolean |  | T/F | | True if mesh block is an offshore mesh block
| current_general_code | int | General Electorate Code | | | Currently assigned General Electorate
| current_maori_code | int | Maori Electorate Code | | | Currently assigned Maori Electorate


## electorates

Contains available General and Maori electorates. This is a spatial table, containing MultiPolygon features in EPSG:2193. Geometries are built from dissolved mesh block boundaries.

| Column name   | Type          |  Descriptive name | Valid Values | Index | Description
| ------------- | ------------- | ----------------- | ------------ | ----- | ----------
| district_id     | int    | District ID   |              | PK    | Unique district ID
| geometry      | geometry(MultiPolygon, 2193)  | Electorate boundary |  | Spatial | Current dissolved boundary of assigned mesh blocks
| type | string(1) | Electorate type | G/M  | Y | Contains 'G' for General electorates, 'M' for Maori electorates
| code | string(4) | Electorate code |  | | Code for electorate, e.g. '0302'
| name | string(50) | Electorate name |  | | Name of electorate
| quota | int | Population quota | | | Target population for electorate
| estimated_pop | int | Estimated population | | | Estimated (offline) population based on rough mesh block populations
| stats_nz_pop | int | Statistics NZ population | | | Population obtained from Statistics NZ API, or NULL if not available
| stats_nz_pop_20 | int | Projected population 2020 | | | Projected population as of 2020 obtained from Statistics NZ API, or NULL if not available
| stats_nz_pop_23 | int | Projected population 2023 | | | Projected population obtained as of 2023 from Statistics NZ API, or NULL if not available
| invalid | boolean |  | T/F | | True if electorate has failed validation tests
| invalid_reason | string(200) |  | | | String describing why electorate failed validation


## meshblock_archive

Contains archived mesh block boundaries. This is a spatial table, containing MultiPolygon features in EPSG:2193. It is used to store outdated mesh block boundaries after users import a new master mesh block boundary file into the database.

| Column name   | Type          |  Descriptive name | Valid Values | Index | Description
| ------------- | ------------- | ----------------- | ------------ | ----- | ----------
| meshblock_archive_id     | int    | Mesh Block archive ID   |              | PK    | 
| meshblock_id     | string(20)    | Mesh Block Code   |              |     | Unique mesh block ID, e.g. MB 0847800
| version     | string(50)    | Version code   |              |     | Meshblock version ID. This is equal for all meshblocks from the same version of the meshblock table
| geometry      | geometry(MultiPolygon, 2193)  | Mesh Block boundary |  |  | Boundary of mesh block stored as it was when the version of the mesh block table was archived



