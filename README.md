<h1 align="center">Hi, I'm Aravind Suresh 👋</h1>

<p align="center">
  <strong>MSc Bioinformatics @ University of Bristol (2026–2027)</strong><br/>
  Reproducible Workflows • HPC & Systems Performance • Open-Source Bioinformatics
</p>

<p align="center">
  <img src="https://img.shields.io/badge/University_of_Bristol-MSc_Bioinformatics-B01C2E?style=flat-square" alt="University of Bristol" />
  <a href="https://github.com/nf-core"><img src="https://img.shields.io/badge/nf--core-Member-24B064?style=flat-square" alt="nf-core Member" /></a>
  <img src="https://img.shields.io/badge/AMRSB-Royal_Society_of_Biology-1D4E89?style=flat-square" alt="AMRSB" />
  <a href="https://orcid.org/0009-0004-3055-6437"><img src="https://img.shields.io/badge/ORCID-0009--0004--3055--6437-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="https://www.linkedin.com/in/aravind-suresh-amrsb-98757a352/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

---

### About Me
Biotechnology graduate and **MSc Bioinformatics** student at the **University of Bristol (2026–2027)**, **Associate Member of the Royal Society of Biology (AMRSB)**, and member of the **[`nf-core`](https://github.com/nf-core)** GitHub organisation. I build reproducible, CI-validated genomics workflows, HPC pipelines, and high-performance scientific software across Snakemake, Nextflow, Python, R, Rust, C++, Bash, and Docker.

---

### Open-Source Bioinformatics Contributions

| Repository | Pull Request / Issue | Status | Summary |
| :--- | :--- | :---: | :--- |
| **`nf-core/modules`** | [#14661](https://github.com/nf-core/modules/pull/14661) | ![Merged](https://img.shields.io/badge/MERGED-8957E5?style=flat-square) | Ported `openms/featurelinkerunlabeledkd` (`bioconda::openms=3.6.0`) with collision guards, EDAM ontologies & deterministic `nf-test` snapshot (Closes #11296; completes #11290 8/8; 22/22 CI checks) |
| **`nf-core/metatdenovo`** | [#671](https://github.com/nf-core/metatdenovo/pull/671) | ![Merged](https://img.shields.io/badge/MERGED-8957E5?style=flat-square) | Added `test_cluster_identity` profile & `nf-test` snapshot for `--cluster_min_seq_id = 0.995` (Closes #533; 19/19 CI checks, 355/355 lint checks) |
| **`cellgeni/nf-reprocessing-public-10x`** | [#45](https://github.com/cellgeni/nf-reprocessing-public-10x/pull/45) | ![Open](https://img.shields.io/badge/OPEN-238636?style=flat-square) | Fixed `REPROCESS10X_BAM2FASTQ` stub output path and version handling (Refs #25) |
| **`MRCIEU/TwoSampleMR`** | [#720](https://github.com/MRCIEU/TwoSampleMR/pull/720) | ![Open](https://img.shields.io/badge/OPEN-238636?style=flat-square) | Fixed finite-sample `qnorm()` vs. Student's *t* CI/`p`-value mismatch in `mr_mode()` (Closes #558; 5/5 tests, 24 assertions in Docker R) |
| **`bioconda/bioconda-recipes`** | [#74218](https://github.com/bioconda/bioconda-recipes/pull/74218) | ![Open](https://img.shields.io/badge/OPEN-238636?style=flat-square) | Migrated `pyham` (2.0.1) & `mimeo` (1.2.1) recipes to sha-less PyPI source URLs for autobump compatibility (Refs #49244; 6/6 CI checks passing) |
| **`nf-core/modules`** | [#14648](https://github.com/nf-core/modules/pull/14648) | ![Open](https://img.shields.io/badge/OPEN-238636?style=flat-square) | Refactored `angsd/dosaf` tests off `${launchDir}` writes via `collectFile` (Part of #13423; 15/15 `nf-test` Docker tests) |
| **`opengwas/opengwasdb`** | [#489](https://github.com/opengwas/opengwasdb/issues/489) | ![Benchmark](https://img.shields.io/badge/BENCHMARK-0969DA?style=flat-square) | Contributed reproducible Python threading profile & Rust `zarrs`/`rayon` decode kernel spike (up to **16.4× warm / 6.3× cold** on FinnGen R12; [spike repo](https://github.com/AravindSuresh-Bio/ogquery-rust-spike)) |

---

### Selected Projects

| Project | What It Does | Stack |
| :--- | :--- | :--- |
| **[ogquery-rust-spike](https://github.com/AravindSuresh-Bio/ogquery-rust-spike)** | Reproducible Python threading profile & Rust `zarrs`/`rayon`/`pyo3` decode kernel spike on real `eQTLGen` & `FinnGen R12` data (GPL-3.0, SHA-256 digest-equal) | Rust • Python • Zarr • PyO3 |
| **[ageing-atlas](https://github.com/AravindSuresh-Bio/ageing-atlas)** [![CI](https://github.com/AravindSuresh-Bio/ageing-atlas/actions/workflows/ci.yml/badge.svg)](https://github.com/AravindSuresh-Bio/ageing-atlas/actions/workflows/ci.yml) | Multi-cohort human ageing RNA-seq pipeline (**8 cohorts, 456 samples**): decoy-aware GRCh38/GENCODE v47 Salmon quantification with node-local scratch streaming on BluePebble HPC | Snakemake • SLURM • Python • fastp • Salmon |
| **[Pixel-DNA](https://github.com/AravindSuresh-Bio/Pixel-DNA)** *(archived)* | Hybrid C++/Python engine for lossless genomic storage and visual diagnostics converting FASTQ data into compression-optimized images | C++ • C • Python • FASTQ |
| **[bristol-meat-mystery](https://github.com/AravindSuresh-Bio/bristol-meat-mystery)** | Reproducible foodborne outbreak analysis of **100 bacterial DNA sequences** across 8 outlets (ORF translation, BLASTP, PCoA clustering, phylogenetics) | Bash • R • Python • Conda |
| **[ENGIN](https://github.com/AravindSuresh-Bio/ENGIN)** | Streaming UDP socket architecture prototype exploring real-time host-vs-non-host read filtering workflows (GPL-3.0, includes demo video) | Python • UDP Streaming • FASTQ/FASTA |

---

### Technical Toolkit
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Snakemake](https://img.shields.io/badge/Snakemake-2D6A4F?style=flat-square)
![Nextflow](https://img.shields.io/badge/Nextflow-0DC09D?style=flat-square&logo=nextflow&logoColor=white)
![SLURM](https://img.shields.io/badge/SLURM_HPC-1F2937?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Conda](https://img.shields.io/badge/Conda-44A833?style=flat-square&logo=anaconda&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

### Earlier Concept Notes
- *Undergraduate literature concept note:* Bone-targeted PLGA-PEG nanoparticles for Trilaciclib delivery in chemotherapy-induced myelosuppression ([OSF DOI](https://doi.org/10.31219/osf.io/qcbd8_v1))

---

### Connect
- 📧 **Email:** [aravindsuresh3333@gmail.com](mailto:aravindsuresh3333@gmail.com)
- 🔬 **ORCID:** [0009-0004-3055-6437](https://orcid.org/0009-0004-3055-6437)
- 💼 **LinkedIn:** [linkedin.com/in/aravind-suresh-amrsb-98757a352](https://www.linkedin.com/in/aravind-suresh-amrsb-98757a352/)
- 🏅 **Memberships:** [`nf-core`](https://github.com/nf-core) • Associate Member, Royal Society of Biology (AMRSB)
