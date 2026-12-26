# Diagrams: UML, C4 and diagrams as code

## Pick the diagram from the question

| Question | Diagram | Tool that suits |
|---|---|---|
| What talks to what? | C4 context or container | Structurizr, Mermaid, Diagrams |
| In what order, and who waits? | Sequence | Mermaid, PlantUML |
| What states can this be in? | State machine | Mermaid, PlantUML |
| What is stored, how is it related? | Entity-relationship | Mermaid `erDiagram`, dbdiagram, generated from schema |
| How do types relate? | UML class | PlantUML, Mermaid; IDE-generated |
| Where does it run? | Deployment | Diagrams (Python), D2 |
| How do we decide? | Flowchart | Mermaid |
| How does data move and change trust? | Data-flow with trust boundaries | draw.io, threat-model tools |

One diagram answers one question. Label every arrow with verb and protocol ("publishes OrderPlaced, Kafka"), state whether arrows mean *calls* or *data flow*, give it a title and date, and stay under about 15 boxes.

**C4 levels**: context (system and its users) → container (deployable units and stores) → component → code. The first two repay maintenance; generate the last from code or skip it.

## UML class diagrams

A class box has three compartments: name, attributes, operations. Visibility: `+` public, `-` private, `#` protected, `~` package. Italic or `<<abstract>>` marks abstract; underline marks static; `<<interface>>` and `<<enumeration>>` mark those kinds.

| Relationship | Notation | Meaning | In code |
|---|---|---|---|
| Dependency | dashed line, open arrow | Uses briefly | Parameter or local |
| Association | solid line | Holds a reference | Field |
| Aggregation | hollow diamond at the whole | Whole-part, part survives alone | Team and players |
| Composition | filled diamond at the whole | Part dies with the whole | Order and order lines |
| Inheritance | solid line, hollow triangle at the parent | Is-a | `extends` |
| Implementation | dashed line, hollow triangle at the interface | Fulfils contract | `implements` |

Multiplicity goes at line ends: `1`, `0..1`, `*`, `1..*`. Aggregation is so weakly defined that many teams use plain association instead. Composition has real consequences: cascade delete, one transaction, one aggregate root.

```mermaid
classDiagram
  class Order { -id: OrderId; +place() ; +cancel() }
  class OrderLine { +qty: int }
  class PaymentMethod { <<interface>> +charge(Money) }
  Order "1" *-- "1..*" OrderLine
  Order --> PaymentMethod
  PaymentMethod <|.. CardPayment
```

Use class diagrams for a domain model or a tricky hierarchy of 5-10 types. Do not hand-draw the entire codebase.

## Diagram as code

Text in the repository is reviewed, diffed and versioned beside the code it describes, and an assistant can write it.

| Tool | Form | Best at | Weak at |
|---|---|---|---|
| Mermaid | Markdown-like text | Renders natively in GitHub, GitLab, many wikis | Layout control on big graphs |
| PlantUML | Text DSL | Full UML, sequence depth | Needs Java or a render server |
| Diagrams | Python | Cloud diagrams with vendor icons (AWS, Azure, GCP, Kubernetes, Alibaba, Oracle), notebooks | Behaviour over time |
| Go Diagrams | Go | Same idea for Go teams | Smaller community |
| Structurizr DSL | Text model | Many C4 views from one model | Learning curve |
| D2 | Text DSL | Good automatic layout | Newer |
| Graphviz DOT | Text graph | Generated dependency graphs | Styling |
| ASCII (asciiflow, Monodraw) | Plain text | Code comments, RFCs, terminals | Editing |
| Markmap | Markdown to mind map | Outlines | Not architecture |

```python
from diagrams import Diagram, Cluster
from diagrams.aws.compute import ECS
from diagrams.aws.database import RDS, ElastiCache
from diagrams.aws.network import ELB

with Diagram("Checkout", show=False, direction="LR"):
    lb = ELB("alb")
    with Cluster("service"):
        api = [ECS("api-1"), ECS("api-2")]
    lb >> api
    api >> ElastiCache("sessions")
    api >> RDS("orders")
```

A sequence diagram that shows the failure path is worth more than one that shows only success:

```mermaid
sequenceDiagram
  Client->>API: POST /orders (Idempotency-Key)
  API->>Payments: charge, 2 s timeout
  alt approved
    Payments-->>API: ok
    API-->>Client: 201
  else timeout, outcome unknown
    API->>API: mark PENDING, enqueue reconcile
    API-->>Client: 202
  end
```

Whiteboards (Excalidraw, draw.io, Miro, Visio) remain better for exploring. Convert what survives to text. draw.io and Excalidraw files are also diffable-ish in git and can embed their source in exported images.

## Visualising data and JSON

Deeply nested JSON is easier to grasp as a graph: JSON Crack renders it as nodes. For work, combine:
- `jq` to cut and reshape: `jq '.items[] | select(.status=="failed") | .id'`; `gron` to make it greppable.
- JSON Schema or generated types to document shape.
- **Privacy**: do not paste production payloads, tokens or customer data into online viewers. Use the local editor extension or a self-hosted copy.

## Keeping diagrams true

| Failure | Symptom | Fix |
|---|---|---|
| Drift | Diagram shows a retired service | Store beside code; update in the same PR; owner and review date |
| Everything diagram | 60 boxes, nobody reads it | Split by C4 level or by scenario |
| Icon soup | Vendor logos with no arrows labelled | Name the responsibility, then technology in brackets |
| Render breaks silently | Blank image in docs | Render in CI (`mmdc -i in.mmd -o out.svg`) |
| Static view for a runtime question | Debate over behaviour | Sequence diagram, or a real trace |

For what truly runs, prefer generated views: service maps from traces, `terraform graph`, dependency graphs from the build, schema diagrams from the database.

## Level 5

Brown, *The C4 model* (c4model.com); the OMG UML 2.5.1 specification for exact semantics; Fowler, *UML Distilled*; Larkin and Simon, *Why a Diagram is (Sometimes) Worth Ten Thousand Words*. Where diagrams stop (interleavings, invariants), executable models begin: TLA+, Alloy, P.
