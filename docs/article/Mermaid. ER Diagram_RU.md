```mermaid
erDiagram
    DDS_STORAGE_CH {
        UUID doc_id PK "Уникальный ID документа"
        String raw_text "Очищенный текст / нарратив"
        Array_String entities_per "Индекс: ФИО людей"
        Array_String entities_org "Индекс: Организации"
        Array_String entities_loc "Индекс: Локации"
        Array_String entities_inn "Индекс: ИНН"
    }

    EDGE_EVIDENCE_CH {
        String edge_hash PK "Сквозной хэш связи"
        UUID doc_id FK "Ссылка на первоисточник"
        String context_window "Вырезка текста +-100 символов"
    }

    HUMAN_FEEDBACK_CH {
        String pair_id PK "Пара entity_id_1 + entity_id_2"
        String decision "VERIFIED / NEVER_LINK / MANUAL"
        DateTime updated_at "Время решения аналитика"
    }

    QDRANT_CACHE {
        UUID point_id PK "ID вектора"
        Vector embedding "768d ruBERT-base-cased"
        String edge_hash FK "Payload: хэш связи"
        UUID doc_id FK "Payload: ID документа"
    }

    NEO4J_GLOBAL {
        String entity_id PK "Каноничный ID узла"
        String name "Canonical Name"
        Float pagerank "Метрика GDS PageRank"
        Int community_id "Кластер GDS Louvain"
    }

    DDS_STORAGE_CH ||--o{ EDGE_EVIDENCE_CH : "подтверждает (doc_id)"
    EDGE_EVIDENCE_CH ||--|| QDRANT_CACHE : "векторизуется (edge_hash)"
    NEO4J_GLOBAL }o--o{ EDGE_EVIDENCE_CH : "ссылается через edge_hashes"
    NEO4J_GLOBAL ||--o{ HUMAN_FEEDBACK_CH : "управляется правилами"
```

```