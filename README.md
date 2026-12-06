<div align="center">

<img src="docs/assets/banner.svg" alt="LLM_Intelligence: 4 regras que fazem a IA programar como um engenheiro sênior" width="100%">

<br>

![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)
![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-orange)
![Cursor](https://img.shields.io/badge/Cursor-rule-black)
![Idioma](https://img.shields.io/badge/docs-portugu%C3%AAs-green)
![Status](https://img.shields.io/badge/status-em%20evolu%C3%A7%C3%A3o-yellow)

**Mais critério, menos retrabalho.**<br>
Um único arquivo de instruções que muda o *comportamento* do seu assistente de IA ao programar.

[O que é](#-o-que-é) · [O problema](#-o-problema) · [Como funciona](#%EF%B8%8F-como-funciona) · [A inteligência por trás](#-a-inteligência-por-trás) · [As 4 regras](#-as-4-regras-em-detalhe) · [Instalação](#-instalação) · [FAQ](#-perguntas-frequentes)

</div>

---

## 📌 O que é

O **LLM_Intelligence** é um conjunto de **4 regras de comportamento** para assistentes de IA que escrevem código, como **Claude Code**, **Cursor** e outros agentes que aceitam instruções em Markdown.

Ele **não é** um programa, biblioteca ou extensão com código. É um arquivo de texto (`CLAUDE.md`) que a IA lê no início de cada sessão e passa a seguir como uma "política de trabalho". O resultado é uma IA que:

- ✅ **pergunta** quando o pedido é ambíguo, em vez de adivinhar;
- ✅ entrega a **solução mais simples** que resolve o problema;
- ✅ mexe **só no que foi pedido**, sem "melhorias" paralelas;
- ✅ trabalha com **metas verificáveis** (testes) e confere o próprio resultado.

> 💡 **Em uma frase:** é o "manual de conduta" que transforma um assistente apressado em um engenheiro sênior cuidadoso.

---

## 🎯 O problema

<img src="docs/assets/problemas.svg" alt="Os 3 vícios de uma IA programando sem regras" width="100%">

Modelos de linguagem (LLMs) são ótimos para gerar código, mas têm vícios conhecidos. Andrej Karpathy, cofundador da OpenAI e ex-diretor de IA da Tesla, resumiu assim:

> *"The models make wrong assumptions on your behalf and just run along with them without checking. They don't manage their confusion, don't seek clarifications, don't surface inconsistencies, don't present tradeoffs, don't push back when they should."*
>
> 🇧🇷 *Os modelos fazem suposições erradas por você e seguem com elas sem checar. Não lidam com a própria confusão, não pedem esclarecimentos, não apontam inconsistências, não apresentam alternativas e não discordam quando deveriam.*

> *"They really like to overcomplicate code and APIs, bloat abstractions, don't clean up dead code... implement a bloated construction over 1000 lines when 100 would do."*
>
> 🇧🇷 *Eles adoram complicar código e APIs, inchar abstrações, não limpam código morto... constroem algo de 1000 linhas quando 100 bastariam.*

> *"They still sometimes change/remove comments and code they don't sufficiently understand as side effects, even if orthogonal to the task."*
>
> 🇧🇷 *Às vezes ainda alteram ou removem comentários e código que não entendem direito, como efeito colateral, mesmo sem relação com a tarefa.*

**O custo disso no dia a dia:**

| Vício | Consequência real |
|-------|-------------------|
| Supor sem perguntar | Você descobre o mal-entendido só depois de revisar tudo e pede para refazer |
| Complicar o simples | Código difícil de ler, manter e testar; mais lugares para bugs |
| Mexer onde não devia | Diffs enormes, revisão lenta, regressões em partes que "não foram tocadas" |
| Metas vagas | A IA declara "pronto" sem ter verificado nada |

---

## ⚙️ Como funciona

O mecanismo é simples: ferramentas como o Claude Code carregam automaticamente o arquivo `CLAUDE.md` da raiz do projeto **no contexto de toda conversa**. Tudo que a IA faz passa a ser "filtrado" pelas 4 regras.

```mermaid
flowchart LR
    A["📄 CLAUDE.md<br/>(4 regras)"] -->|carregado no início<br/>de cada sessão| B["🧠 Contexto da IA"]
    U["👤 Seu pedido"] --> B
    B --> C{"Filtro das<br/>4 regras"}
    C --> D["❓ Pergunta, se houver dúvida"]
    C --> E["✂️ Solução mínima"]
    C --> F["🎯 Mudança cirúrgica"]
    C --> G["🧪 Verificação por teste"]
    D & E & F & G --> H["✅ Entrega revisável"]
```

### O ciclo de trabalho de uma tarefa

```mermaid
sequenceDiagram
    autonumber
    participant V as 👤 Você
    participant IA as 🤖 IA + LLM_Intelligence
    participant C as 💻 Código / Testes
    V->>IA: "Corrija o bug do e-mail vazio"
    IA->>IA: Regra 1: o pedido é ambíguo?
    IA-->>V: "Só rejeitar vazio ou validar formato também?"
    V->>IA: "Só vazio"
    IA->>IA: Regra 4: define a meta verificável
    IA->>C: Escreve teste que reproduz o bug
    C-->>IA: ❌ Teste falha (bug confirmado)
    IA->>C: Regras 2 e 3: correção mínima, só no ponto certo
    C-->>IA: ✅ Teste passa
    IA-->>V: Diff pequeno + evidência de que funciona
```

---

## 🧠 A inteligência por trás

Por que um arquivo de texto muda tanto o resultado? Cinco motivos:

### 1. LLMs seguem instruções de contexto com muita força
Um modelo de linguagem decide cada passo com base em tudo que está no seu contexto. Instruções que ficam **sempre presentes**, como as do `CLAUDE.md`, funcionam como uma "personalidade de trabalho" que pesa em todas as decisões. Não é preciso repetir as regras a cada pedido.

### 2. Cada regra ataca um vício específico e conhecido
As regras não são conselhos genéricos do tipo "escreva código bom". Cada uma foi pensada para um padrão de erro observado na prática:

```mermaid
flowchart LR
    P1["🤔 Supõe sem perguntar"] --> R1["1 · Pensar antes de programar"]
    P2["🏗️ Complica o simples"] --> R2["2 · Simplicidade primeiro"]
    P3["🧨 Mexe onde não devia"] --> R3["3 · Mudanças cirúrgicas"]
    P4["🌫️ Metas vagas, 'pronto' sem verificar"] --> R4["4 · Execução guiada por objetivo"]
    style R1 fill:#0e7490,color:#fff
    style R2 fill:#047857,color:#fff
    style R3 fill:#6d28d9,color:#fff
    style R4 fill:#b45309,color:#fff
```

### 3. Regras com "testes" embutidos
Cada regra traz uma **pergunta de autoverificação** que a IA consegue aplicar sozinha:
- *"Um engenheiro sênior diria que isso está complicado demais?"*
- *"Cada linha alterada tem relação direta com o pedido?"*

Critérios concretos assim são muito mais fáceis de seguir do que "seja cuidadoso".

### 4. Aproveita o ponto mais forte dos LLMs: iterar até atingir uma meta
Karpathy observou:

> *"LLMs are exceptionally good at looping until they meet specific goals... Don't tell it what to do, give it success criteria and watch it go."*
>
> 🇧🇷 *LLMs são excepcionalmente bons em repetir até atingir metas específicas... Não diga o que fazer: dê critérios de sucesso e deixe-o trabalhar.*

A Regra 4 transforma pedidos imperativos ("faça X") em **metas verificáveis** ("este teste deve passar"). A IA ganha um sinal objetivo de "pronto" e pode corrigir os próprios erros sem a sua intervenção:

```mermaid
flowchart TD
    A["🎯 Meta verificável<br/>ex.: teste que reproduz o bug"] --> B["✍️ Implementa"]
    B --> C{"🧪 Verificação<br/>passou?"}
    C -->|não| D["🔍 Analisa a falha"] --> B
    C -->|sim| E["✅ Entrega com evidência"]
```

### 5. Menos código = menos bugs = revisão mais rápida
Simplicidade e mudanças cirúrgicas reduzem o tamanho do diff. Diffs pequenos são revisados em minutos, têm menos superfície para erros e são fáceis de desfazer.

---

## 🏛️ As 4 regras em detalhe

<img src="docs/assets/pilares.svg" alt="Os 4 pilares do LLM_Intelligence" width="100%">

### 1️⃣ Pensar antes de programar
> **Não suponha. Não esconda a confusão. Mostre as alternativas.**

Antes de implementar, a IA deve:
- deixar as **suposições explícitas** e perguntar quando houver dúvida;
- **apresentar as interpretações** quando o pedido for ambíguo, em vez de escolher uma em silêncio;
- **discordar quando fizer sentido**: se existe um caminho mais simples, dizer;
- **parar quando estiver confusa** e dizer exatamente o que não ficou claro.

```mermaid
flowchart TD
    A["Recebe o pedido"] --> B{"Está claro e<br/>tem uma só leitura?"}
    B -->|sim| C["Declara as suposições<br/>e segue"]
    B -->|não| D["Lista as interpretações<br/>e pergunta"]
    C --> E{"Existe caminho<br/>mais simples?"}
    E -->|sim| F["Sugere antes de fazer"]
    E -->|não| G["Implementa"]
```

### 2️⃣ Simplicidade primeiro
> **O mínimo de código que resolve o problema. Nada especulativo.**

- Nenhuma funcionalidade além do que foi pedido.
- Nenhuma abstração para código usado uma vez só.
- Nenhuma "flexibilidade" ou "configurabilidade" não solicitada.
- Nenhum tratamento de erro para cenários impossíveis.
- Se 200 linhas podem ser 50, reescrever.

**🧪 Teste:** *um engenheiro sênior diria que isso está complicado demais?* Se sim, simplificar.

### 3️⃣ Mudanças cirúrgicas
> **Mexa só no necessário. Limpe só a sua própria bagunça.**

Ao editar código existente:
- não "melhorar" código, comentários ou formatação ao redor;
- não refatorar o que não está quebrado;
- seguir o estilo existente, mesmo que preferisse outro;
- código morto que não é seu: **apontar**, não apagar.

Quando a própria mudança deixa sobras (imports, variáveis, funções sem uso), aí sim remover.

**🧪 Teste:** *cada linha alterada tem relação direta com o pedido?*

### 4️⃣ Execução guiada por objetivo
> **Defina critérios de sucesso. Repita até verificar.**

| Em vez de... | Transforme em... |
|--------------|------------------|
| "Adicione validação" | "Escreva testes para entradas inválidas e faça-os passar" |
| "Corrija o bug" | "Escreva um teste que reproduz o bug e faça-o passar" |
| "Refatore X" | "Garanta que os testes passam antes e depois" |

Em tarefas com várias etapas, a IA apresenta um plano curto com verificação em cada passo:

```
1. [Etapa] → verificar: [checagem]
2. [Etapa] → verificar: [checagem]
3. [Etapa] → verificar: [checagem]
```

---

## 🔬 Antes e depois

<img src="docs/assets/antes-depois.svg" alt="Comparação: IA sem regras gera 7 arquivos e 312 linhas; com LLM_Intelligence, 2 arquivos e 6 linhas com teste" width="100%">

Mais exemplos completos, com código, estão em **[EXAMPLES.md](EXAMPLES.md)**.

---

## 🚀 Instalação

### Opção A: plugin do Claude Code (vale para todos os seus projetos)
Dentro do Claude Code:
```
/plugin marketplace add carlos-dataengineer/LLM_Intelligence
/plugin install llm-intelligence@llm-intelligence
```

### Opção B: `CLAUDE.md` em um projeto específico
Projeto novo:
```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/carlos-dataengineer/LLM_Intelligence/main/CLAUDE.md
```
Projeto que já tem um `CLAUDE.md` (acrescenta ao final):
```bash
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/carlos-dataengineer/LLM_Intelligence/main/CLAUDE.md >> CLAUDE.md
```
Depois, **reinicie a sessão** do Claude Code para as regras serem carregadas.

### Opção C: Cursor
Copie `.cursor/rules/llm-intelligence.mdc` para a pasta `.cursor/rules/` do seu projeto. Detalhes em **[CURSOR.md](CURSOR.md)**.

### Compatibilidade

| Ferramenta | Como usar | Arquivo |
|------------|-----------|---------|
| Claude Code | Plugin ou arquivo na raiz | `.claude-plugin/` ou `CLAUDE.md` |
| Cursor | Regra de projeto | `.cursor/rules/llm-intelligence.mdc` |
| Skills (Claude) | Skill reutilizável | `skills/llm-intelligence/SKILL.md` |
| Outros agentes | Arquivo de instruções do agente | conteúdo do `CLAUDE.md` |

---

## 🛠️ Personalização

As regras foram feitas para **somar** com as instruções do seu projeto. Acrescente uma seção própria no `CLAUDE.md`:

```markdown
## Regras do projeto

- Usar TypeScript em modo strict
- Todo endpoint da API precisa de teste
- Seguir o padrão de erros de `src/utils/errors.ts`
```

> ⚖️ **Equilíbrio:** as regras priorizam **cuidado em vez de velocidade**. Em tarefas triviais (corrigir um erro de digitação, uma linha óbvia), a IA deve usar o bom senso: nem toda mudança precisa de todo o rigor.

---

## 📈 Como saber se está funcionando

| Sinal | Sem regras | Com LLM_Intelligence |
|-------|-----------|----------------------|
| Tamanho dos diffs | Grandes, com mudanças paralelas | Só o que foi pedido |
| Reescritas | Frequentes, por excesso de complexidade | Raras: simples desde o início |
| Perguntas da IA | Depois do erro | **Antes** de implementar |
| "Pronto" | Sem verificação | Com teste ou checagem como evidência |

---

## 📂 Estrutura do repositório

```
LLM_Intelligence/
├── CLAUDE.md                            # ⭐ as 4 regras (arquivo principal)
├── EXAMPLES.md                          # exemplos de antes/depois com código
├── CURSOR.md                            # guia de uso no Cursor
├── skills/llm-intelligence/SKILL.md     # versão skill
├── .cursor/rules/llm-intelligence.mdc   # regra do Cursor
├── .claude-plugin/                      # manifestos do plugin do Claude Code
│   ├── plugin.json
│   └── marketplace.json
├── docs/assets/                         # ilustrações deste README
└── LICENSE
```

---

## ❓ Perguntas frequentes

<details>
<summary><b>Isso deixa a IA mais lenta?</b></summary>

Em tarefas pequenas, quase nada. Em tarefas grandes, pode haver uma pergunta a mais no começo, mas isso evita refazer o trabalho inteiro por um mal-entendido. No total, costuma economizar tempo.
</details>

<details>
<summary><b>Funciona com qualquer modelo?</b></summary>

As regras são texto comum, então funcionam com qualquer assistente que aceite instruções de projeto. O efeito é maior em modelos que seguem bem instruções longas, como os do Claude.
</details>

<details>
<summary><b>Por que as regras estão em inglês?</b></summary>

O conteúdo original foi mantido em inglês nesta versão. Os modelos entendem as duas línguas igualmente bem. A tradução completa está no roadmap.
</details>

<details>
<summary><b>Posso misturar com as regras do meu projeto?</b></summary>

Sim, e é o recomendado. Veja a seção [Personalização](#%EF%B8%8F-personalização).
</details>

---

## 🗺️ Roadmap

- [x] Nova identidade e documentação em português
- [x] Ilustrações e diagramas do funcionamento
- [ ] Tradução do `CLAUDE.md`, da skill e dos exemplos para português
- [ ] Remodelagem e expansão das regras
- [ ] Exemplos específicos para engenharia de dados

---

## 🙏 Créditos

Baseado no projeto [andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills), de **Forrest Chang**, que reuniu as [observações de Andrej Karpathy](https://x.com/karpathy/status/2015883857489522876) sobre os erros comuns de IAs ao programar. Distribuído sob a licença MIT.

## 📄 Licença

[MIT](LICENSE) © Carlos Pereira
