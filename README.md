# Smart Router

**Skill para Claude Code que roteia tarefas automaticamente para o modelo mais econômico capaz de executá-las.**

O Opus funciona como roteador inteligente: lê a tarefa, classifica a complexidade, e delega para um subagente Haiku ou Sonnet quando possível — economizando até 95% dos tokens sem perder qualidade.

---

## O Problema

Claude Code roda no modelo configurado (geralmente Opus) para **tudo** — desde um simples "qual porta o Vite usa?" até decisões complexas de arquitetura. Isso significa que tarefas triviais consomem a mesma quantidade de tokens que tarefas críticas.

## A Solução

O Smart Router adiciona uma camada de decisão antes da execução:

```
Usuário → /smart-router <tarefa> → Opus classifica → Delega ao modelo ideal → Resultado
```

| Modelo | Tipo de Tarefa | Economia estimada |
|--------|---------------|-------------------|
| **Haiku** | Perguntas rápidas, consultas, boilerplate | ~95% menos tokens |
| **Sonnet** | Implementação, análise, code review | ~80% menos tokens |
| **Opus** | Arquitetura, bugs críticos, decisões estratégicas | Executa direto |

## Instalação

### Opção 1 — Copiar o arquivo (recomendado)

```bash
cp skill/smart-router.md ~/.claude/commands/smart-router.md
```

### Opção 2 — Clonar e linkar

```bash
git clone https://github.com/SEU_USUARIO/smart-router.git
cp smart-router/skill/smart-router.md ~/.claude/commands/smart-router.md
```

> **Nota:** Skills do Claude Code ficam em `~/.claude/commands/`. Cada arquivo `.md` nesse diretório vira um comando `/nome-do-arquivo` disponível em todas as sessões.

## Uso

No Claude Code, digite:

```
/smart-router implementar componente de login com validação
```

O roteador vai:
1. Ler a tarefa
2. Classificar como **sonnet** (implementação de código)
3. Informar: `[sonnet] implementar componente de login com validação`
4. Spawnar subagente Sonnet para executar
5. Retornar o resultado

### Exemplos

```bash
# Haiku — resposta rápida
/smart-router qual a versão do Node instalada?

# Sonnet — implementação
/smart-router criar endpoint REST para listar usuários

# Sonnet — refatoração
/smart-router refatorar useAuth hook para usar Zustand

# Opus — arquitetura (executa direto, sem delegação)
/smart-router definir estratégia de cache para API com 50k req/min

# Opus — diagnóstico crítico
/smart-router investigar memory leak no worker de processamento de imagens
```

## Como Funciona

### Fluxo de Decisão

```
┌─────────────────────────────────────────┐
│            Tarefa recebida               │
└─────────────┬───────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│     Opus analisa a complexidade          │
│                                          │
│  Simples?  → Haiku   (subagente)        │
│  Moderada? → Sonnet  (subagente)        │
│  Crítica?  → Opus    (executa direto)   │
└─────────────┬───────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│         Resultado ao usuário             │
└─────────────────────────────────────────┘
```

### Critérios de Classificação

#### Haiku (simples)
- Perguntas diretas com resposta curta
- Formatação, renomeação, ajustes triviais
- Listar arquivos, verificar existência
- Gerar boilerplate repetitivo
- Tradução simples
- Explicações de conceitos básicos
- Comandos git simples
- Tarefas do dia a dia sem complexidade

#### Sonnet (moderado)
- Implementação de features
- Análise de dados ou logs
- Resumo de documentos
- Code review padrão
- Debugging de erros comuns
- Refatoração de código
- Testes unitários e de integração
- Perguntas técnicas com raciocínio moderado
- Configuração de ferramentas e infra
- Documentação técnica

#### Opus (crítico)
- Decisões de arquitetura de sistema
- Diagnóstico de bugs complexos e intermitentes
- Escrita refinada (propostas, documentos)
- Planejamento estratégico de projeto
- Trade-offs técnicos com múltiplas variáveis
- Segurança e auditoria
- Migração de sistemas legados
- Debugging multi-sistema
- Qualquer coisa onde errar custa caro

### Regras de Segurança

| Regra | Motivo |
|-------|--------|
| Dúvida entre modelos → escolhe o mais capaz | Melhor gastar um pouco mais que entregar resultado ruim |
| Múltiplas partes → modelo da parte mais complexa | Consistência na execução |
| Edição de arquivos → mínimo Sonnet | Haiku pode cometer erros em edições |
| Código de produção → nunca Haiku | Risco de introduzir bugs |

## Limitações

- **A conversa principal sempre roda em Opus.** O roteamento só afeta a execução da tarefa via subagente.
- **O custo do roteamento não é zero.** Opus gasta alguns tokens analisando a tarefa antes de delegar. Para tarefas muito curtas, o overhead pode não compensar.
- **Subagentes não têm contexto da conversa.** O roteador repassa o contexto relevante no prompt, mas o subagente não vê mensagens anteriores da sessão.
- **Depende da tool `Agent`** do Claude Code, que suporta o parâmetro `model` para selecionar o modelo do subagente.

## Economia Real

A economia depende do perfil de uso. Cenário típico de desenvolvimento:

| Distribuição de tarefas | Sem router | Com router | Economia |
|------------------------|-----------|-----------|----------|
| 40% simples (Haiku) | 100% Opus | 5% Opus + 40% Haiku | ~38% |
| 40% moderadas (Sonnet) | 100% Opus | 5% Opus + 40% Sonnet | ~32% |
| 20% críticas (Opus) | 100% Opus | 20% Opus | 0% |
| **Total** | **100% Opus** | **~30% Opus equiv.** | **~70%** |

> Os percentuais são estimativas baseadas na diferença de custo entre os modelos. A economia real varia conforme o tamanho das tarefas e o volume de tokens por resposta.

## Estrutura do Repositório

```
smart-router/
├── README.md              # Este arquivo
├── LICENSE                 # MIT License
├── skill/
│   └── smart-router.md    # A skill (copiar para ~/.claude/commands/)
└── docs/
    ├── how-it-works.md    # Detalhes técnicos do funcionamento
    ├── customization.md   # Como personalizar os critérios
    └── examples.md        # Exemplos detalhados de uso
```

## Personalização

Os critérios de roteamento podem ser ajustados editando o arquivo `smart-router.md`. Veja [docs/customization.md](docs/customization.md) para detalhes.

## Requisitos

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) instalado e configurado
- Plano com acesso aos modelos Haiku, Sonnet e Opus
- Tool `Agent` disponível (padrão no Claude Code)

## Licença

MIT — veja [LICENSE](LICENSE).
