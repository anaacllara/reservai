# reservai

Sistema de reserva de espaços compartilhados (quadras, salas de estudo e salas de reunião) em campus universitário. O problema central é garantir que dois usuários não fiquem com o mesmo horário: o lock no Redis atua como filtro em memória no pico de disputa; a Lightweight Transaction (LWT) do Cassandra é a garantia definitiva de unicidade.

Projeto do grupo **NoConflict** · Campus Taguatinga · disciplina **Bancos de Dados NoSQL: Persistência e
Distribuição de Big Data** · CEUB.

**Integrantes:** Ana Clara Freitas de Carvalho · Douglas Ramos Jordão · Arthur Gabriel da Silva Barbosa ·
Mariana Rodrigues Sena

---

## Bancos utilizados

| Família | Banco e versão | Papel | É fonte de verdade? |
|---------|----------------|-------|---------------------|
| Chave-Valor | Redis 7.4 | Lock do slot, cache da grade, cota por usuário, ranking, sessão, contadores | Não — estado reconstruível a partir do Cassandra |
| Wide-Column | Cassandra 5.0 | Ocupação dos slots (LWT) e históricos por usuário e por unidade | **Sim, das reservas** |
| Documentos | MongoDB 7.0 | Catálogo de espaços: atributos, regras e funcionamento por tipo | **Sim, do catálogo** |
| Grafos | Neo4j 5.26 Community | Quem usou qual espaço com quem: recomendações e parceiros | Não — projeção reconstruível |

---

## Requisitos

| ID | Requisito | Rota ou componente |
|----|-----------|-------------------|
| RF01 | Grade de disponibilidade do dia em tempo quase real | `GET /espacos/{id}/disponibilidade?data=` |
| RF02 | Reservar um slot sem conflito (espaço, data, horário) | `POST /reservas` |
| RF03 | Cancelar uma reserva, liberando o horário | `DELETE /espacos/{id}/reservas/{data}/{horario}` |
| RF04 | Histórico de reservas por usuário | `GET /usuarios/{id}/reservas` |
| RF05 | Relatório mensal por unidade com taxas de ocupação e cancelamento por espaço | `GET /unidades/{id}/relatorio?mes=AAAA-MM` |
| RF06 | No máximo 2 reservas futuras ativas por usuário | `app/lua/reservar_cota.lua` |
| RF07 | Ranking dos espaços mais reservados por unidade | `GET /unidades/{id}/ranking` |
| RF08 | Recomendar espaços usados por quem divide espaços com o usuário | `GET /usuarios/{id}/recomendacoes` |
| RF09 | Sugerir parceiros: amigos de amigos com quem o usuário nunca dividiu reserva | `GET /usuarios/{id}/parceiros?tipo=` |
| RF10 | Buscar espaços por atributo do tipo (capacidade, modalidade, recursos booleanos) | `GET /espacos?tipo=&capacidade_min=&modalidade=&recursos=` |
| RF11 | Resumo do catálogo: espaços por unidade e tipo, capacidade somada e modalidades | `GET /espacos/resumo` |

