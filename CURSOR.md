# Usando o LLM_Intelligence no Cursor

O projeto traz uma **regra de projeto do Cursor** para que as diretrizes valham automaticamente.

## Neste repositório

1. Abra a pasta no Cursor.
2. A regra [`.cursor/rules/llm-intelligence.mdc`](.cursor/rules/llm-intelligence.mdc) já vem com `alwaysApply: true`, sem instalação extra.
3. Confira em **Settings → Rules**: `llm-intelligence` deve aparecer na lista.

## Em outro projeto

- **Cursor:** copie `.cursor/rules/llm-intelligence.mdc` para a pasta `.cursor/rules/` do outro projeto.
- **Outras ferramentas:** copie o [`CLAUDE.md`](CLAUDE.md) para a raiz do projeto (ou junte com as instruções que já existem).
- **Skill pessoal:** use [`skills/llm-intelligence/SKILL.md`](skills/llm-intelligence/SKILL.md).

## Para quem contribui

Ao mudar as regras, mantenha sincronizados o [`CLAUDE.md`](CLAUDE.md), o [`.cursor/rules/llm-intelligence.mdc`](.cursor/rules/llm-intelligence.mdc) e o [`skills/llm-intelligence/SKILL.md`](skills/llm-intelligence/SKILL.md).
