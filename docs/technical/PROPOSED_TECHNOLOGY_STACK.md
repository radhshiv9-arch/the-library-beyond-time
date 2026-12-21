# Proposed Technology Stack
## The Library Beyond Time

**Document Type:** Technical Exploration & Technology Evaluation  
**Status:** Proposed — Not Finalized  
**Project:** The Library Beyond Time  
**Last Updated:** 21 December 2026

---

## 1. Purpose

This document maintains a structured list of technologies that may contribute to the development of The Library Beyond Time.

The project is intended to be an experimental, immersive experience combining:

- An explorable 3D Library.
- Interactive, world-integrated knowledge experiences.
- Procedurally generated and evolving environments.
- Independent inhabitants and simulated behaviours.
- Interconnected historical, scientific and cultural knowledge.
- Persistent visitor discoveries and experiences.

The purpose is not to select a complete technology stack prematurely. Instead, candidate technologies will be evaluated through research, prototypes and practical experiments.

**No technology listed in this document should be considered permanently selected.**

## 2. Technology Evaluation Principles

Technology candidates should be evaluated using the following principles:

1. Experience capability — Can the technology support the intended experience?
2. Performance — Can it operate efficiently on reasonable hardware?
3. Flexibility — Can it support experimentation and unconventional implementations?
4. Extensibility — Can the implementation evolve without major restructuring?
5. Interoperability — Can it communicate with other systems and technologies?
6. Development complexity — How much engineering effort does it introduce?
7. Ecosystem maturity — Are its tools, documentation and community sufficiently established?
8. Replaceability — Can we replace the technology without rewriting unrelated systems?

The project will prioritize capability over popularity.

---

# 3. Track A — Real-Time World Rendering

The rendering layer will be responsible for the physical experience of the Library: environments, architecture, lighting, materials, cameras, spatial navigation and visual interactions.

### A1. Three.js

**Category:** JavaScript 3D rendering library  
**Role:** Browser-based 3D environments and custom rendering.

**Why consider it?**

Three.js provides direct control over 3D scenes and rendering within web applications. It is a particularly interesting candidate for creating custom environments and experimenting with procedural graphics.

**Advantages**
- Flexible scene and rendering architecture.
- Strong JavaScript and TypeScript ecosystem.
- Browser-native distribution.
- Supports custom shaders and advanced rendering techniques.
- Can integrate with application-level systems.
- WebGPU renderer offers a modern rendering path with WebGL 2 fallback.

**Disadvantages**
- More engine-level functionality must be implemented manually.
- Complex interaction and world-management systems require additional architecture.
- Large environments require careful asset and performance management.
- Advanced rendering techniques may require substantial graphics engineering.

**Potential application:** The Library's primary 3D environment.

**Evaluation priority:** High.

Documentation: https://threejs.org/docs/

### A2. Babylon.js

**Category:** JavaScript 3D engine  
**Role:** Browser-based interactive 3D experiences.

**Why consider it?**

Babylon.js provides a more integrated engine experience, including scene management, cameras, materials, physics integrations, animation and WebGPU support.

**Advantages**
- Integrated engine functionality.
- WebGL and WebGPU support.
- Scene inspection and debugging tools.
- Built-in interaction and animation systems.
- Physics integrations and character-controller functionality.
- Suitable for complex browser-based 3D experiences.

**Disadvantages**
- More engine conventions and abstractions to understand.
- Less direct control over some implementation decisions than a lower-level library.
- Requires evaluation of its architecture against our desired application structure.

**Potential application:** Alternative primary rendering engine or experimental environment.

**Evaluation priority:** High.

Documentation: https://doc.babylonjs.com/

### A3. Unreal Engine 5

**Category:** Real-time 3D engine  
**Role:** High-fidelity environmental experimentation.

**Why consider it?**

Unreal Engine provides sophisticated rendering capabilities and production-oriented environmental tools. It could help us explore the visual ceiling of the Library.

