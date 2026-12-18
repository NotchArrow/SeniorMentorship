# Thesis Extraction Organization | 2026 12 18

## Current Work

Manual parsing and extraction of the physics thesis is slow because of the text density, so research focus has prioritized the initial organization system before progressing further. Human researchers and the local Qwen model are both independently reading and parsing the thesis into the same classifications and format outlined below, so the results can be compared before attempting to automate and generalize the process for other Jefferson Laboratory research. This was briefly discussed on a Microsoft Teams meeting on the 15th, but it primarily served to present the research progress, rather than adjust the system.

## Proposed System

### Entity Classification

Every research component will be assigned to one of the following types:

|Type|Description|
|----|-----------|
|`research_objective`|Research questions and goals|
|`research_activity`|Procedures|
|`data_asset`|Data used or generated|
|`software`|Application resources|
|`model`|Mathematical or computational models|
|`equipment`|Physical resources|
|`condition`|Experimental setting|
|`result`|Outputs of research activities|
|`claim`|Research conclusions and interpretations|
|`document_element`|Publication elements|
|`external_reference`|Supporting external resources|

### Entity Relationships

Entities will be connected through standardized relationships:

| Relationship | Description |
|---|---|
| `uses_input` | Activity uses a dataset or other input |
| `uses_resource` | Activity uses software or equipment |
| `implemented_by` | Activity is implemented through software or an algorithm |
| `produces` | Activity generates an artifact or result |
| `transforms` | Data is converted into another data form |
| `performed_under` | Activity occurs under specified conditions |
| `derived_from` | Entity originates from another entity |
| `validates` | Procedure or evidence verifies a result |
| `corrects_for` | Procedure accounts for an experimental or analytical effect |
| `iterates_with` | Entities participate in an iterative process |
| `documents` | Document element describes a research entity |
| `supports` | Evidence or result supports a research claim |
| `deviates_from` | Completed activity differs from the planned approach |

### File Structure

The extracted information and relationships will be part of the larger proposed file structure. The data will use a comma-separated value (CSV) format.

| File | Purpose |
|---|---|
| `documents.csv` | Publication and source information |
| `entities.csv` | Research objectives, activities, artifacts, and results |
| `relationships.csv` | Connections between entities |
| `evidence.csv` | Source passages, document locations, and citations |
| `evidence_links.csv` | Connections between evidence and entities or relationships |
| `attributes.csv` | Entity-specific metadata and experimental parameters |
| `glossary.csv` | Terminology and abbreviations |
| `vocabulary.csv` | Standardized classifications and relationship types |

After a document is added into the `documents.csv` file, entities will be uniquely identified and extracted into `entities.csv` with matching `evidence.csv` and `evidence_links.csv` entries. Any additional metadata will be placed into `attributes.csv` and any new terms or acronyms will be added to the `glossary.csv`. Once these classifications are completed by following the `vocabulary.csv` standards, the relationships among entities will be created in the `relationships.csv` file, which will serve as the heart of the final analysis metrics.

### Evaluation Metrics

| Metric | Purpose |
|---|---|
| `Artifact Coverage` | Proportion of activities connected to supporting artifacts |
| `Evidence Completeness` | Proportion of applicable documentation requirements satisfied |
| `Artifact Avaliability` | Proportion of referenced resources successfully located and accessed |
| `Classification Accuracy` | Agreement between automated classifications and human-reviewed classifications |
| `Relationship Accuracy` | Agreement between automated relationships and human-reviewed relationships |
| `Research Traceability` | Proportion of claims connected to complete, evidence-supported research chains |
| `Human Consistency` | Agreement between independent human reviewers |

Once all of the extraction and analysis is completed for the initial thesis paper, the system can be automated and expanded for other research work.