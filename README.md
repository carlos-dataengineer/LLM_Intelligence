<div align="center">

<img src="docs/assets/banner.svg" alt="LLM_Intelligence" width="100%">

<br>

![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)
![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-orange)
![Cursor](https://img.shields.io/badge/Cursor-rule-black)

</div>

Quem usa IA para programar no dia a dia conhece a cena: você pede uma correção pequena e recebe de volta um diff enorme, com classe nova, arquivo de configuração que ninguém pediu e metade dos comentários reescritos. Ou então a IA entende o pedido de um jeito, não pergunta nada, e você só percebe o mal-entendido depois de revisar tudo.

O LLM_Intelligence é a minha forma de lidar com isso. É um arquivo `CLAUDE.md` com quatro regras que mudam o jeito como o assistente trabalha. Não tem código para instalar nem dependência. É texto que a IA lê no começo de cada sessão e passa a seguir.

Uso principalmente com o Claude Code, mas também deixei uma versão para o Cursor e uma skill.

## De onde veio a ideia

O ponto de partida foi um post do Andrej Karpathy (um dos fundadores da OpenAI) reclamando justamente desses vícios. Três trechos resumem bem:

> "The models make wrong assumptions on your behalf and just run along with them without checking. They don't manage their confusion, don't seek clarifications, don't surface inconsistencies, don't present tradeoffs, don't push back when they should."

Ou seja: o modelo supõe coisas por você e segue em frente sem conferir. Não pergunta, não aponta inconsistência, não discorda quando deveria.

> "They really like to overcomplicate code and APIs, bloat abstractions, don't clean up dead code... implement a bloated construction over 1000 lines when 100 would do."

Complica o código, cria abstração demais e escreve mil linhas onde cem resolveriam.

> "They still sometimes change/remove comments and code they don't sufficiently understand as side effects, even if orthogonal to the task."

E às vezes altera ou apaga código e comentários que nem entendeu direito, em partes que não tinham nada a ver com a tarefa.

<img src="docs/assets/problemas.svg" alt="Os três vícios: supor sem perguntar, complicar o simples e mexer onde não devia" width="100%">

O Forrest Chang transformou essas observações num `CLAUDE.md` com quatro regras ([andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)). Este repositório parte do trabalho dele. Reorganizei o projeto, escrevi a documentação em português e pretendo evoluir as regras daqui para frente.

## Como funciona

Não tem mágica. O Claude Code carrega o `CLAUDE.md` da raiz do projeto no contexto de toda conversa. Como essas instruções ficam ali o tempo todo, elas pesam em cada decisão que o modelo toma, sem você precisar repetir nada a cada pedido.

```mermaid
flowchart LR
    A["CLAUDE.md<br/>(4 regras)"] -->|lido no início<br/>da sessão| B["Contexto da IA"]
    U["Seu pedido"] --> B
    B --> C{"Regras"}
    C --> D["Pergunta se houver dúvida"]
    C --> E["Faz o mínimo necessário"]
    C --> F["Mexe só no que foi pedido"]
    C --> G["Verifica com teste"]
    D & E & F & G --> H["Entrega fácil de revisar"]
```

Na prática, uma correção de bug costuma seguir este caminho:

```mermaid
sequenceDiagram
    autonumber
    participant V as Você
    participant IA as IA
    participant C as Código/Testes
    V->>IA: "Corrija o bug do e-mail vazio"
    IA-->>V: "Só rejeitar vazio ou validar o formato também?"
    V->>IA: "Só vazio"
    IA->>C: Escreve um teste que reproduz o bug
    C-->>IA: Teste falha (bug confirmado)
    IA->>C: Corrige só o trecho necessário
    C-->>IA: Teste passa
    IA-->>V: Diff pequeno e o teste como prova
```

## Por que funciona

O que mais me convenceu foi que as regras não são conselhos genéricos do tipo "escreva código limpo". Cada uma foi escrita para um erro específico que os modelos cometem.

```mermaid
flowchart LR
    P1["Supõe sem perguntar"] --> R1["1. Pensar antes de programar"]
    P2["Complica o simples"] --> R2["2. Simplicidade primeiro"]
    P3["Mexe onde não devia"] --> R3["3. Mudanças cirúrgicas"]
    P4["Diz que terminou sem conferir"] --> R4["4. Execução guiada por objetivo"]
    style R1 fill:#0e7490,color:#fff
    style R2 fill:#047857,color:#fff
    style R3 fill:#6d28d9,color:#fff
    style R4 fill:#b45309,color:#fff
```

Outra coisa que ajuda: algumas regras trazem uma pergunta que a própria IA consegue usar para se checar. "Um engenheiro sênior acharia isso complicado demais?" ou "Cada linha que mudei tem a ver com o pedido?" são muito mais fáceis de seguir do que "tome cuidado".

A quarta regra aproveita algo que o Karpathy também comentou: os modelos são muito bons em insistir até bater uma meta, desde que a meta seja clara.

> "LLMs are exceptionally good at looping until they meet specific goals... Don't tell it what to do, give it success criteria and watch it go."

Em vez de dizer "corrige isso", você (ou a própria IA) define como saber que ficou certo, normalmente um teste. Aí ela tenta, roda, vê o que falhou e ajusta até passar.

```mermaid
flowchart TD
    A["Meta clara<br/>(ex.: teste que reproduz o bug)"] --> B["Implementa"]
    B --> C{"Passou?"}
    C -->|não| D["Analisa a falha"] --> B
    C -->|sim| E["Entrega"]
```

E tem o efeito mais óbvio: com menos código e menos arquivos mexidos, sobra menos lugar para bug e a revisão vai bem mais rápido.

## As quatro regras

<img src="docs/assets/pilares.svg" alt="As quatro regras" width="100%">

O texto completo está no [`CLAUDE.md`](CLAUDE.md). Aqui vai o resumo de cada uma.

### 1. Pensar antes de programar

A IA não deve supor nada em silêncio. Se o pedido dá margem a mais de uma leitura, ela mostra as opções e pergunta. Se acha que existe um caminho mais simples, fala. Se ficou confusa, para e diz o que não entendeu, em vez de chutar.

```mermaid
flowchart TD
    A["Recebe o pedido"] --> B{"Está claro?"}
    B -->|sim| C["Diz o que está assumindo e segue"]
    B -->|não| D["Mostra as opções e pergunta"]
    C --> E{"Tem jeito mais simples?"}
    E -->|sim| F["Sugere antes de fazer"]
    E -->|não| G["Implementa"]
```

### 2. Simplicidade primeiro

Escrever só o código necessário para resolver o problema. Nada de funcionalidade extra, abstração para algo que só é usado uma vez, configuração que ninguém pediu ou tratamento de erro para cenário que não acontece. Se dá para fazer em 50 linhas, não precisa de 200.

### 3. Mudanças cirúrgicas

Mexer só no que a tarefa exige. Nada de "aproveitar" para reformatar o arquivo, reescrever comentário ou refatorar o que está funcionando. O estilo do projeto é mantido, mesmo que a IA preferisse outro. Se ela encontra código morto que não tem a ver com a tarefa, avisa, mas não apaga. A exceção são as sobras que a própria mudança criou, como um import que deixou de ser usado.

### 4. Execução guiada por objetivo

Transformar o pedido em algo que dá para verificar:

| Pedido | Como fica |
|--------|-----------|
| "Adicione validação" | Escrever testes com entradas inválidas e fazer passar |
| "Corrija o bug" | Escrever um teste que reproduz o bug e fazer passar |
| "Refatore X" | Garantir que os testes passam antes e depois |

Em tarefas maiores, a IA monta um plano curto e diz como vai conferir cada etapa:

```
1. [Etapa] → verificar: [como]
2. [Etapa] → verificar: [como]
3. [Etapa] → verificar: [como]
```

## Um exemplo

Imagine o pedido "corrija o bug do e-mail vazio no cadastro". A imagem abaixo é um exemplo ilustrativo do que costuma acontecer com e sem as regras:

<img src="docs/assets/antes-depois.svg" alt="Sem as regras: 7 arquivos e 312 linhas. Com as regras: 2 arquivos, 6 linhas e um teste" width="100%">

No [`EXAMPLES.md`](EXAMPLES.md) tem vários outros casos, com código.

## Instalação

**Como plugin do Claude Code**, para valer em todos os seus projetos:

```
/plugin marketplace add carlos-dataengineer/LLM_Intelligence
/plugin install llm-intelligence@llm-intelligence
```

**Só em um projeto**, baixando o `CLAUDE.md` para a raiz:

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/carlos-dataengineer/LLM_Intelligence/main/CLAUDE.md
```

Se o projeto já tem um `CLAUDE.md`, dá para acrescentar no final:

```bash
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/carlos-dataengineer/LLM_Intelligence/main/CLAUDE.md >> CLAUDE.md
```

Depois é só reiniciar a sessão do Claude Code.

**No Cursor**, copie o arquivo `.cursor/rules/llm-intelligence.mdc` para a pasta `.cursor/rules/` do seu projeto. Expliquei os detalhes no [`CURSOR.md`](CURSOR.md).

Para outros agentes que aceitam instruções em Markdown, normalmente basta colar o conteúdo do `CLAUDE.md` no arquivo de instruções da ferramenta.

## Adaptando para o seu projeto

As regras foram pensadas para conviver com as instruções específicas de cada projeto. Eu costumo colocar uma seção própria no mesmo arquivo, algo assim:

```markdown
## Regras do projeto

- Usar TypeScript em modo strict
- Todo endpoint da API precisa de teste
- Seguir o padrão de erros de src/utils/errors.ts
```

Vale lembrar que as regras priorizam cuidado em vez de velocidade. Para coisas triviais, como corrigir um erro de digitação, a IA deve usar o bom senso e não transformar tudo num processo.

## Como perceber se está fazendo efeito

Os sinais que eu observo são bem concretos: os diffs ficam menores e só com o que foi pedido, preciso pedir menos para refazer, e as perguntas da IA aparecem antes de ela começar a escrever código, não depois do erro.

## Estrutura

```
LLM_Intelligence/
├── CLAUDE.md                            # as regras (o arquivo principal)
├── EXAMPLES.md                          # exemplos com código
├── CURSOR.md                            # como usar no Cursor
├── skills/llm-intelligence/SKILL.md     # versão em formato de skill
├── .cursor/rules/llm-intelligence.mdc   # regra do Cursor
├── .claude-plugin/                      # arquivos do plugin do Claude Code
├── docs/assets/                         # imagens deste README
└── LICENSE
```

## Dúvidas comuns

**Deixa a IA mais lenta?**
Em tarefa pequena, a diferença é mínima. Em tarefa grande, às vezes ela faz uma pergunta a mais no começo, mas isso costuma evitar refazer tudo depois.

**Funciona com qualquer modelo?**
Como são só instruções em texto, funciona com qualquer assistente que aceite instruções de projeto. O resultado depende de quanto o modelo segue bem esse tipo de orientação.

**Por que as regras estão em inglês?**
Mantive o texto original por enquanto. Os modelos entendem igualmente bem nas duas línguas, mas a tradução está nos meus planos.

## Próximos passos

- [ ] Traduzir o `CLAUDE.md`, a skill e os exemplos
- [ ] Revisar e ampliar as regras
- [ ] Incluir exemplos voltados para engenharia de dados

## Créditos e licença

O projeto é baseado no [andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills), do Forrest Chang, que por sua vez partiu das [observações do Andrej Karpathy](https://x.com/karpathy/status/2015883857489522876). Os dois merecem o crédito pela ideia original.

Licença [MIT](LICENSE).