**Advantages**
- Advanced real-time lighting and rendering.
- Nanite and Lumen capabilities.
- Powerful environmental and cinematic tools.
- Mature animation and interaction systems.
- Strong ecosystem for high-quality 3D production.

**Disadvantages**
- Considerable hardware and resource requirements.
- More complex development and deployment workflow.
- Browser distribution is not its natural strength.
- May introduce unnecessary overhead for a primarily web-oriented experience.

**Potential application:** High-fidelity rendering experiments and visual benchmarking.

**Evaluation priority:** Medium–High.

Documentation: https://dev.epicgames.com/documentation/en-us/unreal-engine/

### A4. Godot

**Category:** Open-source game engine  
**Role:** Lightweight 3D environment and interaction experiments.

**Why consider it?**

Godot offers a relatively lightweight development environment, multiple rendering options and an accessible architecture for experimental 3D experiences.

**Advantages**
- Open-source ecosystem.
- Lightweight editor compared with heavyweight commercial engines.
- Forward+, Mobile and Compatibility renderers.
- Integrated scene and interaction systems.
- Useful for standalone desktop experiments.

**Disadvantages**
- Different development and scripting ecosystem from a JavaScript-first web architecture.
- Browser compatibility renderer has more limited rendering capabilities.
- Some advanced rendering workflows may require custom development.

**Potential application:** Standalone exploration prototypes and alternative engine evaluation.

**Evaluation priority:** Medium.

Documentation: https://docs.godotengine.org/

### A5. WebGPU

**Category:** Modern browser graphics API  
**Role:** Advanced rendering and GPU computation.

**Why consider it?**

WebGPU provides a modern graphics and compute interface for the web. It opens possibilities for custom rendering pipelines, compute shaders and advanced GPU-driven effects.

**Advantages**
- Modern GPU programming model.
- Compute shader support.
- Better access to contemporary graphics capabilities.
- Potential for advanced procedural and particle systems.
- Can work alongside higher-level rendering libraries.

**Disadvantages**
- Browser and hardware support must be validated.
- More low-level graphics engineering.
- Increased shader and debugging complexity.
- Not a complete rendering engine by itself.

**Potential application:** Advanced rendering experiments, environmental effects and procedural computation.

**Evaluation priority:** High.

Documentation: https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API

---

# 4. Track B — Procedural Worlds and 3D Asset Creation

This track investigates how the Library's architecture and environments can be generated, assembled and modified.

### B1. Blender

**Category:** 3D content creation  
**Role:** Architecture, models, materials, animation and environmental assets.

**Advantages**
- Open-source.
- Extensive modelling and sculpting capabilities.
- Procedural Geometry Nodes.
- Animation and material authoring.
- Strong asset-export ecosystem.

**Disadvantages**
- Requires a dedicated asset-production workflow.
- Complex scenes require optimization before runtime use.
- Procedural workflows require additional learning.

**Potential application:** Creation of the Library's architectural assets and reusable environmental elements.

Documentation: https://docs.blender.org/

### B2. Procedural Geometry Systems

**Category:** Procedural generation  
**Candidates:** Blender Geometry Nodes, custom JavaScript geometry systems and Houdini.

**Advantages**
- Reusable architectural generation rules.
- Parameter-driven environments.
- Efficient creation of repetitive structures.
- Possibility of generating variations dynamically.

**Disadvantages**
- Generated geometry can become difficult to control.
- Quality depends heavily on generation rules.
- Runtime generation can introduce performance costs.
- Complex procedural systems require careful testing.

**Potential application:** Shelving systems, architectural patterns, room layouts and unusual spatial structures.

### B3. glTF / GLB

**Category:** 3D asset interchange format  
**Role:** Runtime asset delivery.

**Advantages**
- Standardized asset interchange.
- Supports geometry, materials, textures, cameras and animation.
- Designed for efficient transmission and loading.
- Interoperability across different 3D tools and engines.

