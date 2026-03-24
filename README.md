# Engenharia de Requisitos — Aula 4
## Atividades Práticas: Entrevistas e Questionários

**Disciplina:** Engenharia de Requisitos  
**Alunos:** Lucas Mendes, Karine Carlota, Ana Menezes e Ana Júlia   
**Persona utilizada:** Fernando — proprietário de estabelecimento com problemas no controle de comandas e pedidos

---

## Atividade 1 — Roteiro de Entrevista Semiestruturada

### Sobre a Persona

Fernando tem um bar/restaurante com 8 mesas e até 5 funcionários nos fins de semana. Hoje ele controla tudo com comandas em papel: o garçom anota o pedido à mão, leva até a cozinha, e no fechamento soma tudo na calculadora ou no papel. Os problemas são frequentes — pedidos perdidos, contas erradas, nenhum controle sobre o que foi vendido no dia.

---

### Dados da Entrevista

| Campo | Informação |
|---|---|
| Projeto | Sistema de Gestão de Comandas e Pedidos |
| Entrevistador | Lucas Mendes, Karine Carlota, Ana Menezes e Ana Júlia |
| Entrevistado | Fernando — Proprietário |
| Duração prevista | 60 minutos |
| Objetivo | Entender como Fernando gerencia pedidos e comandas hoje, mapear os problemas reais e identificar o que ele precisa num sistema novo |

---

### Perguntas de Contexto

| # | Pergunta | Tipo |
|---|---|---|
| 1 | Há quanto tempo você tem esse estabelecimento? | Fechada |
| 2 | Como você descreveria o funcionamento do seu negócio num dia normal — da chegada do cliente até o pagamento? | Aberta |
| 3 | Quantos funcionários trabalham com você no atendimento? | Fechada |

---

### Perguntas sobre o Processo Atual

| # | Pergunta | Tipo |
|---|---|---|
| 4 | Como funciona hoje o processo de abertura e controle de uma comanda? | Aberta |
| 5 | Você usa algum sistema ou aplicativo, ou ainda é tudo no papel? | Fechada |
| 6 | Quais são os maiores problemas que você tem com o controle de pedidos hoje? | Aberta |
| 7 | Já aconteceu de um pedido se perder ou de cobrar errado o cliente? Como isso afetou o negócio? | Aberta |
| 8 | Como você faz o fechamento da conta? Esse momento costuma gerar confusão? | Aberta |

---

### Perguntas sobre Necessidades e Expectativas

| # | Pergunta | Tipo |
|---|---|---|
| 9 | Se você pudesse mudar uma coisa no jeito que você controla os pedidos hoje, o que seria? | Aberta |
| 10 | Você consegue ver em tempo real o que cada mesa está consumindo? Isso seria útil pra você? | Fechada + Aberta |
| 11 | Quais informações você precisa ter sobre cada mesa durante o atendimento? | Aberta |
| 12 | Como você imagina um sistema que funcionasse bem pro seu negócio? | Aberta |
| 13 | O sistema precisaria funcionar no celular, tablet ou computador — ou nos três? | Fechada |

---

### Perguntas de Validação

| # | Pergunta | Tipo |
|---|---|---|
| 14 | Tem alguma situação ou problema que eu não perguntei e que você acha que eu deveria saber? | Aberta |
| 15 | Tem mais alguém aqui — garçom, caixa — com quem eu deveria conversar pra entender melhor o processo? | Aberta |

---
---

## Atividade 2 — Simulação de Entrevista (Role-Playing)

### Técnicas de sondagem utilizadas

- **Eco** — repetir o que o entrevistado disse pra estimular continuação
- **Elaboração** — pedir um exemplo concreto quando a resposta fica genérica
- **Clarificação** — esclarecer termos vagos antes de registrá-los como requisito

---

### Transcrição da Simulação

**Entrevistador:** Fernando, obrigado por me receber. Essa conversa vai me ajudar a entender como funciona o seu negócio antes de qualquer coisa. Não tem resposta certa ou errada aqui — quero só entender como as coisas funcionam de verdade. Posso anotar o que você me contar?

**Fernando:** Claro, sem problema.

---

**Entrevistador:** Vamos começar pelo começo. Há quanto tempo você tem esse estabelecimento?

**Fernando:** Uns 6 anos. Começou pequeno — eu e mais dois garçons. Hoje tem 8 mesas e nos fins de semana chega a 5 funcionários.

---

**Entrevistador:** Me conta como funciona um dia normal, desde que o cliente chega até ele pagar.

**Fernando:** É tudo no papel ainda. O garçom anota o pedido numa folhinha, leva pra cozinha, e a comanda fica com ele. Quando o cliente pede mais alguma coisa, vai anotando na mesma folha. No fechamento, o garçom some nas contas antes de passar pro caixa.

---

**Entrevistador:** *(Eco)* Você disse que o garçom "some nas contas". O que acontece nesse momento?

**Fernando:** *(risos)* Eles ficam um tempão somando na mão ou pegam a calculadora. Quando tá cheio, demora demais. O cliente espera, fica impaciente, às vezes vai embora sem consumir mais nada.

---

**Entrevistador:** Quais são os maiores problemas com esse processo hoje?

**Fernando:** São vários. Pedido que se perde — o garçom perde a folhinha ou a letra fica ilegível e a cozinha faz errado. Comanda de uma mesa vai parar na conta de outra. Às vezes o cliente fala que não pediu um item e a gente não tem como provar. E no fim do dia, eu não sei o que foi mais vendido.

---

