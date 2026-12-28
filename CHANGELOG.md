# Changelog

CARTO Analytics Toolbox Core.

All notable commits to this project will be documented in this file.

## 2026-12-28

- fix(sf|h3): send narrow polygons in H3_POLYFILL center mode straight to native H3 (#666)
- chore(pg|deps): bump sqlparse from 0.6.0 to 0.6.1 (#667)
- ci: use GITHUB_TOKEN in the publish-release workflow (#664)

## 2026-11-23

- fix(ora): pass the wallet password in the thin-mode connect (#660)
- chore(ora|ci): use a dedicated CD secret with an admin user (#661)
- test(bq,sf|test-utils): compare floating-point results with one approx helper (#662)

## 2026-10-27

- fix(ora): grant EXECUTE on the toolbox types in GRANT_ACCESS and stop INTERNAL_DROP_FUNCTIONS dropping itself (#656)
- chore(bq): retry the remote-function rate limit error in the test helper

## 2026-09-24

- chore(sf): remove the broken h3_fromlonglat JS library entry (#647)
- chore(sf): connect lazily in the Snowflake test harness (#648)
- chore(sf): ship JavaScript source maps in the native app package (#649)
- fix(sf,pg,ora,bq): insert every replacement literally when building SQL (#650)
- fix(db): renew the Databricks token instead of minting it once per job (#652)
- chore(deps): bump sqlparse from 0.5.4 to 0.6.0 (#642, #643, #644)
- refactor: migrate gsutil to gcloud storage (#651)
- chore(ci): migrate GitHub Actions auth to WIF (#641)
- chore(sf|ci): migrate the Snowflake CD jobs to key-pair auth (#654)

## 2026-08-24

- chore(bq,sf,rs,pg,ora): pin actions/setup-node to SHA across all workflows (#628)
- chore(rs): default Redshift Lambda runtime to python3.12 (Python 3.10 EOL) (#629)
- fix(sf): pin @azure/core-paging to 1.6.2 for node 20 CI compatibility (#630)
- chore(ora): source Oracle CD secrets from GCP Secret Manager (#632)
- chore(bq|sf|rs|pg|db|ora): reliable dedicated/CI env cleanup and unified env naming (#633)
- fix(bq): install node modules before dedicated env removal (#635)
- fix(sf): unblock Snowflake CI — pin @azure/storage-common and tolerate H3_POLYFILL release drift (#636)
- chore(bq|sf|rs|pg|db|ora): unify dedicated env PR comments (#637)
- fix(rs): validate function name in gateway deploy CLI (#640)
- feat(rs|clustering): add CREATE_CLUSTERDBSCAN (#634)

## 2026-06-25

- chore(ci|pg): bump CI Python to 3.10.13 + update pg deps for compat (#618)
- chore(deps): bump redshift-connector from 2.0.884 to 2.1.14 (#615)
- chore(ci): make lint failures fail CI (#616)
- chore(bq|sf|rs|pg|db|ora|lint): bump sqlfluff to 4.2.2 and harden CI lint (#617)
- chore(sf|native_app): bump GET_MODULES_SQL_FROM_STAGE to Python 3.11 (#619)
- fix(bq|accessors,transformations): return NULL in ST_ENVELOPE and ST_CONCAVEHULL for ARRAY of NULL geographies (#620)
- feat(sf,rs,pg,db,ora|h3,quadbin): add H3/QUADBIN_POLYFILL_TABLE procedures (#621)
- fix(db|quadbin): balance single quotes in __QUADBIN_POLYFILL_GEOJSON so Databricks install parses (#622)
- docs(sf|processing): fix ST_DELAUNAYPOLYGONS reference heading (was ST_DELAUNAYLINES) (#623)
- chore(sf|deps): pin @azure/storage-blob to 12.32.0 for node 20 CI compatibility (#623)

## 2026-05-27

- chore(ora): clarify NUMBER(1) usage — not allowed in function RETURN clauses (#603)
- feat(ora|quadbin): add Quadbin spatial indexing module for Oracle (#595)
- feat(ora|h3): add H3 spatial indexing module for Oracle (#594)
- chore(ora): simplify build_modules.js, add linting + libs forward-compat, wire publish workflow (#605)
- chore(bq|sf|rs|pg|db|ora|benchmark): cross-cloud spatial-index benchmark suite (#606)
- feat(ora|test_utils): add escape_sql helper (#612)

## 2026-03-24

- fix(db): package creation from wrong folder (#575)
- fix(rs): show the right links in the created packages (#576)
- fix(rs): local redshift deployment overriding carto.carto (#577)
- chore(sf): deploy internal in CI (#579)
- chore: update root makefile to make it consistent with premium (#581)
- chore(rs): deploy all lambdas if sql changes (#582)
- fix(rs): force packager to drop_functions and provide port and ssl options (#586)
- feat(ora): add Oracle support (#587)
- feat(db|quadbin): migrate quadbin to databricks (#588)
- chore(ora): deploy for production (#589)
- chore(deps): bump sqlparse from 0.5.0 to 0.5.4 in /clouds/databricks/common (#585)
- chore(deps): bump sqlparse from 0.5.0 to 0.5.4 in /clouds/postgres/common (#584)
- chore(deps): bump sqlparse from 0.4.4 to 0.5.4 in /clouds/redshift/common (#583)
- docs(bq,sf,rs,pg,db): unify documentation patterns (#590)
- fix(bq|s2): S2_TOTOKEN and S2_FROMTOKEN produces non-standard 16-char tokens (#591)

## 2025-12-30

- chore(sf): update Snowflake authentication to use RSA key pair [sc-527122] (#568)
- fix(db): handle diff modules without tests and fix diff parsing (#569)
- chore(bq,sf,rs,pg,db): update get diff version (#570)
- feat(rs): python udf deprecation scaffolding (#563, #571, #572)

## 2025-11-26

- chore(sf): increase test timeout from 40000 to 50000 (#558)
- chore(sf): update node version (#559)
- chore(sf): allow slow tests in snowflake (#561)
- feat(db): Reimplement ATC/AT Databricks scaffolding [sc-512318] (#562)
- fix(sf): update turf version (#564)
- chore(db): update ci/cd env for databricks (#565)

## 2025-04-30

- chore(bq,sf,rs|clustering): ST_CLUSTERKMEANS procedure throwing error for null geoms (#550)
- fix(rs): set autocommit in run_query function (#552)
- chore: update deprecated ubuntu image for ci (#553)

## 2025-01-30

- chore(sf): deploy snowflake in CARTO.CARTO when releasing (#536)
- chore: update gh actions versions (#537)
- chore(bq): add skip dependency tag in bigquery build_modules (#538)
- docs(sf|h3): update h3_polyfill_table docs as it does not support points or lines (#539)
- chore(deps): bump jinja2 from 3.1.3 to 3.1.5 in /clouds/databricks/common (#540)
- fix(bq|h3,quadbin): H3_POLYFILL and QUADBIN_POLYFILL functions not working with holes (#542)
- chore(bq): split JS libraries generation (#541, #543)
- chore(sf): SF_ACCOUNT no longer follows "account.region" format (#544)

## 2024-10-28

- chore(bq): fix @google-cloud/bigquery to version 7.9.0 (#531)
- chore(bq,sf,rs,pg|h3,quadbin): added "geo" aliases for certain functions (#526)

## 2024-09-23

- feat(sf): added warehouse option for SF (#524)
- chore(bq): increse jest timeout to 30000 (#525)
- docs(sf): add docs on how to update the analytics toolbox from a native app (#527)
- chore(sf): update python version on stored procedures from 3.8 to 3.9 (#528)

## 2024-08-22

- chore(rs): bump scipy from 0.12.0 to 0.12.1 in /clouds/redshift/libraries/python (#518)
- docs(sf): fix native apps installation doc (#519)
- fix(pg): lock numpy to v1.24.4 until pandas supports 2.X.X (#520)

## 2024-06-27

- chore(sf): refactor at snowflake native app to an installer (#512)
- chore(bq|quadbin): optimize polyfill (#513)

## 2024-05-21

- refactor(sf|h3): avoid memory limit exceeded in H3_POLYFILL_TABLE (#501)
- docs(bq,sf,rs|constructors): fix ST_MAKEELLIPSE angle parameter explanation (#505)
- chore(sf): update create-package and licenses year (#507)
- chore(pg): DB Connection Error in tests when % character in PG_PASSWORD (#509)

## 2024-04-18

- chore(sf|h3): reimplement basic h3 functions (#489)
- docs(bq,sf,rs|processing): update voronoi doc (#492)
- chore(sf|h3): reimplement polyfill h3 functions (#490)
- fix(bq,sf,rs|clustering): improve how ST_CLUSTERKMEANS deals with duplicates (#491, #495)
- chore(deps): bump sqlparse from 0.4.4 to 0.5.0 in /clouds/redshift/common (#494)
- chore(deps): bump sqlparse from 0.4.4 to 0.5.0 in /clouds/postgres/common (#493)
- chore(deps): fix CI crashing because native-apps timeout and sql-parse version (#496)

## 2024-03-18

- fix(sf): CI and CD not working because of snowflake driver breaking changes (#484)
- fix(bq,sf,rs,pg): drop schemas when dedicateds gets released (#485)
- fix(bq|random): ST_GENERATEPOINTS returning exact name of points (#486)
- chore(rs,pg): remove installer tool (#483)
- chore(deps): bump jinja2 from 3.1.2 to 3.1.3 in /clouds/databricks/common (#468)

## 2024-02-15

- chore(sf): add additional tables to native apps (#473)
- docs(bs,sf,rs|transformations): fix ST_DESTINATION bearing parameter description (#475)
- fix(sf|quadbin): QUADBIN_TOPARENT not working with views (#476)
- docs(bq,sf,rs|constructors): fix angle parameter description in ST_MAKEELLIPSE (#477)
- fix(sf|random): ST_GENERATEPOINTS was not accepting column names (#480)

## 2024-01-17

- chore(bq): increase tests timeout to 200000 (#455)
- feat(bq,sf,rs,pg|quadbin): add function QUADBIN_DISTANCE (#457)
- fix(bq|h3): fix broken reference in H3_POLYFILL_TABLE (#458, #460)
- chore(bq,sf,rs,pg): fix naming dedicated deployments for releases (#462)
- fix(sf|quadbin): QUADBIN_FROMLONGLAT not clamping latitudes and return some quadbin functions return NULL when NULL parameters (#456)
- fix(rs|constructors,transformations): adjust SRID and use native ST_GEOMFROMGEOJSON to return geometries instead of VARCHAR (#463)
- chore(pg): fix typo naming dedicated deployments for releases (#464)
- chore(bq,sf,rs,pg): make remove drop functions instead of whole schema (#466)
- fix(bq,sf,rs,pg|quadbin): improve precision of long lat conversion near the latitude limits (#461)
- feat(bq,sf|transformations): add function ST_POINTONSURFACE (#469, #470)

## 2023-08-04

- chore(bq|quadbin,h3): optimize quadbin/h3 polyfill performance (#421)
- chore(pg|quadbin,h3): optimize quadbin/h3 polyfill performance (#418)
- feat(bq,pg|quadbin,h3): center as default mode in QUADBIN_POLYFILL and H3_POLYFILL (#439)
- docs(db): fixed return type in ST_RELATE example (#440)
- docs(sf): added example using array_agg for concave hull in SF (#437)

## 2023-07-11

- chore(bq,rs,pg|quadbin): update QUADBIN_FROMLONGLAT formula (#409, #411)
- chore(bq,rs,pg|quadbin): optimize QUADBIN_TOCHILDREN performance (#412, #413)
- chore(bq,sf,pg): introduce skip_progress_bar option to allow deploying faster (#416, #419)
- chore(all): use matrix in deploy internal and deploy in ci (#430, #433)
- fix(rs): update github actions to prevents python2 incompatibility (#431, #434)

## 2023-06-01

- fix(tools|installer): verify lds config when using cat-installer (#406)

## 2023-05-05

- feat(sf|h3): add H3_CENTER function (#395)
- feat(sf|transformations): add ST_CONVEXHULL function (#397)
- feat(pg|h3): support H3 functions (#396)
- feat(pg|tools): add cat-installer for pg (#400)
- fix(all|h3,quadbin,placekey,s2): update indexes in examples (#401)
- feat(sf|h3): add H3_RESOLUTION function (#402)

## 2023-03-06

- chore(rs): add initial version of cat-installer script (#386)
- docs: update reference links (#389)
- fix(bq,sf,rs|transformations): great circle crashing for equal origin and end (#390)

## 2023-01-30

- fix(bq,sf): use extended toBeCloseTo in tests (#381)
- docs: adapted docs to gitbook (#380)
- docs: remove additional examples from the reference (#382)

## 2022-12-27

- docs(bq,sf|h3): add H3 INT/STRING functions reference (#369)
- feat(bq,sf,rs,pg|quadbin): add quadbin/quadkey conversion functions (#370)
- fix(sf|h3): H3_BOUNDARY by removing duplicated points (#371)
- fix(sf): add missing SECURE tag to share ATC functions (#372)
