# Skills
https://cursor.com/pt-BR/help/customization/skills

## O que são skills?
As habilidades são importantes pois dizem ao agente o que fazer e o que não fazer.
São arquivos que ensinam o agente a executar tarefas específicas
https://cursor.com/pt-BR/docs/skills#o-que-so-skills

Agentes podem fazer muitas coisas =>  é importante limitar o que eles fazem e orientar para atingir uma meta específica.

Objetivo aqui: fazem o Cursor programar muito melhor que o padrão.


## Como faço para criar uma skill?

Vamos criar a skill **`clean-code-jumpad`** no Cursor
A ideia é ensinar **boas práticas de formatação e clean code** para o agente aplicar automaticamente.


## 1️⃣ Estrutura de pasta

Dentro do seu projeto, vai ser criado a estrutura:

```bash
.cursor/
 └── skills/
     └── clean-code-jumpad/
         └── SKILL.md
```

# 2️⃣ Criando o arquivo da Skill

## Formato:

Normalmente eram 8 seções:
Nome da habilidade*
Descrição* 
Instruções*
Templates (modelos)
Examples
Notas
configurações
Validações

Formato:
https://cursor.com/pt-BR/docs/skills#incluindo-scripts-em-skills

---
name: my-skill
description: Breve descrição do que esta skill faz e quando utilizá-la.
---

# My Skill

Instruções detalhadas para o agente.

## When to Use

- Use esta skill quando...
- Esta skill é útil para...


## Instructions

- Orientações passo a passo para o agente
- Convenções específicas do domínio
- Boas práticas e padrões
- Use a ferramenta de fazer perguntas caso precise esclarecer requisitos com o usuário


# Como faço para criar uma skill manual ou via agent? 
https://cursor.com/pt-BR/help/customization/skills


Peça para o Cursor gerar a skill com: (modo agent)

```bash
/create-skill 
```

Depois descreva:

```bash
Crie uma habilidade chamada clean-code-jumpad que imponha código limpo,
boa formatação e convenções de nomenclatura para o nosso projeto.
```

or
```bash
Create a skill called clean-code-jumpad that enforces clean code,
good formatting, and naming conventions for our project.
```

O Cursor cria a estrutura automaticamente.

## Estrutura ideal de uma skill (boa para times)
---
name: clean-code-jumpad
description: Enforces clean code and formatting standards for the Jumpad project.
---

# Clean Code Jumpad
## When to Use
## Scope
## Instructions
## Code Style
## Naming Conventions
## Anti-Patterns
## Examples
## Output Format

✅ Regra prática:
Quanto mais você explica padrões, exemplos e anti-patterns, melhor o agente segue o padrão.


## Como faço para usar uma skill?
Digite / seguido do nome da skill no chat para executá-la (por exemplo, /clean-code-jumpad) ou digite @ e selecione-a para adicioná-la como contexto. O Agent lê o arquivo da skill e segue as instruções.


/clean-code-jumpad refatore o arquivo @carrinho-compras.ts 

## Você também pode referenciar com `@`: @clean-code revisa esse arquivo
O `@` no Cursor serve para referenciar arquivos/pastas como contexto. Como as skills são arquivos, você pode arrastar o `SKILL.md` diretamente para o chat com `@`.
---

## Como o Cursor aciona uma skill

O agente lê o campo `description` de cada `SKILL.md` e decide sozinho quando aplicar, baseado no que você escreve no chat.

**Exemplo:**
```bash
---
name: clean-code
description: Pragmatic coding standards. Use when writing, reviewing, or refactoring code.
---
Descrição: Padrões de codificação pragmáticos. Use ao escrever, revisar ou refatorar código.
```

Se você escrever: *"refatora essa função"* → o agente reconhece que bate com a descrição e carrega a skill automaticamente.

modo plan para testar
```bash
refatore esta classe @carrinho-compras.ts 
```

---

No Cursor, o que determina se a skill será usada é a **qualidade do campo `description`** no frontmatter. Quanto mais específico e com mais palavras-chave de gatilho, mais preciso o acionamento automático.


## Como adiciono algo de melhoria na skill?
```
@.cursor/skills/clean-code-jumpad/SKILL.md
Adicione uma nova seção chamada "Code Style" com boas práticas de formatação e legibilidade do código.
```

...
Adicionando itens novos na skill: (modo plan)
```
@.cursor/skills/clean-code-jumpad/SKILL.md
Adicione uma nova seção chamada "Code Style" com boas práticas de formatação e legibilidade do código.
```

