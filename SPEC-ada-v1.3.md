# SPEC: Ada — Autonomous Crypto Trading Agent (MVP)

**Projeto**: `ada` — codename oficial do projeto (package: `ada-trader`, repo: `b2tech/ada`)
**Autor**: Bruno Bracaioli / B2 Tech
**Versão**: 1.3.0-draft
**Data**: 2026-04-20
**Status**: Draft — pending backtest validation

---

## 0. Identidade do Produto

**Nome**: **Ada**

**Significado da marca** (camadas semânticas):
- **Ada Lovelace** (1815–1852) — considerada a primeira programadora da história, escreveu o primeiro algoritmo para a Analytical Engine de Charles Babbage. Referência direta à natureza algorítmica e analítica do produto.
- **ADA** é também o ticker do **Cardano**, blockchain que leva o nome de Lovelace — ponte semântica natural com o ecossistema cripto.
- **Ada** é fonéticamente curto (3 letras, 2 sílabas), alinhado ao padrão moderno de naming de agentes de IA (Siri, Alexa, Claude) — o produto é uma agente, não um sistema.

**Posicionamento**: "Ada é uma agente de IA autônoma que opera cripto de forma sistemática."

**Tagline principal**: *"Your analytical agent."*
**Tagline alternativa**: *"The first algorithm. Still trading."*

