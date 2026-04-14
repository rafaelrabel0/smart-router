# Como Funciona

## Visao Geral

O Smart Router e uma skill para Claude Code que transforma o Opus em um roteador de tarefas. Em vez de usar o modelo mais caro para tudo, ele analisa a complexidade e delega para o modelo mais barato que consegue resolver.

## Arquitetura

```
┌──────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Usuario    │────▶│  Opus (Roteador)  │────▶│   Subagente     │
│              │     │                    │     │  Haiku/Sonnet   │
│  /smart-     │     │  1. Le a tarefa   │     │                 │
│  router      │     │  2. Classifica    │     │  Executa a      │
│  <tarefa>    │     │  3. Decide modelo │     │  tarefa real    │
└──────────────┘     └──────────────────┘     └────────┬────────┘
                                                        │
                              ┌─────────────────────────┘
                              ▼
                     ┌──────────────────┐
                     │    Resultado     │
                     │  volta ao user   │
                     └──────────────────┘
```

## Mecanismo de Delegacao

O Claude Code possui uma ferramenta nativa chamada `Agent` que permite spawnar subagentes com modelos especificos:

```
Agent({
  description: "Descricao curta",
  model: "haiku",  // ou "sonnet" ou "opus"
  prompt: "Tarefa detalhada..."
})
```

O Smart Router usa exatamente essa ferramenta. Quando classifica uma tarefa como Haiku ou Sonnet, ele cria um subagente com:

1. **O modelo escolhido** — Haiku para tarefas simples, Sonnet para moderadas
2. **O contexto completo** — Diretorio de trabalho, arquivos relevantes, instrucoes claras
3. **As restricoes de comunicacao** — Resposta direta, sem enrolacao

Quando a tarefa e classificada como Opus, nao ha delegacao — o proprio roteador executa, ja que ele JA e Opus.

## Ciclo de Vida de uma Requisicao

### 1. Recepcao
O usuario digita `/smart-router <tarefa>`. O Claude Code carrega o skill e injeta `<tarefa>` no lugar de `$ARGUMENTS`.

### 2. Classificacao
O Opus le a tarefa e compara com os criterios de cada nivel:

| Sinal | Modelo |
|-------|--------|
| Pergunta direta, resposta factual | Haiku |
| Palavra-chave: "listar", "verificar", "qual" | Haiku |
| Palavra-chave: "implementar", "criar", "refatorar" | Sonnet |
| Envolve edicao de arquivos | Sonnet (minimo) |
| Palavra-chave: "arquitetura", "estrategia", "migrar" | Opus |
| Envolve multiplos sistemas | Opus |
| Erro custa caro | Opus |

> Nota: a classificacao nao e baseada apenas em palavras-chave. O Opus usa compreensao semantica completa para decidir.

### 3. Delegacao ou Execucao
- **Haiku/Sonnet**: Spawna subagente via tool `Agent`
- **Opus**: Executa diretamente na mesma sessao

### 4. Retorno
O resultado do subagente volta ao roteador, que repassa ao usuario sem comentarios extras.

## Contexto do Subagente

Subagentes iniciam **sem contexto da conversa**. Por isso, o roteador inclui no prompt:

- A tarefa completa e sem ambiguidade
- O diretorio de trabalho (`cwd`)
- Caminhos de arquivos relevantes
- Restricoes de formato e idioma

Isso e critico — um prompt vago para um subagente produz resultados vagos.

## Custo do Roteamento

O Opus gasta tokens para ler e classificar a tarefa. Esse overhead e pequeno (tipicamente 200-500 tokens de input + 50-100 de output), mas existe.

**Quando compensa:**
- Tarefas medias a longas (>500 tokens de resposta)
- Sessoes com muitas tarefas variadas
- Quando o limite de tokens do plano e uma restricao

**Quando NAO compensa:**
- Tarefas de uma linha que o Opus responderia em 50 tokens
- Sessoes curtas com 1-2 tarefas apenas

## Seguranca

O Smart Router nunca "rebaixa" uma tarefa critica para economizar. As regras de seguranca garantem:

1. **Duvida → modelo mais capaz.** Se esta entre Haiku e Sonnet, escolhe Sonnet.
2. **Edicao de arquivo → minimo Sonnet.** Haiku nao edita codigo de producao.
3. **Multiplas complexidades → modelo do pior caso.** Uma tarefa com parte simples e parte critica roda inteira no modelo critico.
