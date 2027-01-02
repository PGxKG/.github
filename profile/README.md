# PGxKG: the pharmacogenomics knowledge graph

**PGxKG** (formerly **PGxLOD**) is a knowledge graph about pharmacogenomics (PGx), the study of how genes influence drug response.
It brings together PGx knowledge from specialized databases, the scientific literature, and studies on Electronic Health Records (EHRs),
so that it can be compared, traced back to its sources, and mined.

* 🧬 **50,435 PGx relationships** between drugs, genetic factors, and phenotypes [[OM@ISWC, 2025](https://ceur-ws.org/Vol-4144/om2025-oaei-paper0.pdf)]
* 🔗 **88 million triples** in PGxLOD v4 [[BMC MIDM, 2021](https://doi.org/10.1186/s12911-021-01518-6)]

## 🚀 What has PGxKG been used for?

* **Explaining adverse drug reactions**, by mining the graph with explainable AI [[BMC MIDM, 2021](https://doi.org/10.1186/s12911-021-01518-6)] [[MedInfo, 2019](https://hal.inria.fr/hal-02196134)]
* **Matching knowledge from different sources**, with rules and graph neural networks [[OM@ISWC, 2022](https://ceur-ws.org/Vol-3324/om2022_STpaper3.pdf)] [[Semantic Web, 2022](https://doi.org/10.3233/SW-210452)] [[ICCS, 2020](https://doi.org/10.1007/978-3-030-57855-8_4)] [[DL4KG@ESWC, 2019](https://ceur-ws.org/Vol-2377/paper_6.pdf)]
* **Benchmarking ontology matching systems**, in the pharmacogenomics track of the [Ontology Alignment Evaluation Initiative](https://oaei.ontologymatching.org/) every year since 2023 [[OM@ISWC, 2026](https://ceur-ws.org/Vol-4370/om2026-oaei-paper1.pdf)] [[OM@ISWC, 2025](https://ceur-ws.org/Vol-4144/om2025-oaei-paper0.pdf)] [[OM@ISWC, 2024](https://ceur-ws.org/Vol-3897/oaei2024_paper0.pdf)] [[OM@ISWC, 2023](https://ceur-ws.org/Vol-3591/oaei23_paper0.pdf)] ([datasets](https://doi.org/10.5281/zenodo.8419361))
* **Scaling up graph mining algorithms** [[ALGOS, 2020](https://arxiv.org/abs/2007.08821)]

See [Publications](#-publications) for the full references and the code.

## 🏷️ Versions

Versions 1 to 4 were named PGxLOD.

| Version | Main changes | Reference |
|---|---|---|
| v5 | 🚧 **Under construction** | |
| v4 | Fine-grained PGx relationships from PharmGKB, new version of DisGeNET, improved matching and mappings | [[BMC MIDM, 2021](https://doi.org/10.1186/s12911-021-01518-6)] |
| v3 | Addition of CTD | |
| v2 | Addition of PGx relationships from PharmGKB, the literature, and EHR studies, represented with PGxO | [[BMC Bioinformatics, 2019](https://doi.org/10.1186/s12859-019-2693-9)] |
| v1 | Linked data about genes, drugs, and diseases | [[J. Biomed. Semantics, 2017](https://doi.org/10.1186/s13326-017-0125-1)] |

## 📦 Repositories

| Repository | Content |
|---|---|
| [pgxo](https://github.com/PGxKG/pgxo) | PGxO, a lightweight ontology to reconcile and trace PGx knowledge |
| [ehr_studies](https://github.com/PGxKG/ehr_studies) | Manual RDF modeling of some results of EHR studies, to populate PGxKG |
| [clinpgx2sql](https://github.com/PGxKG/clinpgx2sql) | Python scripts to transform ClinPGx (formerly PharmGKB) TSV files into a SQLite database |
| [pgxkg-docker](https://github.com/PGxKG/pgxkg-docker) | Docker composition hosting PGxKG, with a SPARQL endpoint and a faceted browser |

## 📝 Citing

When citing PGxKG or PGxO, please use:

> **[BMC Bioinformatics, 2019]** Monnin, P., Legrand, J., Husson, G., Ringot, P., Tchechmedjiev, A., Jonquet, C., Napoli, A., & Coulet, A. PGxO and PGxLOD: a reconciliation of pharmacogenomic knowledge of various provenances, enabling further comparison. BMC Bioinformatics 20-S(4): 139:1-139:16 (2019). [Link](https://doi.org/10.1186/s12859-019-2693-9)

<details>
<summary>BibTeX</summary>

```
@Article{Monnin2019,
    author="Monnin, Pierre
    and Legrand, Jo{\"e}l
    and Husson, Graziella
    and Ringot, Patrice
    and Tchechmedjiev, Andon
    and Jonquet, Cl{\'e}ment
    and Napoli, Amedeo
    and Coulet, Adrien",
    title="PGxO and PGxLOD: a reconciliation of pharmacogenomic knowledge of various provenances, enabling further comparison",
    journal="BMC Bioinformatics",
    year="2019",
    month="Apr",
    day="18",
    volume="20-S",
    number="4",
    pages="139",
    issn="1471-2105",
    doi="10.1186/s12859-019-2693-9",
    url="https://doi.org/10.1186/s12859-019-2693-9"
}
```

</details>

## 📚 Publications

These papers complement the main one in [Citing](#-citing). Most of them use the former name, PGxLOD.

### Construction

* **[ICCS, 2020]** Monnin, P., Couceiro, M., Napoli, A., & Coulet, A. Knowledge-Based Matching of n-ary Tuples. ICCS 2020: 48-56. [Paper](https://doi.org/10.1007/978-3-030-57855-8_4) | [Code: tcn3r](https://github.com/pmonnin/tcn3r)
  * Rules to match PGx relationships from different sources
* **[Scientific Data, 2020]** Legrand, J., Gogdemir, R., Bousquet, C., Dalleau, K., Devignes, M.-D., Digan, W., Lee, C.-J., Ndiaye, N.-C., Petitpain, N., Ringot, P., Smaïl-Tabbone, M., Toussaint, Y., & Coulet, A. PGxCorpus, a manually annotated corpus for pharmacogenomics. Scientific Data 7: 3 (2020). [Paper](https://doi.org/10.1038/s41597-019-0342-9) | [Code and data: PGxCorpus](https://github.com/practikpharma/PGxCorpus)
  * Corpus behind the PGx relationships extracted from the literature
* **[EKAW DC, 2018]** Monnin, P. Discovering and Comparing Relational Knowledge, the Example of Pharmacogenomics. EKAW Doctoral Consortium 2018. [Paper](https://hal.inria.fr/hal-01955424)
  * Framework to discover, represent, and compare PGx knowledge with Semantic Web technologies and Formal Concept Analysis, with PGxO and PGxLOD as first results
* **[EKAW Workshop, 2018]** Monnin, P., Napoli, A., & Coulet, A. Data-Interlinking: the Seed of Knowledge Reconciliation in Pharmacogenomics. Abstract, workshop "Symbolic methods for data-interlinking" at EKAW 2018. [Abstract](https://hal.inria.fr/hal-01955262)
  * How rules, ontologies, and links between data sets help to identify identical, more specific, or similar PGx relationships
* **[NETTAB, 2017]** Monnin, P., Jonquet, C., Legrand, J., Napoli, A., & Coulet, A. PGxO: A very lite ontology to reconcile pharmacogenomic knowledge units. NETTAB 2017. [Paper](https://doi.org/10.7287/peerj.preprints.3140v1) | [Code: pgxo](https://github.com/PGxKG/pgxo)
  * First version of the PGxO ontology
* **[J. Biomed. Semantics, 2017]** Dalleau, K., Marzougui, Y., Da Silva, S., Ringot, P., Ndiaye, N. C., & Coulet, A. Learning from biomedical linked data to suggest valid pharmacogenes. Journal of Biomedical Semantics 8: 16 (2017). [Paper](https://doi.org/10.1186/s13326-017-0125-1) | [Code: pgx-lod-mining](https://github.com/yassmarzou/pgx-lod-mining)
  * Linked data that became the first version of PGxLOD

### Usage and experiments

* **[OM@ISWC, 2026] [OM@ISWC, 2025] [OM@ISWC, 2024] [OM@ISWC, 2023]** Results of the Ontology Alignment Evaluation Initiative (OAEI), OM@ISWC. Papers: [2026](https://ceur-ws.org/Vol-4370/om2026-oaei-paper1.pdf), [2025](https://ceur-ws.org/Vol-4144/om2025-oaei-paper0.pdf), [2024](https://ceur-ws.org/Vol-3897/oaei2024_paper0.pdf), [2023](https://ceur-ws.org/Vol-3591/oaei23_paper0.pdf) | [Datasets](https://doi.org/10.5281/zenodo.8419361)
  * Pharmacogenomics track, with datasets built from the graph
* **[OM@ISWC, 2022]** Monnin, P., & Coulet, A. Matching Pharmacogenomic Knowledge: Particularities, Results, and Perspectives. OM@ISWC 2022: 79-83. [Paper](https://ceur-ws.org/Vol-3324/om2022_STpaper3.pdf) | Code: [tcn3r](https://github.com/pmonnin/tcn3r), [gcn-matching](https://github.com/pmonnin/gcn-matching)
  * Overview of the two matching approaches (rules and graph embeddings)
* **[Semantic Web, 2022]** Monnin, P., Raïssi, C., Napoli, A., & Coulet, A. Discovering alignment relations with Graph Convolutional Networks: A biomedical case study. Semantic Web 13(3): 379-398 (2022). [Paper](https://doi.org/10.3233/SW-210452) | [Code: gcn-matching](https://github.com/pmonnin/gcn-matching)
  * Matching of PGx relationships with graph embeddings and clustering
* **[BMC MIDM, 2021]** Bresso, E., Monnin, P., Bousquet, C., Calvier, F.-É., Ndiaye, N.-C., Petitpain, N., Smaïl-Tabbone, M., & Coulet, A. Investigating ADR mechanisms with Explainable AI: a feasibility study with knowledge graph mining. BMC Medical Informatics and Decision Making 21: 171 (2021). [Paper](https://doi.org/10.1186/s12911-021-01518-6)
  * Explanation of adverse drug reactions (ADRs) with features mined from the graph
* **[ALGOS, 2020]** Monnin, P., Bresso, E., Couceiro, M., Smaïl-Tabbone, M., Napoli, A., & Coulet, A. Tackling scalability issues in mining path patterns from knowledge graphs: a preliminary study. ALGOS 2020. [Paper](https://arxiv.org/abs/2007.08821) | [Code: kgpm](https://github.com/pmonnin/kgpm)
  * Mining of paths and path patterns
* **[MedInfo, 2019]** Calvier, F.-É., Monnin, P., Boland, M., Jarnot, P., Bresso, E., Smaïl-Tabbone, M., Coulet, A., & Bousquet, C. Providing Molecular Characterization for Unexplained Adverse Drug Reactions. Podium abstract, MedInfo 2019. [Abstract](https://hal.inria.fr/hal-02196134)
  * Early work on explaining adverse drug reactions (ADRs) with the graph
* **[DL4KG@ESWC, 2019]** Monnin, P., Raïssi, C., Napoli, A., & Coulet, A. Knowledge Reconciliation with Graph Convolutional Networks: Preliminary Results. DL4KG@ESWC 2019: 48-56. [Paper](https://ceur-ws.org/Vol-2377/paper_6.pdf)
  * First experiments on matching PGx relationships with graph embeddings

### French venues

* **[JOBIM, 2022a]** Monnin, P., Legrand, J., & Coulet, A. PGxCorpus and PGxLOD: two shared resources for knowledge management in pharmacogenomics. Poster, JOBIM 2022. [Poster](https://hal.inria.fr/hal-03754888)
  * Presentation of the corpus and the graph
* **[JOBIM, 2022b]** Bresso, E., Monnin, P., Bousquet, C., Calvier, F.-É., Ndiaye, N.-C., Petitpain, N., Smaïl-Tabbone, M., & Coulet, A. Investigating ADR mechanisms with Explainable AI: a feasibility study with knowledge graph mining. Abstract, JOBIM 2022. [Abstract](https://hal.inria.fr/hal-03754898)
  * Abstract of [BMC MIDM, 2021]
* **[Santé & IA, 2022]** Monnin, P., Raïssi, C., Napoli, A., & Coulet, A. Combiner plongements de graphes et clustering pour l'alignement de connaissances pharmacogénomiques. Santé & IA 2022. [Paper, in French](https://hal.inria.fr/hal-03754776)
  * Shortened French version of [Semantic Web, 2022]
* **[Bulletin de l'AFIA, 2022]** Monnin, P., & Coulet, A. Étudier les mécanismes des effets indésirables des médicaments avec l'IA explicable : expériences avec la fouille de graphes de connaissances. Bulletin de l'AFIA 116: 37-40 (2022). [Article, in French](https://afia.asso.fr/wp-content/uploads/2022/05/116_avr22.pdf)
  * Introduction to the work on explaining adverse drug reactions (ADRs)
* **[1024, 2022]** Monnin, P., & Coulet, A. Projet ANR (2016-2021) "PractiKPharma" : extraction, comparaison et découverte de connaissances en pharmacogénomique. 1024 - Bulletin de la Société Informatique de France 19: 109-120 (2022). [Article, in French](https://doi.org/10.48556/SIF.1024.19.109)
  * Overview of the project behind PGxLOD

## Contributors

* [Pierre Monnin](https://pmonnin.github.io/) (Inria Researcher within the [Wimmics](https://team.inria.fr/wimmics/) team)
* [Adrien Coulet](https://heka.gitlabpages.inria.fr/team/members/coulet.html) (Inria Researcher within the [HeKA](https://heka.gitlabpages.inria.fr/) team)
* [Joël Legrand](https://joel-legrand.fr/) ([MosAIk](https://mosaik.gitlabpages.inria.fr/site/) team, LORIA)

## Previous contributors

* Graziella Husson
* Clément Jonquet
* Melvin Moreau
* Patrice Ringot
* Andon Tchechmedjiev

## Acknowledgments

PGxKG was originally supported by the *PractiKPharma* project (http://practikpharma.loria.fr/),
funded by the French National Research Agency (ANR) under grant ANR-15-CE23-0028.
It is now maintained by permanent members of the Inria [WIMMICS](https://team.inria.fr/wimmics/)
and [HeKA](https://team.inria.fr/heka/) teams.

[Pierre Monnin](https://pmonnin.github.io) is supported by the French government through the France 2030
investment plan managed by the National Research Agency (ANR), as part of the Initiative of Excellence
Université Côte d'Azur under reference number ANR-15-IDEX-01.