**Disadvantages**
- Not an asset-authoring application.
- Some specialized features require extensions.
- Asset complexity and texture sizes still require optimization.

**Potential application:** Common asset format for environments and reusable 3D objects.

Specification: https://www.khronos.org/gltf/

---

# 5. Track C — Spatial Interaction and Experience Systems

This track focuses on how Seekers interact with the Library and how knowledge is presented through physical objects.

### C1. React + TypeScript

**Category:** Application framework and programming language  
**Role:** Application structure, interface composition and experience management.

**Advantages**
- Component-based architecture.
- Strong TypeScript support.
- Extensive ecosystem.
- Suitable for complex interactive interfaces.
- Integrates with React-based 3D rendering libraries.

**Disadvantages**
- Application state and rendering boundaries need deliberate design.
- React should not control every high-frequency 3D operation.
- Large component trees can become unnecessarily complicated.

**Potential application:** Interface shell, menus, research experiences and application-level systems.

### C2. React Three Fiber

**Category:** React-based 3D renderer  
**Role:** Integration between React and Three.js.

**Advantages**
- Declarative 3D scene composition.
- Reusable scene components.
- Integration with React application state.
- Access to the broader Three.js ecosystem.

**Disadvantages**
- Adds another abstraction layer.
- Requires understanding the separation between React updates and real-time rendering.
- Version compatibility must be monitored.

**Potential application:** 3D scene composition if React and Three.js are adopted together.

Documentation: https://r3f.docs.pmnd.rs/

**Version note:** React Three Fiber v9 is the stable line identified in the documentation reviewed for this draft. The v10 documentation describes a newer development line with WebGPU support; its release status should be rechecked before adoption.

### C3. Custom Interaction Systems

**Category:** Application architecture  
**Role:** Object inspection, interaction, navigation and contextual transitions.

**Potential implementation approaches**
- Event-driven interaction systems.
- Finite-state machines.
- Entity-component-system patterns.
- Spatial interaction registries.
- Data-driven interaction definitions.

**Advantages**
- Can be tailored to the Library's unique experience.
- Separates object behaviour from visual representation.
- Enables reusable interactions across different environments.

**Disadvantages**
- Requires deliberate architecture.
- Poorly designed abstractions can introduce unnecessary complexity.
- Must be tested against actual interaction scenarios.

**Potential application:** Interacting with manuscripts, artefacts, doors, instruments and inhabitants.

---

# 6. Track D — Intelligence and Simulation

This track investigates inhabitants, autonomous behaviour, memory and environmental responsiveness.

### D1. Large Language Models

**Category:** Generative AI  
**Role:** Dialogue, interpretation, conversational discovery and intelligent assistance.

**Potential implementation approaches**
- Hosted model APIs.
- Local inference.
- Model-independent integration layer.
- Retrieval-augmented generation.

**Advantages**
- Flexible dialogue and interpretation.
- Natural language interaction.
- Ability to work with large knowledge collections.
- Can support diverse inhabitant personalities and perspectives.

**Disadvantages**
- Potential factual inaccuracies.
- Latency and inference costs.
- Dependency on external providers when using hosted models.
- Requires safeguards around historical accuracy and fictional content.

**Potential application:** Inhabitant dialogue and contextual assistance.

**Technology selection:** Deferred.

### D2. Agent and Behaviour Systems

**Category:** Autonomous simulation  
**Role:** Independent inhabitant behaviour and interaction.

**Candidate approaches**
- Finite-state machines.
- Behaviour trees.
- Utility-based AI.
- Goal-oriented action planning.
- LLM-assisted agents.

**Advantages**
- Supports inhabitants with distinct motivations.
- Enables independent actions and relationships.
- Allows deterministic behaviour where appropriate.
- Can combine traditional simulation with generative AI.

