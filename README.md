### 🚀 [Click Here to Launch Live Interactive 3D App](https://flyvizion.github.io/proof-morpher/)
# proof-morpher
Zero-dependency 3D topological DAG observatory for auditing Lean 4 proofs, AI reasoning traces, and structured workflows.


ProofMorpher

ProofMorpher is a zero-dependency, single-file HTML5 <canvas> 3D topological graph observatory designed for inspecting and auditing Directed Acyclic Graphs (DAGs)—including Lean 4 formal proofs, multi-agent AI reasoning traces, and hierarchical markdown outlines.
Rather than relying on static 2D layouts, ProofMorpher smoothly morphs the same underlying dependency graph across five data-driven 3D analytical projections, encoding graph topology, topological depth, downstream bottleneck impact, fan-out reuse, and contradiction polarity directly into spatial coordinates.

Key Features

• Zero-Dependency & Offline-Ready: Runs entirely in a single self-contained HTML file (proof-morpher.html) with no external libraries, build steps, or server requirements.
• 5 Data-Driven Analytical Projections:
	1. Spring-Mass Force-Directed Topology: Live Coulomb repulsion and Hooke's law springs to surface coupled sub-proofs and stretched long-range dependencies.
	2. Topological Depth × Bottleneck Impact: Maps longest-path depth vertically while pulling high-impact hinge lemmas toward the focal core.
	3. Spectral Reuse & Dead-End Rings: Arranges nodes into concentric rings by downstream fan-out, isolating unused dead-end steps on the outer rim.
	4. Module & Inductive Depth Torus: Maps detected community clusters around the major ring and topological depth around the minor cross-section.
	5. Contrapositive / Polarity Cut Mirror: Separates constructive derivations from proof-by-contradiction (by_contra / ⊢ False) branches across a central mirror plane.
• Structural Motif & Cyclomatic Diagnostics (Echoes & Bridges): Detects long-range cross-branch jumps, clusters isomorphic structural twins ("echoes") for rapid 3D flight navigation, and computes graph cyclomatic complexity (\(M\)) and multi-scale cyclomatic scaling (\(d_{c}\)).
• Multi-Format Ingestion + Lean 4 InfoTree Exporter: Supports raw .lean files, structured .json graphs, multi-agent AI dialogue/reasoning logs, indented Markdown outlines, and includes ExportProofDAG.lean for exporting ground-truth compiler goalsBefore / goalsAfter states directly from Lean 4's InfoTree.

