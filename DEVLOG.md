# DEVLOG — Amazô.guia

## Registro 001 — Fundação documental

**Data:** 20 de agosto de 2026  
**Status:** Commit inicial realizado; revisão de concisão pendente.

### Decisão

Criar a Amazô.guia como evolução da Amazô Typebot: uma agente SDR-RAG, representante e guia digital do Encontro d’água Hub.

O projeto é de autoria e propriedade de **Lídi Moura**, analista de dados, IA e automações e fundadora do Hub. Ela mantém autonomia sobre escopo, produto, decisões técnicas, configurações, curadoria, testes e responsabilidade final.

O Hub OS NEXUS é utilizado como infraestrutura metodológica e operacional já validada em projetos pessoais e freelas do Hub, para aumentar agilidade e qualidade. Seu uso não substitui a autoria de Lídi nem delega decisões à ferramenta.

### Identidade visual

Foram aprovados dois ativos para o repositório: `assets/amazo-guia-avatar.jpeg`, nova ilustração da Amazô, e `assets/samambaia-amazonas.webp`, fotografia autoral de Lídi Moura no Amazonas. A paleta visual é `#391E13`, `#648D3C`, `#D7F993`, `#D9AAA1` e `#3E2128`, aplicada como referência para futuras interfaces e materiais do produto.

### Escopo aprovado

| Item | Decisão |
|---|---|
| LLM | Google Gemini por variável de ambiente |
| RAG | Primeiro com fontes aprovadas e execução local |
| Fontes | Documentos do Perplexity, ainda pendentes de envio e revisão |
| Armazenamento | OCI Object Storage privado como opção futura |
| Banco vetorial | Avaliação posterior do Autonomous AI Database |
| Canais | WhatsApp, portfólio, LP, Link d’Água, CRM ou outro link público aprovado |
| Integrações | Handoff automático somente no roadmap |
| n8n | Fora do MVP |
| Showcase | Repositório Typebot separado, citado como origem |

### Governança

Nenhum documento comercial, valor, dado de lead, credencial ou fonte privada será inventado ou indexado antes da aprovação de Lídi. O MVP não acessará Supabase, CRM ou dados produtivos diretamente. A agente poderá apresentar um canal público, mas não afirmará que registrou um lead sem integração validada.

### Método

A construção seguirá incrementos funcionais e pedagógicos, sem arquivos vazios: fontes, ingestão, RAG local, testes, interface, documentação e infraestrutura. Cada alteração será acompanhada por escopo, diff, validação e aprovação.

### Estado

O primeiro commit contém somente `README.md` e `DEVLOG.md`. Este incremento adiciona apenas os dois ativos visuais aprovados e atualiza os documentos para a versão concisa. Nenhum código de RAG, interface, notebook ou integração será criado nesta etapa.

---

## Registro 002 — Planejamento de execução e decisões técnicas

**Data:** 23 de agosto de 2026  
**Status:** Planejamento concluído; execução iniciada.

### Decisões técnicas

A fundação documental está completa. Dez fontes de verdade em Markdown (v2.1) foram curadas, versionadas e organizadas em `data/sources/public/`. O foco agora é materializar o código do MVP.

#### Stack definida

| Camada | Tecnologia | Justificativa |
|---|---|---|
| LLM | Gemini 2.0 Flash + fallback Gemini 1.5 Flash | Performance, custo zero e alinhamento com ecossistema Google do Challenge |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` | Leve, compatível com Streamlit Cloud free (1 GB RAM); swap para `mxbai-embed-large-v1` avaliado para versão futura |
| Vector Store | `InMemoryVectorStore` (LangChain) | Simplicidade e velocidade para MVP read-only |
| Orquestração | LangGraph com padrão ReAct | Capacidade de raciocínio + ação; agente decide quando consultar a base vetorial |
| Interface | Streamlit | Rapidez de prototipação, deploy nativo em cloud, histórico de chat via session_state |
| Deploy | Streamlit Cloud | Alternativa à OCI Free Tier (instâncias com capacidade insuficiente em AD-1 São Paulo); URL pública funcional como critério de sucesso |

#### Formato das fontes

Os documentos `.md` são a fonte de verdade primária do RAG: leves, versionáveis pelo Git e parseáveis com extração de metadados YAML frontmatter (`document_id`, `version`, `status`, `owner`, `audience`, `visibility`). Versões em PDF serão geradas como artefato de evidência para entrega do edital.

#### Documentos privados e OCI Object Storage

Os documentos `06-politica-da-informacao.md` e `07-processos.md` contêm políticas internas e não devem ser expostos no repositório público. A arquitetura aprovada utiliza **OCI Object Storage com Pre-Authenticated Requests (PAR)**: os arquivos ficam em bucket privado na OCI, as URLs PAR são cadastradas nos Secrets do Streamlit Cloud, e o código baixa os documentos em runtime. Essa abordagem demonstra uso prático da infraestrutura Oracle no contexto do Challenge, mantém a segurança das fontes internas e permite atualização sem alterar o código.

Para o MVP imediato, o RAG opera com os dez documentos públicos já disponíveis. A integração OCI PAR está mapeada como próximo incremento.

### Identidade visual

O avatar da Amazô.guia foi atualizado para `assets/amazo-guia-avatar-g10.png`, criado especificamente para o Challenge G10. A paleta de cores para a interface Streamlit foi definida:

| Elemento | Cor Hex | Aplicação |
|---|---|---|
| Marrom profundo | `#2C1B12` | Background principal |
| Verde folha | `#2D4F1E` | Sidebar e containers |
| Verde-lima | `#A3C944` | Fontes e destaques |
| Rosa-terra | `#D48166` | Botões de ação (primary) |