## Melhorando a skill:
Modo plan
```
@.cursor/skills/clean-code-jumpad Analise este arquivo SKILL.md e sugira seções adicionais e boas práticas de clena code para habilidades de cursor.
```

Modo plan
```
Quero melhorar a skill @.cursor/skills/clean-code-jumpad/SKILL.md veja o que seria viável e o que precisa ajustar: "cole a skill que você baixou na internet"
```

**Resumo simples da diferença: skill criada da skill baixada**

**Sua skill (`clean-code-jumpad`)**

* Focada **no padrão de código do projeto**.
* Define **formatação, naming conventions e refatoração** para TypeScript/JS.
* Funciona como um **style guide do repositório**.

**Skill da internet (`clean-code`)**

* Focada **no comportamento da IA ao programar**.
* Define **princípios de engenharia (DRY, KISS, YAGNI)**, como editar arquivos e validar mudanças.
* Funciona como um **framework de regras para agentes de código**.

o que a skill da internet etm de diferente:
como a IA deve pensar
como deve responder
como deve editar arquivos
como deve validar mudanças
...
User reports bug → Fix it, don't explain
Usuário reporta bug → Corrija, não explique
User asks feature → Write it directly
Usuário solicita recurso → Escreva diretamente
... Sua skill não muda comportamento da IA, só o estilo do código.
Antes de editar QUALQUER arquivo:
O que importa este arquivo?
Quais testes abrangem este arquivo?
Este é um componente compartilhado?
... Isso é extremamente útil para agentes, porque evita quebrar código.

👉 Ou seja: governança do agente

✅ **Em uma frase:**

* **Sua skill → padroniza o código do projeto.**
* **Skill da internet → controla como a IA pensa e trabalha ao programar.**

As empresas normalmente usam 5-8 skills juntas, por exemplo:
clean-code
bug-hunter → Skill especializada em detectar bugs automaticamente. (code review automatizado)
test-generator → Gera testes automaticamente:
architecture-reviewer → Empresas usam para evitar dívida técnica.
refactor-engineer → Especializada em refatoração profunda (Muito usada em codebase legacy.)
security-auditor
performance-optimizer
owasp-security → boas práticas de segurança web

Ex2.: nova skill /documentation-jumpad 

```
/create-skill
Essa skill deve analisar o repositório e criar ou atualizar automaticamente a documentação do projeto, como:
README.md
docs/architecture.md
docs/api.md
docs/development.md
Quando a skill for chamada, ela deve escanear o código do projeto e atualizar a documentação existente, em vez de reescrever tudo do zero.
```

...

## Skills Nível de projeto e Nível de usuário (global)
https://cursor.com/pt-BR/docs/skills


## Como faço para converter uma regra em uma skill?
https://cursor.com/pt-BR/help/customization/skills#como-fao-para-converter-uma-regra-em-uma-skill


## Como faço para migrar comandos para skills?
https://cursor.com/pt-BR/help/customization/skills#como-fao-para-migrar-comandos-para-skills

Repositórios:

# Agent Skills Marketplace
https://skillsmp.com/pt


## skills 
https://skills.sh/


## antigravity
https://github.com/sickn33/antigravity-awesome-skills?utm_source=chatgpt.com

## awesome
https://github.com/e2b-dev/awesome-ai-agents

## cursor-skills
https://github.com/araguaci/cursor-skills?utm_source=chatgpt.com


## ai-agents-skills
https://github.com/hoodini/ai-agents-skills
google-workspace-cli 🆕	Google Workspace CLI (gws) — Drive, Gmail, Calendar, Sheets, Docs, Chat & more


# Pacote Skills

Lista completa do dia a dia agora fica:

Planejar     →  brainstorming 
Codar seguro →  backend-security-coder + clean-code
Testar       →  unit-testing-test-generate 
Debugar      →  find-bugs + systematic-debugging
Revisar      →  code-reviewer + code-review-checklist
Documentar   →  docs-architect
Manter       →  code-refactoring-tech-debt + kaizen


### Skills de Planejamento
Planejamento antes de codar — brainstorming + plan-writing
A skill que mais economiza tempo — evita retrabalho planejando antes de escrever uma linha.
brainstorming	Usar antes de qualquer feature, componente ou mudança arquitetural — transforma ideia vaga em spec validada
@brainstorming me ajuda a desenhar o fluxo de autenticação

### Skills de Documentação
docs-architect → Gera documentação técnica completa a partir de uma codebase existente
@docs-architect documenta esse projeto para mim

