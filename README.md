# IBD-016 – Banco de Dados Não Relacional

Material da disciplina **IBD-016 – Banco de Dados Não Relacional**, da **FATEC Mauá**: aulas, práticas de laboratório, atividades, projeto técnico e cronograma.

Todas as práticas usam **ferramentas online e gratuitas**, sem instalação obrigatória no laboratório.

> **Professor:** Anderson Silva Vanin · [LinkedIn](https://www.linkedin.com/in/anderson-vanin)
> **Carga horária:** 80 aulas (20 encontros de 4h/a) · **Aulas:** presenciais, aos sábados
> **Edição de referência:** 1º semestre de 2027 (as datas são provisórias até a confirmação do calendário acadêmico oficial)

---

## Sumário

- [Sobre a disciplina](#sobre-a-disciplina)
- [Competências e objetivos](#competências-e-objetivos)
- [Ementa](#ementa)
- [Cronograma](#cronograma)
- [Ferramentas gratuitas](#ferramentas-gratuitas)
- [Metodologia e avaliação](#metodologia-e-avaliação)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como usar este material](#como-usar-este-material)
- [Pré-requisitos](#pré-requisitos)
- [Licença](#licença)

---

## Sobre a disciplina

A disciplina apresenta os bancos de dados que fogem do modelo relacional tradicional e ensina a escolher, modelar e operar cada categoria NoSQL: **chave-valor, documentos, colunas e grafos**. Também cobre Data Warehouse, mineração de dados, bancos paralelos e distribuídos, e segurança.

## Competências e objetivos

**Competências**

- Desenvolver projetos de banco de dados com diferentes abordagens de modelagem e implementação.
- Utilizar técnicas de armazenamento e tratamento de dados não estruturados.
- Suportar a recuperação de dados usados em aplicações.

**Objetivos de aprendizagem**

- Caracterizar bancos de dados relacionais e não relacionais.
- Utilizar bancos de dados não relacionais.
- Utilizar sistemas de banco de dados paralelos e distribuídos.
- Compreender Data Warehouse e Mineração de Dados.
- Identificar métodos seguros de gerenciamento de bancos de dados.

## Ementa

- Dados estruturados e não estruturados
- Arquitetura de bancos de dados não convencionais
- Introdução a Data Warehouse
- Aplicações não convencionais
- Modelagem NoSQL: definições e motivação
- Categorias NoSQL: chave-valor, documentos, colunas e grafos
- Projeto lógico de banco de dados não relacional
- Implementações práticas das principais categorias NoSQL

## Cronograma

São 20 encontros de 4h/a, de 06/02 a 26/06/2027 (pulando 01/05), com o sábado de 03/07 reservado para reposição eventual ou prova substitutiva.

| Enc. | Data | Tema | Prática |
|---|---|---|---|
| 1 | 06/02 | Apresentação; dados estruturados × não estruturados | Casos reais e diagnóstico da turma |
| 2 | 13/02 | Limitações do relacional; ACID, CAP e BASE; motivação do NoSQL | Estudo comparativo SQL × NoSQL |
| 3 | 20/02 | Categorias NoSQL e casos de uso | Mapeamento de aplicações por categoria |
| 4 | 27/02 | Chave-valor: conceitos e arquitetura | [try.redis.io](https://try.redis.io) |
| 5 | 06/03 | Prática chave-valor | Redis Cloud: CRUD, TTL e estruturas |
| 6 | 13/03 | Redis aplicado: cache, sessões e ranking | Mini-projeto com redis-py no Google Colab |
| 7 | 20/03 | Revisão geral e **Avaliação 1 (P1)** | Prova |
| 8 | 27/03 | Documentos: conceitos e modelagem JSON | Embutir × referenciar |
| 9 | 03/04 | Prática documentos | MongoDB Atlas M0: cluster e CRUD |
| 10 | 10/04 | Aggregation Pipeline | Agregações no Atlas |
| 11 | 17/04 | Colunas: conceitos e modelagem orientada a consultas | Exercícios de modelagem colunar |
| 12 | 24/04 | Prática colunas | Astra DB (Cassandra): keyspace, tabelas e CQL |
| 13 | 08/05 | Grafos: conceitos e modelagem | Exercícios de modelagem de grafos |
| 14 | 15/05 | Prática grafos | Neo4j AuraDB Free: Cypher |
| 15 | 22/05 | Projeto lógico de BD não relacional; início do projeto técnico | Workshop de modelagem |
| 16 | 29/05 | Data Warehouse: modelo dimensional, ETL e OLAP | Google Colab e BigQuery sandbox |
| 17 | 05/06 | Mineração de dados | Colab: pandas e scikit-learn |
| 18 | 12/06 | BD paralelos e distribuídos; segurança e gerenciamento | Replicação no Atlas; usuários, papéis e lista de IPs |
| 19 | 19/06 | Acompanhamento e entrega do projeto técnico (**Avaliação 2**) | Bancada de apoio e ensaio |
| 20 | 26/06 | Apresentação dos projetos; Portfólio Digital | Apresentações |

> As datas de início, fim e avaliações ainda dependem do calendário acadêmico oficial de 2027.

## Ferramentas gratuitas

Cada aluno cria a sua própria conta, no dia da prática. Os planos gratuitos apagam ou pausam bases ociosas, então **não crie as contas com muita antecedência**.

| Categoria | Ferramenta | Limite do plano gratuito | Atenção à inatividade |
|---|---|---|---|
| Chave-valor | [Redis Cloud](https://redis.io/cloud/) · [try.redis.io](https://try.redis.io) | 30 MB, 30 conexões, 100 ops/s | Base apagada após cerca de 14 dias sem comandos |
| Documentos | [MongoDB Atlas](https://www.mongodb.com/atlas) (M0) | 0,5 GB, 500 conexões, 100 ops/s, sem sharding | Pausa após 30 dias sem uso |
| Colunas | [DataStax Astra DB](https://www.datastax.com/products/datastax-astra) | Até 5 bancos gratuitos | Hiberna após 48 h; apagado após 30 dias hibernado |
| Grafos | [Neo4j AuraDB Free](https://neo4j.com/cloud/platform/aura-graph-database/) | 200 mil nós e 400 mil relações | Apagado após 30 dias de inatividade |
| Dados e DW | [Google Colab](https://colab.research.google.com) · [BigQuery sandbox](https://cloud.google.com/bigquery/docs/sandbox) | BigQuery: 10 GB e 1 TB de consultas/mês, sem cartão | Tabelas do sandbox expiram em 60 dias |

Os limites vêm da documentação de cada fornecedor e podem mudar. Confira antes do início do semestre.

**Acesso por linha de comando e interface gráfica:** `mongosh` e MongoDB Compass (Atlas), `redis-cli` e Redis Insight (Redis), console CQL (Astra DB), Cypher Shell e Aura Query (Neo4j). Nos laboratórios com rede restrita, a liberação mínima é HTTPS (porta 443). Conexões diretas exigem portas adicionais, como 27017 (Atlas) e 7687 (Neo4j Bolt).

## Metodologia e avaliação

**Metodologia:** aulas expositivas, aprendizagem baseada em projetos e problemas, gamificação e estudo de caso real.

**Avaliação formativa:** exercícios práticos com rubrica.

**Avaliação somativa:**

| Instrumento | Descrição | Quando |
|---|---|---|
| **P1** | Prova sobre fundamentos e chave-valor | Encontro 7 |
| **Avaliação 2** | Projeto técnico com banco NoSQL, entregue e apresentado | Encontros 19 e 20 |
| **P3** | Prova de recuperação, 15 questões objetivas | Sábado reserva, se o calendário permitir |

Os trabalhos também alimentam o Portfólio Digital do aluno.

## Estrutura do repositório

```text
ibd-016-nao-relacional/
├── README.md
├── cronograma/
│   ├── cronograma_IBD-016.md
│   └── IBD-016_informacoes_gerais.md
├── aulas/
│   ├── aula01_IBD-016.md
│   ├── aula02_IBD-016.md
│   ├── aula02_IBD-016.pptx
│   ├── aula03_IBD-016.pptx
│   ├── aula04_IBD-016.md
│   ├── aula08_IBD-016.md
│   ├── aula09_IBD-016.md
│   └── aula_teoria_relacional_nosql.pptx
├── praticas/
│   ├── passo_a_passo_redis_cloud.md
│   ├── pratica_chave_valor_redis_crud.md
│   ├── roteiro_laboratorio_aula04.md
│   ├── exercicio_sistema_tarefas_redis.md
│   └── atividade_mapeamento_nosql.md
├── projeto/
│   └── trabalho_final_IBD-016.md
├── avaliacoes/
│   ├── avaliacao1_P1_versao_A.docx
│   ├── avaliacao1_P1_versao_B.docx
│   ├── avaliacao1_P1_versao_C.docx
│   ├── avaliacao3_P3.docx
│   └── guia_estudos_avaliacao1.md
└── reposicoes/
    └── reposicao_00_visao_geral_docente.md … reposicao_05_modelagem_documentos.md
```

Os encontros 10–14 e 16–18 ainda estão em produção.

## Como usar este material

1. Clone o repositório:
   ```bash
   git clone https://github.com/<usuario>/ibd-016-nao-relacional.git
   ```
2. Abra o [cronograma](cronograma/cronograma_IBD-016.md) para ver o tema de cada encontro.
3. Siga o material da aula em `aulas/` e o roteiro correspondente em `praticas/`.
4. Crie a conta de cada ferramenta apenas no encontro em que ela for usada.
5. Para o projeto técnico, use o enunciado em `projeto/`.

## Pré-requisitos

- Noções de banco de dados relacional e SQL.
- Lógica de programação (a prática em Python usa Google Colab).
- Navegador atualizado e conta Google.
- Acesso a e-mail para criar as contas gratuitas.

## Licença

Material didático de uso acadêmico. Defina a licença antes de publicar. Para conteúdo educacional aberto, uma opção comum é a [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt-br).

© Anderson Silva Vanin – FATEC Mauá
