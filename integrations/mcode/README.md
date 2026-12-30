# Integração com o MiniMax Code

O [MiniMax Code](https://code.minimax.io) (`mcode`) descobre arquivos `SKILL.md`
no padrão Agent-Skills. Cada agente da Agency recebe o prefixo `agency-` e é
instalado como uma skill que você pode usar com `/agency-<slug>`.

Os arquivos gerados vêm de `scripts/convert.sh --tool mcode`, que grava um
`agency-<slug>/SKILL.md` por agente da Agency em `integrations/mcode/`.
Esses arquivos gerados não são commitados (veja `.gitignore`); regenere-os
localmente.

## Gerar

A partir da raiz do repositório:

```bash
./scripts/convert.sh --tool mcode
```

## Instalar

Para o usuário, em `${MINIMAX_DATA_DIR:-~/.minimax}/skills/`:

```bash
./scripts/install.sh --tool mcode
```

Se você define `MINIMAX_DATA_DIR` para o MiniMax Code, defina-o para o instalador também.
As skills vão para a pasta `skills/` correspondente. `MAVIS_DATA_DIR` é usada quando
`MINIMAX_DATA_DIR` não está definida. Para um perfil chamado `work`, use
`MINIMAX_DATA_DIR=~/.minimax-work`.

Se uma pasta antiga `~/.mavis` ainda contiver seus dados e `~/.minimax` estiver vazia,
o instalador para. Abra o app desktop do MiniMax Code uma vez para que ele mova seus
dados e depois instale novamente. Se você usa apenas a linha de comando, adicione
`--path ~/.minimax/skills`. Isso ignora a verificação, então se você realmente precisar
das sessões antigas, garanta primeiro que o app as moveu.

`--link` copia os arquivos para esta ferramenta, porque o MiniMax Code não carrega
arquivos de skill vinculados por symlink. Depois de atualizar agentes, execute
`./scripts/convert.sh --tool mcode` e instale novamente.

Para instalar em um projeto, use `--path`:

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool mcode --path .minimax/skills
```

## Instalar menos agentes

O MiniMax Code entrega ao modelo o nome de cada skill habilitada, mas limita o espaço
disponível para as descrições delas. Com o roster completo, a maioria dos agentes é
listada apenas pelo nome. Suas próprias skills e as skills embutidas do MiniMax Code
também podem perder suas descrições, especialmente na primeira semana. Assim, o modelo
tem menos contexto para escolher uma skill sozinho. Instalar apenas as divisões que você
usa evita a maior parte disso:

```bash
./scripts/install.sh --tool mcode --division engineering
```

Isso não remove skills que você já instalou.

## Ativar

Digite `/` e o nome do agente. `/skills` lista todas as skills e permite ativar ou
desativar cada uma:

```
/agency-frontend-developer revise este componente React
```
