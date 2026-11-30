<div align="center">

# Altair Inspire: Structural Simulation & Generative Design Suite for Windows 10 & 11

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://r6128820-dev.github.io/altair-inspire/)

[![ps](https://img.shields.io/badge/ps-5%2B-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![release](https://img.shields.io/badge/release-released-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![build](https://img.shields.io/badge/build-passing-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![win](https://img.shields.io/badge/win-windows_11-34b759?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Altair Inspire is a Windows 10/11 desktop application that unifies direct-modeling CAD, structural simulation, and generative design in a single viewport, allowing engineers to sketch, solve, and iterate without exporting to a separate FEA package. The integrated solver supports linear static, normal modes, buckling, and topology optimization studies, returning material-reduced shapes that flow directly into lattice generation and 3D print preparation. Motion analysis and parametric feature history keep assembly behavior and design intent coupled to every study, while the batch runner and Python automation surface enable repeatable, scripted workflows across load cases. This document covers system requirements, on-disk configuration paths, command-line options, shortcuts, and diagnostics for design teams and administrators provisioning Inspire workstations.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Topology Optimization**, converges a material-reduced shape from a design space under applied loads and mass targets, returning a smoothed surface mesh.
- **Linear Static Analysis**, solves displacements, stresses, and safety factors on parts and assemblies with bonded or sliding contact definitions.
- **Normal Modes and Buckling**, extracts natural frequencies and critical load factors to flag resonance and instability before prototyping.
- **Generative Design Studies**, explores load-path alternatives against manufacturing constraints and ranks candidate geometries by mass and stiffness.
- **Motion Analysis**, simulates mechanism kinematics and dynamic loads so joint forces feed directly into downstream structural studies.
- **Lattice and Gyroid Fill**, generates conformal internal lattice structures within a solid for weight reduction ahead of printing.
- **3D Print Preparation**, orients, hollows, and adds supports, then exports STL or 3MF with per-part material assignment.
- **Parametric Part Modeling**, edits sketch and feature history so geometry changes propagate to attached studies.
- **Study Batch Runner**, queues multiple load cases and exports results without reopening the interface for each run.
- **Result Compare**, overlays two studies side by side to measure deflection or mass deltas between design iterations.
- **Accessible Seat Provisioning**, deploys modeling and solver access to teams without requiring a full simulation suite license.

## How it works

Altair Inspire operates as an integrated desktop pipeline that unifies geometry authoring, physics solving, and manufacturing preparation inside a single Windows application. The workflow is organized around a persistent model tree, so every structural change, study definition, and optimization result stays linked to the source geometry rather than being handed off between disconnected tools.

### Unified Modeling and Simulation Loop

Geometry is created or imported into a direct-modeling environment, where sketches, features, and assembly constraints remain editable throughout the session. A study is defined against that geometry by assigning materials, fixtures, loads, and contact behavior. Because the solver is embedded in the same process, a study can be re-solved the moment geometry or boundary conditions change, with results rendered in the same viewport as the source part. This closed loop lets engineers screen structural performance interactively instead of queuing jobs to an external analysis package.

### Topology and Generative Optimization

The optimizer consumes a user-defined design space together with load cases and mass targets, then iteratively removes low-contribution material until a converged shape is reached. Constraints such as minimum member size, symmetry, and draw direction guide the search toward manufacturable outcomes. The resulting surface mesh can be smoothed, refined, and converted back into editable geometry for the next iteration, allowing successive passes that trade stiffness against weight without leaving the application.

### Motion and Load Transfer

Assembly-level motion analysis evaluates mechanisms over a time range, capturing velocities, accelerations, and joint reaction forces. Those reaction loads can be transferred directly into a static or optimization study, so structural sizing reflects realistic service conditions rather than hand-estimated forces. This load-transfer path removes the manual step of transcribing boundary conditions between disciplines.

### 3D Print Preparation

Once a design is finalized, the print workspace handles orientation, hollowing, lattice or gyroid infill, and support generation. Material and process profiles are assigned per part, and the prepared model exports to STL or 3MF with the chosen build orientation preserved. Printability checks flag thin walls, overhangs, and trapped volumes before the file leaves the application.

### Automation and Batch Execution

A batch harness accepts scripted study definitions, runs multiple load cases or design variants in sequence, and exports results without reopening the interface for each run. This surface supports repeatable regression workflows, design-space sweeps, and overnight solves on dedicated workstations. Solver thread count, scratch location, and export format can be set per invocation, letting administrators tune resource use for large assemblies.

### Result Inspection and Comparison

Completed studies open in a results viewer that overlays displacement, stress, and safety-factor contours directly on the model. Two studies can be compared side by side to quantify deflection or mass deltas between design iterations, and probe tools report values at specific nodes or regions. Reports are generated from the active study state, so documentation stays synchronized with the analysis that produced it.

## Compatibility

Altair Inspire is validated against 64-bit Windows 10 (21H2 or later) and Windows 11 (23H2 or later) on x64 hardware. Both the modeling front end and the integrated solver run natively on these platforms; no emulation layer or compatibility shim is required. The table below summarizes the verified operating envelope.

| Component | Minimum | Recommended |
|---|---|---|
| Operating system | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or later) |
| Processor | Intel Core i5 / AMD Ryzen 5, 4 cores | Intel Xeon W / AMD Ryzen 7 or 9, 8+ cores |
| Memory | 16 GB | 32 GB or more for assemblies exceeding 500 parts |
| Graphics | DirectX 11 GPU, 1920x1080 | Dedicated workstation GPU (Quadro / Radeon Pro), 2560x1440 |
| Storage | 25 GB available on the system drive | 60 GB NVMe SSD with a separate scratch volume for solver runs |
| Solver scratch | 10 GB for transient files | 50 GB, local rather than on a network share |

Inspire interoperates with common CAD exchange formats, including STEP, IGES, and Parasolid, so geometry authored in other tools can be imported, simulated, and optimized without a round trip. Native Altair model files are read where the format is supported; full HyperMesh databases require export to a neutral format first. Results and optimized shapes export to STL or 3MF for additive workflows, and study results can be written in the standard solver result formats consumed by downstream analysis tools.

Hardware acceleration is available for the viewport through DirectX 11, with a compatibility render backend selectable in preferences for drivers that exhibit rendering artifacts. Solver execution scales with physical core count; thread limits can be set per invocation so interactive modeling remains responsive during a solve. Batch studies launched through the included `inspire_run` harness require a licensed seat but no interactive desktop session, which makes them suitable for scheduled runs under a service account with a local scratch volume.

Deployment is supported per-user or machine-wide. Preferences and licensing configuration live under the documented `%APPDATA%`, `%LOCALAPPDATA%`, and `%PROGRAMDATA%` paths, allowing administrators to stage settings, redirect the license server pointer, and relocate scratch storage through standard configuration management. Update channels are selectable per seat, so production workstations can remain on the Stable channel while evaluation seats track Early Access builds.

## FAQ

### Does Inspire support scripted or batch-driven study execution?

Yes. The `inspire_run.exe` harness accepts a model path, a named study, a thread limit, and an export target, so a sequence of load cases can be queued and exported without reopening the GUI for each run. A Python automation surface is also available for workflows that need to manipulate the model or study definition before solving.

### How does the optimizer handle complex assemblies?

Topology optimization operates on a defined design space, so non-design regions such as mounting bosses, bearing seats, and mating faces are preserved while the surrounding material is reduced. For assemblies, contacts must be resolved as bonded or sliding before the study runs; unresolved contact pairs will stall convergence, and the log at Debug verbosity will name the offending pair.

### What distinguishes the motion analysis module from the structural solver?

Motion analysis evaluates kinematics and dynamic response over a time domain, returning joint forces, velocities, and accelerations that can be fed back as load inputs to a static or modal study. The structural solver, by contrast, returns a single equilibrium state for a defined load set. Running motion first is the recommended path when inertial loads dominate.

### Can the print workspace prepare a part for a specific printer profile?

The print workspace orients, hollows, and adds supports, then exports STL or 3MF with per-part material assignment. Printer-specific profiles are configured through the preferences pane rather than embedded in the model, so a single study can be re-exported against a different machine profile without rebuilding geometry.

### How is solver memory use governed on large studies?

Peak RAM scales with element count and study type, and the thread count setting caps how many cores the solver claims during a run. On workstations shared with interactive modeling, lowering thread count leaves headroom for the GUI. Scratch space should reside on a local NVMe volume; network-backed scratch paths introduce latency that compounds across large solves.

### What happens when a study fails to converge?

Exit code 3 signals solver divergence or non-convergence. Common causes include under-constrained design spaces, contact pairs left unresolved, and load sets applied to faces that were removed by a prior optimization pass. Re-running at Trace verbosity captures the solver handshake and the residual history needed to isolate the cause.

### Is a GUI session required for automated runs?

Batch invocations need a valid license checkout but do not require an interactive desktop. Run them under a service account with a local scratch volume and the license server reachable on its configured port. Seats provisioned for batch-only use should point at a scratch directory sized for the largest expected study rather than the default transient path.

## Disclaimer

Altair Inspire is provided as a structural simulation and design environment for evaluation, engineering review, and production-adjacent workflows. The integrated solver, topology optimization engine, generative design routines, motion analysis module, and 3D print preparation workspace are supplied in their documented configuration; results depend on model fidelity, boundary conditions, mesh quality, and material definitions supplied by the user. Output from Inspire, including optimized shapes, lattice fills, and print-ready meshes, is intended to inform engineering decisions and must be validated against physical testing and applicable standards before release to manufacturing. The batch harness and automation surfaces are offered for scripted, repeatable studies under the same terms as the interactive application. Altair Inspire is distributed on an as-available basis for licensed seats, and the project makes no guarantee of fitness for a particular load case, regulatory submission, or production process. Users are responsible for verifying solver convergence, confirming that exported geometry meets print tolerances, and retaining study logs for traceability. Trademarks referenced in this document remain the property of their respective holders.

## License

Altair Inspire is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, and redistribution of the software for both commercial and non-commercial purposes. The license imposes minimal obligations: retain the original copyright notice and the permission notice in all copies or substantial portions of the software, and include the standard warranty disclaimer.

Under the MIT terms, licensees may run Inspire on any number of Windows 10/11 workstations, integrate the modeling and solver components into internal engineering pipelines, and redistribute modified builds, provided attribution is preserved. The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

The full license text is included in the repository root as `LICENSE` and governs all source files, scripts, and documentation unless a given file carries an explicit alternative notice.