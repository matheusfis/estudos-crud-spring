# Roteiro do hands-on: guia para o tech lead

**Hands-on do Agente de Documentação Técnica, hoje, 15/12/2026, das 15h às 16h.**

O tech lead conduz a apresentação do começo ao fim e é o foco. O Fischer entra só para complementar, nos pontos marcados com **Fischer complementa**. As falas abaixo são ideias para apoiar a condução, não um texto para ler.

## As 3 ideias que a turma deve levar

1. **Instalar é simples.** Com o ambiente que a maioria já usa, basta um comando, e o instalador cuida do resto.
2. **O agente segue boas práticas que a gente construiu.** Ele mexe só na documentação, marca o que não conseguiu confirmar no código e gera algo que o BEX consegue mostrar.
3. **A revisão é do time, e o custo é uma escolha.** Modelo frontier na primeira geração, modelo econômico para evoluir.

Cada bloco do roteiro existe para mostrar uma dessas ideias.

## Quem faz o quê

| Quem | Papel |
|---|---|
| Tech lead | Conduz tudo e compartilha a tela. É o foco da apresentação. |
| Fischer | Complementa nos pontos marcados e cobre as perguntas mais técnicas. Se o tech lead preferir só narrar, o Fischer pode operar a máquina enquanto ele fala. |
| Equipe de apoio | Ajuda quem estiver acompanhando na própria máquina, sem parar a apresentação. |

## Linha do tempo

A geração pode levar até 30 minutos. Por isso ela é disparada às 15h10, logo depois da instalação. O instalador e as boas práticas são explicados enquanto ela roda.

| Horário | O que | Quem | Apoio |
|---|---|---|---|
| 15h00 a 15h05 | Abertura | Tech lead | Slides 1 a 8, com a fala nas notas |
| 15h05 a 15h08 | O que vocês já têm instalado | Tech lead | Slide 8 e doc do kit |
| 15h08 a 15h10 | Instalar ao vivo | Tech lead | Terminal |
| 15h10 a 15h12 | Disparar a geração com o modelo econômico | Tech lead | Copilot Chat |
| 15h12 a 15h18 | Por dentro do instalador | Tech lead, Fischer complementa | Slides 6 e 14 |
| 15h18 a 15h33 | Boas práticas do agente | Tech lead, Fischer complementa | Doc frontier e slides de apoio |
| 15h33 a 15h40 | Perguntas | Tech lead | Slides de apoio |
| 15h40 a 15h52 | Revisão: econômico x frontier | Tech lead | As duas docs lado a lado |
| 15h52 a 15h57 | Publicação em DEV | Tech lead ou Fischer | BEX DEV |
| 15h57 a 16h00 | Fechamento | Tech lead | Slide 7 |

## 15h05 · O que vocês já têm instalado

**Objetivo:** em 3 minutos, todo mundo saber se está pronto. Quem estiver sem algo recebe ajuda da equipe de apoio, e a apresentação segue.

| Pré-requisito | Para quê |
|---|---|
| VS Code com Copilot Chat autenticado | É onde o agente roda |
| Acesso ao projeto e ao kit (`Bradesco-Core/brai-cmn-tech-docs-kit`) | Para instalar e gerar |
| Git Bash ou PowerShell | Para rodar `install.sh` ou `install.ps1` |
| Node.js e npx | O agente usa para converter os diagramas Mermaid em `.svg` |
| `gh auth login` feito no dia | O login do GitHub CLI vence todo dia |
| Acesso ao GitHub e ao BEX DEV | Para abrir o PR e ver a publicação |
| Copilot CLI (opcional) | Outro jeito de usar o agente. Precisa do Node.js 22 ou mais novo |

**Ideia para falar:** "A maior parte disso vocês já usam no dia a dia. O que mais costuma faltar é o Node.js e o login do `gh` do dia. Quem estiver sem algo, chama alguém do apoio."

**Mostrar:** a página de pré-requisitos da doc do kit, rapidinho.

## 15h08 · Instalar ao vivo e disparar a geração

1. Rodar `./install.sh` no Git Bash (ou `.\install.ps1` no PowerShell) dentro do clone do serviço.
2. Responder às perguntas do instalador, como onde instalar: no repositório ou no perfil do usuário.
3. Abrir o Copilot Chat, selecionar **BIA Tech - Documentação Técnica**, conferir o modelo econômico e pedir a documentação.
4. Anotar a hora e os créditos de IA antes de disparar, para a comparação no fim.

