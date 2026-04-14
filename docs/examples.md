# Exemplos de Uso

## Haiku — Tarefas Simples

### Consulta rapida
```
/smart-router qual a porta padrao do PostgreSQL?
```
**Roteamento:** `[haiku] qual a porta padrao do PostgreSQL?`
**Resultado:** `5432`

---

### Verificar existencia de arquivo
```
/smart-router verificar se existe um arquivo .env no projeto
```
**Roteamento:** `[haiku] verificar existencia de .env`

---

### Listar dependencias
```
/smart-router listar as dependencias do package.json
```
**Roteamento:** `[haiku] listar dependencias do package.json`

---

### Traduzir texto
```
/smart-router traduzir "Connection refused" para portugues
```
**Roteamento:** `[haiku] traduzir texto simples`
**Resultado:** `Conexao recusada`

---

### Gerar .gitignore
```
/smart-router gerar .gitignore para projeto Node.js com TypeScript
```
**Roteamento:** `[haiku] gerar boilerplate .gitignore`

---

## Sonnet — Implementacao e Analise

### Implementar componente
```
/smart-router criar componente React de card de produto com imagem, titulo, preco e botao de compra usando Tailwind
```
**Roteamento:** `[sonnet] implementar componente ProductCard`

---

### Refatorar codigo
```
/smart-router refatorar o hook useAuth para usar Zustand em vez de Context API
```
**Roteamento:** `[sonnet] refatorar useAuth para Zustand`

---

### Code review
```
/smart-router revisar o arquivo src/api/users.ts buscando problemas de seguranca e performance
```
**Roteamento:** `[sonnet] code review de users.ts`

---

### Criar testes
```
/smart-router escrever testes unitarios para a funcao calculateShipping em utils/shipping.ts
```
**Roteamento:** `[sonnet] testes para calculateShipping`

---

### Debugging padrao
```
/smart-router o endpoint POST /api/orders retorna 500 quando o campo phone esta vazio. Investigar e corrigir.
```
**Roteamento:** `[sonnet] fix bug no POST /api/orders`

---

### Resumir documento
```
/smart-router resumir o arquivo docs/architecture.md em 5 bullet points
```
**Roteamento:** `[sonnet] resumir architecture.md`

---

### Documentacao tecnica
```
/smart-router documentar a API de autenticacao com exemplos de request/response
```
**Roteamento:** `[sonnet] documentar API de auth`

---

## Opus — Decisoes Criticas

### Arquitetura de sistema
```
/smart-router projetar a arquitetura de um sistema de filas para processamento assincrono de pedidos com retry, dead letter queue, e observabilidade
```
**Roteamento:** `[opus] arquitetura de sistema de filas`
**Execucao:** Direta (sem subagente)

---

### Bug complexo
```
/smart-router temos um memory leak que so aparece apos 48h em producao. O heap cresce 50MB/dia. Os dumps mostram objetos EventEmitter acumulando. Investigar causa raiz.
```
**Roteamento:** `[opus] diagnostico de memory leak em producao`
**Execucao:** Direta (sem subagente)

---

### Trade-off tecnico
```
/smart-router precisamos escolher entre GraphQL e REST para a API publica. Temos 200 endpoints, 3 clientes (web, mobile, parceiros), e time de 4 devs. Qual a melhor opcao e por que?
```
**Roteamento:** `[opus] trade-off GraphQL vs REST`
**Execucao:** Direta (sem subagente)

---

### Migracao
```
/smart-router planejar migracao do monolito Express para microservicos. Atualmente 80k linhas, 15 modulos, banco Postgres compartilhado. Preciso de estrategia incremental sem downtime.
```
**Roteamento:** `[opus] plano de migracao monolito → microservicos`
**Execucao:** Direta (sem subagente)

---

### Auditoria de seguranca
```
/smart-router auditar o fluxo de autenticacao completo: login, refresh token, reset de senha, e sessoes ativas. Buscar vulnerabilidades OWASP top 10.
```
**Roteamento:** `[opus] auditoria de seguranca do auth`
**Execucao:** Direta (sem subagente)

---

## Casos de Borda

### Tarefa mista — usa o modelo mais capaz
```
/smart-router listar todos os endpoints da API e sugerir melhorias de arquitetura
```
**Roteamento:** `[opus]` — a parte "listar" e simples, mas "melhorias de arquitetura" e critica.

---

### Edicao de arquivo — minimo Sonnet
```
/smart-router renomear a variavel `data` para `userData` no arquivo auth.ts
```
**Roteamento:** `[sonnet]` — mesmo sendo trivial, envolve editar codigo.

---

### Duvida entre niveis — escolhe o mais capaz
```
/smart-router explicar como funciona o garbage collector do Node.js
```
**Roteamento:** `[sonnet]` — poderia ser Haiku (explicacao), mas exige raciocinio tecnico moderado.
