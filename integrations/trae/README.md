# Integração com o Trae

Instala todo o roster da Agency como skills do [Trae](https://www.trae.ai). Cada
agente recebe o prefixo `agency-` para evitar conflitos com as suas próprias skills.

## Instalar

```bash
./scripts/install.sh --tool trae
```

Isso copia os arquivos de `integrations/trae/` para `~/.trae/skills/` (escopo de usuário).
O Trae CN mantém as skills de usuário em `~/.trae-cn/skills/`; o instalador usa esse
diretório quando `~/.trae-cn` existe e `~/.trae` não.

Para skills com escopo de projeto, execute o instalador a partir da raiz do seu projeto,
usando o caminho completo para a sua cópia deste repositório:

```bash
TRAE_SKILLS_DIR=.trae/skills /path/to/agency-agents/scripts/install.sh --tool trae
```

O Trae carrega skills de projeto apenas de pastas em que você confia. Se elas não
aparecerem, verifique se o projeto não está aberto em Modo Restrito (Restricted Mode).
Em um projeto não confiável, essas cópias também ocultam suas skills de usuário com os
mesmos nomes.

`TRAE_SKILLS_DIR` sobrescreve o destino padrão, e `--path` sobrescreve ambos.

Para instalar menos skills, escolha divisões:

```bash
./scripts/install.sh --tool trae --division engineering
```

Isso não remove skills que você já instalou.

## Usar uma Skill

O Trae carrega skills a partir dos diretórios abaixo. No chat, digite `/` e escolha uma:

```
/agency-frontend-developer Revise este componente.
```

Os slugs disponíveis seguem o padrão `agency-<agent-name>`, por exemplo:
- `agency-frontend-developer`
- `agency-backend-architect`
- `agency-reality-checker`
- `agency-growth-hacker`

## Regerar

Depois de modificar agentes, regenere os arquivos de skill:

```bash
./scripts/convert.sh --tool trae
```

## Formato de Arquivo

Cada skill é um diretório contendo um arquivo `SKILL.md` com o frontmatter padrão
Agent-Skills (`name` e `description`) e a persona do agente como corpo:

```markdown
---
name: 'agency-frontend-developer'
description: 'Especialista em desenvolvimento frontend focado em tecnologias web modernas, frameworks React/Vue/Angular, implementação de UI e otimização de performance'
---
...corpo do agente...
```

Isso é idêntico byte a byte à saída de skills do Antigravity, Osaurus e DeepSeek
Harness (formato `skill-md`).

## Diretórios de Skills Lidos pelo Trae

| Escopo | Trae | Trae CN |
|---|---|---|
| projeto | `<project>/.trae/skills` | `<project>/.trae/skills` |
| usuário | `~/.trae/skills` | `~/.trae-cn/skills` |
