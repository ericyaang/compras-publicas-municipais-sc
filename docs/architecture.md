# Arquitetura do Pipeline de Dados

Pipeline Bronze > Silver > Gold para processamento de dados de contratos públicos.

---

## Visão Geral

```
APIs Originais  >  Bronze (Raw)  >  Silver (Clean)  >  Gold (OBT)  >  Parquet
PNCP + BrasilAPI    JSON/JSONL      DuckDB Normal      Desnormalizado   Distribuição
```

---

## Diagrama ER Completo

```mermaid
erDiagram

    %% === BRONZE LAYER (APIs Originais) ===

    BRONZE_contratos_pncp {
        VARCHAR numeroControlePNCP PK
        VARCHAR numeroControlePncpCompra FK
        VARCHAR niFornecedor
        DATE dataAssinatura
    }

    BRONZE_compras_pncp {
        VARCHAR numeroControlePNCP PK
        VARCHAR modalidadeNome
        DOUBLE valorTotalEstimado
    }

    BRONZE_cnpj_brasilapi {
        VARCHAR cnpj PK
        VARCHAR razao_social
        VARCHAR porte
    }

    BRONZE_sancoes_portal_transparencia {
        VARCHAR cpf_ou_cnpj
        VARCHAR categoria
        DATE data_inicio
    }

    %% === SILVER LAYER (Normalizado) ===

    contratos {
        VARCHAR numero_controle_pncp PK
        VARCHAR numero_controle_pncp_compra FK
        VARCHAR ni_fornecedor FK
        DATE data_assinatura
        DOUBLE valor_inicial
    }

    compras {
        VARCHAR numero_controle_pncp PK
        VARCHAR modalidade_nome
        DOUBLE valor_total_estimado
    }

    empresas {
        VARCHAR cnpj PK
        VARCHAR razao_social
        VARCHAR porte
    }

    empresas_qsa {
        VARCHAR empresa_cnpj FK
        VARCHAR socio_nome
        VARCHAR socio_cpf_cnpj
    }

    empresas_cnaes_secundarios {
        VARCHAR empresa_cnpj FK
        INT cnae_codigo
    }

    sancoes_consolidado {
        VARCHAR cpf_ou_cnpj_do_sancionado
        VARCHAR categoria
        DATE data_inicio_sancao
    }

    %% === GOLD LAYER (OBT Desnormalizada) ===

    obt_sc_m_contratos {
        VARCHAR numero_controle_pncp PK
        VARCHAR ni_fornecedor
        VARCHAR empresa_razao_social
        INT total_sancoes_fornecedor
        INT qsa_has_shared_partner
    }

    %% === LINEAGE: Bronze > Silver ===

    BRONZE_contratos_pncp ||--o{ contratos : transforma
    BRONZE_compras_pncp ||--o{ compras : transforma
    BRONZE_cnpj_brasilapi ||--o{ empresas : transforma
    BRONZE_cnpj_brasilapi ||--o{ empresas_qsa : unnest
    BRONZE_cnpj_brasilapi ||--o{ empresas_cnaes_secundarios : unnest
    BRONZE_sancoes_portal_transparencia ||--o{ sancoes_consolidado : consolida

    %% === RELAÇÕES: Silver (Entidades de Negócio) ===

    contratos ||--o| compras : referencia
    contratos }o--|| empresas : contrata
    empresas ||--o{ empresas_qsa : possui_socios
    empresas ||--o{ empresas_cnaes_secundarios : possui_cnaes
    contratos }o--o{ sancoes_consolidado : verifica_fornecedor

    %% === LINEAGE: Silver > Gold ===

    contratos ||--o{ obt_sc_m_contratos : desnormaliza
    compras ||--o{ obt_sc_m_contratos : desnormaliza
    empresas ||--o{ obt_sc_m_contratos : desnormaliza
    empresas_qsa ||--o{ obt_sc_m_contratos : agrega
    empresas_cnaes_secundarios ||--o{ obt_sc_m_contratos : agrega
    sancoes_consolidado ||--o{ obt_sc_m_contratos : agrega
```

---

## Transformações por Camada

### Bronze > Silver

**Transformações aplicadas:**
- Conversão de 15 colunas de data (VARCHAR > DATE/TIMESTAMP)
- Normalização de CPF/CNPJ (regex, padding)
- Extração de campos aninhados (JSON > colunas)
- Consolidação de 5 bases de sanções em uma única tabela
- Conversão camelCase > snake_case

**Filtros:**
- `WHERE ok = true` (remove falhas de API)
- `WHERE cnpj IS NOT NULL` (remove registros inválidos)

### Silver > Gold

**Transformações aplicadas:**
- Deduplicação de empresas (`DISTINCT ON` por CNPJ)
- Hierarquia CNAE completa (5 níveis via `dim_cnae`)
- Agregação de QSA (total_socios, lista concatenada)
- Agregação de sanções (categorias, datas min/max)
- Agregação de CNAEs secundários
- Flags de qualidade (missing_*, data_inconsistente)
- Flags de vínculos (has_shared_partner, partner_in_sancoes)

**Join Strategy:**
- LEFT JOIN preserva todos os contratos (802.673)
- Enriquecimento opcional para PJ (via CNPJ)
- CTEs inline para agregações (sem tabelas intermediárias)

---

## Camadas Detalhadas

### BRONZE LAYER (APIs Originais)

**8 tabelas raw:**
- `contratos` (PNCP)
- `compras_pncp` (PNCP)
- `cnpj_brasilapi` (BrasilAPI)
- `pt_cnep` (Portal Transparência)
- `pt_ceis` (Portal Transparência)
- `pt_ceaf` (Portal Transparência)
- `pt_cepim` (Portal Transparência)
- `pt_acordos_leniencia` (Portal Transparência)

**Características:**
- Preserva estrutura original (JSON)
- Inclui metadados de coleta (`fetched_at`, `ok`, `status`)
- Armazenamento: JSONL.gz compactado

### SILVER LAYER (Normalizado)

**6 tabelas normalizadas:**
- `contratos` (802.673 registros)
- `compras` (enriquecimento de contratos)
- `empresas` (cadastro Receita Federal)
- `empresas_qsa` (quadro societário desnormalizado)
- `empresas_cnaes_secundarios` (CNAEs secundários)
- `sancoes_consolidado` (5 bases unificadas)

**Características:**
- Schema normalizado (snake_case)
- Tipos corretos (DATE, TIMESTAMP, DOUBLE)
- Campos descartados documentados em `metadata/`

### GOLD LAYER (OBT - One Big Table)

**1 tabela analítica:**
- `obt_sc_m_contratos` (91 colunas, 802.673 registros)

**Características:**
- Desnormalizada (sem JOINs necessários)
- Todas as análises em uma única tabela
- 55 MB compactado (Parquet + zstd)
- Exportada com schema YAML completo

---

## Metadados

Para cada camada, metadados JSON documentam:

- **Bronze:** APIs, endpoints, parâmetros, taxa de sucesso
- **Silver:** Transformações aplicadas, campos descartados, filtros
- **Gold:** Agregações, campos derivados, total de colunas

Ver: [`metadata/`](../metadata/)

---

## Performance

| Camada | Tamanho DB | Tempo Criação | Tabelas |
|---|---|---|---|
| Bronze | - | - | 8 |
| Silver | 95 MB | ~2 min | 6 |
| Gold | 237 MB | ~6 min | 1 |
| Parquet | 55 MB | ~30 seg | - |

**Total:** ~8 minutos para regenerar pipeline completo