**Entrevistador:** *(Elaboração)* Você falou que não sabe o que foi mais vendido. Isso te prejudica de alguma forma prática?

**Fernando:** Com certeza. Eu não sei se o frango saiu mais que o hambúrguer, então fico chutando na hora de comprar pra semana. Já faltou produto em dia de movimento, já sobrou coisa que acabou estragando. Perdi dinheiro por isso mais de uma vez.

---

**Entrevistador:** E cobrar errado o cliente já aconteceu?

**Fernando:** Semana passada mesmo. O garçom cobrou uma cerveja a mais. O cliente ficou furioso, tivemos que estornar. É ruim pro caixa e ainda passa uma imagem ruim do lugar.

---

**Entrevistador:** Se você pudesse mudar uma coisa no controle de pedidos hoje, o que seria?

**Fernando:** Que fosse automático. O garçom anota no celular, vai direto pra cozinha, soma tudo sozinho e no fechamento é só apertar um botão.

---

**Entrevistador:** *(Clarificação)* Quando você fala "vai direto pra cozinha" — você quer dizer que apareceria numa tela lá, sem o garçom precisar ir pessoalmente?

**Fernando:** Isso. Hoje o garçom tem que caminhar até lá pra entregar o pedido. Se tiver atendendo outra mesa, o pedido atrasa. Com uma tela na cozinha, ele anotou e já aparece lá.

---

**Entrevistador:** Você consegue acompanhar em tempo real o que cada mesa tá consumindo?

**Fernando:** Não, zero. Só sei quando o garçom me fala. Às vezes uma mesa já tá no terceiro pedido de bebida e eu nem tinha noção.

---

**Entrevistador:** Isso seria útil — ver o consumo por mesa em tempo real?

**Fernando:** Muito. Daria pra ver qual mesa tá parada, se alguém precisa de atendimento, se o movimento tá forte num setor específico.

---

**Entrevistador:** O sistema precisaria rodar no celular, tablet ou computador?

**Fernando:** Celular com certeza, os garçons ficam andando. No caixa podia ser computador ou tablet. E eu queria conseguir acompanhar pelo celular mesmo de casa.

---

**Entrevistador:** Tem alguma situação que eu não perguntei e que você acha que eu preciso saber?

**Fernando:** Sim. O controle de fiado. Alguns clientes têm conta aqui e pagam no fim do mês. Hoje eu anoto num caderno, mas já perdi o controle e fiquei no prejuízo. Queria isso no sistema também.

---

**Entrevistador:** Anotei. Tem mais alguém aqui com quem eu deveria conversar?

**Fernando:** Fala com a Joana, ela é caixa há 3 anos e é quem mais sofre no fechamento. E o Marco, garçom mais antigo — ele tem bastante opinião sobre como as coisas deveriam funcionar.

---

**Entrevistador:** Obrigado, Fernando. Vou organizar tudo que você me contou e te mando um resumo pra você confirmar se eu entendi certinho.

---
---

## Requisitos Identificados

### Funcionais (RF)

| ID | Requisito |
|---|---|
| RF01 | O sistema deve permitir que o garçom registre pedidos pelo celular |
| RF02 | Os pedidos devem ser enviados automaticamente para a cozinha ao serem registrados |
| RF03 | O sistema deve exibir o consumo de cada mesa em tempo real |
| RF04 | O sistema deve calcular o valor total da comanda automaticamente no fechamento |
| RF05 | O sistema deve controlar clientes com conta (fiado), registrando débitos e pagamentos |
| RF06 | O sistema deve gerar relatório de vendas por produto ao final do dia |

### Não-Funcionais (RNF)

| ID | Requisito |
|---|---|
| RNF01 | O sistema deve rodar em celular, tablet e computador |
| RNF02 | O proprietário deve conseguir acessar o sistema remotamente pelo celular |
| RNF03 | O fechamento de uma comanda deve ser concluído em no máximo 10 segundos |
| RNF04 | A interface deve ser simples o suficiente para uso sem treinamento técnico |

### Regras de Negócio (RN)

| ID | Regra |
|---|---|
| RN01 | Cada pedido deve estar vinculado a uma mesa específica e não pode ser transferido sem registro |
| RN02 | Itens da comanda só podem ser removidos com autorização do caixa ou gerente |
| RN03 | Clientes com conta (fiado) devem ter limite de crédito configurável pelo proprietário |

---

## Reflexão

A técnica do funil funcionou bem nessa entrevista. Começar perguntando sobre o dia a dia do negócio deixou o Fernando à vontade antes de entrar em detalhes mais específicos — e foi nessa abertura que apareceu o problema do fechamento demorado, que provavelmente não teria surgido numa pergunta direta.

A sondagem por **Eco** foi a mais útil aqui. Quando Fernando disse que o garçom "some nas contas", repetir a expressão dele fez com que ele explicasse o real impacto no atendimento, algo que a pergunta original não captaria.

O que poderia ter sido melhor: a pergunta sobre dispositivos (celular/tablet/computador) ficou tarde demais no roteiro — ela influencia como o sistema todo seria pensado e deveria aparecer antes das perguntas sobre funcionalidades. Além disso, o controle de fiado só surgiu na pergunta de validação. Uma pergunta sobre formas de pagamento e crédito no bloco de necessidades já teria capturado isso mais cedo.

---

*Referências: SOMMERVILLE, I. Engenharia de Software. 10ª ed. Pearson, 2019. / WIEGERS, K.; BEATTY, J. Software Requirements. 3rd ed. Microsoft Press, 2013.*
