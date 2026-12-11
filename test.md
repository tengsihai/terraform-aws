# GitHub Mermaid Support Test List

## 0. Check Mermaid version
```mermaid
info
```

## 1. flowchart
```mermaid
flowchart LR
    A[Start] --> B{Is it ok?}
    B -->|Yes| C[OK]
    B -->|No| D[Error]
```

## 2. sequenceDiagram
```mermaid
sequenceDiagram
    participant Client
    participant API
    participant DB
    Client->>API: Request
    API->>DB: Query
    DB-->>API: Result
    API-->>Client: Response
```

## 3. classDiagram
```mermaid
classDiagram
    class User {
        +id: int
        +name: string
        +login()
    }
    User <|-- Admin
```

## 4. stateDiagram-v2
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running : start
    Running --> Idle : stop
    Running --> Error : fail
    Error --> Idle : reset
```

## 5. erDiagram
```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ LINE-ITEM : contains
    USER {
        int id
        string name
    }
    ORDER {
        int orderId
    }
```

## 6. gantt
```mermaid
gantt
    title Project Schedule
    dateFormat  YYYY-MM-DD
    section Phase A
    Task A     :a1, 2026-12-01, 3d
    Task B     :a2, after a1, 2d
```

## 7. pie
```mermaid
pie
    title Resource Usage
    "CPU" : 40
    "Memory" : 25
    "Disk" : 35
```

## 8. gitGraph
```mermaid
gitGraph
    commit
    branch dev
    commit
    checkout main
    merge dev
    commit
```

## 9. mindmap
```mermaid
mindmap
  root((Cloud))
    AWS
    Azure
    GCP
```

## 10. timeline
```mermaid
timeline
    title Release Timeline
    2024 : v1.0
    2025 : v2.0
    2026 : v3.0
```

## 11. userJourney
```mermaid
userJourney
    title User Login Flow
    section Login
        Open page: 5: User
        Enter password: 3: User
        Submit: 5: User, System
```

## 12. quadrantChart
```mermaid
quadrantChart
    title Priority Matrix
    x-axis Low Effort --> High Effort
    y-axis Low Impact --> High Impact
    quadrant-1 Quick Wins
    quadrant-2 Major Projects
    quadrant-3 Fill-ins
    quadrant-4 Avoid
    Task A: [0.2, 0.8]
    Task B: [0.7, 0.3]
```

## 13. C4
```mermaid
C4Context
    title System Context
    Person(User)
    System(App)
    System_Ext(Payment)
    User --> App
    App --> Payment
```

## Beta / Experimental (may fail)

### xychart-beta
```mermaid
xychart-beta
    title "Traffic"
    x-axis ["Jan","Feb","Mar"]
    bar [10, 20, 15]
```

### sankey-beta
```mermaid
sankey-beta
    A,B,10
    B,C,5
    B,D,5
```

### architecture-beta
```mermaid
architecture-beta
    group api(cloud)[API]
    service db(database)[DB] in api
    service cache(disk)[Cache] in api
```

### kanban
```mermaid
kanban
    column "To do"
        card "Design"
    column "Done"
        card "Deploy"
```

### radar-beta
```mermaid
radar-beta
    title Skill Radar
    axis "Python" "Cloud" "Security"
    "Me": [80,70,60]
```

### block-beta
```mermaid
block-beta
    columns 3
    A B C
    D space E
```

### packet-beta
```mermaid
packet-beta
    0-15: "Source Port"
    16-31: "Dest Port"
```
