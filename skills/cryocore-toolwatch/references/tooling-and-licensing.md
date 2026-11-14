# Tooling And Licensing

Last reviewed: 2026-11-13

Use the [software registry](../references/software-registry.yaml) to check
versions, source, dependencies, license terms, and expected outputs. The
[November toolwatch](toolwatch-2026-11-13.md) summarizes release changes that
affect tool selection. Each registry entry has its own review date.

| Status | Use |
| --- | --- |
| `planned` | Prepare a workflow or adapter. Pin the selected build and review dependency terms before packaging. |
| `watch` | Review the method, release, or source. Resolve the recorded runtime, asset, or evidence questions before adoption. |
| `gated` | Confirm the license and use context before execution, upload, or redistribution. |

## Terms That Change Tool Selection

| Tool or asset | Check |
| --- | --- |
| CryoSPARC | Choose the applicable academic nonprofit or commercial license. Match CryoSPARC Tools to the runtime's minor version. [Terms](https://guide.cryosparc.com/licensing) |
| Phenix and ChimeraX | Review the intended use and obtain the applicable license. ChimeraX is intentionally duplicated with Structure Factory. [Phenix](https://www.phenix-online.org/license), [ChimeraX](https://www.rbvi.ucsf.edu/chimerax/) |
| CTFFIND, cisTEM and CCP-EM | Check the exact release and each packaged component. [CTFFIND](https://grigoriefflab.umassmed.edu/ctf_estimation_ctffind_ctftilt), [cisTEM](https://www.cistem.org/downloads), [CCP-EM](https://www.ccpem.ac.uk/software/licences/) |
| RELION, Topaz, cryoDRGN and IsoNet2 | Follow the version's source and notice obligations when distributing builds or images. |
| MotionCor3 and GCtfFind | Record the BSD-licensed source revision and native binary version. The adapters document the versions they accept. [Micrograph QC](micrograph-qc-and-output-checks.md) |
| RECOVAR | The pinned registry revision uses MIT. Use the license that accompanies each earlier package. [Pinned license](https://github.com/ma-gilles/recovar/blob/b1ceda7c5e5d77eadbb229908d5e61139ee2fe34/LICENSE) |
| Model weights and datasets | Review terms separately from the code. Emap2lig checkpoints require qualifying institutional research intended for dissemination. [Emap2lig weights](https://huggingface.co/KiharaLab/Emap2lig/blob/main/LICENSE.md) |
| Hosted tools | Check what the service receives and stores before uploading a map, model, or sequence. |

## Record The Build

1. Record the source URL, version or commit, and artifact hashes.
2. Identify any separately licensed packages, drivers, and checkpoints.
3. Record the command, input identifiers, and outputs.
4. Validate derived maps and models against the original experimental data.

Cryo-EM model building, reconstruction, and refinement belongs in CryoCore.
[Shared tools](chimerax-shared-posture.md) and the [promotion criteria](toolwatch-to-lane-policy.md)
define which records apply across toolkits.
