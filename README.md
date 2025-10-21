# OBT Contratos Municipais de Santa Catarina

Dataset de contratos públicos municipais de Santa Catarina, com dados de compras (PNCP), cadastro empresarial (Receita Federal), quadro societário (QSA), sanções administrativas (CEIS/CEAF/CNEP/CEPIM) e flags de vínculos empresariais.

**Fontes:** PNCP, BrasilAPI, Portal da Transparência, IBGE  
**Período:** Contratos posteriores à Lei 14.133/2021 (novo marco de licitações): 2022 a 2025

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1lrL_M9-7CXj1VjG5sP9lYocATEpovtEO#scrollTo=GBopE029Yjaz)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-0.1-blue)

---

## Quick Start

```python
import pandas as pd

# Baixar dataset
url = "https://github.com/ericyaang/compras-publicas-municipais-sc/releases/download/v0.1.0/obt_sc_m_contratos.parquet"
df = pd.read_parquet(url)

# Filtro recomendado (remove inconsistências temporais)
df = df[df['flag_data_assinatura_pos_publicacao'] == 0]

# Top 10 municípios por valor total homologado
# IMPORTANTE: valor_total_homologado é por COMPRA, não por contrato
top_municipios = (df.drop_duplicates('numero_controle_pncp_compra')
                   .groupby('unidade_municipio_nome')['valor_total_homologado']
                   .sum()
                   .sort_values(ascending=False)
                   .head(10))
print(top_municipios)
```


---

## Documentação

| Arquivo | Descrição |
|---|---|
| [**Dicionário de Dados**](schema/obt_sc_contratos_core_v0.1.csv) | 91 colunas documentadas
| [**Schema YAML**](data/obt_sc_m_contratos_schema.yml) | Schema técnico com tipos e lineage |
| [**Arquitetura**](docs/architecture.md) | Pipeline Bronze > Silver > Gold (diagrama ER completo) |
| [**Metadados**](metadata/) | Fontes, transformações e campos descartados (JSON) |

---

## Estrutura do Dataset

### 11 Grupos de Colunas (91 total)

| Grupo | Qtd | Descrição |
|---|---|---|
| **A. Identificação/Tempo** | 15 | IDs, datas do contrato e da compra |
| **B. Órgão/Geografia** | 7 | CNPJ órgão, município, UF, código IBGE |
| **C. Fornecedor** | 3 | CPF/CNPJ, nome, tipo documento |
| **D. Compra/Mecanismo** | 13 | Modalidade, amparo legal, SRP, valores estimados |
| **E. Valores** | 6 | **valor_total_homologado** (recomendado), inicial, global, parcela |
| **F. Flags Qualidade** | 5 | Dados faltantes, inconsistências temporais |
| **G. Sanções** | 4 | Histórico CEIS/CEAF/CNEP/CEPIM, status vigente |
| **H. Empresa (RF)** | 30 | Porte, CNAE (5 níveis), situação cadastral, flag público |
| **I. QSA** | 3 | Quadro societário: total sócios, lista nomes/CPFs |
| **J. CNAEs Secundários** | 2 | Total e lista de CNAEs secundários |
| **K. Flags Vínculos** | 2 | Sócios compartilhados, sócio sancionado |

**Nota:** Para análises de valores, utilize `valor_total_homologado` (valor efetivo após homologação da licitação).

---

## Dimensões Temporais

**IMPORTANTE:** Este dataset possui múltiplas datas. Use o campo adequado ao seu objetivo:

| Objetivo | Campo Recomendado | Filtro |
|---|---|---|
| **Análise geral** | `data_assinatura_dt` | `flag_data_assinatura_pos_publicacao = 0` |
| **Agregação anual** | `ano_contrato` | - |
| **Transparência** | `data_publicacao_pncp_contrato_ts` | - |
| **Processo licitatório** | `data_publicacao_pncp_compra_ts` | - |

**Linha do tempo típica de um contrato:**
```
1. data_publicacao_pncp_compra_ts: Edital publicado
2. data_abertura_proposta_ts: Propostas abertas
3. data_encerramento_proposta_ts: Prazo fechado
4. [Homologação]
5. data_assinatura_dt: Contrato assinado
6. data_publicacao_pncp_contrato_ts: Contrato publicado
7-8. data_vigencia_inicio/fim_dt: Execução
```

---

## Limitações Conhecidas

**1. Inconsistência temporal** (`flag_data_assinatura_pos_publicacao = 1`)  
Contratos onde `data_assinatura > data_publicacao`. **Sempre filtrar com `= 0`** para análises temporais.

**2. Sanções vigentes** (`flag_sancao_vigente_assinatura`)  
Usa intervalo agregado (primeira a última sanção). Pode incluir gaps entre sanções individuais.

**3. Dados de Pessoa Física**  
Empresas PF não possuem dados da Receita Federal (QSA, CNAE, porte, etc).


---

## Fontes de Dados

| Fonte | Dados Extraídos | Cobertura |
|---|---|---|
| **PNCP** | Contratos e compras municipais | 295 municípios de SC |
| **BrasilAPI** | Cadastro empresarial (Receita Federal) | Nacional |
| **Portal da Transparência** | Sanções administrativas (5 bases) | Nacional |
| **IBGE** | Códigos municipais e CNAE | Nacional |

**Sanções cobertas:** CEIS, CEAF, CNEP, CEPIM, Acordos de Leniência

---


## Licença

**CC0 1.0 Universal (Domínio Público)**

Você pode copiar, modificar, distribuir e executar o trabalho, mesmo para fins comerciais, sem pedir permissão.

**Base legal:** Dados públicos por obrigação legal (Lei 12.527/2011, Lei 14.133/2021).

---

## Referências

- Portal Nacional de Contratações Públicas: https://pncp.gov.br
- Lei 14.133/2021: http://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/L14133.htm
- BrasilAPI: https://brasilapi.com.br
- Portal da Transparência: https://portaldatransparencia.gov.br
- CNAE (IBGE): https://concla.ibge.gov.br/classificacoes/por-tema/atividades-economicas

