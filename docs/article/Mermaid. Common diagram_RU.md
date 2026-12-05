```mermaid
flowchart TD
    subgraph L0 [Layer 0: Сбор данных]
        EXT[Внешние источники: Web, TG, PDF, Дампы] -->|Go парсеры / Airflow| S3[(SSoT: S3 / SSD)]
    end

    subgraph L1 [Layer 1: Парсинг и DDS]
        S3 -->|Event Notification| KAFKA[Kafka]
        KAFKA -->|Наратив: NER Natasha / OCR| CH[(DDS: ClickHouse)]
        KAFKA -->|Логи: Прямой маппинг| CH
    end

    subgraph L2_L3 [Layer 2-3: Поиск и контекст]
        CH -->|hasAny + мутации| FOCUS[Фокус-кластер]
        FOCUS -->|Co-occurrences| NEO_LOC[(Локальный Neo4j)]
        FOCUS -->|Эмбеддинги ruBERT| QDRANT[(Локальный Qdrant)]
    end

    subgraph L4_L6 [Layer 4-6: Дедупликация и HITL]
        NEO_LOC & QDRANT -->|ИНН + HNSW + Жаккар| UMB[UmbrellaNode]
        UMB <-->|Валидация / Фидбек| ANALYST((Аналитик HITL))
        UMB -->|VERIFIED| NEO_GLOB[(Глобальный Neo4j + GDS)]
    end

    subgraph L7_L8 [Layer 7-8: Синтез отчёта]
        NEO_GLOB & CH -->|JSON-подграф 2-3 hops| LLM[Локальная LLM 14B]
        LLM --> REPORT[Финальное досье .md / .doc]
    end

```