### Segurança

Chaves de API gerenciadas via `.env` (local, gitignored) e `st.secrets` (Streamlit Cloud). Arquivo `.env.example` público documenta as variáveis necessárias sem expor valores. O system prompt da Amazô inclui blindagem contra jailbreak, não-divulgação de instruções internas e recusa educada para perguntas fora de escopo.

### Estado

Estrutura de código (`src/`), dependências, configuração de tema e segurança sendo criados. Pipeline de ingestão, agente e interface em sequência.

---

## Registro 003 — Entrega do Challenge G10

**Data:** 23 de agosto de 2026  
**Status:** MVP funcional entregue. Deploy público ativo.

### Redesign da Sidebar

A sidebar foi redesenhada para focar no projeto e não duplicar o papel da Amazô:
- Removidos emojis dos links e botões
- Removidos links do Hub (a Amazô os fornece nas respostas — sidebar seria redundância)
- Adicionada descrição do projeto com referência ao Challenge G10 / ONE / Oracle Next Education
- Mantidos apenas links do Repositório GitHub e da LP Showcase
- CSS atualizado: links em verde temático `#A3C944` em vez do azul padrão do Streamlit

### Migração de LLM: Google Gemini → Groq

**Diagnóstico:** O erro `google.api_core.exceptions.NotFound` persistia mesmo após trocar os nomes dos modelos. A causa raiz foi identificada: a `GOOGLE_API_KEY` disponível começa com `AQ.Ab`, que é um **OAuth2 token**, não uma API key do Google AI Studio. Keys válidas do AI Studio começam com `AIza`. O `langchain_google_genai` não aceita OAuth2 tokens nesse contexto.

**Decisão:** Migrar para **Groq** como provedor LLM — mais rápido, free tier generoso, sem restrições regionais, sem dependência de tipo de credencial Google.

| Antes | Depois |
|---|---|
| `langchain-google-genai` | `langchain-groq` |
| `google-generativeai` | — (removido) |
| `gemini-2.0-flash` → `gemini-1.5-flash` | `llama-3.1-70b-versatile` |
| `gemini-1.5-flash` (fallback) | `llama-3.1-8b-instant` (fallback) |
| `GOOGLE_API_KEY` | `GROQ_API_KEY` |

**Arquivos alterados:** `requirements.txt`, `src/config.py`, `src/agent.py`, `app.py`, `.env.example`

### Documentação para entrega

| Artefato | Ação |
|---|---|
| README.md | URL de deploy, exemplos Q&A, badge "MVP Funcional", seção de evidências, menção aos PDFs |
| notebooks/amazo_sandbox.ipynb | Criado a partir do .py para visualização no GitHub e execução no Colab |
| data/sources/pdf/ | 9 PDFs gerados com Unicode + links clicáveis para atendimento ao edital |
| DEVLOG.md | Registro 003 adicionado |
| showcase-status.yml | Atualizado para `mvp_funcional`, deploy ativo, Groq como LLM |

> **Decisão:** O script de geração de PDFs (`scripts/generate_pdfs.py`) foi usado para gerar os artefatos e removido do repositório. PDFs são estáticos — pipeline automatizado não agrega valor no escopo do MVP. Código limpo > código inútil.

### Deploy