Regras de negócio RN01 a RN08: ver [`docs/marco1.md`](docs/marco1.md#2-regras-de-negócio).

---

## Modelagem resumida

### Redis — chaves

| Chave | Estrutura | TTL |
|-------|-----------|-----|
| `lock:slot:{espaco}:{data}:{HH:MM}` | String `SET NX EX` | 30 s |
| `disponibilidade:espaco:{espaco}:{data}` | Hash `HH:MM → livre/ocupado` | 300 s |
| `ativas:usuario:{usuario}` | Sorted Set, score = início do slot | — |
| `ranking:espacos:unidade:{unidade}` | Sorted Set `ZINCRBY` | — |
| `sessao:{token}` | Hash `usuario_id, nome, email, perfil` | 3.600 s (sliding) |
| `metricas:reservas` | Hash de contadores | — |

Schema completo: [`schema/cassandra.cql`](schema/cassandra.cql) · [`docs/marco1.md`](docs/marco1.md#3-modelo-de-dados).

### Cassandra — modelagem query-first

| Tabela | Partition key | Clustering | Consulta |
|--------|---------------|------------|----------|
| `reservas_por_espaco` | `(espaco_id, data_reserva)` | `horario ASC` | A: ocupação de um espaço num dia. Toda escrita via LWT. |
| `reservas_por_usuario` | `usuario_id` | `data_reserva DESC, horario DESC, reserva_id ASC` | B: histórico do usuário, do mais recente ao mais antigo. |
| `reservas_por_unidade` | `(unidade_id, ano_mes)` | `data_reserva, espaco_id, horario, reserva_id` | C: ocupação mensal da unidade (relatório administrativo). |

A existência de uma linha em `reservas_por_espaco` **é** a ocupação do slot: só há escrita via `INSERT … IF NOT EXISTS` ou `DELETE … IF`. O `reserva_id` está na clustering key dos históricos para que cancelar e reservar de novo o mesmo slot não sobrescreva o registro cancelado (RN05).

### MongoDB — catálogo

Coleção `espacos`. Cada documento tem os atributos que fazem sentido para o seu tipo (uma quadra tem
`modalidades` e `coberta`; uma sala de reunião tem `capacidade` e `videoconferencia`). Índice composto
`{unidade_id, tipo}` e índice curinga `{"atributos.$**": 1}`, que cobre consultas em qualquer atributo.
Seed em [`schema/mongo-seed.js`](schema/mongo-seed.js).

### Neo4j — grafo de participantes

```text
(:Usuario)-[:RESERVOU]->(:Reserva)-[:EM]->(:Espaco)-[:FICA_EM]->(:Unidade)
(:Usuario)-[:PARTICIPOU]->(:Reserva)
```

A reserva é um **nó** (e não uma aresta com contador): ela liga N pessoas ao mesmo evento, a escrita é
idempotente (`MERGE` pelo `id`) e o cancelamento é um `DETACH DELETE`. Só reservas ativas ficam no grafo.
Implementação: [`app/repositorios/grafo.py`](app/repositorios/grafo.py).

---

## Decisões técnicas

**CAP por operação.** Confirmar (RF02) e cancelar (RF03) são CP: a LWT usa `SERIAL` (Paxos) para a leitura
e `QUORUM` para o commit, o que garante unicidade mesmo com até um nó fora. Grade (RF01), histórico
(RF04, RF05), catálogo (RF10, RF11) e grafo (RF08, RF09) são AP: leitura com `ONE` ou de réplicas, podendo
mostrar um estado alguns segundos desatualizado.

**ACID vs. BASE.** O sistema segue predominantemente o modelo BASE. Garantia forte (similar a atomicidade e
isolamento) existe apenas na ocupação do slot, paga com 4 viagens de Paxos. O resto é eventual consistency
ou soft state: cache e sessão expiram, o grafo é uma projeção assíncrona.

**Sem transação distribuída.** Não há commit de duas fases entre os bancos. A consistência entre eles vem da
ordem das operações e de compensações locais: se a LWT falhar, a cota é devolvida (`ZREM`); o lock expira
em 30 s no pior caso. Falhas na escrita dos históricos após a LWT não têm compensação — o slot fica
corretamente ocupado, mas o histórico pode ficar incompleto (limitação conhecida).

**Sharding e replicação — topologia proposta para produção** (não implementada; em desenvolvimento cada
banco roda como nó único):

- **Redis:** Cluster com particionamento por hash slots (CRC16 mod 16.384); réplicas atendem leituras de
  grade. Os scripts Lua tocam uma única chave cada, compatível com o Cluster.
- **Cassandra:** Consistent Hashing (Murmur3 + vnodes), `NetworkTopologyStrategy` com RF = 3
  (peer-to-peer, sem ponto único de falha). No `docker-compose.yml`, `SimpleStrategy` com RF = 1.
- **MongoDB:** Replica set (1 primário + 2 secundários, eleição automática). Sem sharding: o catálogo
  inteiro tem ~50 documentos e cabe na memória de qualquer nó.
- **Neo4j:** Sem sharding (grafos são difíceis de particionar sem quebrar a localidade das travessias). O
  cluster com primários Raft e réplicas de leitura é recurso da edição **Enterprise** ou do **AuraDB**;
  o projeto usa a edição **Community**, que não oferece clustering nativo.

---

## Fluxos

### Reserva (RF02 + RF06)

1. MongoDB: lê o espaço; valida regras e capacidade (RN08). Violação → 422, sem tocar nos outros bancos.
2. Redis: `SET lock:slot:… NX EX 30`. Falha → 409 (barrada no lock).
3. Redis: script Lua da cota (`ZREMRANGEBYSCORE` + `ZCARD` + `ZADD`). Limite atingido → 409.
4. Cassandra: `INSERT … IF NOT EXISTS` em `reservas_por_espaco`. `[applied] = false` → devolve a cota (`ZREM`) → 409.
5. Cassandra: BATCH logged em `reservas_por_usuario` e `reservas_por_unidade`.
6. Redis: atualiza o cache da grade (se existir), `ZINCRBY` no ranking, libera o lock (em `finally`).
7. Neo4j: projeta a reserva no grafo, em segundo plano, depois de liberar o lock.

Compensação: a cota é devolvida se a LWT falhar (passo 4). Falha no passo 5 não tem compensação.

### Cancelamento (RF03)

1. `usuario_id` extraído exclusivamente da sessão no Redis.
2. Cassandra: lê a ocupação com `SERIAL` para obter o `reserva_id`.
3. Cassandra: `DELETE … IF usuario_id = ? AND reserva_id = ?` (LWT: só o dono, e só se a reserva ainda é a mesma).
4. Cassandra: BATCH logged com `status = 'cancelada'` em `reservas_por_usuario` e `reservas_por_unidade`.
5. Redis: `ZREM` na cota; marca o slot como `livre` no cache da grade.
6. Neo4j: `DETACH DELETE` do nó da reserva, em segundo plano.

---

## API

| Método e rota | Requisito | Acesso |
|---------------|-----------|--------|
| `POST /auth/login` | sessão | público |
| `POST /auth/logout` | sessão | sessão |
| `GET /espacos` | RF10 | público |
| `GET /espacos/resumo` | RF11 | público |
| `GET /espacos/{id}` | catálogo | público |
| `GET /espacos/{id}/disponibilidade?data=` | RF01 | público |
| `POST /reservas` | RF02, RF06, RN06, RN08 | sessão |
| `DELETE /espacos/{id}/reservas/{data}/{horario}` | RF03 | sessão (dono) |
| `GET /usuarios/{id}/reservas` | RF04 | o próprio usuário ou admin |
| `GET /usuarios/{id}/recomendacoes` | RF08 | o próprio usuário ou admin |
| `GET /usuarios/{id}/parceiros?tipo=` | RF09 | o próprio usuário ou admin |
| `GET /unidades/{id}/relatorio?mes=AAAA-MM` | RF05 | admin |
| `GET /unidades/{id}/ranking` | RF07 | público |
| `GET /metricas` | demo | público |

Documentação interativa: `http://localhost:8000/docs` (Swagger).

---

## Como rodar

Pré-requisito: Docker Desktop.

```bash
docker compose up -d --build
```

O primeiro start do Cassandra leva cerca de 1 minuto (o container `cassandra-init` aplica o schema CQL e
encerra; a API sobe quando ele termina).

| URL | O que é |
|-----|---------|
| `http://localhost:8000` | Front da demo (buscar espaços, reservar, histórico, recomendações, painel) |
| `http://localhost:8000/docs` | Swagger (documentação interativa da API) |
| `http://localhost:7474` | Neo4j Browser (usuário `neo4j`, senha `reservai-dev`) |

Visualizar o grafo no Neo4j Browser:

```cypher
MATCH p=(:Usuario)-[]->(:Reserva)-[:EM]->(:Espaco) RETURN p LIMIT 50
```

Para zerar todos os bancos e recriar os volumes (necessário se você subiu o projeto com um schema
anterior):

```bash
docker compose down -v
```

Para rodar a API fora do Docker (desenvolvimento), copie `.env.example` para `.env` e execute:

```bash
uvicorn app.main:app --reload
```

---

## Autenticação (demonstração)

As rotas que escrevem ou expõem dados pessoais exigem um token de sessão. Para obtê-lo:

```bash
curl -X POST localhost:8000/auth/login \
     -H "Content-Type: application/json" \
     -d '{"usuario_id": 842, "senha": "senha123"}'
```

Use o `token` retornado no cabeçalho `Authorization: Bearer <token>` (no Swagger, botão **Authorize**).

O que esta camada demonstra é a sessão no Redis (Hash com TTL renovado a cada uso — sliding expiration) e
o `usuario_id` vindo do token, nunca do corpo da requisição. Usuário `1` tem perfil `admin` e pode
acessar o relatório mensal; os demais têm perfil `aluno`.

**Ressalva:** esta é uma autenticação de demonstração. Todos os usuários usam a mesma senha e qualquer
`usuario_id` positivo é aceito (o script de disputa simula centenas de usuários). Em produção seria
necessário um cadastro com hash de senha ou login institucional.

---

## Demo: disputa por um slot

Simula o pico de abertura da agenda: N usuários já logados tentam o mesmo horário ao mesmo tempo.

```bash
python scripts/disputa_slot.py --tentativas 200 --espaco 1 --horario 19:00
```

O script autentica todos os usuários antes da rajada (eles já estariam logados no pico real) e depois
dispara todos ao mesmo tempo. Saída esperada: **exatamente 1 resposta 201**. As demais mostram onde cada
tentativa foi barrada: no lock do Redis (em memória) ou na LWT do Cassandra.

Resultado medido pelo grupo e registrado na documentação final, com 200 tentativas simultâneas na Quadra
Poliesportiva (5 participantes + dono, conforme exige a RN08):

```text
Respostas HTTP:  201: 1   409: 199
barradas_no_lock     160
rejeitadas_na_lwt     39
confirmadas            1
OK: 1 vencedor para o slot.
```

Fonte: [`docs/documentacao-final.md`](docs/documentacao-final.md), seção 6.2.

---

## Testes

Use **Python 3.11** (o `cassandra-driver` não suporta 3.12+).

```bash
python -m venv .venv
.venv/Scripts/activate       # Windows
# source .venv/bin/activate  # Linux / macOS
pip install -r requirements-dev.txt
```

**Testes unitários** (sem Docker, ~4 s):

```bash
pytest -v -m "not integracao and not integration"
# 96 testes passando
```

Os testes usam `fakeredis` e repositórios em memória (Cassandra, MongoDB e Neo4j). O módulo
`tests/test_integracao.py` é ignorado automaticamente neste ambiente porque usa `pytest.importorskip`
para os drivers que não estão em `requirements-dev.txt`.

**Testes de integração** (exigem o Docker no ar e `requirements.txt` instalado):

```bash
pip install -r requirements.txt -r requirements-dev.txt
docker compose up -d --build
python scripts/esperar_bancos.py   # aguarda a prontidão de todos os serviços
pytest -v -m integracao
# 7 testes contra os bancos reais
```

O CI (GitHub Actions) executa os dois jobs de forma independente: `testes-unitarios` não depende de
Docker; `testes-integracao` sobe o `docker compose`, aguarda com `scripts/esperar_bancos.py` e encerra
os containers ao fim (ver [`.github/workflows/ci.yml`](.github/workflows/ci.yml)).

---

## Limitações conhecidas

- **Reconstrução do grafo:** reservas confirmadas com o Neo4j fora do ar não entram no grafo. A correção
  exige um script que releia `reservas_por_unidade` e refaça a projeção (não implementado).
- **Autenticação de demonstração:** qualquer `usuario_id` positivo é aceito; não há cadastro nem hash de senha.
- **Cota em failover do Redis:** replicação assíncrona pode perder a última escrita e permitir uma terceira
  reserva futura. A cota pode ser reconstruída a partir de `reservas_por_usuario`.
- **Falha ao gravar históricos após a LWT:** o slot fica corretamente ocupado, mas o histórico nas tabelas
  B e C pode ficar incompleto. Não há compensação para este caso.
- **Ranking não desconta cancelamentos:** conta reservas feitas, não ocupação final.
- **Taxa de ocupação do relatório:** usa todos os slots do mês como denominador (inclusive os que ainda não
  abriram na agenda); num mês em andamento a taxa aparece abaixo da ocupação real.
- **Ambiente em nó único:** a topologia de produção (RF = 3, replica set, Redis Cluster) é proposta na
  documentação, mas não foi montada.
- **Sem rotas administrativas para o catálogo:** criar e editar espaços exige acesso direto ao MongoDB.

---

## Estrutura de pastas

```text
app/
  api.py              rotas FastAPI
  auth.py             login de demonstração e sessão no Redis
  servicos.py         regras de negócio (fluxos de reserva e cancelamento)
  dominio.py          entidades, erros e interfaces dos repositórios
  chaves.py           nomes das chaves do Redis
  lua/                scripts atômicos do Redis (reservar_cota.lua, liberar_lock.lua)
  static/index.html   front da demo (HTML + JS puro, servido em /)
  repositorios/
    cassandra.py      repositório Wide-Column
    mongo.py          catálogo de espaços (MongoDB)
    grafo.py          projeção de reservas e travessias (Neo4j)
  main.py             lifespan da aplicação: conexão com os bancos
schema/
  cassandra.cql       keyspace e as 3 tabelas (query-first)
  mongo-seed.js       catálogo inicial de espaços e unidades
scripts/
  disputa_slot.py     demo de concorrência
  esperar_bancos.py   healthcheck ativo (usado no CI de integração)
tests/
  fakes.py            repositórios em memória (Cassandra, MongoDB, Neo4j)
  conftest.py         fixtures compartilhadas
  test_api.py         testes de rota (autenticação, controle de acesso, contratos)
  test_servicos.py    testes dos fluxos de reserva e cancelamento
  test_catalogo.py    testes de busca e regras do catálogo (MongoDB fake)
  test_grafo.py       testes das travessias e projeção (Neo4j fake)
  test_integracao.py  testes e2e contra os bancos reais (marcador: integracao)
docs/
  marco1.md           especificação: requisitos, modelagem e correções do Marco 1
  documentacao-final.md  documentação completa do Marco 2
.env.example          variáveis de ambiente para rodar fora do Docker
.github/workflows/
  ci.yml              CI: job unitário + job de integração com Docker
```

---

## Fluxo de trabalho no Git

- Branches partem de `develop`: prefixos `feat/`, `fix/`, `docs/`, `test/`
- PR para `develop` usando o template do repositório, com pelo menos 1 aprovação e o CI verde
- `develop` vai para `main` nas entregas
