# REA · Claude Tokens — Guia Desktop

> **Projeto de economia e eficiência de tokens no Claude**, com várias contas, usando **somente dois conectores**: **Google Drive** e **Zapier**.
> O Google Drive funciona como uma **"pseudo-LLM"**: uma memória externa e persistente que guarda o estado do projeto, para que qualquer instância nova (em qualquer conta) continue exatamente de onde a anterior parou.

---

## Sumário

1. [Objetivo](#1-objetivo)
2. [Conceito: o Drive como pseudo-LLM](#2-conceito-o-drive-como-pseudo-llm)
3. [Arquitetura](#3-arquitetura)
4. [Estrutura de pastas no Google Drive](#4-estrutura-de-pastas-no-google-drive)
5. [Arquivos de memória (templates)](#5-arquivos-de-memória-templates)
6. [Papel do Zapier](#6-papel-do-zapier)
7. [Rotação de contas](#7-rotação-de-contas)
8. [Protocolo de sessão (BOOT → TRABALHO → CHECKPOINT → HANDOFF)](#8-protocolo-de-sessão)
9. [Prompts prontos](#9-prompts-prontos)
10. [Regras de economia de tokens](#10-regras-de-economia-de-tokens)
11. [Métricas e controle](#11-métricas-e-controle)
12. [Riscos, limites e cuidados](#12-riscos-limites-e-cuidados)
13. [Checklist de implantação](#13-checklist-de-implantação)

---

## 1. Objetivo

| Meta | Como se mede |
|---|---|
| Nunca perder contexto quando uma instância/conta atinge o limite | Nova sessão retoma o trabalho em **≤ 1 mensagem** |
| Reduzir tokens gastos "relembrando" o projeto | Contexto de boot **≤ 2.000 tokens** |
| Distribuir uso entre contas de forma organizada | Planilha de rotação atualizada a cada sessão |
| Manter histórico auditável de decisões | `DECISOES.md` e `LOG.md` sempre atualizados |

**Princípio central:** o Claude não precisa "lembrar" de nada. Quem lembra é o Drive. O Claude só **lê o mínimo necessário**, **trabalha**, e **escreve um resumo compacto** antes de acabar.

---

## 2. Conceito: o Drive como pseudo-LLM

Uma LLM tem três coisas que importam aqui: **memória de longo prazo** (pesos), **memória de trabalho** (janela de contexto) e **estado da conversa**. Quando uma instância acaba, a memória de trabalho e o estado se perdem.

O Drive substitui essas peças de forma externa:

| Componente de uma LLM | Equivalente no Drive | Arquivo |
|---|---|---|
| "Pesos" / conhecimento fixo do projeto | Contexto estável, raramente muda | `CONTEXTO.md` |
| Memória de trabalho | Estado atual comprimido | `ESTADO.md` |
| Próximo token / próxima ação | Fila de tarefas | `TAREFAS.md` |
| Atenção sobre o passado | Decisões já tomadas (não rediscutir) | `DECISOES.md` |
| Estado da conversa ao ser interrompida | Bilhete de passagem | `HANDOFF.md` |
| Log de treino | Histórico de sessões | `LOG.md` |

Assim, **qualquer conta** com o conector do Drive vira uma "continuação" da mesma mente do projeto.

---

## 3. Arquitetura

```mermaid
flowchart LR
    subgraph Contas["Contas Claude"]
        A[Conta A]
        B[Conta B]
        C[Conta C]
    end

    subgraph Drive["Google Drive — pseudo-LLM"]
        IDX[00_INDEX.md]
        CTX[CONTEXTO.md]
        EST[ESTADO.md]
        TAR[TAREFAS.md]
        DEC[DECISOES.md]
        HND[HANDOFF.md]
        LOG[LOG.md]
    end

    subgraph Zapier["Zapier — automação"]
        Z1[Registrar sessão na planilha]
        Z2[Avisar próxima conta]
        Z3[Backup/versão do HANDOFF]
    end

    A -- lê/escreve --> Drive
    B -- lê/escreve --> Drive
    C -- lê/escreve --> Drive
    A -- dispara --> Zapier
    B -- dispara --> Zapier
    C -- dispara --> Zapier
    Zapier -- grava --> Drive
```

**Fluxo resumido:**

1. Conta abre sessão → lê `HANDOFF.md` (e só o que ele mandar ler).
2. Trabalha.
3. Perto do limite → escreve `ESTADO.md`, `TAREFAS.md`, `HANDOFF.md`, adiciona linha em `LOG.md`.
4. Aciona Zapier → registra uso na planilha, versiona o handoff, avisa qual conta usar em seguida.
5. Próxima conta repete o passo 1.

---

## 4. Estrutura de pastas no Google Drive

```
📁 REA-Claude/
├── 📄 00_LEIA-ME.md                 ← regras globais (curto, igual para todos os projetos)
├── 📊 ROTACAO-CONTAS (Google Sheets)
├── 📁 _templates/
│   ├── CONTEXTO.md
│   ├── ESTADO.md
│   ├── TAREFAS.md
│   ├── DECISOES.md
│   ├── HANDOFF.md
│   └── LOG.md
└── 📁 projetos/
    ├── 📁 <nome-do-projeto-1>/
    │   ├── 00_INDEX.md               ← mapa do projeto: o que existe e quando ler
    │   ├── CONTEXTO.md
    │   ├── ESTADO.md
    │   ├── TAREFAS.md
    │   ├── DECISOES.md
    │   ├── HANDOFF.md
    │   ├── LOG.md
    │   ├── 📁 artefatos/             ← código, textos, entregáveis
    │   └── 📁 _historico/            ← HANDOFFs antigos (versionados pelo Zapier)
    └── 📁 <nome-do-projeto-2>/
        └── ...
```

**Regras de nomenclatura**

- Nomes de projeto em `kebab-case` sem acento: `tcc-economia`, `app-financas`.
- Handoffs versionados: `HANDOFF_2026-12-02_1430_contaB.md`.
- Nunca colocar dados sensíveis (senhas, tokens, chaves) em nenhum arquivo.

---

## 5. Arquivos de memória (templates)

> Os templates abaixo foram pensados para ficarem **pequenos**. Limites sugeridos de tamanho estão em cada um.

### 5.1 `00_INDEX.md` — mapa do projeto (≤ 150 palavras)

```markdown
# INDEX — <projeto>
Leitura obrigatória no boot: HANDOFF.md
Ler só se o HANDOFF pedir: CONTEXTO.md, ESTADO.md, TAREFAS.md
Ler só para consultar: DECISOES.md, LOG.md, artefatos/
Artefatos principais:
- artefatos/<arquivo-1> — <para que serve>
- artefatos/<arquivo-2> — <para que serve>
```

### 5.2 `CONTEXTO.md` — o que nunca muda (≤ 400 palavras)

```markdown
# CONTEXTO — <projeto>
Objetivo: <1 frase>
Público/uso: <1 frase>
Stack/ferramentas: <lista curta>
Restrições: <prazo, formato, idioma, estilo>
Definição de pronto: <critério objetivo>
```

### 5.3 `ESTADO.md` — memória de trabalho comprimida (≤ 300 palavras)

```markdown
# ESTADO — <projeto>
Atualizado: <AAAA-MM-DD HH:MM> · Conta: <A/B/C>
Fase atual: <ex.: implementação do módulo X>
O que já está pronto:
- <item>
O que está pela metade:
- <item> → parou em <ponto exato>
Problemas abertos:
- <item>
```

### 5.4 `TAREFAS.md` — fila de próximas ações (≤ 15 itens)

```markdown
# TAREFAS — <projeto>
## Agora (próxima sessão começa aqui)
- [ ] <tarefa 1, verbo no imperativo, específica>
## Depois
- [ ] <tarefa>
## Feito (manter só as 5 últimas; o resto vai para LOG)
- [x] <tarefa>
```

### 5.5 `DECISOES.md` — o que não deve ser rediscutido

```markdown
# DECISOES — <projeto>
| Data | Decisão | Motivo |
|---|---|---|
| 2026-12-02 | Usar formato X | Mais barato em tokens |
```

### 5.6 `HANDOFF.md` — o bilhete de passagem (≤ 250 palavras) ⭐

Este é **o arquivo mais importante**. É a única leitura obrigatória no boot.

```markdown
# HANDOFF — <projeto>
De: Conta <X> · <AAAA-MM-DD HH:MM>
Para: próxima instância

## Onde parei
<2–3 frases, com o ponto exato>

## Próxima ação (faça isto primeiro)
<1 ação concreta>

## Ler antes de agir
- <arquivo> (só se necessário)

## Não fazer
- <armadilha já identificada>

## Estado dos arquivos alterados
- artefatos/<arquivo>: <o que mudou>
```

### 5.7 `LOG.md` — histórico (somente acrescentar no final)

```markdown
# LOG — <projeto>
| Data | Conta | Duração aprox. | Resumo (1 linha) |
|---|---|---|---|
| 2026-12-02 | B | 40 min | Implementou módulo X; falta testes |
```

---

## 6. Papel do Zapier

O Zapier é o **sistema nervoso**: faz o que não precisa gastar tokens de raciocínio. O Claude só dispara a ação; o Zapier executa.

| # | Automação (Zap / ação do conector) | Gatilho | O que faz | Economia |
|---|---|---|---|---|
| Z1 | **Registrar sessão** | Fim de sessão (Claude chama a ação) | Adiciona linha na planilha `ROTACAO-CONTAS` | Claude não precisa ler/editar planilha |
| Z2 | **Versionar handoff** | `HANDOFF.md` atualizado no Drive | Copia para `_historico/HANDOFF_<data>_<conta>.md` | Histórico sem gastar contexto |
| Z3 | **Avisar próxima conta** | Linha nova na planilha | Envia e-mail/notificação: "Use Conta C, projeto X" | Evita abrir conta errada |
| Z4 | **Resumo diário** (opcional) | Agendado, 1x/dia | Junta linhas do `LOG.md` do dia e envia resumo | Visão geral sem abrir o Claude |
| Z5 | **Criar projeto novo** (opcional) | Ação manual | Copia `_templates/` para `projetos/<novo>/` | Zero tokens para montar estrutura |

**Boas práticas com o Zapier**

- Prefira ações **determinísticas** (copiar, anexar linha, enviar aviso). Nada de "Zapier + IA" que gaste outra LLM sem necessidade.
- Exponha ao Claude só as ações que ele precisa chamar (Z1 e, opcionalmente, Z5). Menos ferramentas disponíveis = menos tokens de definição de ferramenta em cada mensagem.
- Mantenha os nomes das ações curtos e claros, ex.: `registrar_sessao`, `novo_projeto`.

---

## 7. Rotação de contas

### 7.1 Planilha `ROTACAO-CONTAS`

| Data | Hora início | Hora fim | Conta | Projeto | Motivo do fim | Próxima conta | Liberação estimada |
|---|---|---|---|---|---|---|---|
| 2026-12-02 | 08:40 | 09:30 | A | tcc-economia | limite | B | 13:40 |

### 7.2 Regras

1. **Ordem fixa** (A → B → C → A…), para não ter que pensar.
2. Cada conta tem o **mesmo conjunto de conectores** (Drive + Zapier) apontando para o **mesmo Drive**.
3. O fim de uma conta **sempre** gera checkpoint, mesmo que o trabalho pareça "quase pronto".
4. Registre a hora estimada em que cada conta volta a ter uso disponível.

> ⚠️ **Antes de adotar várias contas**, confira os Termos de Uso e a Política de Uso da Anthropic para o seu plano. Use contas que sejam legitimamente suas e respeite as regras do serviço. Este guia trata da **organização e continuidade** do trabalho; as técnicas de economia (seção 10) funcionam igualmente bem com uma única conta.

---

## 8. Protocolo de sessão

```mermaid
sequenceDiagram
    participant U as Você
    participant C as Claude (Conta N)
    participant D as Google Drive
    participant Z as Zapier

    U->>C: Prompt BOOT
    C->>D: Lê HANDOFF.md
    D-->>C: Próxima ação + arquivos a ler
    C->>D: Lê só o necessário
    C-->>U: "Retomando: <resumo de 2 linhas>"
    loop Trabalho
        U->>C: Instruções curtas
        C-->>U: Respostas objetivas
    end
    U->>C: Prompt CHECKPOINT
    C->>D: Atualiza ESTADO, TAREFAS, HANDOFF, LOG
    C->>Z: registrar_sessao
    Z->>D: Versiona HANDOFF
    Z-->>U: Aviso: próxima conta
```

### Quando fazer CHECKPOINT

- A cada **marco concluído** (não esperar o limite).
- Quando a conversa ficar longa (muitas mensagens ou arquivos grandes carregados).
- Ao perceber aviso de limite de uso próximo.
- Antes de sair, **sempre**.

> Dica: checkpoint cedo é barato; perder uma sessão inteira sem checkpoint é caro.

---

## 9. Prompts prontos

### 9.1 BOOT — iniciar/retomar em qualquer conta

```text
Projeto: <nome>. Use o Google Drive em REA-Claude/projetos/<nome>/.
1. Leia APENAS HANDOFF.md.
2. Leia somente os arquivos que o HANDOFF mandar.
3. Responda em no máximo 3 linhas: onde paramos e qual a próxima ação.
Não leia LOG.md nem DECISOES.md a menos que eu peça.
```

### 9.2 CHECKPOINT — salvar antes de acabar

```text
CHECKPOINT. No Drive, em REA-Claude/projetos/<nome>/:
1. Reescreva ESTADO.md (≤300 palavras).
2. Atualize TAREFAS.md (mova concluídas, defina a próxima ação).
3. Reescreva HANDOFF.md (≤250 palavras) no template.
4. Acrescente 1 linha ao final de LOG.md.
5. Se decidimos algo importante, acrescente em DECISOES.md.
6. Chame a ação do Zapier registrar_sessao com: conta=<X>, projeto=<nome>, resumo=<1 linha>.
Responda só "OK" e a próxima ação.
```

### 9.3 CHECKPOINT DE EMERGÊNCIA — quando o limite está muito perto

```text
URGENTE: reescreva apenas HANDOFF.md no Drive (≤120 palavras): onde parei + próxima ação. Responda "OK".
```

### 9.4 NOVO PROJETO

```text
Crie REA-Claude/projetos/<nome>/ copiando _templates/ (ou chame a ação novo_projeto do Zapier).
Preencha CONTEXTO.md com: <objetivo, público, restrições>.
Crie HANDOFF.md com a primeira ação. Responda "OK".
```

### 9.5 COMPACTAÇÃO — quando os arquivos de memória crescerem

```text
Compacte o projeto <nome> no Drive:
- ESTADO.md ≤300 palavras, TAREFAS.md ≤15 itens, HANDOFF.md ≤250 palavras.
- Mova detalhes antigos para LOG.md.
Não altere CONTEXTO.md nem DECISOES.md. Responda "OK".
```

---

## 10. Regras de economia de tokens

### 10.1 Leitura

| Faça | Evite |
|---|---|
| Ler só `HANDOFF.md` no boot | Ler a pasta inteira "para ter contexto" |
| Pedir trechos específicos de um arquivo | Colar arquivos grandes inteiros no chat |
| Usar o `00_INDEX.md` como mapa | Fazer o Claude "procurar" arquivos no Drive |

### 10.2 Escrita/resposta

| Faça | Evite |
|---|---|
| Pedir respostas curtas: "responda em 3 linhas" | Pedir "explique tudo" sem necessidade |
| Pedir só o **trecho alterado** de código/texto | Pedir o arquivo inteiro reescrito |
| Salvar entregáveis direto no Drive | Repetir o mesmo conteúdo no chat e no Drive |

### 10.3 Conversa

- **Uma conversa por tarefa.** Conversa longa = cada nova mensagem carrega todo o histórico anterior. Terminou a tarefa → CHECKPOINT → nova conversa.
- **Instruções agrupadas**: mande 3 pedidos numa mensagem em vez de 3 mensagens.
- **Não corrija em loop**: se a resposta veio errada duas vezes, faça CHECKPOINT, ajuste a instrução e abra conversa nova.
- **Conectores enxutos**: deixe ativos só Drive e Zapier. Cada conector/ferramenta ativa adiciona definições ao contexto.
- **Escolha de modelo**: tarefas simples (resumir, formatar, atualizar arquivos de memória) podem ir para um modelo mais leve, se o seu plano permitir escolher; reserve o modelo mais forte para raciocínio pesado.

### 10.4 Memória

- `HANDOFF.md` é **reescrito**, não acumulado.
- `LOG.md` é **só acrescentado**, e nunca lido no boot.
- `DECISOES.md` evita o maior desperdício de todos: **rediscutir o que já foi decidido**.

---

## 11. Métricas e controle

Acompanhe na planilha `ROTACAO-CONTAS` (colunas extras opcionais):

| Métrica | Meta | Como obter |
|---|---|---|
| Mensagens até retomar | 1 | Contar no boot |
| Tamanho do HANDOFF | ≤ 250 palavras | Contagem de palavras |
| Sessões sem checkpoint | 0 | Linhas sem "Motivo do fim" |
| Retrabalho por contexto perdido | 0 | Anotar no LOG quando acontecer |
| Tempo útil por conta | ↑ ao longo do tempo | Hora fim − hora início |

---

## 12. Riscos, limites e cuidados

| Risco | Mitigação |
|---|---|
| Duas contas editando o mesmo projeto ao mesmo tempo | Uma conta por projeto por vez; registrar início na planilha |
| HANDOFF desatualizado (sessão caiu sem checkpoint) | Checkpoints frequentes + versão anterior em `_historico/` |
| Arquivos de memória crescendo demais | Prompt de COMPACTAÇÃO semanal |
| Dados sensíveis no Drive | Nunca salvar senhas, tokens ou chaves; revisar compartilhamento da pasta |
| Termos de uso | Verificar as regras da Anthropic para o seu plano antes de usar várias contas |
| Conector fora do ar | Manter cópia local do `HANDOFF.md` e colar no chat se necessário |

---

## 13. Checklist de implantação

- [ ] Criar pasta `REA-Claude/` no Google Drive
- [ ] Criar `00_LEIA-ME.md` e a pasta `_templates/` com os 6 templates
- [ ] Criar planilha `ROTACAO-CONTAS`
- [ ] Conectar **Google Drive** em cada conta Claude (mesma conta Google)
- [ ] Conectar **Zapier** em cada conta Claude
- [ ] Configurar Z1 (`registrar_sessao`) e Z2 (versionar handoff)
- [ ] (Opcional) Configurar Z3, Z4, Z5
- [ ] Desativar conectores que não sejam Drive e Zapier
- [ ] Salvar os prompts BOOT e CHECKPOINT em local de fácil acesso
- [ ] Testar: iniciar na Conta A → CHECKPOINT → retomar na Conta B em 1 mensagem

---

*Versão desktop · REA Claude Tokens · atualizado em 2026-12-02*
*Versão para celular: `REA-Claude-Tokens-CELULAR.md`*
