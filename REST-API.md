API is like that:
(draft version)

Link | Type | Desc
--- | --- | ---
/raws/packs | GET | Get all the packs names
/raws/packs | POST | Upload pack
/raws/packs | PUT | Update pack
/raws/packs/{pack_name} | GET | Get all raw file names in pack
/raws/packs/{pack_name}/{file_name} | GET | Get file from pack
/raws/packs/{pack_name}/{file_name}?format=json | GET | Get file for d3 lib
/raws/packs/{pack_name}/{file_name} | PUT | Update file in pack