# Personalizacao

O Smart Router pode ser ajustado editando o arquivo `smart-router.md` em `~/.claude/commands/`.

## Ajustando Criterios de Roteamento

### Mover tarefas entre niveis

Se voce quer que code review sempre rode no Opus (em vez de Sonnet), mova o item:

```diff
### Sonnet — Implementacao e analise
Usar quando a tarefa for:
- Implementacao de features (codigo novo ou edicoes)
- Analise de dados ou logs
- Resumo de documentos
-- Code review padrao
+ (removido daqui)

### Opus — Decisoes criticas e complexidade alta
Usar quando a tarefa for:
- Decisoes de arquitetura de sistema
+ - Code review (todos os tipos)
```

### Adicionar criterios novos

Adicione itens na lista do nivel desejado:

```markdown
### Sonnet — Implementacao e analise
Usar quando a tarefa for:
- Implementacao de features
- ...todos os existentes...
- Migracao de banco de dados simples (adicional)
- Geracao de seeds e fixtures (adicional)
```

## Ajustando o Prompt do Subagente

A secao "Prompt do Subagente" define o que o roteador inclui ao delegar. Voce pode adicionar instrucoes especificas:

```markdown
## Prompt do Subagente

Ao delegar, inclua no prompt:
- O contexto completo da tarefa
- O diretorio de trabalho atual
- Arquivos relevantes que voce ja leu
- Instrucoes claras do que entregar
- "Responda em Portugues Brasil. Sem enrolacao. Direto ao resultado."
- "Siga as convencoes de codigo do projeto (ver CLAUDE.md)"  ← NOVO
- "Use TailwindCSS v4, nunca v3"                              ← NOVO
```

## Ajustando Regras de Seguranca

As regras de seguranca estao na secao "Regras". Voce pode relaxar ou apertar:

### Exemplo: nunca usar Haiku

```markdown
## Regras
- Nunca use haiku para nenhuma tarefa — minimo sempre sonnet
```

### Exemplo: permitir Haiku para edicoes simples

```markdown
## Regras
- Haiku pode editar arquivos de configuracao (package.json, tsconfig, etc)
- Para codigo de producao, minimo sonnet
```

## Mudando o Idioma

O roteador instrui subagentes a responder em Portugues Brasil. Para mudar:

```markdown
## Prompt do Subagente
- "Responda em Ingles. No filler. Straight to the result."
```

## Desabilitando o Roteamento para Opus

Se voce quer que TUDO rode em subagente (inclusive tarefas Opus), mude o processo:

```markdown
## Processo
1. Leia a tarefa completa
2. Classifique em: `haiku`, `sonnet`, ou `opus`
3. Spawne um subagente com o modelo escolhido usando a tool `Agent`
4. Antes de executar, informe ao usuario em UMA linha: `[modelo] tarefa`
5. Repasse o resultado do subagente ao usuario
```

> **Atencao:** isso adiciona overhead para tarefas Opus, ja que o roteador (Opus) spawna outro Opus. So faz sentido se voce quer isolar o contexto do subagente.

## Criando Perfis

Voce pode criar variantes da skill para diferentes contextos:

```
~/.claude/commands/
├── smart-router.md          # Padrao
├── smart-router-strict.md   # Tudo minimo Sonnet
└── smart-router-fast.md     # Maximo de Haiku possivel
```

Cada um seria chamado com `/smart-router-strict`, `/smart-router-fast`, etc.

## Dicas

1. **Comece com o padrao.** Ajuste somente depois de notar que tarefas estao sendo roteadas para o modelo errado.
2. **Monitore os resultados.** Se subagentes Haiku estao dando respostas incompletas, mova esses tipos de tarefa para Sonnet.
3. **Nao otimize demais.** O ganho de mover uma tarefa de Sonnet para Haiku e menor que o risco de uma resposta ruim.