### Skills de Detecção de Bugs
find-bug → Varre mudanças do branch atual em busca de bugs, vulnerabilidades e problemas de qualidade
"Tem um bug no meu código, me ajuda a achar" → find-bugs
debugger → Especialista em erros, falhas de testes e comportamentos inesperados
systematic-debugging → Metodologia sistemática antes de propor qualquer fix
"Meu teste está falhando" → systematic-debugging + debugger
"Código lento ou comportamento estranho" → debugging-strategies
fix-review	→ Verifica se um fix realmente resolveu o problema sem introduzir novos bugs
"Corrigi um bug, quero validar" → fix-review

### Skills de Testes Unitários
unit-testing-test-generate	Gera testes unitários completos em qualquer linguagem, com foco em cobertura e edge 
"Gera testes unitários para esse arquivo" → unit-testing-test-generate
test-fixing	Roda os testes, agrupa os erros e corrige todos os testes falhando
Meus testes estão falhando" → test-fixing

### Skills de Testes End-to-End (validação em execução)
e2e-testing-patterns	Playwright e Cypress — suites E2E confiáveis, corrige testes flaky
playwright-skill	Automação completa de browser — testa páginas, forms, login flows, responsive, screenshots
test-automator	Estratégias completas de automação com self-healing tests e integração CI/CD

### Skills para Refatoração Profunda
A mais poderosa — varredura completa da codebase:
production-code-audit — Faz deep-scan linha por linha de toda a codebase, entende arquitetura e padrões, e transforma o código em qualidade enterprise/corporativa de forma autônoma.
Refatoração cirúrgica e controlada:
code-refactoring-refactor-clean Especialista em SOLID, clean code e design patterns. Propõe plano incremental de refatoração, aplica em fatias pequenas e verifica que o comportamento não muda.
Recomendação:
Projeto desorganizado, precisa virar produção → production-code-audit
Refatoração controlada, com revisão a cada passo → code-refactoring-refactor-clean
Depois da refatoração, prevenir regressão → code-refactoring-tech-debt + clean-code

### Skills para Code Review
code-reviewer	Review completo com análise de segurança, performance, confiabilidade e qualidade — nível elite
code-review-checklist	Checklist estruturado cobrindo funcionalidade, segurança, performance e manutenibilidade
requesting-code-review	Garante que o trabalho está pronto para review antes de abrir PR
lint-and-validate	Linting automático, análise estática e verificação de tipos após cada modificação — usar a

1. Code Review — code-reviewer + code-review-checklist
É a skill mais usada em qualquer time. Acontece todo dia antes de qualquer merge.
@code-reviewer revisa esse PR antes de eu mergear

### Skills para Evitar/Eliminar Dívida Técnica

code-refactoring-tech-debt → Especialista em identificar, quantificar e priorizar dívida técnica — gera plano de ação
codebase-cleanup-tech-debt → Mesmo foco, versão voltada para limpeza geral da codebase

Prevenir dívida no dia a dia
clean-code	Padrões pragmáticos de código limpo — sem over-engineering, sem comentários desnecessários
kaizen	Melhoria contínua, error proofing e padronização — mentalidade preventiva
architect-review	Revisa código e design para integridade arquitetural antes de acumular débito
architecture-decision-records	Documenta decisões técnicas (ADRs) para evitar que más decisões se repitam

Pagar dívida existente
codebase-cleanup-refactor-clean	Refatora aplicando SOLID e clean code
codebase-cleanup-tech-debt	Mesmo foco, versão voltada para limpeza geral da codebase

Fluxo recomendado
1. Diagnosticar  →  code-refactoring-tech-debt
2. Refatorar     →  codebase-cleanup-refactor-clean
3. Prevenir      →  clean-code + kaizen
4. Documentar    →  architecture-decision-records


### Skills para Segurança Web
top-web-vulnerabilities	Referência completa OWASP-aligned — definições, causas, impactos e mitigações das 100+ vulnerabilidades mais comuns
security-auditor	Auditor completo — DevSecOps, threat modeling, OWASP, OAuth2/OIDC, compliance
cc-skill-security-review	Checklist de segurança ao adicionar auth, inputs, secrets, endpoints ou pagamentos
backend-security-coder	Práticas seguras no backend — validação de input, autenticação, segurança de API
frontend-security-coder	Prevenção de XSS, sanitização de output, padrões client-side

Fluxo recomendado por objetivo:
Desenvolver seguro    →  backend-security-coder + frontend-security-coder
Auditar código        →  security-auditor + cc-skill-security-review
Entender riscos       →  top-web-vulnerabilities + vulnerability-scanner