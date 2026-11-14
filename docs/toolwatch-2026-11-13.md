# Toolwatch, November 13, 2026

Topaz 0.3.21 corrects picker training and MRC metadata. CryoSPARC 5.1
changes motion and extraction output precision. CryoAtom 2.2.0 corrects map
placement. The [software registry](../references/software-registry.yaml) records
versions, source revisions and terms for these and the research tools below.

## Processing And Reconstruction

| Update | Adoption check |
| --- | --- |
| **Topaz 0.3.21**, Nov 13 | The release fixes particle-fraction estimation, negative sampling, repeated worker batches and MRC headers. Compare retrained pickers on the same held-out micrographs. [Release notes](https://github.com/tbepler/topaz/releases/tag/v0.3.21), [PyPI](https://pypi.org/project/topaz-em/0.3.21/) |
| **CryoSPARC 5.1.2**, Nov 9, and **Tools 5.1.0**, Nov 5 | Check downstream float16 readers and record preprocessing junk masks. Tools 5.1 requires Python 3.10 or later. For installations on 5.0, **5.0.8** fixes potential file deletion during Live compaction. [5.1 notes](https://cryosparc.com/updates/v5.1), [5.0 notes](https://cryosparc.com/updates/v5.0), [Tools release](https://github.com/cryoem-uoft/cryosparc-tools/releases/tag/v5.1.0), [runtime terms](https://guide.cryosparc.com/licensing) |
| **Scipion Miffi 1.2.0**, Nov 5, and **CryoSPARC plugin 5.0.2**, Nov 11 | Miffi improves stream continuation and leaves failed batches out until retried. Record failed micrograph IDs alongside QC decisions. The CryoSPARC plugin fixes class collapse with previously aligned particles and restores v5 job log streaming. Compare particle assignments with the native output. [Miffi release](https://pypi.org/project/scipion-em-miffi/1.2.0/), [CryoSPARC plugin](https://pypi.org/project/scipion-em-cryosparc2/5.0.2/) |
| **Diamond cryoem-services 1.6.0**, Oct 27, and **Murfey 0.28.2**, Nov 11 | BSD-licensed processing recipes and acquisition transfer services. Check recipe-to-job records and RELION-continuable outputs. Review the external executables and facility access separately. [Services](https://pypi.org/project/cryoemservices/1.6.0/), [Murfey](https://pypi.org/project/murfey/0.28.2/) |
| **EMAN2 2.99.86**, Nov 10 | Development packages are available for Linux and macOS. Track EMAN3's draft CTF and picking programs by their separate source revision. [EMAN2 release](https://github.com/cryoem/eman2/releases/tag/v2.99.86), [Conda artifacts](https://api.anaconda.org/release/cryoem/eman-dev/2.99.86), [EMAN3 source](https://github.com/cryoem/eman3/commit/91950241891f03de1994f6ae2c2f570baab940c0) |
| **Warp dev41**, Sept 17, with Nov 2 source changes | The tagged development build adds Linux ARM64 support. Later changes address physical dimensions in tilt alignment and CTF fitting. An Oct 21 source fix changes masked half-map FSC. [Tagged release](https://github.com/warpem/warp/releases/tag/v2.0.0dev41), [alignment fix](https://github.com/warpem/warp/commit/c3ca56e43c175e59b848e0ebcd2bc7aa3cd2c0d4), [CTF fix](https://github.com/warpem/warp/commit/5ffe6033cdcbff0ba4495eda9995aa3bc716d715), [FSC fix](https://github.com/warpem/warp/commit/0ed243a6d13a2255978cc81773cf10ffd7f8b827) |
| **tomoDRGN 1.0.5**, Oct 23 | Supports WarpTools compact visible-tilt stacks. Check tilt visibility, particle IDs and STAR round trips with non-CTF-premultiplied input. [Release](https://github.com/bpowell122/tomodrgn/releases/tag/v1.0.5) |

RELION 5.0.1 remains stable and 5.1.0 remains a prerelease. The CTFFIND
downloads page lists 5.0.2 with no confirmed date. The nextPYP changelog lists
0.7.3. Scipion versioning distinguishes EM core 3.11.1, app 3.9.0, PyWorkflow
3.12.0 and Xmipp plugin 29.0.1. [RELION releases](https://github.com/3dem/relion/releases),
[CTFFIND downloads](https://grigoriefflab.umassmed.edu/ctf_estimation_ctffind_ctftilt),
[nextPYP changelog](https://nextpyp.app/files/pyp/latest/docs/changelog.html),
[Scipion EM](https://pypi.org/project/scipion-em/3.11.1/),
[app](https://pypi.org/project/scipion-app/3.9.0/),
[PyWorkflow](https://pypi.org/project/scipion-pyworkflow/3.12.0/),
[Xmipp plugin](https://pypi.org/project/scipion-em-xmipp/29.0.1/)

## Research Tools And Benchmarks

| Resource | Available evidence and adoption check |
| --- | --- |
| **CryoDECO**, Nov 3 preprint revision and Nov 5 Pacific source update | GPLv3 source documents adaptive latent gating and automatic cluster count with a fixed fallback. The source pins CryoSPARC Tools 4.7.1. Verify newer particle exports and validate assignments with independent evidence. The registry records the DECO-IEF model revision and published file digest. [Preprint v3](https://langtaosha.org.cn/lts/en/preprint/view/75/1688), [source](https://github.com/yanyang1998/CryoDECO/commit/ea2c78ec671768087488b0679b9a871a6ea33e7c) |
| **CryoCodex 1.0.0**, Oct 28, and **IsoNet2 2.1.0**, Oct 29 | CryoCodex supplies an MIT backend and Scipion plugin. Resolve checkpoint terms and hashes, then check grids and masks against original experimental maps. IsoNet2 publishes GPLv3 source and a checksummed Linux AppImage. Its default CTF path and paired-half batching changed. Check voxel dimensions and half-set independence. [CryoCodex](https://github.com/YangLab-SDU/CryoCodex/releases/tag/v1.0.0), [Scipion plugin](https://pypi.org/project/scipion-em-cryocodex/0.3.2/), [IsoNet2](https://github.com/IsoNet-cryoET/IsoNet2/releases/tag/IsoNet-2.1.0) |
| **CryoET-DDM**, Nov 12 accepted manuscript, and **phaselp**, Nov 1 preprint | CryoET-DDM reports restoration tests on three experimental datasets. Its earlier source and checkpoint terms need review. phaselp has MIT source for ramped phase randomization. Match registration, grid and amplitude scaling, and keep the original maps. [CryoET-DDM paper](https://doi.org/10.1093/bioinformatics/btag824), [source](https://github.com/wxinsheng/CryoET-DDM/tree/0d966778d89cb2a87f7616503b38613e357f5035), [phaselp paper](https://doi.org/10.64898/2026.10.30.763149), [source](https://github.com/jianglab/phaselp/tree/f357518f290c347436ba6b01fd0bfdce2aa6a668) |
| **CryoAtlas**, Oct 30 preprint, and **Primum**, Nov 4 preprint | CryoAtlas reports 618 common completions among 721 eligible cases. Track failures and compare the same completed cases. The CC BY-NC 4.0 Primum dataset requires manual access. Its re-refinement comparison motivates an unchanged control and independent residue-level metrics. [CryoAtlas paper](https://arxiv.org/abs/2610.41411), [dataset revision](https://huggingface.co/datasets/markfaa/CryoAtlas/tree/3900388d7b3e9c06e5cecd7eba9f7fd9c34164cb), [Primum paper](https://doi.org/10.64898/2026.10.31.763284), [dataset](https://huggingface.co/datasets/INTOSYN/primum) |
| **CryoID2**, Nov 4 preprint and Nov 8 Pacific source revision | The MIT source and model card are available. Inspect full-pickle checkpoint loading, file digests, external structure retrieval and database scope before evaluating candidate protein assignments. [Preprint](https://doi.org/10.64898/2026.11.03.764069), [source](https://github.com/t00shadow/cryoID2/tree/b2f71f4a0353559b977a5efa93c95fe6009dab22), [model revision](https://huggingface.co/cryoid2/cryoID2/tree/3ae72b857d69e16dbfecc3af875733de55ef39a7) |

Older additions include **ICECREAM 0.4** (Apr 23) for missing-wedge
estimation, **ARCTiC** (July 4 source) for tilt QC, and **checkMySequence
1.5.15** (Oct 14) for protein register review. The **IMOD 5.1.13** stable
download has an unconfirmed release date. Review bundled CTFFIND and RAPTOR
terms separately. [ICECREAM](https://github.com/swing-research/icecream/releases/tag/v0.4),
[ARCTiC](https://github.com/turonova/ARCTiC/commit/b3fdcaafcd3636e3938e22411e4dedf9d540ebee),
[checkMySequence](https://gitlab.com/gchojnowski/checkmysequence/-/tree/1.5.15),
[IMOD downloads](https://bio3d.colorado.edu/imod/download.html),
[component terms](https://bio3d.colorado.edu/imod/COPYRIGHT.txt)

TRAP (Nov 3), End2EndPtychoSPA (Nov 2), CryoAssign and the Nov 13
unsupervised particle-classification preprint remain at paper watch. The
public checks yielded no verified implementations. End2EndPtychoSPA requires
4D-STEM diffraction input. The Nov 13 abstract reports SPA contamination
separation and experimental cryo-ET class separation. [TRAP](https://doi.org/10.64898/2026.11.02.763610),
[ptychography](https://doi.org/10.64898/2026.10.31.763295),
[CryoAssign](https://pmc.ncbi.nlm.nih.gov/articles/PMC13715899/),
[particle classification](https://doi.org/10.64898/2026.11.12.766036)

## Model Building, Validation And Workflow Versions

- **CryoAtom 2.2.0** (Oct 28) corrects MRC-origin placement and a stage-1
  phosphate offset. Version 2.1.1 changed checkpoints. Verify the selected
  checkpoint and check physical coordinates against the original map.
  **Emap2lig 0.7.1** (Oct 31) has weight terms limited to eligible academic or
  nonprofit research intended for dissemination. [CryoAtom release](https://github.com/YangLab-SDU/CryoAtom/releases/tag/v2.2.0),
  [checkpoint update](https://github.com/YangLab-SDU/CryoAtom/releases/tag/v2.1.1),
  [Emap2lig release](https://github.com/kiharalab/Emap2lig/releases/tag/v0.7.1),
  [Emap2lig weight terms](https://huggingface.co/KiharaLab/Emap2lig/blob/main/LICENSE.md)
- **CCTBX 2026.10** (Nov 2) and **Coot 1.3.4** (Oct 20) change mmCIF
  handling. Check occupancies, IDs and anisotropic displacement parameters on
  round trip. For **Phenix 2.2.1-6174** stable, preserve the exact validation
  build. **2.3rc2-6237** remains a release candidate. [CCTBX](https://github.com/cctbx/cctbx_project/releases/tag/v2026.10),
  [Coot](https://github.com/pemsley/coot/releases/tag/Release-1.3.4),
  [Phenix builds](https://phenix-online.org/download/nightly_builds.cgi)
- **ModelAngelo 1.0.18** (June 15) fixes installer termination. **EMReady
  2.1.2** (July 29) has source and separately distributed checkpoints.
  **EM3DFold** (Nov 2 source) changes tracing and optional pruning. Record
  removed segments and validate derived outputs against the original
  experimental evidence. [ModelAngelo](https://github.com/3dem/model-angelo/releases/tag/v1.0.18),
  [EMReady](https://github.com/huang-laboratory/EMReady/releases/tag/2.1.2),
  [EM3DFold](https://github.com/huang-laboratory/EM3DFold/commit/6f4deed22eba0b6ca922d958ddf073463fbb8738),
  [EMDB Validation Analysis](https://www.ebi.ac.uk/emdb/va/)
- **Nextflow 26.10.6** (Nov 12) changes typed-process hashing and resume
  behavior. **nf-prov 1.8.0** (Oct 13) adds typed-workflow support. Review
  command arguments and files copied into provenance crates before sharing.
  **Apptainer 1.5.5** (Oct 22) is stable. **1.6.0-rc.1** (Nov 3) is a
  prerelease. [Nextflow](https://github.com/nextflow-io/nextflow/releases/tag/v26.10.6),
  [nf-prov](https://github.com/nextflow-io/nf-prov/releases/tag/1.8.0),
  [Apptainer stable](https://github.com/apptainer/apptainer/releases/tag/v1.5.5),
  [prerelease](https://github.com/apptainer/apptainer/releases/tag/v1.6.0-rc.1)
- **ChimeraX 1.12**, **Mol* 5.13.1** and **CCP-EM Doppio 1.6.1** are
  available for review workflows. Record the exact build and review the
  ChimeraX and CCP-EM terms. [ChimeraX release record](https://www.rbvi.ucsf.edu/chimerax/data/release-info/production.json),
  [Mol* release](https://github.com/molstar/molstar/releases/tag/v5.13.1),
  [CCP-EM downloads](https://www.ccpem.ac.uk/software/downloads/)
