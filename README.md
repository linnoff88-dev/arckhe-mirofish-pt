![MiroFish Hero](static/image/mirofish_hero.png)

# MiroFish

> **[Leia em PortuguÃªs](#mirofish-portuguÃªs)**

A swarm intelligence prediction engine. Upload documents describing any scenario, and MiroFish simulates thousands of AI agents reacting on social media to predict how events will unfold.

**Live:** [synth.scty.org](https://synth.scty.org)

> Fork of [666ghj/MiroFish](https://github.com/666ghj/MiroFish) â€” fully translated to English, local KuzuDB graph storage, Claude/Codex CLI support added.

## What it does

1. **Upload reality seeds** â€” PDFs, markdown, or text files (news articles, policy drafts, financial reports, anything)
2. **Describe what to predict** â€” natural language prompt (e.g., "Predict public reaction to this policy over 60 days")
3. **MiroFish builds a world** â€” extracts entities and relationships into a knowledge graph, generates AI agent personas with distinct personalities and opinions
4. **Agents simulate social media** â€” dual-platform simulation (Twitter + Reddit) where agents post, reply, like, argue, and follow each other
5. **Get a prediction report** â€” AI analyzes all simulation data and produces findings. Chat with the report agent or interview individual simulated agents.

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
# Edit .env â€” pick your LLM provider (see below)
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
      graph_builder.py     Ontology â†’ graph pipeline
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
Document upload â†’ LLM ontology extraction â†’ Knowledge graph (KuzuDB)
    â†’ Entity filtering â†’ Agent persona generation (LLM)
    â†’ OASIS dual-platform simulation (Twitter + Reddit subprocess)
    â†’ Graph memory updates â†’ Report generation (ReACT agent)
    â†’ Interactive chat with report agent or individual agents
```

## Acknowledgments

- [MiroFish](https://github.com/666ghj/MiroFish) by 666ghj â€” original project
- [OASIS](https://github.com/camel-ai/oasis) by CAMEL-AI â€” multi-agent social simulation framework
- [KuzuDB](https://github.com/kuzudb/kuzu) â€” embedded graph database

## License

AGPL-3.0

---

![MiroFish Dashboard](static/image/mirofish_dashboard.png)

---

# MiroFish (PortuguÃªs)

Um motor de previsÃ£o baseado em inteligÃªncia de enxame. Envie documentos descrevendo qualquer cenÃ¡rio e o MiroFish simula milhares de agentes de IA reagindo em redes sociais para prever como os eventos vÃ£o se desenrolar.

**Demo:** [synth.scty.org](https://synth.scty.org)

> Fork de [666ghj/MiroFish](https://github.com/666ghj/MiroFish) â€” totalmente traduzido para inglÃªs, armazenamento local em grafo com KuzuDB, suporte a Claude/Codex CLI adicionado.

## O que faz

1. **Envie sementes de realidade** â€” PDFs, markdown ou arquivos de texto (notÃ­cias, propostas de polÃ­ticas, relatÃ³rios financeiros, qualquer coisa)
2. **Descreva o que prever** â€” prompt em linguagem natural (ex.: "Preveja a reaÃ§Ã£o pÃºblica a esta polÃ­tica em 60 dias")
3. **MiroFish constrÃ³i um mundo** â€” extrai entidades e relacionamentos em um grafo de conhecimento, gera personas de agentes de IA com personalidades e opiniÃµes distintas
4. **Agentes simulam redes sociais** â€” simulaÃ§Ã£o em duas plataformas (Twitter + Reddit) onde agentes postam, respondem, curtem, debatem e seguem uns aos outros
5. **Obtenha um relatÃ³rio de previsÃ£o** â€” a IA analisa todos os dados da simulaÃ§Ã£o e produz conclusÃµes. Converse com o agente de relatÃ³rios ou entreviste agentes simulados individualmente.

## MudanÃ§as em relaÃ§Ã£o ao upstream

| Ãrea | Upstream | Este fork |
|------|----------|-----------|
| **Idioma** | Interface e prompts em chinÃªs | Totalmente em inglÃªs (60+ arquivos traduzidos) |
| **Provedores LLM** | Apenas Alibaba Qwen | OpenAI, Anthropic, Claude CLI, Codex CLI |
| **Banco de grafos** | ServiÃ§o de grafo hospedado | KuzuDB local (embutido, gratuito) |
| **ExtraÃ§Ã£o de entidades** | Pipeline de extraÃ§Ã£o gerenciada | ExtraÃ§Ã£o via LLM (usa seu prÃ³prio modelo) |
| **AutenticaÃ§Ã£o** | Requer chaves de API | Pode usar assinaturas do Claude Code ou Codex CLI (sem custo de API separado) |

## InÃ­cio rÃ¡pido

### PrÃ©-requisitos

- Node.js 18+
- Python 3.11-3.12
- [uv](https://docs.astral.sh/uv/) (gerenciador de pacotes Python)

### ConfiguraÃ§Ã£o

```bash
cp .env.example .env
# Edite .env â€” escolha seu provedor LLM (veja abaixo)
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

O Docker compila o frontend Vue, serve-o a partir do app Flask e expÃµe o app combinado na porta `5001` dentro do container.

## Provedores LLM

Defina `LLM_PROVIDER` no `.env`:

| Provedor | ConfiguraÃ§Ã£o | Custo |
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
frontend/          Vue 3 + Vite + D3.js (visualizaÃ§Ã£o de grafos)
backend/
  app/
    api/           Endpoints REST Flask enxutos (grafo, simulaÃ§Ã£o, relatÃ³rio)
    core/          SessÃ£o workbench, registro de sessÃµes, carregador de recursos, tarefas
    resources/     Adaptadores para projetos, documentos, Kuzu, simulaÃ§Ãµes, relatÃ³rios
    tools/         OperaÃ§Ãµes combinÃ¡veis do workbench (ingestÃ£o, construÃ§Ã£o, preparaÃ§Ã£o, execuÃ§Ã£o, relatÃ³rio)
    services/
      graph_db.py          Grafo de conhecimento com KuzuDB
      entity_extractor.py  ExtraÃ§Ã£o de entidades/relacionamentos via LLM
      graph_builder.py     Pipeline ontologia â†’ grafo
      simulation_runner.py SimulaÃ§Ã£o multi-agente OASIS (subprocesso)
      report_agent.py      Agente ReACT com chamada de ferramentas para relatÃ³rios
      kuzu_tools.py        Ferramentas de busca, entrevista e anÃ¡lise
    utils/
      llm_client.py        Cliente LLM multi-provedor (OpenAI/Anthropic/CLI)
  scripts/         Scripts do simulador OASIS (Twitter + Reddit)
```

Os metadados da sessÃ£o workbench sÃ£o persistidos em `backend/uploads/workbench_sessions/`, e o estado de tarefas de longa duraÃ§Ã£o Ã© persistido em `backend/uploads/tasks/`.

O backend estÃ¡ sendo refatorado em formato pi: um nÃºcleo de sessÃ£o workbench, adaptadores de recursos plugÃ¡veis, ferramentas combinÃ¡veis e camadas de API enxutas.

## Como o pipeline funciona

```
Upload de documento â†’ ExtraÃ§Ã£o de ontologia via LLM â†’ Grafo de conhecimento (KuzuDB)
    â†’ Filtragem de entidades â†’ GeraÃ§Ã£o de personas de agentes (LLM)
    â†’ SimulaÃ§Ã£o OASIS em duas plataformas (Twitter + Reddit, subprocesso)
    â†’ AtualizaÃ§Ãµes de memÃ³ria do grafo â†’ GeraÃ§Ã£o de relatÃ³rio (agente ReACT)
    â†’ Chat interativo com o agente de relatÃ³rios ou agentes individuais
```

## Agradecimentos

- [MiroFish](https://github.com/666ghj/MiroFish) por 666ghj â€” projeto original
- [OASIS](https://github.com/camel-ai/oasis) por CAMEL-AI â€” framework de simulaÃ§Ã£o social multi-agente
- [KuzuDB](https://github.com/kuzudb/kuzu) â€” banco de dados de grafos embutido

## LicenÃ§a

AGPL-3.0

---

![MiroFish Architecture](static/image/mirofish_architecture.png)

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe