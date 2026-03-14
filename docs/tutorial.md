# Skills
https://cursor.com/pt-BR/help/customization/skills

## O que são skills?
As habilidades são importantes pois dizem ao agente o que fazer e o que não fazer.
https://cursor.com/pt-BR/docs/skills#o-que-so-skills

Agentes que podem muita coisa =>  é importante limitar o que eles fazem e orientar para atingir uma meta específica.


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
Instruções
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


# Como faço para criar uma skill via agent? Criando automaticamente (modo rápido)
https://cursor.com/pt-BR/help/customization/skills


Peça para o Cursor gerar a skill com: (modo agent)

```
/create-skill
```

Depois descreva:

```
Crie uma habilidade chamada clean-code-jumpad que imponha código limpo,
boa formatação e convenções de nomenclatura para o nosso projeto.
```

or
```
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
Adicionando itens novos na skill: (modo plan)
```
@.cursor/skills/clean-code-jumpad/SKILL.md
Adicione uma nova seção chamada "Code Style" com boas práticas de formatação e legibilidade do código.
```

## Melhorando a skill:
```
@.cursor/skills/clean-code-jumpad Analise este arquivo SKILL.md e sugira seções adicionais e boas práticas de clena code para habilidades de cursor.
```


...

# Skills Nível de projeto e Nível de usuário (global)
https://cursor.com/pt-BR/docs/skills


Como faço para converter uma regra em uma skill?
https://cursor.com/pt-BR/help/customization/skills#como-fao-para-converter-uma-regra-em-uma-skill


Como faço para migrar comandos para skills?
https://cursor.com/pt-BR/help/customization/skills#como-fao-para-migrar-comandos-para-skills

Repositórios:

# Agent Skills Marketplace
https://skillsmp.com/pt


## skills 
https://skills.sh/


## antigravity
https://github.com/sickn33/antigravity-awesome-skills?utm_source=chatgpt.com

# awesome
https://github.com/e2b-dev/awesome-ai-agents

---

# Tutorial — Criando uma Skill no Cursor

Vamos criar uma skill chamada **clean-code-jumpad/** para aplicar boas práticas de código automaticamente.

## 1️⃣ Estrutura de pasta

Dentro do seu projeto, crie a seguinte estrutura:

```
.cursor/
 └── skills/
     └── clean-code-jumpad/
         └── SKILL.md
```

Ou seja:

```
.cursor/skills/clean-code-jumpad/SKILL.md
```

O **Cursor carrega automaticamente** todas as skills dentro de:

* `.cursor/skills/`
* `.agents/skills/`
* `~/.cursor/skills/` (global)

---

# 2️⃣ Criando o arquivo da Skill

Crie o arquivo:

```
SKILL.md
```

E adicione o seguinte conteúdo:

```markdown
# Clean Code Jumpad

This skill ensures code follows consistent clean code and formatting standards used at Jumpad.

## Principles

1. Prefer small and readable functions
2. Use descriptive variable and function names
3. Avoid deeply nested conditionals
4. Keep functions with a single responsibility
5. Remove dead or commented-out code

## Formatting Rules

- Use consistent indentation
- Keep line length under 100 characters
- Separate logical blocks with blank lines
- Prefer early returns instead of nested ifs
- Organize imports at the top of the file

## Naming Conventions

Variables:
- camelCase

Functions:
- verb + noun (example: `calculateTotal`, `fetchUsers`)

Constants:
- UPPER_SNAKE_CASE

## When to Apply

Apply these rules when:

- Writing new code
- Refactoring code
- Reviewing pull requests
- Generating code examples

## Expected Behavior

When generating code:

1. First think about readability
2. Then reduce complexity
3. Then improve naming
4. Finally format the code properly
```

---

# 4️⃣ Criando automaticamente (modo rápido)

Você também pode pedir para o Cursor gerar a skill com:

```
/create-skill
```

Depois descreva:

```
Create a skill called clean-code-jumpad that enforces clean code,
good formatting, and naming conventions for our project.
```

O Cursor cria a estrutura automaticamente.

---

# 5️⃣ Exemplo prático

Antes:

```javascript
function a(x){if(x>10){return x*2}else{return x}}
```

Depois usando a skill:

```javascript
function calculateValue(value) {
  if (value <= 10) {
    return value
  }

  return value * 2
}
```

---

# 6️⃣ Dica avançada (muito usada em times)

Times costumam criar skills para:

* **clean-code**
* **write-tests**
* **api-patterns**
* **frontend-patterns**
* **refactor-large-files**

Isso transforma o agente em um **engenheiro seguindo os padrões da empresa**.

---


