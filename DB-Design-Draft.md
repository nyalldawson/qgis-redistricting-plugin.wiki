
## meshblocks 

Contains mesh block boundaries and various statistics and properties of these mesh blocks. This is a spatial table, containing MultiPolygon features in EPSG:2193.


| Column name   | Type          |  Descriptive name | Valid Values | Index | Description
| ------------- | ------------- | ----------------- | ------------ | ----- | ----------
| meshblock     | string(20)    | Mesh Block Code   |              | PK    | Unique mesh block ID, e.g. MB 0847800
| geometry      | geometry(MultiPolygon, 2193)  | Mesh Block boundary |  | Spatial | 
| prev_general_code | int | Previous General Electorate code |  | | Previous General Electorate at last election
| prev_maori_code | int | Previous Maori Electorate code |  | | Previous Maori Electorate at last election
| estimated_pop_general | int | Offline general population | | | Offline rough general population of mesh block
| estimated_pop_maori | int | Offline Maori population | | | Offline rough Maori population of mesh block
| offshore | boolean |  | T/F | | True if mesh block is an offshore mesh block
| current_general_code | int | General Electorate Code | | | Currently assigned General Electorate
| current_maori_code | int | Maori Electorate Code | | | Currently assigned Maori Electorate


## meshblocks 

Contains mesh block boundaries and various statistics and properties of these mesh blocks. This is a spatial table, containing MultiPolygon features in EPSG:2193.


| Column name   | Type          |  Descriptive name | Valid Values | Index | Description
| ------------- | ------------- | ----------------- | ------------ | ----- | ----------
| meshblock     | string(20)    | Mesh Block Code   |              | PK    | Unique mesh block ID, e.g. MB 0847800
| geometry      | geometry(MultiPolygon, 2193)  | Mesh Block boundary |  | Spatial | 
| prev_general_code | int | Previous General Electorate code |  | | Previous General Electorate at last election
| prev_maori_code | int | Previous Maori Electorate code |  | | Previous Maori Electorate at last election
| estimated_pop_general | int | Offline general population | | | Offline rough general population of mesh block
| estimated_pop_maori | int | Offline Maori population | | | Offline rough Maori population of mesh block
| offshore | boolean |  | T/F | | True if mesh block is an offshore mesh block
| current_general_code | int | General Electorate Code | | | Currently assigned General Electorate
| current_maori_code | int | Maori Electorate Code | | | Currently assigned Maori Electorate