> Reference: <https://www.ebi.ac.uk/pdbe/api/doc/sifts.html>

* API Implemented: `SIFTS Mappings (PDB <-> UniProt all isoforms)`
    * <https://www.ebi.ac.uk/pdbe/api/mappings/all_isoforms/:accession>

## Raw Data Provided by `REST calls based on SIFTS mappings`

### e.g `1a01`

<details><summary>CLICK ME</summary>
<p>

```json
{
    "1a01": {
        "UniProt": {
            "P68871": {
                "identifier": "HBB_HUMAN",
                "name": "HBB_HUMAN",
                "mappings": [{
                    "entity_id": 2,
                    "end": {
                        "author_residue_number": 146,
                        "author_insertion_code": "",
                        "residue_number": 146
                    },
                    "chain_id": "B",
                    "pdb_start": 1,
                    "start": {
                        "author_residue_number": 1,
                        "author_insertion_code": "",
                        "residue_number": 1
                    },
                    "unp_end": 147,
                    "pdb_end": 146,
                    "struct_asym_id": "B",
                    "unp_start": 2,
                    "is_canonical": true,
                    "identity": 0.99
                }, {
                    "entity_id": 2,
                    "end": {
                        "author_residue_number": 146,
                        "author_insertion_code": "",
                        "residue_number": 146
                    },
                    "chain_id": "D",
                    "pdb_start": 1,
                    "start": {
                        "author_residue_number": 1,
                        "author_insertion_code": "",
                        "residue_number": 1
                    },
                    "unp_end": 147,
                    "pdb_end": 146,
                    "struct_asym_id": "D",
                    "unp_start": 2,
                    "is_canonical": true,
                    "identity": 0.99
                }]
            },
            "P69905": {
                "identifier": "HBA_HUMAN",
                "name": "HBA_HUMAN",
                "mappings": [{
                    "entity_id": 1,
                    "end": {
                        "author_residue_number": 141,
                        "author_insertion_code": "",
                        "residue_number": 141
                    },
                    "chain_id": "A",
                    "pdb_start": 1,
                    "start": {
                        "author_residue_number": 1,
                        "author_insertion_code": "",
                        "residue_number": 1
                    },
                    "unp_end": 142,
                    "pdb_end": 141,
                    "struct_asym_id": "A",
                    "unp_start": 2,
                    "is_canonical": true,
                    "identity": 1
                }, {
                    "entity_id": 1,
                    "end": {
                        "author_residue_number": 141,
                        "author_insertion_code": "",
                        "residue_number": 141
                    },
                    "chain_id": "C",
                    "pdb_start": 1,
                    "start": {
                        "author_residue_number": 1,
                        "author_insertion_code": "",
                        "residue_number": 1
                    },
                    "unp_end": 142,
                    "pdb_end": 141,
                    "struct_asym_id": "C",
                    "unp_start": 2,
                    "is_canonical": true,
                    "identity": 1
                }]
            }
        }
    }
}
```

</p>
</details>