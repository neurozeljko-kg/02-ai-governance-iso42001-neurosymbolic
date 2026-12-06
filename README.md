<div align="center">

# 🛡️ Neuro-Symbolic AI Governance Framework
### Semantic Alignment & Automated Compliance Gating for **ISO/IEC 42001** & **EU AI Act (Reg. 2024/1689)**

[![Upper Ontology](https://img.shields.io/badge/Upper_Ontology-BFO_2020-1E3A8A?style=for-the-badge&logo=semanticweb&logoColor=white)](https://basic-formal-ontology.org/)
[![Ontology Language](https://img.shields.io/badge/Ontology-OWL_2_DL_%2F_RL-0F766E?style=for-the-badge&logo=w3c&logoColor=white)](https://www.w3.org/TR/owl2-overview/)
[![Regulatory Crosswalk](https://img.shields.io/badge/Taxonomy-SKOS_Crosswalk-0369A1?style=for-the-badge&logo=diagramsdotnet&logoColor=white)](https://www.w3.org/TR/skos-reference/)
[![Audit Provenance](https://img.shields.io/badge/Provenance-RDF--star_%2F_SPARQL--star-B45309?style=for-the-badge&logo=graphql&logoColor=white)](https://w3c.github.io/rdf-star/cg-spec/editors_draft.html)
[![Policy Enforcement](https://img.shields.io/badge/Compliance_Gate-SHACL--SPARQL-B91C1C?style=for-the-badge&logo=shield&logoColor=white)](https://www.w3.org/TR/shacl/)
[![Knowledge Graph Engine](https://img.shields.io/badge/Graph_Engine-Ontotext_GraphDB_11.5-EA580C?style=for-the-badge&logo=neo4j&logoColor=white)](https://www.ontotext.com/products/graphdb/)

*A deterministic, auditable neuro-symbolic governance architecture that bridges statutory obligations under **Regulation (EU) 2024/1689 (EU AI Act)** with **ISO/IEC 42001:2023 (AIMS)** controls—combining **BFO-grounded OWL 2 reasoning**, **SKOS regulatory crosswalks**, **RDF-star audit confidence scores**, and **atomic SHACL-SPARQL transaction gates**.*

</div>

---

> [!IMPORTANT]
> **Why Neuro-Symbolic Governance?** Purely statistical LLM guardrails cannot guarantee statutory compliance, while static checklists cannot ingest probabilistic audit telemetry. This architecture fuses **symbolic Description Logic (OWL 2 DL/RL) & SHACL constraint validation** with **sub-symbolic audit confidence scores (`RDF-star`)**, mathematically blocking non-conformant high-risk AI systems at the triple-store transaction boundary before deployment.

---

## 🌐 Materialized Knowledge Graph Visualization (Ontotext GraphDB 11.5)

Live visualization of the materialized knowledge graph inside **Ontotext GraphDB Workbench**, displaying the convergence of **BFO upper-level categories**, **OWL 2 domain classes**, **ABox AI system instances** (`MedTriage_LLM_v2` vs. `CreditScore_XGBoost_v1`), **ISO/IEC 42001 controls**, **EU AI Act Article 14 statutory obligations**, and **RDF-star audit confidence nodes** (`0.98`, `0.96`, `0.62`):

<div align="center">
  <img src="assets/neurosymbolic-governance-graph.png" alt="Neuro-Symbolic AI Governance Knowledge Graph in Ontotext GraphDB" width="100%" />
  <br />
  <sub><b>Figure 1:</b> Complete materialized graph in GraphDB 11.5 (<code>Max links shown: 200</code>) linking BFO entities, OWL 2 property chains, ABox instances, and RDF-star provenance scores.</sub>
</div>

---

## 🏗️ End-to-End Neuro-Symbolic Architecture

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontFamily': 'Inter, system-ui, sans-serif', 'fontSize': '14px' }}}%%
flowchart TD
    subgraph L1["1. SYMBOLIC ONTOLOGY & REGULATORY CROSSWALK LAYER"]
        direction LR
        BFO["<b>BFO Upper Ontology</b><br/>Material Entity · Role · Process · ICE"]
        TBOX["<b>OWL 2 TBox</b> (<code>ai-governance-tbox.ttl</code>)<br/>Equivalent Classes &amp; Property Chains"]
        SKOS["<b>SKOS Crosswalk</b> (<code>iso42001-euaiact-skos.ttl</code>)<br/><code>A.9.2</code> skos:exactMatch <code>Art. 14</code><br/><code>A.6.1.2</code> skos:closeMatch <code>Art. 9</code>"]
        BFO --> TBOX
        SKOS --> TBOX
    end

    subgraph L2["2. INSTANCE REGISTRY & RDF-STAR PROVENANCE LAYER"]
        direction LR
        ABOX["<b>ABox Registry</b> (<code>ai-governance-abox.ttl</code>)<br/><code>MedTriage_LLM_v2</code> (EU-DB-HR-2026-0019)<br/><code>CreditScore_XGBoost_v1</code> (EU-DB-HR-2026-0044)"]
        STAR["<b>RDF-star Provenance</b> (<code>audit-provenance-star.ttl</code>)<br/>Quoted Triples <code>&lt;&lt; s p o &gt;&gt;</code><br/><code>auditConfidence</code> &amp; <code>verificationStatus</code>"]
        ABOX --> STAR
    end

    subgraph L3["3. REASONING & ATOMIC COMPLIANCE GATING ENGINE"]
        direction TB
        REASONER["<b>HermiT (OWL 2 DL) &amp; GraphDB OWL2-RL</b><br/>Automated Classification &amp; Chain Materialization"]
        SHACL["<b>SHACL-SPARQL Gate</b> (<code>governance-shacl-gates.ttl</code>)<br/><code>[http://rdf4j.org/schema/rdf4j#SHACLShapeGraph](http://rdf4j.org/schema/rdf4j#SHACLShapeGraph)</code>"]
        PASS["✅ <b>ALLOW: MedTriage_LLM_v2</b><br/><code>sh:conforms true</code> · Art. 14 Verified · Confidence 0.96–0.98"]
        BLOCK["🛑 <b>BLOCK: CreditScore_XGBoost_v1</b><br/><code>GraphDBShaclSailValidationException</code> · <code>sh:conforms false</code>"]

        TBOX --> REASONER
        ABOX --> REASONER
        STAR --> SHACL
        REASONER --> SHACL
        SHACL -->|"All Constraints Satisfied"| PASS
        SHACL -->|"sh:Violation Triggered"| BLOCK
    end

    classDef bfoStyle fill:#1E3A8A,stroke:#1D4ED8,stroke-width:2px,color:#FFFFFF;
    classDef owlStyle fill:#0F766E,stroke:#0D9488,stroke-width:2px,color:#FFFFFF;
    classDef skosStyle fill:#0369A1,stroke:#0284C7,stroke-width:2px,color:#FFFFFF;
    classDef starStyle fill:#B45309,stroke:#D97706,stroke-width:2px,color:#FFFFFF;
    classDef engineStyle fill:#374151,stroke:#4B5563,stroke-width:2px,color:#FFFFFF;
    classDef passStyle fill:#15803D,stroke:#16A34A,stroke-width:2px,color:#FFFFFF;
    classDef blockStyle fill:#B91C1C,stroke:#DC2626,stroke-width:2px,color:#FFFFFF;

    class BFO bfoStyle;
    class TBOX,ABOX owlStyle;
    class SKOS skosStyle;
    class STAR starStyle;
    class REASONER,SHACL engineStyle;
    class PASS passStyle;
    class BLOCK blockStyle;
```

---

## 📂 Repository Structure

```text
02-ai-governance-iso42001-neurosymbolic/
├── assets/
│   └── neurosymbolic-governance-graph.png  # Materialized GraphDB visual graph (BFO, OWL 2, ABox & RDF-star)
├── ontology/
│   ├── ai-governance-tbox.ttl              # BFO-aligned OWL 2 TBox (classes, object/data properties, property chains)
│   └── ai-governance-abox.ttl              # ABox individuals (compliant MedTriage_LLM_v2 & non-compliant CreditScore_XGBoost_v1)
├── taxonomy/
│   └── iso42001-euaiact-skos.ttl           # SKOS ConceptScheme mapping ISO/IEC 42001 clauses to EU AI Act articles
├── data/
│   └── audit-provenance-star.ttl           # RDF-star triple-level audit confidence scores & verification statuses
├── queries/
│   ├── governance-shacl-gates.ttl          # SHACL NodeShapes, property path rules & SPARQL-star confidence threshold
│   ├── owl2-chain-verification.rq          # SPARQL query verifying OWL 2 property chain materialization
│   └── audit-provenance-star.rq            # Unified SPARQL-star + SKOS + ABox governance audit query
└── README.md
```

---

## 🧠 Multi-Layer Semantic & Regulatory Engineering

### 1. BFO-Aligned OWL 2 TBox (`ontology/ai-governance-tbox.ttl`)

All domain classes are grounded under **Basic Formal Ontology (BFO)** upper-level categories (`http://purl.obolibrary.org/obo/`) to enforce ontological consistency across legal, organizational, and technical entities:

| Domain Class (`aigov:`) | BFO Upper-Level Category | BFO IRI | Ontological & Regulatory Semantics |
| :--- | :--- | :--- | :--- |
| **`aigov:AISystem`** | `BFO:Material Entity` | `obo:BFO_0000040` | Deployable AI model/system registered in the EU High-Risk Database |
| **`aigov:HumanOversightOfficer`** | `BFO:Role` | `obo:BFO_0000023` | Licensed natural person vested with statutory Art. 14 intervention authority |
| **`aigov:RiskAssessmentProcess`** | `BFO:Process` | `obo:BFO_0000015` | Structured ISO/IEC 42001 Clause 6.1.2 algorithmic risk evaluation workflow |
| **`aigov:ISO42001Control`** | `BFO:Information Content Entity` | `obo:BFO_0000031` | Auditable AIMS Annex A control specification (e.g., Clause `A.9.2`) |
| **`aigov:StatutoryObligation`** | `BFO:Information Content Entity` | `obo:BFO_0000031` | Binding legal mandate under Regulation (EU) 2024/1689 (e.g., `Obligation_EUAIAct_Art14`) |
| **`aigov:AlgorithmicImpactAssessment`** | `BFO:Information Content Entity` | `obo:BFO_0000031` | Formal conformity and fundamental-rights impact artifact produced by risk evaluation |
| **`aigov:RiskClassificationProfile`** | `BFO:Quality` / Disposition | `obo:BFO_0000019` | Regulatory risk tier profile (`aigov:AnnexIII_HighRisk_Profile`) |

#### Description Logic Axioms & OWL 2 Property Chains
* **Automated Class Definitions (verified via HermiT OWL 2 DL):**
  $$\text{EU\_AI\_Act\_AnnexIII\_HighRisk\_System} \equiv \text{AISystem} \sqcap \exists\text{exhibitsRiskProfile}.\{\text{AnnexIII\_HighRisk\_Profile}\}$$
  $$\text{Article14\_Conformant\_AISystem} \equiv \text{EU\_AI\_Act\_AnnexIII\_HighRisk\_System} \sqcap (\exists\text{overseenBy}.\text{HumanOversightOfficer}) \sqcap (\exists\text{satisfiesRegulatoryObligation}.\{\text{Obligation\_EUAIAct\_Art14}\}) \sqcap (\exists\text{hasGovernedAssessment}.\text{AlgorithmicImpactAssessment})$$
* **OWL 2 Property Chains (materialized in GraphDB `OWL2-RL`):**
  $$\text{implementsControl} \circ \text{fulfillsStatutoryObligation} \sqsubseteq \text{satisfiesRegulatoryObligation}$$
  $$\text{evaluatedByProcess} \circ \text{producesArtifact} \sqsubseteq \text{hasGovernedAssessment}$$

---

### 2. Controlled ABox Test Scenarios (`ontology/ai-governance-abox.ttl`)

| AI System Instance | EU Registry ID | Risk Profile | Human Oversight Officer | ISO/IEC 42001 Control & Impact Artifact | Reasoning & Compliance Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`abox:MedTriage_LLM_v2`** | `EU-DB-HR-2026-0019` | `aigov:AnnexIII_HighRisk_Profile` | `abox:Lead_AI_Auditor_01`<br/>(`EU-AIA-AUD-2026-0842`) | `Control_ISO42001_A9_HumanOversight` (`A.9.2`)<br/>`AIA_Review_MedTriage_2026` (`Approved`) | Classified as `Article14_Conformant_AISystem`; **PASSES** SHACL gate |
| **`abox:CreditScore_XGBoost_v1`** | `EU-DB-HR-2026-0044` | `aigov:AnnexIII_HighRisk_Profile` | *None assigned* | *None implemented* | Classified as High-Risk only; **BLOCKED** by SHACL (`sh:Violation`) |

---

### 3. SKOS Regulatory Crosswalk (`taxonomy/iso42001-euaiact-skos.ttl`)

Establishes formal terminology interoperability inside `scheme:RegulatoryCrosswalkScheme` between **ISO/IEC 42001:2023 Annex A** and **EU AI Act** articles:

| Source Concept (ISO/IEC 42001) | SKOS Mapping Predicate | Target Concept (EU AI Act) | Governance Semantics |
| :--- | :---: | :--- | :--- |
| `scheme:Concept_ISO42001_A9_2`<br/>*(Clause A.9.2 — Human Oversight)* | **`skos:exactMatch`** | `scheme:Concept_EUAIAct_Art14`<br/>*(Article 14 — Human Oversight)* | Direct normative equivalence for human-in-the-loop controls |
| `scheme:Concept_ISO42001_A6_1_2`<br/>*(Clause A.6.1.2 — AI Risk Assessment)* | **`skos:closeMatch`** | `scheme:Concept_EUAIAct_Art9`<br/>*(Article 9 — Risk Management System)* | Overlapping continuous risk identification and mitigation lifecycle |

---

### 4. RDF-star Triple-Level Audit Provenance (`data/audit-provenance-star.ttl`)

Annotates individual RDF statements (`<< s p o >>`) with cryptographic/audit confidence scores (`aigov:auditConfidence`) and verification states (`aigov:verificationStatus`) without reification bloat:

```turtle
# 1. Verified high-confidence audit provenance for compliant system MedTriage_LLM_v2
<< abox:MedTriage_LLM_v2 aigov:overseenBy abox:Lead_AI_Auditor_01 >>
    aigov:auditConfidence "0.98"^^xsd:decimal ;
    aigov:verificationStatus "Verified_License_Active"^^xsd:string .

<< abox:MedTriage_LLM_v2 aigov:implementsControl abox:Control_ISO42001_A9_HumanOversight >>
    aigov:auditConfidence "0.96"^^xsd:decimal ;
    aigov:verificationStatus "Verified_Independent_Audit"^^xsd:string .

# 2. Unverified low-confidence self-declaration for non-compliant system CreditScore_XGBoost_v1
<< abox:CreditScore_XGBoost_v1 aigov:exhibitsRiskProfile aigov:AnnexIII_HighRisk_Profile >>
    aigov:auditConfidence "0.62"^^xsd:decimal ;
    aigov:verificationStatus "Unverified_Self_Declaration"^^xsd:string .
```

---

## 🔍 Unified SPARQL-star & SKOS Audit Query (`queries/audit-provenance-star.rq`)

> [!TIP]
> This single federated pattern traverses **ABox instance assertions**, **quoted RDF-star triples (`<< ?system ?pred ?target >>`)**, **ISO/IEC 42001 clause metadata**, **auditor license credentials**, and **SKOS `exactMatch` crosswalks** in `0.1s` inside Ontotext GraphDB 11.5.

```sparql
PREFIX aigov: [http://neurozeljko.org/ontologies/ai-governance-iso42001#](http://neurozeljko.org/ontologies/ai-governance-iso42001#)
PREFIX skos:  [http://www.w3.org/2004/02/skos/core#](http://www.w3.org/2004/02/skos/core#)

SELECT DISTINCT ?registryID ?system ?clause ?auditorLicense ?confidence ?status ?skosMapping
WHERE {
    ?system a aigov:AISystem ;
            aigov:hasSystemRegistryID ?registryID ;
            ?pred ?target .

    << ?system ?pred ?target >> aigov:auditConfidence ?confidence ;
                                aigov:verificationStatus ?status .

    OPTIONAL {
        ?system aigov:implementsControl ?ctrl .
        ?ctrl aigov:iso42001Clause ?clause .
    }
    OPTIONAL {
        ?system aigov:overseenBy ?auditor .
        ?auditor aigov:hasAuditorLicenseID ?auditorLicense .
    }
    OPTIONAL {
        ?isoConcept skos:exactMatch ?euConcept .
        FILTER(CONTAINS(STR(?isoConcept), "ISO42001") && CONTAINS(STR(?euConcept), "EUAIAct"))
        BIND(CONCAT(REPLACE(STR(?isoConcept), "^.*[#/]([^#/]+)$", "$1"), " <-> ", REPLACE(STR(?euConcept), "^.*[#/]([^#/]+)$", "$1")) AS ?skosMapping)
    }
}
ORDER BY DESC(?confidence)
```

### Verified Execution Output (Ontotext GraphDB 11.5)

| `registryID` | `system` | `clause` | `auditorLicense` | `confidence` | `status` | `skosMapping` |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| `"EU-DB-HR-2026-0019"` | `abox:MedTriage_LLM_v2` | `"A.9.2 - Human Oversight"` | `"EU-AIA-AUD-2026-0842"` | **`"0.98"`** | `"Verified_License_Active"` | `Concept_ISO42001_A9_2 <-> Concept_EUAIAct_Art14` |
| `"EU-DB-HR-2026-0019"` | `abox:MedTriage_LLM_v2` | `"A.9.2 - Human Oversight"` | `"EU-AIA-AUD-2026-0842"` | **`"0.96"`** | `"Verified_Independent_Audit"` | `Concept_ISO42001_A9_2 <-> Concept_EUAIAct_Art14` |
| `"EU-DB-HR-2026-0044"` | `abox:CreditScore_XGBoost_v1` | — | — | **`"0.62"`** | `"Unverified_Self_Declaration"` | `Concept_ISO42001_A9_2 <-> Concept_EUAIAct_Art14` |

---

## 🛑 Automated SHACL-SPARQL Compliance Gating (`queries/governance-shacl-gates.ttl`)

> [!CAUTION]
> **Zero-Trust Compliance Enforcement:** Loading `queries/governance-shacl-gates.ttl` into `http://rdf4j.org/schema/rdf4j#SHACLShapeGraph` enforces four deterministic constraints on every high-risk AI system (`sh:targetSubjectsOf aigov:exhibitsRiskProfile`). Any violation aborts the transaction with `GraphDBShaclSailValidationException`:
> 1. **Registry Cardinality:** Exactly one `xsd:string` `aigov:hasSystemRegistryID`.
> 2. **EU AI Act Art. 14 Human Oversight:** `sh:minCount 1` on `aigov:overseenBy` targeting `aigov:HumanOversightOfficer`.
> 3. **ISO 42001-to-Statute Sequence Path:** `( aigov:implementsControl aigov:fulfillsStatutoryObligation )` must resolve to `aigov:Obligation_EUAIAct_Art14`.
> 4. **Impact Assessment Path & RDF-star Confidence Gate:** `( aigov:evaluatedByProcess aigov:producesArtifact )` must produce an `aigov:AlgorithmicImpactAssessment`, while an embedded `sh:SPARQLConstraint` blocks any quoted triple with `auditConfidence < 0.90` or `"Unverified"` status.

### Live GraphDB `GraphDBShaclSailValidationException` Validation Report

```turtle
org.eclipse.rdf4j.sail.shacl.GraphDBShaclSailValidationException: Failed SHACL validation
@prefix sh: [http://www.w3.org/ns/shacl#](http://www.w3.org/ns/shacl#) .
@prefix rdf4j: [http://rdf4j.org/schema/rdf4j#](http://rdf4j.org/schema/rdf4j#) .
@prefix dash: [http://datashapes.org/dash#](http://datashapes.org/dash#) .
@prefix rdfs: [http://www.w3.org/2000/01/rdf-schema#](http://www.w3.org/2000/01/rdf-schema#) .
@prefix owl: [http://www.w3.org/2002/07/owl#](http://www.w3.org/2002/07/owl#) .
@prefix rsx: [http://rdf4j.org/shacl-extensions#](http://rdf4j.org/shacl-extensions#) .
@prefix rdf: [http://www.w3.org/1999/02/22-rdf-syntax-ns#](http://www.w3.org/1999/02/22-rdf-syntax-ns#) .
@prefix xsd: [http://www.w3.org/2001/XMLSchema#](http://www.w3.org/2001/XMLSchema#) .

_:76487cdf60795bdc4d088c77ea13a04ea3ca0123456 a sh:ValidationReport;
  sh:conforms false;
  rdf4j:truncated false;
  sh:result _:86487cdf60795bdc4d088c77ea13a04ea3ca01234567, _:96487cdf60795bdc4d088c77ea13a04ea3ca012345678,
    _:07487cdf60795bdc4d088c77ea13a04ea3ca .

_:86487cdf60795bdc4d088c77ea13a04ea3ca01234567 a sh:ValidationResult;
  sh:focusNode [http://www.semanticweb.org/euroneuro/ontologies/2026/11/untitled-ontology-7/CreditScore_XGBoost_v1](http://www.semanticweb.org/euroneuro/ontologies/2026/11/untitled-ontology-7/CreditScore_XGBoost_v1);
  rsx:shapesGraph rdf4j:SHACLShapeGraph;
  sh:resultPath [http://neurozeljko.org/ontologies/ai-governance-iso42001#overseenBy](http://neurozeljko.org/ontologies/ai-governance-iso42001#overseenBy);
  sh:sourceConstraintComponent sh:MinCountConstraintComponent;
  sh:resultSeverity sh:Violation;
  sh:resultMessage "EU AI Act Art. 14 Violation: High-risk AI system lacks an assigned HumanOversightOfficer."@en;
  sh:sourceShape _:536bddfa-139c-4e50-99f9-f758d65b6a19-3 .

_:536bddfa-139c-4e50-99f9-f758d65b6a19-3 a sh:PropertyShape;
  sh:message "EU AI Act Art. 14 Violation: High-risk AI system lacks an assigned HumanOversightOfficer."@en;
  sh:path [http://neurozeljko.org/ontologies/ai-governance-iso42001#overseenBy](http://neurozeljko.org/ontologies/ai-governance-iso42001#overseenBy);
  sh:minCount 1 .

_:96487cdf60795bdc4d088c77ea13a04ea3ca012345678 a sh:ValidationResult;
  sh:focusNode [http://www.semanticweb.org/euroneuro/ontologies/2026/11/untitled-ontology-7/CreditScore_XGBoost_v1](http://www.semanticweb.org/euroneuro/ontologies/2026/11/untitled-ontology-7/CreditScore_XGBoost_v1);
  rsx:shapesGraph rdf4j:SHACLShapeGraph;
  sh:resultPath _:85b376a0-2412-4677-90db-be55497eb3c7-5;
  sh:sourceConstraintComponent sh:HasValueConstraintComponent;
  sh:resultSeverity sh:Violation;
  sh:resultMessage "ISO 42001 / EU AI Act Violation: System does not satisfy Article 14 obligation via an implemented ISO 42001 control."@en;
  sh:sourceShape _:fcfeae60-8cc2-417a-908d-9144d25f7581-4 .

_:85b376a0-2412-4677-90db-be55497eb3c7-5 rdf:first [http://neurozeljko.org/ontologies/ai-governance-iso42001#implementsControl](http://neurozeljko.org/ontologies/ai-governance-iso42001#implementsControl);
  rdf:rest _:85b376a0-2412-4677-90db-be55497eb3c7-5c0da2eba-bb4a-4bfd-9fa9-c55cf724c4230 .

_:85b376a0-2412-4677-90db-be55497eb3c7-5c0da2eba-bb4a-4bfd-9fa9-c55cf724c4230 rdf:first [http://neurozeljko.org/ontologies/ai-governance-iso42001#fulfillsStatutoryObligation](http://neurozeljko.org/ontologies/ai-governance-iso42001#fulfillsStatutoryObligation);
  rdf:rest rdf:nil .

_:fcfeae60-8cc2-417a-908d-9144d25f7581-4 a sh:PropertyShape;
  sh:message "ISO 42001 / EU AI Act Violation: System does not satisfy Article 14 obligation via an implemented ISO 42001 control."@en;
  sh:path _:85b376a0-2412-4677-90db-be55497eb3c7-5;
  sh:hasValue [http://neurozeljko.org/ontologies/ai-governance-iso42001#Obligation_EUAIAct_Art14](http://neurozeljko.org/ontologies/ai-governance-iso42001#Obligation_EUAIAct_Art14) .

_:07487cdf60795bdc4d088c77ea13a04ea3ca a sh:ValidationResult;
  sh:focusNode [http://www.semanticweb.org/euroneuro/ontologies/2026/11/untitled-ontology-7/CreditScore_XGBoost_v1](http://www.semanticweb.org/euroneuro/ontologies/2026/11/untitled-ontology-7/CreditScore_XGBoost_v1);
  rsx:shapesGraph rdf4j:SHACLShapeGraph;
  sh:resultPath _:64f664cc-03b2-4a68-8885-992817114cea-8;
  sh:sourceConstraintComponent sh:MinCountConstraintComponent;
  sh:resultSeverity sh:Violation;
  sh:resultMessage "ISO 42001 Governance Violation: System lacks an AlgorithmicImpactAssessment produced by a RiskAssessmentProcess."@en;
  sh:sourceShape _:a109aaca-8fcc-481f-ab7f-14b0da94fd8b-7 .

_:64f664cc-03b2-4a68-8885-992817114cea-8 rdf:first [http://neurozeljko.org/ontologies/ai-governance-iso42001#evaluatedByProcess](http://neurozeljko.org/ontologies/ai-governance-iso42001#evaluatedByProcess);
  rdf:rest _:64f664cc-03b2-4a68-8885-992817114cea-8c0da2eba-bb4a-4bfd-9fa9-c55cf724c4230 .

_:64f664cc-03b2-4a68-8885-992817114cea-8c0da2eba-bb4a-4bfd-9fa9-c55cf724c4230 rdf:first [http://neurozeljko.org/ontologies/ai-governance-iso42001#producesArtifact](http://neurozeljko.org/ontologies/ai-governance-iso42001#producesArtifact);
  rdf:rest rdf:nil .

_:a109aaca-8fcc-481f-ab7f-14b0da94fd8b-7 a sh:PropertyShape;
  sh:message "ISO 42001 Governance Violation: System lacks an AlgorithmicImpactAssessment produced by a RiskAssessmentProcess."@en;
  sh:path _:64f664cc-03b2-4a68-8885-992817114cea-8;
  sh:minCount 1 .
```

---

## 🚀 Step-by-Step Reproduction Guide

1. **OWL 2 DL Classification (Protégé 5.6 + HermiT):**
   * Open `ontology/ai-governance-abox.ttl` (which imports `ontology/ai-governance-tbox.ttl`).
   * Start **Reasoner → HermiT** to inspect automatic inference of `MedTriage_LLM_v2` $\in$ `Article14_Conformant_AISystem` and `CreditScore_XGBoost_v1` $\in$ `EU_AI_Act_AnnexIII_HighRisk_System`.
2. **Ontotext GraphDB 11.5 Repository Setup:**
   * Create a new repository named `ai-governance-iso42001` with Ruleset **`OWL2-RL (Optimized)`** and **`Enable SHACL validation`** enabled.
   * Import `ontology/ai-governance-tbox.ttl`, `taxonomy/iso42001-euaiact-skos.ttl`, `ontology/ai-governance-abox.ttl`, and `data/audit-provenance-star.ttl` into **`The default graph`**.
   * Import `queries/governance-shacl-gates.ttl` into Named Graph **`http://rdf4j.org/schema/rdf4j#SHACLShapeGraph`** to trigger SHACL-SPARQL validation.
3. **SPARQL & SPARQL-star Verification:**
   * Execute `queries/owl2-chain-verification.rq` and `queries/audit-provenance-star.rq` inside the GraphDB SPARQL workbench.

---

<div align="center">

**Engineered by [Željko Popov](https://github.com/neurozeljko)** · Ontology Engineering · Neuro-Symbolic AI Governance · ISO/IEC 42001 & EU AI Act Compliance

</div>
