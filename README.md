# cathtedassign-test-datasets

Test data for [nf-cath-ted-assign](https://github.com/UCLOrengoGroup/nf-cath-ted-assign) (nf-core/cathtedassign).

Interim location until the data moves to its long-term home (nf-core/test-datasets or S3). Paths below are relative to the repository root and match what the pipeline expects under `params.pipelines_testdata_base_path`.

## Content

### `prepare_input/`

Small structure archives for the input-preparation steps. Every structure is an unmodified file from its source.

| File | Structures | Exercises |
| --- | --- | --- |
| `predicted_set1.zip` | AFDB models A0A009DWJ5 (47 residues), A0A009DYA3 (50), A0A003 (340) | listing and chunking structures from a zip; length filtering (raise the minimum residue threshold to reject the two short models) |
| `predicted_set2.zip` | AFDB models A0A009DY47 (56), A0A000 (394) | a second input zip |
| `experimental_set1.zip` | PDB entries 1UBQ (ubiquitin, one chain plus waters), 4HHB (haemoglobin, four chains) | renumbering experimental structures and removing waters; rejection of multi-chain entries |
| `samplesheet_test.csv` | All three archives | pipeline-level test (`-profile test`) |

### `homcheck/`

Small inputs for the HOMcheck (CATH homology) steps. Built with Foldseek 10.941cd33, the version pinned by the nf-core `foldseek/easysearch` module.

| File | Contents | Exercises |
| --- | --- | --- |
| `chopped_domains.tar.gz` | Four CATH domains, as the pipeline's chopping step packs them: 1nl0L01 (2.60.40.10), 2wteA02 (1.10.10.10), 6egeD01 (3.30.200.20) and 4ar9A03 (3.30.980.50) | Searching a chunk of chopped domains |
| `cath_test_foldseekdb.tar.gz` | `foldseekdb/cath_test_db`: a Foldseek database of 44 CATH S95 domains. It has 8 other members from each of the first three queries' superfamilies, plus 20 decoys from unrelated superfamilies. | Search against a CATH database |
| `CathDomainList.S95.v4.4.0.test` | The 48 rows of `CathDomainList.S95.v4.4.0` for these domains | Mapping hits to CATH superfamilies |
| `chopped_domains.m8` | Foldseek `easy-search` results for `chopped_domains.tar.gz` against `cath_test_db`, run with the pipeline's settings (columns: query, target, fident, evalue, qlen, tlen, qtmscore, ttmscore, qcov, tcov) | Picking and classifying the best hit per domain |
| `contrasted_pdbs/*.pdb` | The same four domains as `chopped_domains.tar.gz`, unpacked (1nl0L01, 2wteA02, 4ar9A03, 6egeD01) | 3Di for the ContrasTED module (Foldseek) |
| `contrasted_test_md5.tsv` | md5-table layout (`all_md5.tsv`): domain file in column 1, sequence in column 4 | ContrasTED FASTA input |
| `aa3di_s20_seed40_head.pt` | ContrasTED projection head, 4.5 MB (`checkpoints/production` from [dmmiller597/contrasted](https://github.com/dmmiller597/contrasted) at 093a8af; sha256 `d30189163f60744f28e56e495c77d6955c4ff84928e10a4ad2583a3f675e9eb3`, matching its `registry.json`) | ContrasTED head |
| `contrasted_test_index.pt` | 128-d reference index built from the four domains above with their CATH superfamily labels. It is not the S95 index, and the queries are also in it, so every query matches itself at distance 0 | ContrasTED annotation (pipeline check only) |

Expected outcome: the first three queries are assigned to their own superfamily (type H). 4ar9A03, whose superfamily is not in the database, gets no assignment.

## Sources and licences

- AlphaFold DB models, taken from the TED test set in [UCLOrengoGroup/domain-annotation-pipeline](https://github.com/UCLOrengoGroup/domain-annotation-pipeline) (`assets/test_ids/30-ted-ids.zip`). AlphaFold DB data is available under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).
- ContrasTED head (`aa3di_s20_seed40_head.pt`) from [dmmiller597/contrasted](https://github.com/dmmiller597/contrasted), MIT licence.
- PDB entries [1UBQ](https://www.rcsb.org/structure/1UBQ) and [4HHB](https://www.rcsb.org/structure/4HHB), downloaded from RCSB PDB. PDB data is available under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- CATH v4.4.0 domain structures from the [CATH API](https://www.cathdb.info), and rows of `CathDomainList.S95.v4.4.0`. CATH data is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
