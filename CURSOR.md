# Usando no Cursor

O repositório já vem com uma regra de projeto do Cursor, então as mesmas diretrizes valem quando você abre a pasta nele.

## Neste repositório

Basta abrir a pasta no Cursor. A regra fica em [`.cursor/rules/llm-intelligence.mdc`](.cursor/rules/llm-intelligence.mdc) com `alwaysApply: true`, então não precisa configurar nada. Se quiser conferir, ela aparece em **Settings → Rules** com o nome `llm-intelligence`.

## Em outro projeto

Copie o arquivo `.cursor/rules/llm-intelligence.mdc` para a pasta `.cursor/rules/` do projeto (crie as pastas se não existirem). Se o projeto já tiver regras próprias, pode manter as duas ou juntar num arquivo só.

Se a ferramenta que você usa só lê um arquivo de instruções na raiz, copie o [`CLAUDE.md`](CLAUDE.md).

Também dá para usar como skill pessoal: o conteúdo está em [`skills/llm-intelligence/SKILL.md`](skills/llm-intelligence/SKILL.md). Copie ou crie um link dele na pasta onde você guarda suas skills.

## Diferença entre Claude Code e Cursor

O Claude Code usa o plugin ou o `CLAUDE.md`. O Cursor não lê nenhum dos dois por padrão, por isso a regra em `.cursor/rules/` existe separada.

## Se for alterar as regras

Mantenha os três arquivos iguais: [`CLAUDE.md`](CLAUDE.md), [`.cursor/rules/llm-intelligence.mdc`](.cursor/rules/llm-intelligence.mdc) e [`skills/llm-intelligence/SKILL.md`](skills/llm-intelligence/SKILL.md).