**Frase para a turma:** "Isso leva até meia hora. Enquanto roda, eu mostro o que o instalador fez e o que o agente faz por baixo."

## 15h12 · Por dentro do instalador

**Objetivo:** mostrar que a complexidade ficou dentro do instalador, e não com o time.

Ideias para falar:

- **Um comando e poucas perguntas.** Ninguém precisa saber em que pasta o VS Code ou o Copilot CLI procuram agentes e skills. O instalador sabe e copia tudo para o lugar certo.
- **Dois lugares possíveis:**
  - no repositório (`.github/agents`): o agente vale só para aquele projeto;
  - no perfil do usuário (`~/.copilot/agents`): vale para todos os projetos da máquina.
- **Vem tudo de uma vez:** o agente e as 5 skills (genérica, Java/JAX-RS, Spring Boot, Node e Mainframe). O agente usa a skill da stack do projeto e, se nenhuma combinar, a genérica.
- **Funciona do jeito que vocês já trabalham no Windows:** Git Bash ou PowerShell.
- **Dica:** instale num lugar só. Com cópias nos dois, o Copilot CLI dá preferência ao agente do perfil e pode acabar rodando uma versão antiga (slide 14).

**Fischer complementa:** por que o instalador foi feito assim e o que vem depois, como o instalador em Node e o AgentiX 2.0 (slide 7).

## 15h18 · As boas práticas do agente

**Objetivo:** este é o coração da conversa. A doc sai confiável porque o agente foi construído com regras, e a doc frontier do serviço serve de prova na tela.

Sugestão: contar em quatro temas, cada um com um exemplo na tela.

### 1. Não atrapalha a esteira

- Escreve só em `docs/` e no `mkdocs.yaml`. Assim o PR passa pelo TechDocs gate, e SAST, SCA e DAST não barram a publicação (slide 15).
- Usa sempre `mkdocs.yaml`, nunca `mkdocs.yml`, porque a esteira só aceita `.yaml`.
- O TechDocs só aparece no BEX depois que o `mkdocs.yaml` chega à main, a branch default (slide 21).
- **Mostrar:** o diff da branch frontier, só com `docs/` e o `mkdocs.yaml`.
- **Fischer complementa:** o TechDocs gate e como o MkDocs monta o site a partir dos `.md`, que aceitam Markdown e HTML juntos (slides 15 e 16).

### 2. Não inventa

- O que está na doc vem do código. O que o agente não conseguiu confirmar fica marcado.
- O kit roda uma checagem de qualidade (P10) e aponta o que faltou.
- Nada de segredo: hosts mascarados e exemplos com dados fictícios, por causa da LGPD.
- **Mostrar:** um trecho marcado como não confirmado na doc frontier.

### 3. Escreve para quem vai ler

- A Home tem um caminho para cada público (Negócio, Arquitetura, API e Sustentação) e avisa que o conteúdo foi gerado com IA (slide 11).
- Os diagramas viram `.svg`, porque o TechDocs do BEX não renderiza Mermaid. O agente faz a conversão sozinho (slide 18).
- Há uma skill por stack, para a doc falar a língua do projeto.
- **Mostrar:** a Home e um diagrama da doc frontier.

### 4. A revisão é do time, e o custo é uma escolha

- O agente gera e valida, e quem revisa e publica é a equipe (slide 10).
- Dá para usar de três jeitos: gerar do zero, melhorar uma doc que já existe ou manter a doc viva a partir de um commit (slide 17).
- Modelo frontier na primeira geração e econômico na evolução. É exatamente o teste de hoje (slide 19).
- Quanto mais contexto, melhor: logs, diagramas do Ardoq e a doc antiga (slide 20).

**Checar a geração** por volta de 15h20 e de 15h30, só para mostrar que está andando.

## 15h33 · Perguntas

Respostas curtas para as perguntas mais prováveis:

| Pergunta | Resposta curta | Slide |
|---|---|---|
| Quanto custa? | Usa os créditos de IA do Copilot de quem roda o agente. Depende do modelo, e hoje vamos ver os dois. | 12 e 19 |
| Dá para confiar no que ele gera? | Ele marca o que não confirmou e roda a checagem P10. A revisão do time continua obrigatória. | 12 |
| Funciona na minha stack? | Há skills para Java/JAX-RS, Spring Boot, Node e Mainframe. As outras stacks usam a genérica. | 6 e 12 |
| E se eu já tenho documentação? | Ele melhora a existente ou atualiza a partir de um commit. | 17 |
| Por que a aba TechDocs não aparece? | O `mkdocs.yaml` precisa estar na main. | 21 |
| Posso pedir para ele mexer no README? | Melhor não: o PR sai do TechDocs gate e pode travar na esteira. | 13 e 15 |
| Quanto tempo leva? | No serviço de hoje, uma doc nova levou até uns 30 minutos. | Nenhum |

## 15h40 · Revisão: econômico x frontier

**Como conduzir:** abrir as duas docs lado a lado, escolher 3 fatos e conferir no código ao vivo. Preencher o quadro com a turma:

| O que comparar | Econômico | Frontier |
|---|---|---|
| Tempo de geração | [min] | [min] |
| Créditos de IA consumidos | [créditos] | [créditos] |
| Seções e páginas geradas | | |
| Endpoints da API completos e corretos | | |
| Diagramas gerados e legíveis | | |
| 3 fatos conferidos no código | | |
| Itens marcados como não confirmados | | |
| Resultado da checagem de qualidade (P10) | | |

**Ideia para fechar a revisão:** "Para a primeira geração, vale o modelo frontier. Para evoluir uma doc que já existe, o econômico costuma dar conta. Nos dois casos, a revisão do time é obrigatória." Ajustar a frase ao que a comparação mostrar de fato.

## 15h52 · Publicação em DEV

Uma única publicação, só para mostrar a aba TechDocs no BEX DEV. Se demorar, mostrar a doc frontier já publicada e explicar o caminho pelo slide 21.

## 15h57 · Fechamento

- Repetir as 3 ideias, uma frase para cada.
- Próximos passos (slide 7): instalador em Node e AgentiX 2.0, ainda em discussão.
- Onde pedir ajuda: [canal do time].

## Antes das 15h

- [ ] `gh auth login` feito hoje na máquina que vai compartilhar a tela.
- [ ] Clone do serviço **[nome do serviço]** atualizado, numa branch nova a partir da main.
- [ ] Doc gerada com o **modelo frontier** desse serviço aberta numa branch ou já publicada em DEV.
- [ ] **Plano B:** uma doc gerada com o **modelo econômico** pronta numa branch separada, para o caso de a geração ao vivo não terminar a tempo.
- [ ] Modelo econômico já escolhido no seletor do Copilot Chat: **[nome do modelo]**.
- [ ] Abas abertas: doc do kit (pré-requisitos), BEX DEV, doc frontier e PowerPoint no slide 1.
- [ ] Zoom do VS Code alto (Ctrl + =) e notificações desligadas.

## Se algo der errado

| Situação | O que fazer |
|---|---|
| A geração não terminou às 15h40 | Seguir com a doc do plano B e deixar a geração rodando. Se der tempo, mostrar o resultado no fim. |
| Erro de autenticação do `gh` | Rodar `gh auth login` na hora. É o problema mais comum. |
| O agente não aparece no Copilot Chat | Recarregar o VS Code e conferir a pasta onde o instalador colocou o agente. |
| A publicação em DEV demora | Mostrar a doc frontier já publicada e explicar o caminho pelo slide 21. |
| Sobrou tempo | Slides de apoio e mais perguntas. |

## Para o Fischer conferir antes de enviar

- Nome do serviço e do modelo econômico, e o tempo e os créditos da geração frontier.
- Quais perguntas o instalador faz hoje e se atualizar o kit é rodar o instalador de novo.
- Se a instalação no repositório deixa os arquivos de `.github/` fora do commit. Se eles entrarem no PR, o PR deixa de ser só `docs/` e `mkdocs.yaml` e sai do TechDocs gate, o que vale avisar a turma.
- Se o modo doc nova (branch nova e PR em rascunho) já está no kit. Se estiver, dá para citar no tema 1 das boas práticas.
- Os slides 2 e 8 ainda falam em "comparar com a versão de produção". Se a comparação agora é com a doc frontier, ajusto os dois.
