If you want to be guided through this checklist in more detail, [use this playbook](https://app.process.st/templates/Boundary-Data-PR-Review-Checklist-sieuWFcTr4gxkqdFEzpJxA/checklists/run).

* Check the shapefile looks sane in [QGIS](https://qgis.org).
* Shapefile projection - should be `WGS 84`
* Shapefile encoding - should be `utf-8`
* Check copyright file - it should specify where the file was obtained and what the license attached to it there was. There should be a copyright file for every subdirectory of the boundaries directory that has a shapefile (not needed if there's only a CSV)
* Check number of rows in attribute table matches row number in `csv`file
* Check `MS_FB` and `MS_FB_PARE` and `WIKIDATA` exist and are populated (`WIKIDATA` only needs to appear in the `csv` file
* Check source of abbreviations in them 
* Are the `MS_FB` values all unique?
* Does it make sense to treat the national constituencies as children of the FLACS in terms of the elements of the `MS_FB` ID?
* Are `MS_FB` and `MS_FB_PARE` all ascii 7-bit? 
* Are `MS_FB` and `MS_FB_PARE` all lowercase and have spaces been replaced with hyphens?
* Are the header names `WIKIDATA`, `MS_FB` and `MS_FB_PARE` capitalized?
