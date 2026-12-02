# 📱 REA · Claude Tokens

**Versão celular** — curta, sem tabelas largas, com prompts prontos para copiar.

---

## ⚡ Ideia em 3 linhas

1. Várias contas Claude, todas com **só 2 conectores**: Google Drive e Zapier.
2. O **Drive é a memória** do projeto (a "pseudo-LLM").
3. Quando uma conta acaba, a próxima **lê o HANDOFF** e continua.

---

## 🧠 O Drive como memória

- **CONTEXTO.md** → o que nunca muda
- **ESTADO.md** → onde o projeto está
- **TAREFAS.md** → próxima ação
- **DECISOES.md** → o que não rediscutir
- **HANDOFF.md** → bilhete para a próxima conta ⭐
- **LOG.md** → histórico (nunca ler no início)

---

## 📁 Pastas

```
REA-Claude/
 ├ 00_LEIA-ME.md
 ├ ROTACAO-CONTAS (planilha)
 ├ _templates/
 └ projetos/
    └ <projeto>/
       ├ 00_INDEX.md
       ├ CONTEXTO.md
       ├ ESTADO.md
       ├ TAREFAS.md
       ├ DECISOES.md
       ├ HANDOFF.md
       ├ LOG.md
       ├ artefatos/
       └ _historico/
```

---

## 🔄 Ciclo de cada sessão

1. **BOOT** → lê só o HANDOFF
2. **TRABALHO** → mensagens curtas
3. **CHECKPOINT** → salva no Drive
4. **ZAPIER** → registra e avisa
5. **Próxima conta** → volta ao 1

---

## 📋 Prompts para copiar

### ▶️ BOOT

```text
Projeto: <nome>. Drive: REA-Claude/projetos/<nome>/.
Leia APENAS HANDOFF.md e o que ele mandar.
Responda em 3 linhas: onde paramos e próxima ação.
```

### 💾 CHECKPOINT

```text
CHECKPOINT em REA-Claude/projetos/<nome>/:
reescreva ESTADO (≤300 pal.), TAREFAS, HANDOFF (≤250 pal.),
+1 linha no LOG, decisões no DECISOES.
Chame Zapier registrar_sessao (conta=<X>, projeto=<nome>).
Responda só "OK" + próxima ação.
```

### 🚨 EMERGÊNCIA

```text
URGENTE: reescreva só HANDOFF.md (≤120 pal.): onde parei + próxima ação. "OK".
```

### 🆕 NOVO PROJETO

```text
Crie projetos/<nome>/ a partir de _templates/.
Preencha CONTEXTO com: <objetivo>. Crie HANDOFF com a 1ª ação. "OK".
```

### 🗜️ COMPACTAR

```text
Compacte <nome>: ESTADO ≤300, TAREFAS ≤15 itens, HANDOFF ≤250.
Detalhes antigos → LOG. "OK".
```

---

## 📝 Modelo do HANDOFF

```markdown
# HANDOFF — <projeto>
De: Conta <X> · <data hora>

## Onde parei
<2–3 frases>

## Próxima ação
<1 ação>

## Ler antes
- <arquivo>

## Não fazer
- <armadilha>
```

---

## ⚙️ Zapier (o que automatizar)

- **Z1 · registrar_sessao** → linha na planilha
- **Z2 · versionar handoff** → cópia em `_historico/`
- **Z3 · avisar** → "use a Conta C agora"
- **Z4 · resumo diário** (opcional)
- **Z5 · novo_projeto** → copia templates (opcional)

👉 Só ações simples. Nada de IA dentro do Zapier.

---

## 🔁 Rotação de contas

- Ordem fixa: **A → B → C → A**
- Mesmo Drive em todas
- **Sempre** CHECKPOINT antes de trocar
- Anote quando cada conta libera de novo

⚠️ Confira os Termos de Uso da Anthropic do seu plano antes de usar várias contas. As dicas de economia abaixo valem também com uma conta só.

---

## 💰 Regras de economia

✅ **Faça**
- Ler só o HANDOFF no início
- Uma conversa por tarefa
- Pedir respostas curtas
- Pedir só o trecho alterado
- Juntar pedidos numa mensagem
- Deixar só Drive + Zapier ativos
- Checkpoint a cada marco

❌ **Evite**
- Ler a pasta inteira
- Colar arquivos grandes no chat
- Conversas muito longas
- Corrigir em loop (2 erros → nova conversa)
- Rediscutir decisões já tomadas

---

## 🛡️ Cuidados

- 1 conta por projeto por vez
- Nunca salvar senhas/chaves no Drive
- Compactar a memória 1x por semana
- Guardar cópia do HANDOFF no celular

---

## ✅ Checklist rápido

- [ ] Pasta `REA-Claude/` no Drive
- [ ] Templates em `_templates/`
- [ ] Planilha `ROTACAO-CONTAS`
- [ ] Drive conectado em cada conta
- [ ] Zapier conectado em cada conta
- [ ] Z1 e Z2 configurados
- [ ] Prompts salvos nas notas do celular
- [ ] Teste: Conta A → CHECKPOINT → Conta B

---

*Versão completa: `REA-Claude-Tokens-DESKTOP.md`*
