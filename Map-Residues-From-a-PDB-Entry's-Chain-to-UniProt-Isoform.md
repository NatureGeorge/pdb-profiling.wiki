## Pipeline

1. Input: Chain Identifiers
    * OPTION_1: `<PDB Entry ID><PDB Entity ID><PDB Author Chain ID>` (e.g. `{pdb_id: 6a8r, entity_id: 1, chain_id: B}`)
    * OPTION_2: `<PDB Entry ID><PDB Struct Asym ID>` (e.g. `{pdb_id: 6a8r, struct_asym_id: A}`)
    * NOTE: `{pdb_id: 6a8r, entity_id: 1, chain_id: B, struct_asym_id: A}, {pdb_id: 6a8r, entity_id: 1, chain_id: A, struct_asym_id: B}`
2. External Resource: Retrieve the Corresponding UniProt Isoform via `SIFTS`
    * Map PDB Chain instance to corresponding UniProt isoform considering the following properties:
        * **identity** (sequence identity score yield from the alignment of that PDB Entity's SEQRES and UniProt Isoform sequence)
        * **mapped range/coverage** (the aligned range)
3. Define the best isoform of those mapping results
    * Sort by `identity`, if same, then by `coverage length`. Select the one with the highest `identity` or `coverage length`
    * If `identity` and `coverage length` can not define the best isoform, select the canonical sequence defined by UniProtKB.
4. Get mapped range of both PDB's perspective and UniProt's perspective
    * in ideal cases, the two range are of the same length and contains one segment in each range
    * for those multi-segment mapped ranges:
        * We can classify them into three categories: `Insertion`, `Deletion` and `Insertion&Deletion`
        * We can examine whether the mapping is the result of _reverse matching_ and whether the mapping is the result of _segment-repeated matching_
    * for those mapped ranges that have unequal length, we can either redo the alignment or retrieve the residue-level mapping details from `PDBe Graph DataBase` to yield the new mapped ranges with equal length
5. Filtering data that does not meet the user's requirements
    * e.g. filtering records with `identity` less than 0.9, with segment-repeated matching 
6. External Resource: Retrieve the Corresponding Residue-level Information provided by `PDBe`, get the following information of a particular chain instance, for each residue we have:
    * `residue_number`: Residue index of that residue in SEQRES, assigned starting from 1
    * `author_residue_number`: Author defined residue index of the residue
    * `author_insertion_code`: Author defined residue insertion code of the residue (rare cases, e.g. `1jxq`)
    * ...
7. Integrate information collected by step4-5 and step6
    * The `pdb range` yield from step4-5 is the interval format of a sequence-segment of `residue_number`(serialized), so we can deserialize the `pdb range` and get corresponding `author_residue_number` and `author_insertion_code` for those residues. In the meantime, the `unp range` yield from step4 is also deserialized. Thus we can link each UNP residue to the PDB residue with the author-defined-identifier.

## PDB2UNP (via PDBe Graph Database)

pass

## PDB2UNP (via PDBe REST API)

pass