**Disadvantages**
- Complex behaviour is difficult to validate.
- LLM-driven behaviour can be unpredictable.
- Persistent simulation introduces additional state-management requirements.

**Potential application:** Inhabitants with independent opinions, memories and evolving relationships.

### D3. Memory and Knowledge Retrieval

**Category:** Retrieval and contextual memory  
**Role:** Giving inhabitants access to relevant records and previous interactions.

**Candidates**
- PostgreSQL.
- Vector search through pgvector.
- Dedicated graph databases.
- Retrieval and ranking pipelines.

**Advantages**
- Enables context-aware conversations.
- Supports persistent information retrieval.
- Allows relationships between inhabitants and knowledge records.

**Disadvantages**
- Retrieval quality requires evaluation.
- Vector similarity alone does not establish historical truth.
- Multiple storage systems introduce operational complexity.

**Potential application:** Inhabitant memory, contextual dialogue and discovery assistance.

---

# 7. Track E — Knowledge Architecture

The knowledge system is fundamental to the Library's identity. It must preserve sources, historical context, interpretations, uncertainty and relationships.

### E1. PostgreSQL

**Category:** Relational database  
**Role:** Structured knowledge and persistent application data.

**Advantages**
- Mature relational database.
- Transactions and data integrity.
- Flexible JSONB support.
- Strong ecosystem.
- Can support pgvector.

**Disadvantages**
- Requires schema design and database management.
- Complex graph traversal may require additional modelling.
- Operational infrastructure may be unnecessary during early prototypes.

**Potential application:** Historical records, artefacts, visitor discoveries and persistent state.

Documentation: https://www.postgresql.org/docs/

### E2. Neo4j

**Category:** Graph database  
**Role:** Knowledge relationships and graph exploration.

**Advantages**
- Natural representation of interconnected knowledge.
- Expressive graph traversal.
- Useful for discovering relationships across civilizations, events and people.
- Graph visualization and exploration ecosystem.

**Disadvantages**
- Introduces another database and operational dependency.
- May duplicate functionality that can initially be implemented using relational tables.
- Requires evaluation against actual graph-query workloads.

**Potential application:** Experimental knowledge graph and relationship exploration.

Documentation: https://neo4j.com/docs/

### E3. RDF and Semantic Web Technologies

**Category:** Semantic data representation  
**Role:** Formal representation of knowledge and relationships.

**Advantages**
- Explicit semantic relationships.
- Established vocabulary and ontology concepts.
- Useful for representing provenance and complex knowledge relationships.
- Interoperability potential.

**Disadvantages**
- Higher modelling complexity.
- Requires ontology and vocabulary design.
- May be excessive for the initial district.

**Potential application:** Advanced knowledge representation experiments.

### E4. Markdown and Structured Content

**Category:** Content representation  
**Role:** Authoring and maintaining initial knowledge collections.

**Advantages**
- Human-readable.
- Version-control friendly.
- Easy to review and edit.
- Suitable for early content development.

**Disadvantages**
- Relationships require additional metadata.
- Large collections need indexing and validation.
- Not sufficient by itself for every runtime query.

**Potential application:** Initial knowledge records, historical research and worldbuilding content.

---

# 8. Cross-Cutting Technologies

These technologies may support multiple exploration tracks.

| Technology | Potential role | Evaluation |
|---|---|---|
| Vite | Frontend development and bundling | High |
| TypeScript | Application and system development | High |
| Zustand | Client-side state management | Medium–High |
| Web Workers | Background computation | Medium–High |
| Web Audio API | Environmental and spatial audio | High |
| WebSockets | Real-time communication | Medium |
| Python / FastAPI | Backend services and experimentation | Medium–High |
| Docker | Reproducible development environments | Medium |
| Git LFS | Large binary asset versioning | Medium |
| OpenTelemetry | Observability and performance diagnostics | Medium |

These are supporting candidates, not mandatory dependencies.

---

# 9. Preliminary Candidate Comparison

