## Initial Domain Model

```mermaid
classDiagram
    class Analyst {
        role
    }

    class Recording {
        name
        creationTime
        description
    }

    class DataSource {
        name
        sourceKind
    }

    class ObservedSubject {
        name
        identifier
    }

    class Observation {
        timestamp
        value
        modality
    }

    class Timeline {
        name
        timeBasis
    }

    class View {
        name
        presentationKind
    }

    Analyst "0..*" -- "0..*" Recording : explores
    Recording "1" *-- "0..*" Observation : contains
    Recording "1" *-- "1..*" Timeline : organizes data on
    Recording "1" -- "0..*" View : is presented through
    DataSource "1" -- "0..*" Observation : produces
    ObservedSubject "1" -- "0..*" Observation : is described by
    Observation "0..*" -- "1..*" Timeline : occurs on
    View "0..*" -- "1..*" ObservedSubject : displays
```