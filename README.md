ï»¿![MiroFish Hero](static/image/mirofish_hero.png)

# MiroFish

> **[Leia em PortuguêÂªs](#mirofish-portuguêÂªs)**

A swarm intelligence prediction engine. Upload documents describing any scenario, and MiroFish simulates thousands of AI agents reacting on social media to predict how events will unfold.

**Live:** [synth.scty.org](https://synth.scty.org)

> Fork of [666ghj/MiroFish](https://github.com/666ghj/MiroFish) ê¢â¬â fully translated to English, local KuzuDB graph storage, Claude/Codex CLI support added.

## What it does

1. **Upload reality seeds** ê¢â¬â PDFs, markdown, or text files (news articles, policy drafts, financial reports, anything)
2. **Describe what to predict** ê¢â¬â natural language prompt (e.g., "Predict public reaction to this policy over 60 days")
3. **MiroFish builds a world** ê¢â¬â extracts entities and relationships into a knowledge graph, generates AI agent personas with distinct personalities and opinions
4. **Agents simulate social media** ê¢â¬â dual-platform simulation (Twitter + Reddit) where agents post, reply, like, argue, and follow each other
5. **Get a prediction report** ê¢â¬â AI analyzes all simulation data and produces findings. Chat with the report agent or interview individual simulated agents.

## Changes from upstream

| Area | Upstream | This fork |
|------|----------|-----------|
| **Language** | Chinese UI + prompts | Full English (60+ files translated) |
| **LLM providers** | Alibaba Qwen only | OpenAI, Anthropic, Claude CLI, Codex CLI |
| **Graph database** | Hosted graph service | Local KuzuDB (embedded, free) |
| **Entity extraction** | Managed extraction pipeline | LLM-based extraction (uses your own model) |
| **Auth** | Requires API keys | Can use Claude Code or Codex CLI subscriptions (no separate API cost) |

## Quick start

### Prerequisites

- Node.js 18+
- Python 3.11-3.12
- [uv](https://docs.astral.sh/uv/) (Python package manager)

### Setup

```bash
cp .env.example .env
# Edit .env ê¢â¬â pick your LLM provider (see below)
npm run setup:all
npm run dev
```

- Frontend: http://localhost:3000
- Backend API: http://localhost:5001

### Docker

```bash
cp .env.example .env
docker compose up -d --build
```

Docker builds the Vue frontend, serves it from the Flask app, and exposes the combined app on port `5001` inside the container.

## LLM providers

Set `LLM_PROVIDER` in `.env`:

| Provider | Config | Cost |
|----------|--------|------|
| `claude-cli` | Just set `LLM_PROVIDER=claude-cli` | Uses your Claude Code subscription |
| `codex-cli` | Just set `LLM_PROVIDER=codex-cli` | Uses your Codex CLI subscription |
| `openai` | Set `LLM_API_KEY` + `LLM_MODEL_NAME` | Pay-per-token |
| `anthropic` | Set `LLM_API_KEY` + `LLM_MODEL_NAME` | Pay-per-token |

```env
# Example: use Codex CLI (no API key needed)
LLM_PROVIDER=codex-cli

# Example: use OpenAI API
LLM_PROVIDER=openai
LLM_API_KEY=sk-...
LLM_MODEL_NAME=gpt-4o-mini
```

## Architecture

```
frontend/          Vue 3 + Vite + D3.js (graph visualization)
backend/
  app/
    api/           Thin Flask REST endpoints (graph, simulation, report)
    core/          Workbench session, session registry, resource loader, tasks
    resources/     Adapters for projects, documents, Kuzu, simulations, reports
    tools/         Composable workbench operations (ingest, build, prepare, run, report)
    services/
      graph_db.py          KuzuDB-backed knowledge graph
      entity_extractor.py  LLM-based entity/relationship extraction
      graph_builder.py     Ontology ê¢â â graph pipeline
      simulation_runner.py OASIS multi-agent simulation (subprocess)
      report_agent.py      ReACT agent with tool-calling for reports
      kuzu_tools.py        Search, interview, and analysis tools
    utils/
      llm_client.py        Multi-provider LLM client (OpenAI/Anthropic/CLI)
  scripts/         OASIS simulation runner scripts (Twitter + Reddit)
```

Workbench session metadata is persisted under `backend/uploads/workbench_sessions/`, and long-running task state is persisted under `backend/uploads/tasks/`.

The backend is being refactored toward a pi-style shape: one workbench session core, pluggable resource adapters, composable tools, and thin API shells.

## How the pipeline works

```
Document upload ê¢â â LLM ontology extraction ê¢â â Knowledge graph (KuzuDB)
    ê¢â â Entity filtering ê¢â â Agent persona generation (LLM)
    ê¢â â OASIS dual-platform simulation (Twitter + Reddit subprocess)
    ê¢â â Graph memory updates ê¢â â Report generation (ReACT agent)
    ê¢â â Interactive chat with report agent or individual agents
```

## Acknowledgments

- [MiroFish](https://github.com/666ghj/MiroFish) by 666ghj ê¢â¬â original project
- [OASIS](https://github.com/camel-ai/oasis) by CAMEL-AI ê¢â¬â multi-agent social simulation framework
- [KuzuDB](https://github.com/kuzudb/kuzu) ê¢â¬â embedded graph database

## License

AGPL-3.0

---

![MiroFish Dashboard](static/image/mirofish_dashboard.png)

---

# MiroFish (PortuguêÂªs)

Um motor de previsêÂ£o baseado em inteligêÂªncia de enxame. Envie documentos descrevendo qualquer cenêÂ¡rio e o MiroFish simula milhares de agentes de IA reagindo em redes sociais para prever como os eventos vêÂ£o se desenrolar.

**Demo:** [synth.scty.org](https://synth.scty.org)

> Fork de [666ghj/MiroFish](https://github.com/666ghj/MiroFish) ê¢â¬â totalmente traduzido para inglêÂªs, armazenamento local em grafo com KuzuDB, suporte a Claude/Codex CLI adicionado.

## O que faz

1. **Envie sementes de realidade** ê¢â¬â PDFs, markdown ou arquivos de texto (notêÂ­cias, propostas de polêÂ­ticas, relatêÂ³rios financeiros, qualquer coisa)
2. **Descreva o que prever** ê¢â¬â prompt em linguagem natural (ex.: "Preveja a reaêÂ§êÂ£o pêÂºblica a esta polêÂ­tica em 60 dias")
3. **MiroFish constrêÂ³i um mundo** ê¢â¬â extrai entidades e relacionamentos em um grafo de conhecimento, gera personas de agentes de IA com personalidades e opiniêÂµes distintas
4. **Agentes simulam redes sociais** ê¢â¬â simulaêÂ§êÂ£o em duas plataformas (Twitter + Reddit) onde agentes postam, respondem, curtem, debatem e seguem uns aos outros
5. **Obtenha um relatêÂ³rio de previsêÂ£o** ê¢â¬â a IA analisa todos os dados da simulaêÂ§êÂ£o e produz conclusêÂµes. Converse com o agente de relatêÂ³rios ou entreviste agentes simulados individualmente.

## MudanêÂ§as em relaêÂ§êÂ£o ao upstream

| êÂrea | Upstream | Este fork |
|------|----------|-----------|
| **Idioma** | Interface e prompts em chinêÂªs | Totalmente em inglêÂªs (60+ arquivos traduzidos) |
| **Provedores LLM** | Apenas Alibaba Qwen | OpenAI, Anthropic, Claude CLI, Codex CLI |
| **Banco de grafos** | ServiêÂ§o de grafo hospedado | KuzuDB local (embutido, gratuito) |
| **ExtraêÂ§êÂ£o de entidades** | Pipeline de extraêÂ§êÂ£o gerenciada | ExtraêÂ§êÂ£o via LLM (usa seu prêÂ³prio modelo) |
| **AutenticaêÂ§êÂ£o** | Requer chaves de API | Pode usar assinaturas do Claude Code ou Codex CLI (sem custo de API separado) |

## InêÂ­cio rêÂ¡pido

### PrêÂ©-requisitos

- Node.js 18+
- Python 3.11-3.12
- [uv](https://docs.astral.sh/uv/) (gerenciador de pacotes Python)

### ConfiguraêÂ§êÂ£o

```bash
cp .env.example .env
# Edite .env ê¢â¬â escolha seu provedor LLM (veja abaixo)
npm run setup:all
npm run dev
```

- Frontend: http://localhost:3000
- API Backend: http://localhost:5001

### Docker

```bash
cp .env.example .env
docker compose up -d --build
```

O Docker compila o frontend Vue, serve-o a partir do app Flask e expêÂµe o app combinado na porta `5001` dentro do container.

## Provedores LLM

Defina `LLM_PROVIDER` no `.env`:

| Provedor | ConfiguraêÂ§êÂ£o | Custo |
|----------|--------------|-------|
| `claude-cli` | Apenas defina `LLM_PROVIDER=claude-cli` | Usa sua assinatura do Claude Code |
| `codex-cli` | Apenas defina `LLM_PROVIDER=codex-cli` | Usa sua assinatura do Codex CLI |
| `openai` | Defina `LLM_API_KEY` + `LLM_MODEL_NAME` | Pagamento por token |
| `anthropic` | Defina `LLM_API_KEY` + `LLM_MODEL_NAME` | Pagamento por token |

```env
# Exemplo: usar Codex CLI (sem chave de API)
LLM_PROVIDER=codex-cli

# Exemplo: usar API da OpenAI
LLM_PROVIDER=openai
LLM_API_KEY=sk-...
LLM_MODEL_NAME=gpt-4o-mini
```

## Arquitetura

```
frontend/          Vue 3 + Vite + D3.js (visualizaêÂ§êÂ£o de grafos)
backend/
  app/
    api/           Endpoints REST Flask enxutos (grafo, simulaêÂ§êÂ£o, relatêÂ³rio)
    core/          SessêÂ£o workbench, registro de sessêÂµes, carregador de recursos, tarefas
    resources/     Adaptadores para projetos, documentos, Kuzu, simulaêÂ§êÂµes, relatêÂ³rios
    tools/         OperaêÂ§êÂµes combinêÂ¡veis do workbench (ingestêÂ£o, construêÂ§êÂ£o, preparaêÂ§êÂ£o, execuêÂ§êÂ£o, relatêÂ³rio)
    services/
      graph_db.py          Grafo de conhecimento com KuzuDB
      entity_extractor.py  ExtraêÂ§êÂ£o de entidades/relacionamentos via LLM
      graph_builder.py     Pipeline ontologia ê¢â â grafo
      simulation_runner.py SimulaêÂ§êÂ£o multi-agente OASIS (subprocesso)
      report_agent.py      Agente ReACT com chamada de ferramentas para relatêÂ³rios
      kuzu_tools.py        Ferramentas de busca, entrevista e anêÂ¡lise
    utils/
      llm_client.py        Cliente LLM multi-provedor (OpenAI/Anthropic/CLI)
  scripts/         Scripts do simulador OASIS (Twitter + Reddit)
```

Os metadados da sessêÂ£o workbench sêÂ£o persistidos em `backend/uploads/workbench_sessions/`, e o estado de tarefas de longa duraêÂ§êÂ£o êÂ© persistido em `backend/uploads/tasks/`.

O backend estêÂ¡ sendo refatorado em formato pi: um nêÂºcleo de sessêÂ£o workbench, adaptadores de recursos plugêÂ¡veis, ferramentas combinêÂ¡veis e camadas de API enxutas.

## Como o pipeline funciona

```
Upload de documento ê¢â â ExtraêÂ§êÂ£o de ontologia via LLM ê¢â â Grafo de conhecimento (KuzuDB)
    ê¢â â Filtragem de entidades ê¢â â GeraêÂ§êÂ£o de personas de agentes (LLM)
    ê¢â â SimulaêÂ§êÂ£o OASIS em duas plataformas (Twitter + Reddit, subprocesso)
    ê¢â â AtualizaêÂ§êÂµes de memêÂ³ria do grafo ê¢â â GeraêÂ§êÂ£o de relatêÂ³rio (agente ReACT)
    ê¢â â Chat interativo com o agente de relatêÂ³rios ou agentes individuais
```

## Agradecimentos

- [MiroFish](https://github.com/666ghj/MiroFish) por 666ghj ê¢â¬â projeto original
- [OASIS](https://github.com/camel-ai/oasis) por CAMEL-AI ê¢â¬â framework de simulaêÂ§êÂ£o social multi-agente
- [KuzuDB](https://github.com/kuzudb/kuzu) ê¢â¬â banco de dados de grafos embutido

## LicenêÂ§a

AGPL-3.0

---

![MiroFish Architecture](static/image/mirofish_architecture.png)

---

Projeto  - ARCKHÉe