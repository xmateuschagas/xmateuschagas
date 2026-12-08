# Mateus Chagas

**Engenheiro de Software · CREA-RJ ativo · Fundador da [MicrotecON](https://www.microtecon.com.br) · AWS Certified Cloud Practitioner**

Trabalhei por mais de dez anos com infraestrutura de TI, redes e gestão de projetos. Hoje desenvolvo sistemas de autoatendimento e integro pagamentos, equipamentos e serviços de software.

## Escolha uma missão

| Situação | Projeto | Estado |
| --- | --- | --- |
| **01** A confirmação do pagamento chegou duas vezes | [PeguePagON](#peguepagon) | Em produção |
| **02** Uma loja inteira parou de vender | [InboxON](#inboxon) | Demonstração |
| **03** O morador tem um problema na rua e precisa saber se foi atendido | [Fala Aí](#fala-aí) | Protótipo em equipe |

### PeguePagON

**O desafio.** A confirmação do pagamento chegou duas vezes. Quantas vendas devem ser registradas?

<details>
<summary>Ver a decisão de engenharia</summary>

Uma só. O sistema descarta eventos de pagamento repetidos. A confirmação do provedor é obrigatória para liberar a compra. A venda fica registrada primeiro no terminal, e a sincronização com o painel pode esperar a conexão voltar.

</details>

Integrei balança, impressora térmica, pagamentos e painel de gestão. O [repositório público do PeguePagON](https://github.com/xmateuschagas/peguepagon-showcase) mostra a arquitetura e o fluxo de venda. O código do produto é privado.

### InboxON

**O desafio.** “O sistema caiu” e “Todos os caixas estão fora do ar” podem descrever a mesma urgência. Como saber se as duas mensagens vão para a fila certa?

<details>
<summary>Ver o que o teste revelou</summary>

Em um ensaio local com 30 mensagens fictícias, as duas frases completas sobre vendas paradas caíram em filas diferentes. “O sistema caiu e a loja não consegue vender” foi para a fila prioritária. “Todos os caixas estão fora do ar e ninguém consegue vender” foi para triagem. As regras da demonstração reconheceram 5 de 10 casos que eu esperava ver na fila prioritária. Foi um teste do modo de demonstração por regras. A próxima comparação usaria chamados anonimizados e rotulados pela equipe de suporte.

</details>

Na [demonstração do InboxON](https://github.com/xmateuschagas/InboxON), uma API em Python valida a mensagem. Quando habilitado, um modelo local sugere a classificação. O n8n aplica as regras de encaminhamento, e a mensagem segue para revisão manual se o modelo devolver uma classificação inválida. [Veja os testes do fluxo](https://github.com/xmateuschagas/InboxON/blob/main/tests/smoke_n8n.py).

### Fala Aí

**O desafio.** Quem recebe o relato se o morador desconhece o órgão que atende aquela rua?

<details>
<summary>Acompanhar o caminho do chamado</summary>

O morador registra o problema e recebe um protocolo. O relato passa pela triagem e chega ao painel do gestor, que pode acompanhar o atendimento.

</details>

Desenvolvemos o [protótipo do Fala Aí](https://github.com/xmateuschagas/FalaAi) em equipe. [Veja um chamado do início ao fim em 54 segundos.](https://github.com/xmateuschagas/FalaAi/blob/main/apresentacao/fala-ai-demo.mp4)

<details>
<summary>Outros projetos e estudos</summary>

- [APINodeMongo](https://github.com/xmateuschagas/APINodeMongo) · API com autenticação e isolamento de dados por usuário
- [FullStP1](https://github.com/xmateuschagas/FullStP1) · Chat em tempo real com WebSocket
- [TechMarica](https://github.com/xmateuschagas/TechMarica-Banco-de-Dados) · Modelagem e consultas em MySQL
- [Clima](https://github.com/xmateuschagas/clima) · Aplicativo em React Native e TypeScript

</details>

## Como posso ajudar

Desenvolvo APIs e automatizo rotinas de atendimento e operação. Trabalho com Python, TypeScript, Node.js, React, SQL, Docker e n8n.

Estou disponível para projetos de integração e oportunidades em engenharia de software, inclusive presenciais na região do Rio de Janeiro.

[LinkedIn](https://www.linkedin.com/in/mateusbchagas) · [E-mail](mailto:mateuschagas@id.uff.br)