| Technology | Primary strength | Main concern |
|---|---|---|
| Three.js | Rendering flexibility | More systems to build |
| Babylon.js | Integrated web 3D engine | Engine abstraction |
| Unreal Engine 5 | High visual fidelity | Hardware and deployment overhead |
| Godot | Lightweight standalone experimentation | Web rendering limitations |
| WebGPU | Advanced GPU capabilities | Compatibility and complexity |
| Blender | Asset production and procedural geometry | Asset pipeline effort |
| React Three Fiber | Declarative 3D integration | Additional abstraction |
| PostgreSQL | Structured persistent data | Schema and operations |
| Neo4j | Knowledge relationships | Additional infrastructure |
| LLM APIs | Flexible conversational intelligence | Cost and reliability |

This comparison is qualitative and will be revised as experiments produce evidence.

---

# 10. Proposed Evaluation Methodology

Each candidate should be evaluated through a small, controlled prototype.

### Suggested evaluation dimensions

| Criterion | What to investigate |
|---|---|
| Performance | CPU, GPU, memory and loading behaviour |
| Visual quality | Lighting, materials, shadows and atmosphere |
| Interaction | Navigation, object inspection and responsiveness |
| Complexity | Development effort and architectural overhead |
| Extensibility | Ability to support new environments and systems |
| Compatibility | Browser, operating system and hardware support |
| Maintainability | Documentation, debugging and ecosystem health |

### Technology adoption statuses

- **Proposed:** Identified as a candidate.
- **Under Investigation:** Research or prototype work started.
- **Validated:** Demonstrated to satisfy a specific requirement.
- **Adopted:** Selected for an actual project implementation.
- **Deferred:** Interesting but not currently required.
- **Rejected:** Evaluated and found unsuitable for the intended role.

---

# 11. Proposed First Experiment

## LAB-01 — The First Hall

**Objective:** Build a small but convincing, explorable environment representing the first physical space of the Library.

### Requirements

- Monumental architectural environment.
- Mixed exploration and navigation.
- Interactive objects.
- One diegetic knowledge interaction.
- Atmospheric lighting and sound.
- Performance testing on ordinary hardware.

### Candidate technologies

- Three.js.
- Babylon.js.
- Unreal Engine 5.
- Godot.

The experiment should compare appropriate candidates without requiring all four implementations to be completed.

### Expected deliverables

1. Working prototype.
2. Architecture notes.
3. Performance measurements.
4. Visual and interaction evaluation.
5. Identified limitations.
6. Recommendation for subsequent experimentation.

No production engine is selected by this experiment alone.

---

# 12. Current Position

The Library Beyond Time will follow a frontier-oriented technology exploration strategy.

The current direction is:

- Web-first remains a possibility, not a locked decision.
- 3D rendering is a core capability.
- Procedural generation is worth investigating.
- Knowledge interactions should remain integrated with the world.
- Intelligence and simulation should be explored selectively.
- Historical accuracy and knowledge provenance are essential.
- Technology choices will be evidence-driven.

**Guiding principle:**

> Experiment freely at the edges. Keep the core architecture understandable and replaceable.

The objective is not to build the project using the greatest number of technologies. It is to discover the most appropriate technologies for creating the experience we envision.

---

## 13. Reference Documentation

- Three.js: https://threejs.org/docs/
- Babylon.js: https://doc.babylonjs.com/
- Unreal Engine: https://dev.epicgames.com/documentation/en-us/unreal-engine/
- Godot: https://docs.godotengine.org/
- WebGPU: https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API
- Blender: https://docs.blender.org/
- Khronos glTF: https://www.khronos.org/gltf/
- React Three Fiber: https://r3f.docs.pmnd.rs/
- PostgreSQL: https://www.postgresql.org/docs/
- Neo4j: https://neo4j.com/docs/

**Document maintenance:** Update this document as technologies are investigated, prototypes are completed and architecture decisions are accepted.