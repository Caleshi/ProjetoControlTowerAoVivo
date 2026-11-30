# Projeto Farol: torre de controle de projetos no Databricks

Projeto construído durante a **Imersão Control Tower da Jornada de Dados** (19 a 22 de outubro de 2026, ao vivo), com o gabarito público em [lvgalvao/ImersaoControlTower](https://github.com/lvgalvao/ImersaoControlTower).

A Vértice Tecnologia é uma empresa fictícia com 60 projetos, 520 pessoas e R$ 305 mi de carteira. Cada gerente controla seu projeto numa ferramenta diferente (20 em Excel, 25 no ClickUp e 15 no MS Project), e ninguém consegue dizer quais projetos estão atrasados. A torre de controle junta as três fontes num lakehouse e responde às quatro perguntas do dono:

1. Quais projetos estão atrasados, e de quais clientes? (SPI, CPI e situação)
2. Quanto esse atraso vai custar? (EAC, estouro previsto e margem)
3. Há gente parada enquanto outro projeto pede gente? (utilização do timesheet e causa no status)
4. O que vai dar errado no próximo mês? (modelo de estouro em 30 dias)

## Arquitetura

Tudo roda em serverless no Databricks Free Edition e é implantado como um Databricks Asset Bundle (`databricks.yml`).

```
job vertice_farol (toda segunda às 6h)
 ingestao_feriados ──┐
                     ├── conferencia_bronze ── medalhao (pipeline Lakeflow) ──┬── testes_de_qualidade
 ingestao_data_lake ─┘                         silver ×7  →  gold ×4          └── status_com_ia
                                                                                  (ai_classify + ai_extract)
 + ml_features → ml_modelo → ml_score   + métrica governada (mv_projetos)   + Genie   + app minha-torre
```

| Camada | O que faz | Onde |
|---|---|---|
| Ingestão | Feriados pela BrasilAPI e arquivos do data lake (Supabase Storage, protocolo S3) com `boto3` | `src/ingestao/` |
| Bronze | 9 tabelas brutas, com a sujeira de propósito | conferida em `src/conferencia/` |
| Silver | Limpeza de 18 problemas de qualidade (datas em 3 formatos, % em texto, vírgula decimal, linhas de TOTAL, duplicatas) e integração das três ferramentas em `silver.tarefas` | `src/silver/` |
| Gold | `fato_projeto_semana`, `projeto_situacao_atual`, `utilizacao_pessoa_semana`, `status_estruturado` | `src/gold/`, `src/ia/` |
| Testes | Restrições `EXPECT` no pipeline e testes que param o job | `src/testes/` |
| ML | Prevê o pior índice (min de SPI e CPI) nas próximas 4 semanas, com corte temporal, baseline, MLflow e Unity Catalog (`@prod`) | `src/ml/` |
| Métrica governada | Metric view `mv_projetos` | `src/metricas/` |
| Consumo | Dashboard AI/BI, Genie Space da diretoria e um app React/TypeScript (Databricks Apps) com a tela "Perguntar" | `resources/`, `minha-torre/` |

## Números de conferência

| Indicador | Valor |
|---|---|
| Tarefas integradas na silver | 4.917 (Excel 1.643, ClickUp 2.119, MS Project 1.155) |
| Projetos críticos / em atenção | 7 / 10 |
| Estouro previsto (em andamento) | R$ 6,47 mi |
| SPI / CPI da carteira | 0,92 / 0,97 |
| "Melancias" (farol verde com SPI < 0,9) | 4 |
| Custo real total (igual na bronze e na silver) | R$ 193,35 mi |

## Como rodar

Pré-requisitos: um workspace Databricks (o Free Edition basta), a [Databricks CLI](https://docs.databricks.com/dev-tools/cli/) e o catálogo `lakehouse_vertice` com os schemas `bronze`, `silver` e `gold`.

1. Se o seu catálogo tiver outro nome, ajuste `catalog` em `databricks.yml`.
2. Endereços e chaves não ficam no repositório. Coloque-os em `.databricks/bundle/dev/variable-overrides.json` (esse arquivo fica fora do Git):
   ```json
   {
     "warehouse_id": "<id do seu SQL Warehouse>",
     "s3_endpoint": "https://<projeto>.storage.supabase.co/storage/v1/s3",
     "s3_access_key_id": "...",
     "s3_secret_access_key": "..."
   }
   ```
   Ou exporte como variáveis de ambiente: `BUNDLE_VAR_warehouse_id`, `BUNDLE_VAR_s3_endpoint` e assim por diante.
3. Implante e rode:
   ```bash
   databricks bundle deploy --profile <perfil>
   databricks bundle run vertice_farol --profile <perfil>
   databricks bundle deploy --profile <perfil>   # de novo, para o Genie achar as tabelas
   ```
4. O app fica em `minha-torre/`, que é um bundle próprio. Ele usa o workspace do seu perfil da CLI e lê `BUNDLE_VAR_sql_warehouse_id` e `BUNDLE_VAR_genie_space_id`. Veja o [README do app](minha-torre/README.md).

## Estrutura

```
databricks.yml      bundle "vertice": variáveis, targets e recursos
resources/          job, pipeline, dashboard e Genie
src/                SQL e notebooks de cada camada
scripts/            geração do dashboard e do Genie, execução de SQL pela API
minha-torre/        app Databricks (React + TypeScript + AppKit)
aulas/, prompts/    material e prompts usados na imersão
CLAUDE.md           contexto completo do projeto (regras de negócio, sujeiras e armadilhas)
```
