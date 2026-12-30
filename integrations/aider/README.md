# Integração com o Aider

`CONVENTIONS.md` é o índice do roster: o nome de cada agente, para que ele serve,
sua divisão e o caminho para suas instruções completas.

## Por que um índice e não os agentes (Why an index and not the agents)

O Aider mantém no contexto um arquivo de convenções durante toda a sessão — esse é o
propósito do arquivo. Os corpos de agentes juntos somam cerca de 4 milhões de
caracteres, aproximadamente um milhão de tokens, então um arquivo de convenções com
todos eles preencheria sozinho a janela de contexto da maioria dos modelos e deixaria
pouco espaço para o seu código e para a conversa.

O índice tem cerca de 100.000 caracteres (~25k tokens). Carregue-o como somente leitura
para que o aider o marque como cacheável, e traga as instruções completas de um único
agente quando você realmente precisar delas.

## Instalação (Install)

```bash
# Rode a partir da raiz do seu projeto
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool aider
```

## Usar um agente (Use an agent)

Nomear o agente normalmente já basta — a descrição dele já está no contexto:

```
Use o agente Frontend Developer para refatorar este componente.
```

Quando você quiser as instruções completas do agente, leia o arquivo dele na sessão.
O índice te dá o caminho:

```
/read-only /path/to/agency-agents/engineering/engineering-frontend-developer.md
```

## Uso manual (Manual usage)

```bash
aider --read CONVENTIONS.md
```

`--read` marca o arquivo como somente leitura e permite que o aider o coloque em cache
quando o prompt caching está habilitado, então o índice não é reenviado a cada turno.

## Regerar (Regenerate)

```bash
./scripts/convert.sh --tool aider
```