**Identidade visual (diretrizes)**:
- **Tipografia**: monospace (JetBrains Mono alinhado com SpecOps.black) + serif display opcional para títulos (nod ao período vitoriano de Lovelace)
- **Paleta primária**: preto (#0a0a0a) + verde-terminal (#00ff88) + branco off
- **Paleta secundária opcional**: azul-petróleo / roxo escuro (referência vitoriana-cyberpunk)
- **Logo sugerido**: letra "A" em monospace com underline piscando (cursor de terminal), ou símbolo ∀ (quantificador universal — easter egg matemático)
- **Mascote**: não é Gh0stnel (esse pertence à marca B2 Tech / SpecOps). Ada tem personalidade própria, minimalista, sem mascote obrigatório.

**Identificadores técnicos**:
| Recurso | Valor |
|---------|-------|
| Codename interno | `ada` |
| Repositório GitHub | `b2tech/ada` (ou `brunobracaioli/ada`) |
| PyPI package | `ada-trader` (provável — `ada` está ocupado) |
| Docker image | `ada` |
| Cloud Run job | `ada-trader` |
| Service account GCP | `ada-runner@<project>.iam.gserviceaccount.com` |
| Secret prefix | `ada-*` (ex: `ada-bybit-api-key`) |
| Tabela master no Postgres | prefixo `ada_*` ou schema `ada` |

**Domínios a verificar/registrar** (Bruno deve checar disponibilidade em Porkbun, Namecheap ou Cloudflare Registrar):

Tier 1 — prioritários:
- `ada.black` — alinhado com SpecOps.black, família B2 Tech
- `ada.trade` — descritivo
- `heyada.io` — estilo conversacional (HeyAda, como "Hey Siri")
- `getada.io` — estilo SaaS moderno

Tier 2 — alternativas:
- `ada.capital`, `ada.fund`, `ada.bot`
- `adatrader.io`, `adaquant.io`
- `ada-ai.io`, `adaops.black`

**Atenção trademark**: existem outras entidades com nome "Ada":
- Linguagem de programação Ada (domínio distinto, sem conflito em trading)
- Ada Health (saúde, sem conflito)
- ADA = Americans with Disabilities Act (EUA, sem conflito com tech)
- AdaDomains.io (naming system Cardano, nicho diferente)

Nenhum desses é conflito direto com "AI agent de trading cripto". Recomendado trademark search formal antes de registrar marca comercial (INPI Brasil + USPTO se internacionalizar).

## 0.2 Estratégia de Produto e Go-to-Market

Esta seção registra decisões estratégicas sobre o posicionamento, monetização e evolução do projeto. É **crítica para a arquitetura** porque decisões de go-to-market afetam decisões técnicas (multi-tenancy, compliance, auditabilidade, escalabilidade).

### 0.2.1 Princípio fundamental: validação técnica antes de qualquer compromisso

Nenhuma decisão de sociedade, captação, fusão com tokens externos, parceria comercial formal ou contratação é tomada **antes de validação técnica comprovada**. Validação técnica = track record real de operação com capital próprio, não backtest.

**Motivação**: sem edge real comprovado, qualquer acordo é feito sobre hipótese. Isso:
- Diminui o leverage de negociação (você está vendendo promessa)
- Aumenta risco de ter que renegociar/desfazer depois
- Compromete credibilidade se os resultados não vierem
- Protege amizades e relações profissionais (não envolver terceiros em produto não validado)

**Gate explícito**: primeira conversa séria sobre sociedade/captação/venda acontece **apenas após mínimo 6 meses de operação real com capital próprio e métricas auditáveis**.

### 0.2.2 Tese de valor do produto

Ada **não é** um "bot que faz trader comum ganhar dinheiro". Posicionar assim coloca o produto num mercado saturado (3Commas, Cryptohopper, Pionex) com margem apertada, alto CAC e baixa defensabilidade.

Ada **é**: infraestrutura quant sistemática com track record auditável, voltada para entidades profissionais (family offices, gestoras cripto, exchanges, prop desks) que querem estratégia executável sem construir time quant próprio.

### 0.2.3 Vetores de valor identificados

Ordenados por probabilidade × retorno esperado (análise feita na fase de planejamento):

| Vetor | Retorno potencial | Probabilidade | Esforço incremental |
|-------|-------------------|---------------|---------------------|
| Portfolio técnico + consultoria B2 Tech (indireto) | R$ 100-300k/ano | muito alta | zero (decorre da execução) |
| Conteúdo educacional (cursos, newsletter, YouTube) | R$ 10-50k/mês | alta | baixo (alinhado com content Bruno) |
| Licenciamento B2B (white-label para gestoras/exchanges) | R$ 20-200k/mês por cliente | média | médio (requer multi-tenancy) |
| Exit / aquisição por player cripto | R$ 300k-3M | média | baixo (decorre natural) |
| Gestão de capital de terceiros (2/20) | não-linear | baixa | muito alto (compliance CVM) |

### 0.2.4 Decisões estratégicas registradas

**DEC-001: Neutralidade em tokens**. Ada não emite token próprio, não se funde com tokens existentes, e não aceita acoplamento a tokens específicos como condição de parceria. Razões:
- Evita risco regulatório CVM (tokens atrelados a performance podem ser caracterizados como valores mobiliários não registrados)
- Preserva apelo para compradores institucionais (family offices, gestoras) que evitam projetos token-centric
- Mantém foco técnico em execução quant, não em engenharia de tokenomics

Integrações opcionais com tokens externos podem ser consideradas **após validação técnica** e apenas se agregarem utilidade real ao usuário (ex: desconto para holders), nunca como core da proposta de valor.

**DEC-002: Operação solo até validação**. Bruno é único fundador/operador até resultados reais estarem comprovados. Nenhuma sociedade, advisory board formal ou captação acontece antes de:
- Mínimo 6 meses de operação real com capital próprio
- Sharpe ratio > 1.0 em operação live
- Mínimo 200 trades executados e auditáveis
- Drawdown máximo dentro do especificado

Após esse gate, conversas sobre sociedade/captação podem ser iniciadas com estruturas padrão de tech (equity com vesting, revenue share, advisor agreements), **nunca 50/50 e nunca sem contrato formal**.

**DEC-003: Auditabilidade desde o dia 1**. Todo trade é auditável externamente. Implementação:
- Logs estruturados completos (signal → risk → order → fill → position)
- Hash criptográfico SHA-256 do snapshot diário de estado (equity, positions, daily stats)
- Publicação periódica do hash em blockchain pública (anchoring em Polygon ou Ethereum L2 via serviço tipo OpenTimestamps)
- Custo estimado: R$ 10-50/mês em gas
- Benefício: prova verificável de que resultados não foram manipulados retroativamente

Esta decisão **não requer token próprio nem fusão com blockchain específica**. É blockchain-agnostic e serve apenas como timestamp imutável de evidência.

**DEC-004: Capital próprio, não de terceiros, na fase de validação**. Durante os primeiros 12-18 meses, Ada opera **apenas capital próprio de Bruno**. Capital de terceiros exige:
- Estrutura legal apropriada (fundo de investimento, gestora CVM, ou offshore)
- Compliance KYC/AML
- Auditoria independente
- Contratos de gestão formais

Tudo isso é prematuro antes de edge comprovado. Operar capital de terceiros sem estrutura legal apropriada é crime (gestão não autorizada). Nunca fazer.

**DEC-005: Go-to-market prioritário — conteúdo + consultoria**. Durante fase de validação, monetização acontece via:
1. **Build in public**: documentar processo em Threads, X, YouTube, LinkedIn (Bruno já faz conteúdo técnico)
2. **Consultoria B2 Tech elevada**: case demonstrável eleva ticket e pipeline
3. **Produto educacional opcional**: curso/workshop sobre como construir sistema quant (após ter o próprio funcionando)

**Não fazer** na fase de validação:
- Vender bot pra trader comum (queima posicionamento institucional futuro)
- Cobrar antes de ter track record (compromisso ético)
- Prometer retornos (ético + regulatório)

### 0.2.5 Roadmap estratégico (complementar ao roadmap técnico da seção 15)

| Fase | Timeline | Entregas estratégicas | Métrica gate |
|------|----------|----------------------|--------------|
| Fase 0 — Setup | Mês 1 | Repo, infra, spec | Código rodando |
| Fase 1 — Backtest | Mês 2-3 | Validação estatística edge | Sharpe > 1.2 walk-forward |
| Fase 2 — Paper trading | Mês 4-5 | Validação operacional | 100+ trades, zero bugs |
| Fase 3 — Live pequeno | Mês 6-8 | Track record inicial | 6 meses operação, Sharpe > 1.0 live |
| **Gate crítico** | Mês 9 | **Decisão: escalar, iterar ou encerrar** | Edge real comprovado |
| Fase 4 — Conteúdo + consultoria | Mês 9-12 | Monetização indireta | Receita de content/consultoria |
| Fase 5 — Primeiras conversas B2B | Mês 12-18 | Pipeline de licenciamento | 1-3 LOIs com gestoras/family offices |
| Fase 6 — Escala ou exit | Mês 18-24 | Licenciamento ativo, possível venda | Contrato fechado ou M&A |

### 0.2.6 Não-objetivos explícitos

Deixar claro o que Ada **não é** previne drift de escopo:

- **Não é** plataforma SaaS B2C para traders retail (mercado saturado, baixa margem)
- **Não é** sistema de copy trading (modelo diferente, requer regulação específica)
- **Não é** meme coin ou projeto especulativo (atrelamento a hype destrói tese institucional)
- **Não é** fundo de investimento (requer estrutura legal CVM que está fora de escopo)
- **Não é** oracle ou infraestrutura DeFi (tese diferente, competição diferente)
- **Não é** produto white-label enquanto não houver track record (multi-tenancy é fase 5, não fase 0)

---

## 0.3 Meta-documento

Este documento segue **Spec-Driven Development**: toda feature, comportamento e decisão arquitetural é especificada antes da implementação. Nenhum código de produção é escrito sem spec correspondente. Mudanças no sistema exigem mudança na spec primeiro.

**Princípios de design**:
- Vertical Slice Architecture
- Domain-Driven Design (bounded contexts: Market Data, Signal, Risk, Execution, Reporting)
- Security by Design
- Fail-fast e observabilidade nativa
- Reproducibilidade estatística (seeds, snapshots, versionamento de modelos)

---

## 1. Visão e Escopo

### 1.1 Objetivo

Construir um sistema algorítmico de trading que opera spot em BTC/USDT, ETH/USDT e SOL/USDT na Bybit, executando estratégia de Mean Reversion via Z-Score em candles de 15 minutos, com validação estatística rigorosa antes de capital real.

### 1.2 Hipótese central a validar

> Em candles de 15min de BTC/ETH/SOL, desvios de preço superiores a ±2σ **acompanhados de choque de volume (z-score de volume ≥ +1.5)** apresentam reversão estatisticamente significativa à média dentro de 1-4 candles, com edge positivo após custos de transação (0.1% taker + slippage). A confirmação por volume aumenta a probabilidade de acerto (win rate) em 4-8 pontos percentuais comparado a sinal puro de preço, conforme literatura (Chordia, Roll & Subrahmanyam 2002; Karpoff 1987).

**Hipótese auxiliar**: divergência entre preço e volume (movimento de preço sem confirmação de volume) é sinal preditivo de reversão à média com força estatística mensurável.

### 1.3 Critérios de sucesso do MVP

**Fase de backtest (offline)**:
- Sharpe ratio > 1.2 em walk-forward out-of-sample
- Max drawdown < 15% do capital
- Profit factor > 1.4
- Mínimo 100 trades no período out-of-sample
- Win rate entre 60% e 72% (se >72%, investigar overfitting)
- **Estratégia com volume deve superar baseline de apenas preço em Sharpe e expectância** (teste A/B obrigatório)

**Fase de paper trading (2 semanas mínimo)**:
- Mínimo 100 trades executados
- Win rate dentro de 1 desvio padrão do backtest
- Slippage real < 0.05% médio por trade
- Zero falhas de execução por bugs de código

**Fase de produção (capital pequeno)**:
- Equity curve positiva em 30 dias rolling
- Nenhum trade executado com risco > limite configurado
- Uptime > 99% do worker

### 1.4 Fora de escopo (MVP)

- Trading de perpétuos/futuros (apenas spot)
- Short selling (somente long-only, já que spot)
- Múltiplos timeframes simultâneos
- Múltiplas estratégias em paralelo
- Machine learning / modelos adaptativos
- High-frequency / order book trading
- Arbitragem entre exchanges
- Dashboard frontend (fase 2)

---

## 2. Bounded Contexts (DDD)

### 2.1 Market Data Context
Responsável por aquisição, armazenamento e disponibilização de dados de mercado. Não conhece estratégia nem execução.

### 2.2 Signal Context
Consome dados de mercado, aplica transformações estatísticas, produz sinais (BUY/SELL/HOLD). Não executa ordens.

### 2.3 Risk Context
Valida sinais contra regras de risco (position sizing, exposure limits, daily loss limits). Pode vetar sinais.

### 2.4 Execution Context
Recebe sinais aprovados, traduz em ordens na exchange, gerencia ciclo de vida (submitted → filled → closed). Não calcula sinal nem risco.

### 2.5 Reporting Context
Agrega dados dos demais contextos, calcula métricas, expõe para dashboards e alertas.

---

## 3. Arquitetura Técnica

### 3.1 Diagrama de componentes

```
┌────────────────────────────────────────────────────────────────┐
│                   CLOUD SCHEDULER (15min cron)                 │
└───────────────────────────┬────────────────────────────────────┘
                            │ HTTP trigger
                            ▼
┌────────────────────────────────────────────────────────────────┐
│                     CLOUD RUN JOB: trader                      │
│                                                                │
│  ┌──────────────┐  ┌───────────┐  ┌────────┐  ┌─────────────┐  │
│  │ Market Data  │→ │  Signal   │→ │  Risk  │→ │  Execution  │  │
│  │   Fetcher    │  │  Engine   │  │ Manager│  │   Adapter   │  │
│  └──────┬───────┘  └─────┬─────┘  └────┬───┘  └──────┬──────┘  │
│         │                │             │              │         │
│         └────────────────┴─────────────┴──────────────┘         │
│                          │                                      │
│                          ▼                                      │
│                  ┌──────────────┐                               │
│                  │   Reporter   │                               │
│                  └──────┬───────┘                               │
└─────────────────────────┼──────────────────────────────────────┘
                          │
           ┌──────────────┼──────────────┐
           ▼              ▼              ▼
    ┌──────────┐  ┌──────────────┐  ┌──────────┐
    │ Supabase │  │   Upstash    │  │  Bybit   │
    │ Postgres │  │    Redis     │  │   API    │
    └──────────┘  └──────────────┘  └──────────┘
           ▲              ▲              ▲
           │              │              │
           └──────────────┴──────────────┘
                          │
                  ┌───────┴────────┐
                  │ GCP Secret Mgr │
                  └────────────────┘
```

### 3.2 Stack técnico definitivo

| Camada | Tecnologia | Justificativa |
|--------|-----------|---------------|
| Linguagem | Python 3.11+ | Ecossistema quant, stack Bruno |
| Exchange SDK | `pybit` 5.x | SDK oficial Bybit, WebSocket nativo |
| DataFrames | `pandas` 2.x + `numpy` | Requisito do vectorbt |
| Backtest | `vectorbt` 0.26+ | Vetorizado, grid search, padrão indústria |
| Validação | `pydantic` 2.x | Configs e schemas tipados |
| Logging | `loguru` | Estruturado, JSON-ready |
| Scheduling | APScheduler (dev) / Cloud Scheduler (prod) | Flexível |
| Storage OLTP | Supabase Postgres | Trades, sinais, candles |
| Cache/estado | Upstash Redis | Locks, estado entre execuções |
| Secrets | GCP Secret Manager | Padrão B2 Tech |
| Runtime | Cloud Run Jobs | Serverless, $0 free tier |
| IaC | Terraform | Padrão B2 Tech |
| CI/CD | Cloud Build | Padrão B2 Tech |
| Observabilidade | Cloud Logging + Sentry | Logs + exceptions |
| Teste | `pytest` + `pytest-asyncio` + `hypothesis` | Property-based testing |
| Lint/format | `ruff` + `mypy` strict | Qualidade de código |

### 3.3 Estrutura de diretórios

```
ada/
├── .github/workflows/
│   └── ci.yml
├── infra/
│   ├── terraform/
│   │   ├── main.tf
│   │   ├── cloud_run.tf
│   │   ├── scheduler.tf
│   │   ├── secrets.tf
│   │   └── variables.tf
│   └── cloudbuild.yaml
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_backtest_mean_reversion.ipynb
│   ├── 03_walk_forward_analysis.ipynb
│   └── 04_param_sensitivity.ipynb
├── src/
│   └── ada/
│       ├── __init__.py
│       ├── config/
│       │   ├── __init__.py
│       │   ├── settings.py          # Pydantic Settings
│       │   └── strategy_params.py   # Z-score thresholds, janelas
│       ├── domain/
│       │   ├── market_data/
│       │   │   ├── entities.py      # Candle, Symbol
│       │   │   ├── repository.py    # Interface
│       │   │   └── fetcher.py       # Bybit implementation
│       │   ├── signal/
│       │   │   ├── entities.py           # Signal, SignalType, SignalStrength, IndicatorSnapshot
│       │   │   ├── indicators/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── price_zscore.py   # Price z-score
│       │   │   │   ├── volume_zscore.py  # Volume z-score (log-transform)
│       │   │   │   ├── rvol.py           # Relative volume
│       │   │   │   ├── vwap.py           # VWAP rolling
│       │   │   │   └── composite.py      # Composição, volume_shock, signal_strength
│       │   │   ├── rules.py              # Regras de ENTER/EXIT/STOP
│       │   │   └── engine.py             # Orquestra indicadores + regras
│       │   ├── risk/
│       │   │   ├── entities.py      # Position, RiskLimits
│       │   │   ├── sizer.py         # Position sizing
│       │   │   └── validator.py     # Aprovação/rejeição
│       │   ├── execution/
│       │   │   ├── entities.py      # Order, Trade
│       │   │   ├── broker.py        # Interface
│       │   │   ├── bybit_broker.py  # Impl real
│       │   │   └── paper_broker.py  # Impl simulada
│       │   └── reporting/
│       │       ├── metrics.py       # Sharpe, DD, win rate
│       │       └── reporter.py
│       ├── infrastructure/
│       │   ├── persistence/
│       │   │   ├── supabase_client.py
│       │   │   ├── models.py        # ORM/SQLModel
│       │   │   └── migrations/
│       │   ├── cache/
│       │   │   └── redis_client.py
│       │   ├── secrets/
│       │   │   └── gcp_secrets.py
│       │   └── observability/
│       │       ├── logging.py
│       │       └── sentry.py
│       ├── application/
│       │   ├── trading_cycle.py     # Use case principal
│       │   ├── backtest_runner.py
│       │   └── paper_runner.py
│       └── entrypoints/
│           ├── cloud_run_job.py     # Entry de produção
│           ├── local_worker.py      # Entry local com APScheduler
│           └── cli.py               # Comandos admin
├── tests/
│   ├── unit/
│   ├── integration/
│   └── property/
├── pyproject.toml
├── Dockerfile
├── .env.example
├── README.md
└── SPEC.md
```

---

## 4. Especificação Funcional Detalhada

### 4.1 Market Data Context

#### 4.1.1 Entidade Candle

```python
class Candle(BaseModel):
    symbol: Symbol                # BTC/USDT, ETH/USDT, SOL/USDT
    timeframe: Timeframe          # enum: M15 (único no MVP)
    open_time: datetime           # UTC, inclusive
    close_time: datetime          # UTC, exclusive
    open: Decimal
    high: Decimal
    low: Decimal
    close: Decimal
    volume: Decimal
    quote_volume: Decimal
    trades_count: int
    fetched_at: datetime          # quando foi buscado
```

**Invariantes**:
- `close_time - open_time == 15 minutes`
- `low <= open <= high`
- `low <= close <= high`
- `volume >= 0`
- Precisão decimal: 8 casas para preço, 8 para volume

#### 4.1.2 Comportamento: Fetch de candles

**Input**: symbol, timeframe, lookback_periods
**Output**: `list[Candle]` ordenado por open_time ascendente
**Fonte**: Bybit REST `/v5/market/kline`

**Regras**:
- Sempre busca N+1 candles e descarta o último (candle em formação)
- Valida continuidade temporal (sem gaps)
- Em caso de gap, loga ERROR e aborta ciclo (não extrapola dados)
- Rate limit: respeita 600 req/min da Bybit via token bucket local
- Retry: 3 tentativas com exponential backoff (1s, 2s, 4s)
- Timeout: 5s por request

**Persistência**:
- Candles fechados são persistidos no Postgres (tabela `market_candles`)
- PK composta: `(symbol, timeframe, open_time)`
- Índice em `(symbol, open_time DESC)` para queries recentes

### 4.2 Signal Context

**Mudança chave na v1.2**: volume deixa de ser filtro binário simples e passa a ser **sinal primário confirmatório**. A estratégia é uma **composição de indicadores** (compound signal) onde preço e volume precisam estar alinhados para disparar entrada.

#### 4.2.1 Indicadores calculados

Todos os indicadores são calculados por symbol a cada ciclo, usando a série de candles fechados.

##### 4.2.1.1 Price Z-Score

Detecta desvios anormais de retorno.

```
returns[t]       = ln(close[t] / close[t-1])
μ_price          = mean(returns[t-N_price : t])
σ_price          = stdev(returns[t-N_price : t])
price_zscore[t]  = (returns[t] - μ_price) / σ_price
```

##### 4.2.1.2 Volume Z-Score

Detecta choques de volume (spikes ou quedas anormais).

```
log_volume[t]    = ln(quote_volume[t] + 1)     # +1 para evitar log(0)
μ_vol            = mean(log_volume[t-N_vol : t])
σ_vol            = stdev(log_volume[t-N_vol : t])
volume_zscore[t] = (log_volume[t] - μ_vol) / σ_vol
```

Uso do log: volume tem distribuição log-normal em cripto (fat tails, skew positivo). Log-transform aproxima gaussiana, tornando z-score estatisticamente válido.

##### 4.2.1.3 Relative Volume (RVOL)

Ratio simples de atividade vs. média.

```
rvol[t] = quote_volume[t] / mean(quote_volume[t-N_rvol : t])
```

Interpretação:
- `rvol < 0.5` → mercado morto, evitar
- `rvol ~ 1.0` → atividade normal
- `rvol >= 1.5` → atividade elevada, sinais mais confiáveis
- `rvol >= 3.0` → evento/notícia, cautela redobrada

##### 4.2.1.4 VWAP Rolling

Preço médio ponderado por volume em janela móvel.

```
typical_price[t] = (high[t] + low[t] + close[t]) / 3
vwap[t]          = Σ(typical_price[i] × quote_volume[i]) / Σ(quote_volume[i])
                   para i em [t-N_vwap, t]
vwap_deviation   = (close[t] - vwap[t]) / vwap[t]
```

Interpretação:
- `close < vwap` → preço abaixo do "valor justo" recente → favorece long
- `close > vwap` → preço acima → desfavorece long (em estratégia mean reversion)

##### 4.2.1.5 Volume Shock Detection

Sinal binário derivado, facilita leitura de regras.

```
volume_shock[t]  = (volume_zscore[t] >= vol_shock_threshold)
                   AND (rvol[t] >= rvol_min_threshold)
```

##### 4.2.1.6 Parâmetros configuráveis (defaults MVP)

| Parâmetro | Default | Faixa grid-search |
|-----------|---------|-------------------|
| `N_price` (lookback preço) | 60 | [30, 60, 90, 120] |
| `N_vol` (lookback volume) | 60 | [30, 60, 90, 120] |
| `N_rvol` (janela RVOL) | 20 | [10, 20, 30] |
| `N_vwap` (janela VWAP) | 96 | [48, 96, 192] (12h, 24h, 48h) |
| `price_entry_threshold` | 2.0 | [1.5, 2.0, 2.5] |
| `price_stop_threshold` | 3.0 | [2.5, 3.0, 3.5] |
| `price_exit_threshold` | 0.0 | fixo (reversão à média) |
| `vol_shock_threshold` | 1.5 | [1.0, 1.5, 2.0, 2.5] |
| `rvol_min_threshold` | 1.3 | [1.0, 1.3, 1.5, 2.0] |
| `vwap_max_deviation` | -0.002 | [-0.005, -0.002, 0.0] |
| `min_quote_volume_abs` | 100000 USDT | fixo (liquidez mínima) |

#### 4.2.2 Entidade Signal

```python
class SignalType(str, Enum):
    ENTER_LONG = "enter_long"
    EXIT_LONG = "exit_long"
    STOP_LONG = "stop_long"
    HOLD = "hold"

class SignalStrength(str, Enum):
    """Força do sinal, derivada de quantos indicadores confirmaram."""
    NONE = "none"
    WEAK = "weak"        # 1 indicador
    MODERATE = "moderate" # 2 indicadores
    STRONG = "strong"    # 3 indicadores
    VERY_STRONG = "very_strong"  # 4+ indicadores

class IndicatorSnapshot(BaseModel):
    """Snapshot de todos os indicadores no momento do sinal."""
    price_zscore: Decimal
    volume_zscore: Decimal
    log_volume_zscore: Decimal
    rvol: Decimal
    vwap: Decimal
    vwap_deviation: Decimal
    volume_shock: bool
    quote_volume: Decimal

class Signal(BaseModel):
    symbol: Symbol
    signal_type: SignalType
    signal_strength: SignalStrength
    generated_at: datetime
    candle_close_time: datetime
    price_reference: Decimal
    indicators: IndicatorSnapshot
    triggered_rules: list[str]    # quais regras foram satisfeitas
    metadata: dict                # params usados
```

#### 4.2.3 Regras de geração de sinal (composite)

**Filosofia**: sinal só é aprovado quando **múltiplos indicadores confirmam** a mesma tese. Mean reversion apenas de preço é ruído; mean reversion com choque de volume é estatisticamente mais robusto.

**Estado**: posição atual por symbol (LONG ou FLAT), lida do Redis.

##### 4.2.3.1 Lógica de entrada (FLAT → ENTER_LONG)

Para gerar ENTER_LONG, **todas** as condições obrigatórias devem ser satisfeitas:

**Condições obrigatórias (AND)**:
1. `price_zscore <= -price_entry_threshold` (preço caiu anormalmente)
2. `volume_shock == True` (volume_zscore ≥ threshold E rvol ≥ threshold)
3. `quote_volume >= min_quote_volume_abs` (liquidez absoluta mínima)

**Condições bonus (contribuem para signal_strength, não obrigatórias)**:
4. `vwap_deviation <= vwap_max_deviation` (preço abaixo do VWAP)
5. `rvol >= 2.0` (atividade muito elevada)

Pseudo-código:

```
função avaliar_entrada(indicators):
    triggered = []

    if indicators.price_zscore <= -price_entry_threshold:
        triggered.append("price_oversold")
    else:
        return HOLD, NONE, []

    if indicators.volume_shock:
        triggered.append("volume_shock")
    else:
        return HOLD, NONE, triggered

    if indicators.quote_volume < min_quote_volume_abs:
        return HOLD, NONE, triggered  # sem liquidez, aborta

    # Bonus
    if indicators.vwap_deviation <= vwap_max_deviation:
        triggered.append("below_vwap")

    if indicators.rvol >= 2.0:
        triggered.append("high_activity")

    strength = map_strength(len(triggered))
    return ENTER_LONG, strength, triggered
```

##### 4.2.3.2 Lógica de saída (LONG → EXIT/STOP)

Saída tem lógica mais simples — prioriza preservação de capital:

```
se posição == LONG:
    se price_zscore >= price_exit_threshold:
        gera EXIT_LONG (reason: "mean_reversion_completed")

    senão se price_zscore <= -price_stop_threshold:
        gera STOP_LONG (reason: "stop_loss_zscore")

    senão se tempo_desde_entrada > max_hold_candles (default 12 = 3h):
        gera EXIT_LONG (reason: "time_stop")
        # evita ficar preso em posição que não reverteu

    senão:
        gera HOLD
```

**Novo parâmetro**:
- `max_hold_candles` = 12 (3 horas em 15min) — time stop para evitar posições "zumbi"

##### 4.2.3.3 Rejeição de sinal por anomalia de volume

**Guardrail**: se `rvol >= 5.0`, isso indica evento extraordinário (notícia, hack, pump & dump). Em vez de entrar, **sistema gera HOLD e alerta operacional** — mercado está em regime não modelado pela estratégia.

Este é um **filtro de regime** simples mas efetivo contra trades em condições fora do treinamento do modelo estatístico.

##### 4.2.3.4 Trade-off esperado pela composição

Adicionar requisito de volume **reduz frequência de trades** mas **aumenta qualidade**:

| Métrica | Só preço (v1.1) | Preço + volume (v1.2) |
|---------|----------------|----------------------|
| Trades/dia por symbol | ~8-12 | ~3-5 |
| Win rate esperado | 55-62% | 60-68% |
| Avg win / avg loss | 1.0 | 1.1-1.3 |
| Expectância | marginal | significativamente melhor |

**Trade-off**: menor frequência significa amostra menor para convergência estatística. Por isso o MVP exige mínimo 100 trades no out-of-sample para validação.

**Rastreabilidade**: todo Signal é persistido em `signals` tabela com IndicatorSnapshot completo antes de ir pro Risk Context. Permite análise post-hoc de quais combinações de indicadores performaram melhor.

### 4.3 Risk Context

#### 4.3.1 Entidade Position

```python
class Position(BaseModel):
    id: UUID
    symbol: Symbol
    side: Literal["long"]
    status: Literal["open", "closed"]
    entry_price: Decimal
    entry_time: datetime
    quantity: Decimal
    quote_amount: Decimal         # quanto USDT foi alocado
    stop_loss_zscore: Decimal
    exit_price: Decimal | None
    exit_time: datetime | None
    pnl_quote: Decimal | None
    pnl_percent: Decimal | None
    fees_paid: Decimal
    exit_reason: Literal["mean_reversion", "stop_loss", "manual"] | None
```

#### 4.3.2 Regras de Risk Management

**Position sizing (fixo no MVP)**:
- `per_trade_quote_usdt` = 20 USDT (configurável)
- Quantidade = `per_trade_quote_usdt / price_reference`
- Arredondamento para lot size da Bybit

**Limites hard (trade rejeitado se violado)**:
- Máximo 1 posição aberta por symbol simultaneamente
- Máximo 3 posições abertas totais no sistema
- Capital total alocado ≤ 60 USDT (3 × 20)
- Loss diário máximo: -5 USDT → circuit breaker ativa, sistema não abre novas posições até UTC midnight
- Saldo mínimo na conta: 100 USDT (aborta se abaixo)

**Validação de Signal**:
- ENTER_LONG é rejeitado se:
  - Já existe posição aberta no symbol
  - Limite de posições totais atingido
  - Circuit breaker de loss diário ativo
  - Saldo insuficiente
- EXIT_LONG / STOP_LONG nunca são rejeitados (sempre prioriza saída)

**Decisão registrada**: todo veto é logado em `risk_decisions` com razão.

### 4.4 Execution Context

#### 4.4.1 Entidade Order

```python
class OrderStatus(str, Enum):
    PENDING = "pending"
    SUBMITTED = "submitted"
    FILLED = "filled"
    PARTIALLY_FILLED = "partially_filled"
    REJECTED = "rejected"
    CANCELLED = "cancelled"

class Order(BaseModel):
    id: UUID
    signal_id: UUID
    symbol: Symbol
    side: Literal["buy", "sell"]
    order_type: Literal["market"]  # somente market no MVP
    quantity: Decimal
    status: OrderStatus
    exchange_order_id: str | None
    submitted_at: datetime | None
    filled_at: datetime | None
    avg_fill_price: Decimal | None
    filled_quantity: Decimal | None
    fees: Decimal | None
    error_message: str | None
```

#### 4.4.2 Broker Interface

```python
class Broker(Protocol):
    async def submit_market_order(
        self, symbol: Symbol, side: Side, quantity: Decimal
    ) -> Order: ...
    async def get_order_status(self, exchange_order_id: str) -> OrderStatus: ...
    async def get_balance(self, asset: str) -> Decimal: ...
    async def get_lot_size(self, symbol: Symbol) -> LotSize: ...
```

**Implementações**:
- `BybitBroker` — real, chama API Bybit
- `PaperBroker` — simulado, usa preço de mercado real + slippage estimado

#### 4.4.3 Regras de execução

- Somente ordens MARKET no MVP (aceita slippage por simplicidade)
- Timeout de fill: 10s. Se não fillou, cancela e loga alerta
- Após fill confirmado, cria/atualiza Position correspondente no DB
- Fees são lidas da resposta real da exchange, nunca estimadas
- Idempotência: cada Order tem `client_order_id` (UUID) enviado pra Bybit pra evitar duplicatas em retry

### 4.5 Reporting Context

#### 4.5.1 Métricas calculadas

Por ciclo (real-time):
- Posições abertas
- PnL não realizado
- Saldo atual

Diário (agregado):
- Número de trades
- Win rate (wins / total)
- Profit factor (gross_profit / gross_loss)
- Expectância em R (ganho médio / perda média ponderado)
- PnL realizado
- Fees pagas

Rolling (30 dias):
- Sharpe ratio (anualizado)
- Sortino ratio
- Max drawdown (% e absoluto)
- Calmar ratio
- Equity curve

#### 4.5.2 Storage

Tabela `daily_stats` agregada via cron diário (Cloud Scheduler 00:05 UTC).

#### 4.5.3 Blockchain Anchoring (Auditabilidade Imutável)

**Objetivo**: provar para futuros auditores, compradores ou investidores que o histórico de trades e métricas não foi alterado retroativamente. Implementa DEC-003.

**Mecanismo**:

Diariamente, após o cálculo de `daily_stats`:

1. **Gera snapshot do estado**: JSON serializado contendo:
   - Hash do dia anterior (encadeamento estilo blockchain)
   - Data
   - Número de trades
   - Equity
   - PnL realizado
   - Lista ordenada de trade IDs do dia
   - Posições abertas

2. **Calcula hash SHA-256** do snapshot JSON canonicalizado (keys ordenadas).

3. **Publica hash** em blockchain pública. Três opções de implementação:

   **Opção A (recomendada): OpenTimestamps**
   - Serviço gratuito, usa Bitcoin como ancora
   - Cliente Python: `opentimestamps-client`
   - Prova é verificável independentemente
   - Sem custo direto de gas
   - Latência: ~6h para confirmação final

   **Opção B: Transação simples em Polygon/Base**
   - Envia transação com 0 valor, hash como `data` field
   - Custo: ~R$ 0,10 por anchor (Polygon) ou ~R$ 0,05 (Base)
   - Latência: segundos
   - Requer wallet dedicada com saldo mínimo

   **Opção C: EAS (Ethereum Attestation Service)**
   - Cria attestation estruturado on-chain
   - Mais caro (~R$ 1-3 em L2), mais rich em metadados
   - Útil se for oferecer "auditoria como serviço" no futuro

   **Default MVP**: Opção A (OpenTimestamps). Zero custo, sem gerenciamento de wallet.

4. **Persiste comprovante**: tabela `anchor_proofs` com:
   - Data
   - Hash do snapshot
   - ID da transação / prova OTS
   - URL de verificação pública

**Verificação externa**: qualquer auditor pode, dado um snapshot de data X, recalcular o hash e verificar que ele bate com o hash ancorado em blockchain naquela data. Se snapshot foi alterado após ancoragem, hashes divergem — prova de manipulação.

**O que NÃO é**:
- NÃO é smart contract complexo
- NÃO é emissão de token
- NÃO é "IA on-chain"
- NÃO requer integração com blockchain específica ou token específico
- É apenas timestamp imutável de evidência criptográfica

**Componente**: novo módulo `src/ada/domain/reporting/anchoring.py` com classe `BlockchainAnchor`.

**Custo operacional estimado**: R$ 0-50/mês dependendo da opção escolhida.

---

## 5. Modelo de Dados (Postgres)

### 5.1 Schemas principais

```sql
-- Candles de mercado
CREATE TABLE market_candles (
    symbol          TEXT NOT NULL,
    timeframe       TEXT NOT NULL,
    open_time       TIMESTAMPTZ NOT NULL,
    close_time      TIMESTAMPTZ NOT NULL,
    open            NUMERIC(20,8) NOT NULL,
    high            NUMERIC(20,8) NOT NULL,
    low             NUMERIC(20,8) NOT NULL,
    close           NUMERIC(20,8) NOT NULL,
    volume          NUMERIC(28,8) NOT NULL,
    quote_volume    NUMERIC(28,8) NOT NULL,
    trades_count    INTEGER NOT NULL,
    fetched_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (symbol, timeframe, open_time)
);
CREATE INDEX idx_candles_symbol_time ON market_candles (symbol, open_time DESC);

-- Sinais gerados (v1.2: inclui indicadores de volume)
CREATE TABLE signals (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    symbol                  TEXT NOT NULL,
    signal_type             TEXT NOT NULL,
    signal_strength         TEXT NOT NULL,       -- none, weak, moderate, strong, very_strong
    generated_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    candle_close_time       TIMESTAMPTZ NOT NULL,
    price_reference         NUMERIC(20,8) NOT NULL,

    -- Indicadores de preço
    price_zscore            NUMERIC(10,4) NOT NULL,

    -- Indicadores de volume (novos na v1.2)
    volume_zscore           NUMERIC(10,4) NOT NULL,
    rvol                    NUMERIC(10,4) NOT NULL,
    vwap                    NUMERIC(20,8) NOT NULL,
    vwap_deviation          NUMERIC(10,6) NOT NULL,
    volume_shock            BOOLEAN NOT NULL DEFAULT FALSE,
    quote_volume            NUMERIC(28,8) NOT NULL,

    -- Rastreabilidade
    triggered_rules         TEXT[] NOT NULL DEFAULT '{}',
    metadata                JSONB NOT NULL DEFAULT '{}'::jsonb
);
CREATE INDEX idx_signals_symbol_time ON signals (symbol, generated_at DESC);
CREATE INDEX idx_signals_strength ON signals (signal_strength) WHERE signal_type != 'hold';

-- Decisões de risco
CREATE TABLE risk_decisions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    signal_id       UUID NOT NULL REFERENCES signals(id),
    decision        TEXT NOT NULL,  -- approved, rejected
    reason          TEXT,
    decided_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    context         JSONB NOT NULL DEFAULT '{}'::jsonb
);

-- Ordens
CREATE TABLE orders (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    signal_id           UUID NOT NULL REFERENCES signals(id),
    symbol              TEXT NOT NULL,
    side                TEXT NOT NULL,
    order_type          TEXT NOT NULL,
    quantity            NUMERIC(20,8) NOT NULL,
    status              TEXT NOT NULL,
    exchange_order_id   TEXT UNIQUE,
    client_order_id     UUID NOT NULL UNIQUE,
    submitted_at        TIMESTAMPTZ,
    filled_at           TIMESTAMPTZ,
    avg_fill_price      NUMERIC(20,8),
    filled_quantity     NUMERIC(20,8),
    fees                NUMERIC(20,8),
    error_message       TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_orders_status ON orders (status);
CREATE INDEX idx_orders_symbol ON orders (symbol, created_at DESC);

-- Posições
CREATE TABLE positions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    symbol              TEXT NOT NULL,
    side                TEXT NOT NULL,
    status              TEXT NOT NULL,
    entry_order_id      UUID REFERENCES orders(id),
    exit_order_id       UUID REFERENCES orders(id),
    entry_price         NUMERIC(20,8) NOT NULL,
    entry_time          TIMESTAMPTZ NOT NULL,
    quantity            NUMERIC(20,8) NOT NULL,
    quote_amount        NUMERIC(20,8) NOT NULL,
    stop_loss_zscore    NUMERIC(10,4),
    exit_price          NUMERIC(20,8),
    exit_time           TIMESTAMPTZ,
    pnl_quote           NUMERIC(20,8),
    pnl_percent         NUMERIC(10,4),
    fees_paid           NUMERIC(20,8) NOT NULL DEFAULT 0,
    exit_reason         TEXT
);
CREATE INDEX idx_positions_status ON positions (status);
CREATE INDEX idx_positions_symbol ON positions (symbol, entry_time DESC);

-- Estatísticas diárias (materializada via cron)
CREATE TABLE daily_stats (
    date                DATE PRIMARY KEY,
    total_trades        INTEGER NOT NULL,
    wins                INTEGER NOT NULL,
    losses              INTEGER NOT NULL,
    win_rate            NUMERIC(6,4),
    gross_profit        NUMERIC(20,8),
    gross_loss          NUMERIC(20,8),
    profit_factor       NUMERIC(10,4),
    expectancy_r        NUMERIC(10,4),
    realized_pnl        NUMERIC(20,8),
    fees_paid           NUMERIC(20,8),
    computed_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Provas de ancoragem blockchain (auditabilidade)
CREATE TABLE anchor_proofs (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    snapshot_date       DATE NOT NULL UNIQUE,
    snapshot_hash       TEXT NOT NULL,           -- SHA-256 hex
    snapshot_json       JSONB NOT NULL,          -- snapshot completo
    previous_hash       TEXT,                    -- hash do dia anterior (encadeamento)
    anchor_method       TEXT NOT NULL,           -- 'opentimestamps', 'polygon', 'base', 'eas'
    anchor_tx_id        TEXT,                    -- tx hash ou OTS proof id
    anchor_url          TEXT,                    -- URL de verificação pública
    anchored_at         TIMESTAMPTZ NOT NULL,
    verified_at         TIMESTAMPTZ,             -- quando foi verificado on-chain
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_anchor_date ON anchor_proofs (snapshot_date DESC);
```

### 5.2 Migrations

- Gerenciadas via `alembic`
- Cada PR que altera schema inclui migration
- Rollback sempre testado em staging

---

## 6. Redis — Estado e Locks

### 6.1 Keys

| Key | Tipo | TTL | Propósito |
|-----|------|-----|-----------|
| `lock:trading_cycle` | String | 120s | Lock global de execução do ciclo (evita overlap) |
| `position:{symbol}` | Hash | nenhum | Estado da posição aberta |
| `circuit_breaker:daily_loss` | String | até UTC midnight | Flag de circuit breaker ativo |
| `last_cycle:{symbol}` | String | 900s | Timestamp do último ciclo bem-sucedido |
| `balance:usdt` | String | 60s | Cache de saldo USDT |

### 6.2 Lock de ciclo

- Cloud Scheduler pode disparar concorrentemente em edge cases
- Primeira ação do job: `SET lock:trading_cycle <run_id> NX EX 120`
- Se falha ao adquirir: loga WARN e sai com exit 0
- Release: `DEL lock:trading_cycle` no finally

---

## 7. Fluxo de Execução — Trading Cycle

Pseudo-código do use case principal:

```
function trading_cycle(run_id):
    acquire_lock(timeout=120s) or exit(0)

    try:
        check_circuit_breaker() or exit(0)

        for symbol in [BTC, ETH, SOL]:
            candles = fetcher.fetch_last_n(symbol, n=70)
            persist(candles)

            signal = signal_engine.generate(symbol, candles)
            persist(signal)

            if signal.type == HOLD:
                continue

            risk_decision = risk_manager.validate(signal)
            persist(risk_decision)

            if risk_decision.rejected:
                continue

            order = execution.execute(signal, risk_decision)
            persist(order)

            if order.filled:
                update_position(order)
                invalidate_balance_cache()

        update_daily_stats_if_first_run_of_day()

    except Exception as e:
        log_error(e)
        sentry.capture(e)
        raise
    finally:
        release_lock()
```

**Idempotência**: mesmo que o ciclo seja executado 2x pro mesmo candle, a geração de sinal é determinística e o Risk Manager bloqueia segunda ordem no mesmo symbol.

---

## 8. Backtesting — Spec da Fase 1

### 8.1 Dados

- Fonte: Bybit histórico via `pybit.unified_trading.HTTP().get_kline()` ou dataset público (Binance Vision como fallback)
- Período: mínimo **18 meses** para ter amostras em diferentes regimes (bull, bear, ranging)
- Timeframe: 15min
- Armazenamento: Parquet local em `data/candles/{symbol}.parquet`
- **Importante**: dataset deve conter `quote_volume` e `trades_count` por candle — não apenas OHLCV básico. Volume é input primário da estratégia v1.2.

### 8.2 Metodologia

**Walk-forward analysis**:
- Janela de treino: 6 meses
- Janela de teste: 1 mês
- Step: 1 mês (rolling)
- Total: ~12 janelas out-of-sample

**Grid search de parâmetros v1.2** (no treino):

Parâmetros de preço:
- `N_price`: [30, 60, 90, 120]
- `price_entry_threshold`: [1.5, 2.0, 2.5]
- `price_stop_threshold`: [2.5, 3.0, 3.5]

Parâmetros de volume:
- `N_vol`: [30, 60, 90]
- `vol_shock_threshold`: [1.0, 1.5, 2.0]
- `rvol_min_threshold`: [1.0, 1.3, 1.5, 2.0]

Total: 4 × 3 × 3 × 3 × 3 × 4 = **432 combinações**.

Dado o volume de combinações, aplicar regularização para evitar overfitting:
- **Nested cross-validation**: parâmetros selecionados em fold interno, avaliados em fold externo
- **Bonferroni correction** ao reportar p-valores do edge
- **Minimum trades per config**: descartar combinações com <50 trades no treino

**Seleção de parâmetros**: melhor Sharpe em treino → aplicado em teste sem refit.

### 8.3 Teste A/B — Baseline vs v1.2 (obrigatório)

**Objetivo**: confirmar que adicionar volume como sinal primário **melhora estatisticamente** a estratégia vs. baseline apenas de preço.

**Estratégia A (baseline)**: Z-score de preço puro (spec v1.1 original).
**Estratégia B (v1.2)**: Z-score de preço + volume shock + filtros compostos.

**Métricas comparadas** em dados out-of-sample:
- Sharpe ratio
- Profit factor
- Win rate
- Expectância por trade
- Max drawdown
- Total return

**Teste estatístico**:
- Bootstrap resampling (1000 iterações) da diferença de Sharpe entre A e B
- Intervalo de confiança 95% deve excluir zero para afirmar que B > A
- Se IC inclui zero: volume não adiciona edge mensurável → reverter para v1.1 ou revisar abordagem

**Gate obrigatório**: v1.2 só segue pra paper trading se superar baseline com significância estatística. Caso contrário, simplicidade vence (Occam).

### 8.4 Custos modelados

- Taker fee Bybit spot: 0.1% por lado (0.2% round-trip)
- Slippage estimado: 0.02% por lado (conservador, baseado em spreads observados)
- Total fricção por trade: 0.24%
- **Slippage dependente de RVOL**: em candles com RVOL < 1.0 (mercado morto), slippage modelado como 0.05% por lado (2.5x maior). Isso penaliza estratégia que tenta operar em baixa liquidez.

### 8.5 Análise de sensibilidade

Produzir obrigatoriamente:

1. **Heatmap** Sharpe por (price_threshold × vol_shock_threshold) — identifica robustez
2. **Equity curve** por regime de mercado (bull, bear, ranging) — estratégia funciona em quais condições?
3. **Distribuição de trades por signal_strength** — sinais STRONG performam melhor que WEAK?
4. **Decomposição de edge** — quanto vem de preço, quanto de volume, quanto de VWAP?

### 8.6 Critérios de aprovação pro MVP

Ver seção 1.3. Se falhar em qualquer critério, estratégia volta pra pesquisa, não vai pra paper trading.

---

## 9. Paper Trading — Spec da Fase 2

### 9.1 Diferenças do real

- `PaperBroker` em vez de `BybitBroker`
- Preços de mercado reais (WebSocket ou REST)
- Slippage aplicado artificialmente (0.03% pessimista)
- Fees calculadas como 0.1% (simulando taker)
- Saldo inicial simulado: 1000 USDT em tabela `paper_balances`

### 9.2 Duração

Mínimo 14 dias corridos ou 100 trades (o que vier depois).

### 9.3 Saída do paper pra prod

Checklist obrigatório:
- [ ] Win rate dentro de 1σ do backtest
- [ ] Sharpe > 0.8 no período
- [ ] Zero bugs em logs
- [ ] Zero divergência entre estado Redis e Postgres
- [ ] Review manual de 10 trades aleatórios

---

## 10. Segurança

### 10.1 Chaves de API

- API keys Bybit criadas com permissões mínimas: **spot trading only**, sem withdraw
- IP whitelist configurado na Bybit pro IP do Cloud Run (via VPC connector ou NAT estático)
- Keys armazenadas em GCP Secret Manager, nunca em código ou env files commitados
- Rotação: a cada 90 dias

### 10.2 Ambientes

- `dev`: keys de testnet Bybit
- `staging`: keys de mainnet com limite baixo
- `prod`: keys de mainnet principal

### 10.3 Acesso

- Cloud Run service account com permissões mínimas:
  - `secretmanager.versions.access` para secrets específicos
  - `cloudsql.client` se usar Cloud SQL (não usamos — Supabase externo)
  - `logging.logWriter`
- Nenhum usuário humano acessa prod diretamente

### 10.4 Auditoria

- Todos os trades são registrados com `run_id` (UUID único por ciclo)
- Logs estruturados JSON em Cloud Logging com retenção de 30 dias
- Trades críticos (> 50 USDT) disparam alerta em canal Slack/Discord

---

## 11. Observabilidade

### 11.1 Logs estruturados

Todo log tem:
- `run_id`
- `symbol` (quando aplicável)
- `context` (market_data, signal, risk, execution, reporting)
- `level` (DEBUG, INFO, WARN, ERROR, CRITICAL)
- `message`
- `data` (payload estruturado)

### 11.2 Métricas

Exportadas pra Cloud Monitoring:
- `trading_cycle_duration_seconds` (histograma)
- `signals_generated_total` (counter, labels: symbol, type)
- `orders_submitted_total` (counter, labels: symbol, side)
- `orders_failed_total` (counter, labels: symbol, error_type)
- `open_positions_count` (gauge, labels: symbol)
- `daily_pnl_usdt` (gauge)

### 11.3 Alertas (Cloud Monitoring)

- Ciclo falhou 3x consecutivas → PagerDuty/Slack
- Order rejeitada pela exchange → Slack
- Circuit breaker ativado → Slack
- Nenhum ciclo executado em 30min → Slack (deve rodar 15/15)
- Divergência saldo exchange vs DB > 1% → Slack crítico

### 11.4 Sentry

Captura todas as exceções não tratadas. Ambiente: `dev`, `staging`, `prod`.

---

## 12. Testes

### 12.1 Unitários (obrigatórios, cobertura > 80% em `domain/`)

- Cálculo de z-score com casos conhecidos
- Geração de sinal em cada estado (flat/long × zscore variados)
- Position sizing com lot rounding
- Validações de risk manager (cada limite)
- Parsing de responses da Bybit (fixtures reais)

### 12.2 Integração

- Fluxo completo com PaperBroker e DB in-memory
- Persistência e leitura consistente Postgres + Redis
- Lock de ciclo impede execução concorrente

### 12.3 Property-based (hypothesis)

- Invariantes de Candle (high >= close, etc.)
- Idempotência do trading_cycle com mesmo input
- Z-score: média de amostra aleatória ≈ 0, stdev ≈ 1

### 12.4 End-to-end (staging)

- Conecta Bybit testnet
- Executa 5 ciclos forçados
- Valida trades no testnet

---

## 13. Deployment e IaC

### 13.1 Terraform — recursos

- `google_cloud_run_v2_job` — trader job
- `google_cloud_scheduler_job` — cron 15/15min
- `google_secret_manager_secret` — para cada chave
- `google_service_account` — `ada-runner@...`
- `google_project_iam_binding` — permissões mínimas
- `google_artifact_registry_repository` — imagens Docker

### 13.2 CI/CD — Cloud Build

Pipeline em `cloudbuild.yaml`:

1. Lint (`ruff check`)
2. Type check (`mypy`)
3. Tests unitários (`pytest tests/unit`)
4. Tests integração (`pytest tests/integration`)
5. Build Docker image
6. Push para Artifact Registry
7. Deploy Cloud Run Job (apenas branch `main`)

Environments:
- PR → roda CI, não deploya
- Merge em `main` → deploy automático em `staging`
- Tag `v*.*.*` → deploy em `prod` (manual approval)

### 13.3 Rollback

- Cada deploy gera nova revision no Cloud Run Job
- Rollback: `gcloud run jobs execute trader --image <previous_image>`
- Dados: migrations são reversíveis via alembic downgrade

---

## 14. Configuração

### 14.1 Variáveis de ambiente

```
ENVIRONMENT=prod|staging|dev
LOG_LEVEL=INFO
BYBIT_API_KEY_SECRET=projects/.../secrets/bybit-api-key/versions/latest
BYBIT_API_SECRET_SECRET=projects/.../secrets/bybit-api-secret/versions/latest
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_DB_URL_SECRET=projects/.../secrets/supabase-db-url/versions/latest
UPSTASH_REDIS_URL_SECRET=projects/.../secrets/upstash-redis-url/versions/latest
SENTRY_DSN_SECRET=projects/.../secrets/sentry-dsn/versions/latest
STRATEGY_LOOKBACK=60
STRATEGY_ENTRY_THRESHOLD=2.0
STRATEGY_STOP_THRESHOLD=3.0
RISK_PER_TRADE_USDT=20
RISK_MAX_POSITIONS=3
RISK_DAILY_LOSS_LIMIT_USDT=5
```

### 14.2 Feature flags

Implementadas via Redis:
- `flag:trading_enabled` — kill switch global
- `flag:symbol_enabled:{symbol}` — desabilita symbol específico

---

## 15. Roadmap de Entrega

Roadmap dividido em **fases técnicas** (entrega do sistema) e **fases estratégicas** (monetização e evolução de negócio). Fases estratégicas só iniciam após gates técnicos aprovados.

### Fase 0 — Setup (semana 1)
- [ ] Repo `ada` criado, pyproject.toml, ruff, mypy strict
- [ ] Estrutura de pastas conforme seção 3.3
- [ ] CI básico (lint + test)
- [ ] Supabase project criado, schema aplicado
- [ ] Upstash Redis criado
- [ ] Terraform inicial
- [ ] Domínios registrados (tier 1 da seção 0)

### Fase 1 — Backtest (semanas 2-6)
- [ ] Fetcher histórico (Bybit ou Binance Vision)
- [ ] Implementação indicadores (price z-score, volume z-score, RVOL, VWAP)
- [ ] Motor de geração de sinal composto
- [ ] Notebook backtest com vectorbt
- [ ] Walk-forward analysis com 432 combinações
- [ ] Teste A/B baseline vs v1.2 (seção 8.3)
- [ ] Análise de sensibilidade (seção 8.5)
- [ ] Relatório de validação em PDF
- [ ] **GATE TÉCNICO 1**: aprovação dos critérios da seção 1.3

### Fase 2 — Paper Trading (semanas 7-10)
- [ ] PaperBroker implementado
- [ ] Trading cycle completo
- [ ] Cloud Run Job + Scheduler em staging
- [ ] Observabilidade ligada (Cloud Logging + Sentry)
- [ ] Blockchain anchoring dos hashes diários (DEC-003)
- [ ] 14+ dias rodando, mínimo 100 trades
- [ ] **GATE TÉCNICO 2**: aprovação dos critérios da seção 9.3

### Fase 3 — Live com capital próprio pequeno (meses 3-5)
- [ ] BybitBroker implementado
- [ ] Secret Manager com keys de prod
- [ ] Deploy prod com capital inicial R$ 500-2000 de Bruno
- [ ] Monitoramento diário
- [ ] Circuit breakers testados em ambiente real
- [ ] Dashboard mínimo de acompanhamento (pode ser Grafana Cloud)

### Fase 4 — Track record (meses 6-9)
- [ ] Operação contínua sem interrupções críticas
- [ ] Auditoria de logs mensal
- [ ] Análise de performance vs backtest
- [ ] Publicação de hashes em blockchain pública
- [ ] **GATE ESTRATÉGICO 1**: decisão de escalar, iterar ou encerrar (seção 0.2.5)

Critérios do gate:
- Mínimo 6 meses de operação real
- Mínimo 200 trades executados
- Sharpe ratio > 1.0 em operação live
- Drawdown dentro do especificado
- Zero falhas críticas de infraestrutura

### Fase 5 — Monetização indireta (meses 9-12)
- [ ] Conteúdo em Threads/X/YouTube sobre o projeto (DEC-005)
- [ ] Case do Ada integrado em portfolio B2 Tech (consultoria)
- [ ] Eventualmente: produto educacional (curso/workshop)
- [ ] Eventualmente: newsletter paga

**Nenhuma conversa comercial (venda/licenciamento) até chegar aqui.**

### Fase 6 — Conversas B2B (meses 12-18)
- [ ] Identificar lista de compradores potenciais (family offices BR, gestoras cripto, exchanges)
- [ ] Materiais de apresentação (pitch deck, due diligence dossier)
- [ ] Primeiras reuniões exploratórias
- [ ] Pipeline de 3-5 prospects qualificados
- [ ] **GATE ESTRATÉGICO 2**: primeira LOI (Letter of Intent) recebida

### Fase 7 — Escala ou exit (meses 18-24)
- [ ] Estrutura legal apropriada (se licenciamento B2B) — sociedade, contratos, compliance
- [ ] Multi-tenancy implementado (se necessário pro modelo B2B escolhido)
- [ ] Negociação e fechamento de contrato principal
- [ ] Possível M&A (aquisição)

**Só nesta fase se considera sociedade formal, equity com terceiros, ou estruturas de captação complexas. Todas decisões com advogado societário especializado.**

---

## 16. Decisões arquiteturais registradas (ADRs resumidos)

| # | Decisão | Alternativa considerada | Razão |
|---|---------|-------------------------|-------|
| 1 | Python ao invés de Rust/Go | Rust pra performance | Timeframe de 15min não exige perf, ecossistema quant Python é imbatível |
| 2 | Bybit ao invés de Binance | Binance (mais liquidez) | Bybit BR-friendly, taxas equivalentes, API moderna |
| 3 | Cloud Run Job ao invés de worker persistente | Fly.io Machine | Reaproveita conhecimento GCP Bruno, $0 free tier, sem WebSocket necessário em 15min |
| 4 | Spot somente (não perpétuos) | Perps com alavancagem | Reduz risco no MVP, elimina funding rate e liquidação |
| 5 | vectorbt ao invés de Backtrader | Backtrader, nautilus | Velocidade de grid search, padrão indústria 2025 |
| 6 | Monorepo src/ layout | Multi-repo | Projeto único, facilita refactor |
| 7 | pybit ao invés de ccxt | ccxt | Perf, features day-0 Bybit, WebSocket grátis |
| 8 | Long-only no MVP | Long + short | Spot não suporta short; margin/perps seria outro contexto |
| 9 | Nome "Ada" | Turing, Turing Trade, Daemon, Merkle, Axiom, Lovelace completo | Turing.com ($2.2B) e TuringTrader.com (direto concorrente) bloqueiam "Turing". "Ada" cruza IA moderna (naming estilo Siri/Claude) + Ada Lovelace (legado algorítmico) + ADA Cardano (bridge cripto nativa) + 3 letras memoráveis. Espaço livre em "AI trader cripto". |
| 10 | Volume como sinal primário (composite signal) | Apenas z-score de preço (v1.1) ou tick data/CVD (avançado) | Literatura (Chordia/Karpoff) mostra volume confirma movimentos; choques de volume + desvios de preço têm maior probabilidade de reversão. OHLCV disponível gratuitamente na Bybit, zero custo extra de infra vs ganho esperado de 4-8pp em win rate. Tick data/order book fica como fase 3 (complexidade desproporcional pro MVP). |
| 11 | Log-transform em volume antes de z-score | Z-score direto no volume bruto | Volume em cripto tem distribuição log-normal (fat tails). Z-score em distribuição não-gaussiana gera thresholds mal calibrados (muitos falsos positivos em candles normais, falsos negativos em verdadeiros spikes). Log-transform aproxima gaussiana e torna threshold estatisticamente interpretável. |
| 12 | Time stop obrigatório (max_hold_candles) | Segurar posição até exit/stop | Sem time stop, posições "zumbi" que não revertem nem param prendem capital e aumentam drawdown. 12 candles (3h) é janela conservadora baseada em decay de sinal de mean reversion em cripto. |
| 13 | Operação solo até validação técnica comprovada | Sociedade 50/50 com parceiro de marketing desde o início | 50/50 é estrutura ruim em tech (deadlock, desbalanço de esforço, difícil exit). Sem track record, qualquer sociedade é feita sobre hipótese — compromete leverage de negociação e pode gerar conflitos se resultados não vierem. Validar primeiro, estruturar depois com vesting/milestones. |
| 14 | Neutralidade em tokens externos | Fundir/integrar com token específico de parceiro cripto | Acoplamento a token específico: (1) introduz risco regulatório CVM, (2) afasta compradores institucionais (family offices, gestoras sérias), (3) compromete posicionamento técnico do produto. Auditabilidade on-chain é implementada via blockchain anchoring genérico (hash em Polygon/Ethereum), sem dependência de token específico. |
| 15 | Blockchain anchoring para auditabilidade | Database logs apenas; OU emissão de token próprio; OU fusão com blockchain parceira | Hash SHA-256 de snapshot diário publicado em blockchain pública custa centavos/mês, é chain-agnostic, e prova imutabilidade de histórico para due diligence futura. Sem lock-in, sem overhead, sem risco regulatório. |
| 16 | Capital próprio (apenas) na fase de validação | Captar capital de terceiros desde início | Gestão de capital de terceiros sem estrutura legal apropriada (CVM ou offshore) é crime. Validar edge com capital próprio pequeno elimina risco regulatório e permite iterar sem pressão externa. Capital de terceiros só após gate estratégico da seção 0.2.5. |
| 17 | Posicionamento institucional (B2B) em vez de SaaS B2C | Vender como bot de assinatura para traders retail | Mercado retail saturado (3Commas, Cryptohopper, Pionex), CAC alto, churn brutal, margem apertada. Mercado B2B (family offices, gestoras, exchanges) tem menos competidores, ticket maior, ciclo de venda mais longo mas compradores mais sofisticados que valorizam rigor técnico. Alinha melhor com perfil de execução de Bruno (arquiteto, consultor B2). |

---

## 17. Glossário

- **Z-score**: quantos desvios padrão um valor está da média
- **Mean reversion**: hipótese de que preços retornam à média após desvios extremos
- **Walk-forward**: metodologia de backtest que simula treino/teste rolando no tempo
- **Sharpe ratio**: retorno ajustado ao risco (excess return / volatility)
- **Max drawdown**: maior queda pico-vale da equity curve
- **Profit factor**: soma de ganhos / soma de perdas (em valor absoluto)
- **Expectância R**: retorno médio esperado por unidade de risco
- **Slippage**: diferença entre preço esperado e preço executado
- **Taker/Maker**: taker remove liquidez do order book (fee maior), maker adiciona (fee menor)
- **Circuit breaker**: mecanismo que para o sistema automaticamente ao atingir loss limit
- **RVOL (Relative Volume)**: razão entre volume atual e média móvel de volume; medida de atividade relativa
- **VWAP**: Volume Weighted Average Price; preço médio ponderado por volume, usado como referência de "valor justo" recente
- **Volume shock**: evento de volume estatisticamente anormal (z-score ≥ threshold), indica presença de participantes motivados
- **Composite signal**: sinal derivado de múltiplos indicadores independentes que devem alinhar antes de disparar ação
- **Signal strength**: classificação qualitativa de um sinal baseada em quantos indicadores confirmatórios foram satisfeitos
- **Regime filter**: filtro que impede operação em condições de mercado fora da distribuição de treinamento (ex: pump & dump, flash crash)
- **A/B test em backtest**: comparação estatística entre duas versões de estratégia em dados out-of-sample para validar melhoria real vs ruído
- **Blockchain anchoring**: prática de publicar hash criptográfico de um dado em blockchain pública para provar existência e imutabilidade naquele momento
- **DEC (Decisão Estratégica)**: decisões registradas na seção 0.2 que guiam estratégia de produto e monetização, complementares aos ADRs (decisões técnicas)
- **Gate técnico**: checkpoint obrigatório entre fases de desenvolvimento, com critérios quantitativos que devem ser satisfeitos para avançar
- **Gate estratégico**: checkpoint de negócio onde decisões de sociedade/captação/venda podem (ou não) ser tomadas, baseadas em evidências reais
- **LOI (Letter of Intent)**: carta de intenção, documento pré-contratual em negociações B2B indicando interesse sério
- **Track record**: histórico comprovado e auditável de resultados operacionais reais, distinto de backtest ou simulação
- **Build in public**: prática de documentar publicamente o processo de construção do produto, gerando audiência e credibilidade no caminho

---

## 18. Próximos passos pós-SPEC

1. Review desta spec pelo Bruno, ajustes
2. Criação do repositório `ada` no GitHub
3. Setup inicial (Fase 0)
4. Início do backtest (Fase 1)
5. Gate de decisão com base em resultados reais

---

**Fim do documento.**
