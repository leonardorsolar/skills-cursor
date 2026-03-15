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