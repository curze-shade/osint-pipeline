```mermaid
flowchart TD
    START([Кандидаты на склейку из локального Neo4j]) --> FB{Есть запись в<br/>human_feedback_events?}
    
    FB -->|Статус: NEVER_LINK| BLOCK[Жёсткая блокировка склейки]
    FB -->|Статус: VERIFIED| SKIP[Пропуск: узел уже проверен]
    FB -->|Нет истории| HARD{Есть жёсткие ID:<br/>ИНН или Паспорт?}

    HARD -->|Да, и они РАЗНЫЕ| BLOCK
    HARD -->|Да, и они СОВПАДАЮТ| MERGE_AUTO[Разрешить склейку]

    HARD -->|Нет жёстких ID| VEC[Поиск соседей в Qdrant<br/>HNSW Cosine > 0.85]
    VEC --> ORG[Предварительная склейка<br/>дублей организаций]
    ORG --> JACC[Расчёт коэффициента Жаккара<br/>по общим связям в Neo4j]
    
    JACC -->|Jaccard <= 0.4| KEEP[Оставить узлы раздельно]
    JACC -->|Jaccard > 0.4| UMB[Создать UmbrellaNode<br/>Статус: PENDING_REVIEW]
    MERGE_AUTO --> UMB

    UMB --> HITL((Проверка аналитиком<br/>в интерфейсе HITL))
    HITL -->|Approve| VER[Статус: VERIFIED_BY_HUMAN<br/>Перенос в глобальный Neo4j]
    HITL -->|Split| NL[Запись NEVER_LINK<br/>в ClickHouse]
```