- **URL:** https://amazo-guia-g10.streamlit.app/
- **Plataforma:** Streamlit Cloud (aceita conforme a live do Challenge como alternativa à OCI)
- **Secrets configurados:** `GROQ_API_KEY` via `st.secrets`
- **Cache version:** `v3.0-groq-llama31`

---

## Registro 004 — Resiliência de Deploy & Estabilização Final

**Data:** 23 de agosto de 2026  
**Status:** Validação final e estabilização de produção 100% concluída.

### 1. Resolução do Bug PyTorch Meta Tensor / Streamlit Cloud
- **Causa:** O ambiente de deploy provisionava Python 3.14 + PyTorch 2.13 nightly, gerando `NotImplementedError` na movimentação de meta tensores do `sentence-transformers`.
- **Solução 1:** Criação do `.python-version` fixando o runtime em `3.11`.
- **Solução 2 (Fallback Blindado):** Implementação da classe `TfidfEmbeddings` em `src/embeddings.py` que herda de `langchain_core.embeddings.Embeddings`. Se o modelo HuggingFace/PyTorch falhar por qualquer incompatibilidade de ambiente ou falta de GPU, o fallback de TF-IDF é ativado instantaneamente sem interromper o serviço.

### 2. Calibração de Modelos Groq
- Os modelos anteriores (`llama-3.3-70b` e `gemma2-9b-it`) foram descontinuados/restringidos no tier do Groq.
- Ativação dos modelos de alto desempenho abertos hospedados na infraestrutura Groq LPU:
  - **Primário:** `openai/gpt-oss-120b` (raciocínio avançado, respostas acolhedoras e fundamentadas)
  - **Fallback:** `openai/gpt-oss-20b` (alta velocidade)
- Atualização do `.env.example` para documentar `OPENAI_API_KEY` como contingência adicional.

### 3. Validação Funcional
- Respostas testadas em produção com citações de fonte em conformidade com as diretrizes da Amazô.guia e Encontro d'Água Hub.

---

## Registro 005 — Sincronização do Showcase & Artefatos de Evidência

**Data:** 23 de agosto de 2026  
**Status:** LP Showcase sincronizada e publicada com evidências visuais.

### 1. Atualização do Showcase (`amazo-g10-showcase`)
- **Prints de Evidência:** Inclusão de `Deploy-amazo-guia-G10-streamlit.png` (deploy público ativo com citação de fonte) e `Teste-QA-Amazo-guia-g10.png` (bateria completa de 6 testes QA).
- **UI/UX para Imagem Longa:** Como o print de QA cobre os 6 cenários verticalmente, foi desenvolvido um container com altura máxima (`420px`), `overflow-y` suave e setas direcionais de navegação (`↑` e `↓`) estilizadas na paleta temática (`#A3C944`), mantendo o design da LP preservado e responsivo.
- **Auditoria de Status:** Seção de evidências e métricas atualizada de "ingestão pendente" para "9 docs ingeridos / RAG ativo / 6 QA validados ✅".
- **Deploy do Showcase:** Commit `76b0fd5` sincronizado no branch `main` do GitHub Pages.

### 2. Governança e Contrato
- `showcase-status.yml` e `SHOWCASE_SYNC.md` atualizados com `update_required: false` e data de sincronização `2026-08-23`.

---

## Registro 006 — Botão de Agendamento Google Calendar (R$ 180) & Alinhamento da Fonte de Verdade v2.2

**Data:** 26 de outubro de 2026  
**Status:** Concluído — Fonte de Verdade v2.2 alinhada com as LPs do Hub Digital e Link d'Água.

### 1. Incorporação do Agendamento de Consultoria no Streamlit (`app.py`)
- Adicionado botão **"📅 Agende sua consultoria"** na Sidebar e no Cabeçalho principal de `app.py`.
- Implementado modal `@st.dialog` exibindo a agenda oficial do Google Calendar (`https://calendar.google.com/calendar/appointments/schedules/AcZssZ39jIFaE98TdoKnOmL7sOYtM0lQHu7F-hcQm5JU8nYfeCbtzoUAJ7lQXXO9hHxYW-9hvOMejMAm?gv=true`) com fundo branco sólido (`#ffffff`, `color-scheme: light`) e link direto `https://calendar.app.google/qztptMcM3QYkeo539`.
- Adicionado botão direto para o **WhatsApp Business do Hub (`5541992557600`)** com tag de rastreamento `[Origem: Amazô.guia G10 Streamlit]`.

### 2. Alinhamento da Fonte de Verdade RAG (`v2.2`) com Hub & Link d'Água
- **`01-perfil-lidi-moura.md` & `09-formacao-ferramentas.md`:** Atualizadas as credenciais estratégicas de Lídi Moura (Analista de Dados, IA e Automação · Parceira Certificada Kommo · Certificada OCI Foundations Associate e OCI AI Foundations Associate · Certificada Power BI Fundação Bradesco · Líder Técnica campeã em 1º lugar do Hackathon G9 NoCountry em Data Science · ONE G9, G10 IA for Tech e G11 IA for Business).
- **`03-catalogo-produtos-servicos.md` & `08-faq-publico.md`:** Alinhados os preços e posicionamentos:
  - **Link d'Água (Serviço Concierge Entregue Pronto):** Cartão Simples (`R$ 80`), Cartão Personalizado Completo (`R$ 197` com QR Code dinâmico, galeria até 10 itens com 2 CTAs, banner, fundo, PIX e FAQ + 3 meses de suporte), Combo Link + Diagnóstico (`a partir de R$ 497`), LP Base (`a partir de R$ 690`) e LP Personalizada (`a partir de R$ 1.200`).
  - **Encontro d'Água Hub:** Consultoria/Diagnóstico Inicial (`R$ 180`), Agente de IA 24/7 (`a partir de R$ 80/mês + implementação` via GPTMaker + Kommo), Licenças Oficiais Kommo CRM em Dólar (`US$ 15` Base, `US$ 25` Avançado, `US$ 45` Empresarial por usuário/mês), Nova Prova d'Água (Teste Grátis Guiado Kommo 14 dias) e Estruturação de Base de Conhecimento do zero como Analista de Dados.
- **`04-canais-e-roteamento.md` & `src/prompts.py`:** Incluída a Agenda Oficial do Google Calendar (`https://calendar.app.google/qztptMcM3QYkeo539`) e o WhatsApp Business (`5541992557600`) com identificação de origem.

---

## Registro 007 — Currículo-Base como Fonte Única de Verdade (SSOT) & Alinhamento v2.3

**Data:** 07 de dezembro de 2026  
**Status:** Alterações locais preparadas para revisão antes de commit/push.

### 1. Currículo-Base Oficial (SSOT)
- Criado `data/sources/public/12-curriculo-base-lidi-moura.md` (versão pública sanitizada, sem telefone pessoal ou endereço residencial) e `docs/curriculo-lidi-moura.html` (versão visual pronta para impressão/PDF).
- Adicionado `"12-curriculo-base-lidi-moura.md"` em `LAYER_2_DOCS` no `src/config.py` para disponibilização na camada complementar do RAG da Amazô.guia.

### 2. Atualização da Fonte de Verdade (`v2.3`)
- **`00-README-e-ordem.md`:** Versão atualizada para `2.3` (`07/12/2026`) com registro do documento `12-curriculo-base-lidi-moura.md` na Camada 2.
- **`01-perfil-lidi-moura.md` & `09-formacao-ferramentas.md`:** Atualizados para `v2.3` com conclusão dos ciclos ONE G9, G10 (2º lugar Hackathon — MentorIA Tech) e G11 (Taranis Black), atuação como Consultora Freelancer + Lab Digital (Encontro d'Água Hub) + ClickUp, e inclusão das formações em andamento (*Programa Negócios em dIA*, *Databricks*, *SQL — Oracle Dev* e *Programa Aprenda Mais*).

---

## Registro 008 — Alinhamento v2.3/v3.1 com Amazô G3 (Telegram), Grafia brand d'água & Agenda Unificada

**Data:** 10 de dezembro de 2026  
**Status:** Publicado em `origin/main`.

- **`02-encontro-dagua-hub.md` (`v3.1`) & `04-canais-e-roteamento.md` (`v2.3`):** Aplicada a grafia oficial (`Encontro d'água hub`, `gotas d'água`, `link d'água`, `hub`), unificado o link da Agenda Oficial (`https://calendar.app.google/xU6noRc9TU2J7TEL8`), registrada a **Amazô pública G3** ativa hoje no Telegram (`https://t.me/Amazoagent_bot`, n8n OCI em `https://n8n.encontrodagua.com` + Supabase CRAG, em breve no WhatsApp) — estritamente separada da **Mazô** (privada) — e incluído o link do novo Showcase G3 (`https://lidimoura.github.io/amazo-hub-showcase/`).



