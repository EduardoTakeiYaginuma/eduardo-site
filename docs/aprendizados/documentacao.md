---
title: Documentação como produto
---

# Documentação como produto

<p class="lede">Em algum momento meus projetos pararam de ter README e passaram a ter documentação. A mudança não foi de volume — foi de estrutura, e ela muda o que o projeto é capaz de ser.</p>

## README não escala, e o sintoma é visível

Um README começa como instrução de instalação. Depois ganha a lista de
variáveis de ambiente. Depois a explicação dos conceitos. Depois a referência
dos endpoints. Em certo ponto ele vira um documento que ninguém lê inteiro e no
qual ninguém acha nada — porque não foi escrito para ser achado, foi escrito
para ser acrescentado.

O sintoma é a pessoa que pergunta no chat algo que está documentado. Quase
sempre não é desatenção: é que a informação existe num parágrafo no meio de um
arquivo de seiscentas linhas.

No backend da cantina a solução foi separar por **pergunta**, não por assunto:

- *Como rodo isso?* → instalação e execução
- *O que significa "evento ativo"?* → autenticação e conceitos
- *Qual é a rota de X?* → referência da API, com os 164 endpoints
- *Por que é assim?* → arquitetura

O README virou o que deveria ter sido desde o começo: uma página de índice que
cabe numa tela.

## O leitor não é você daqui a uma semana

A tentação é escrever documentação para si mesmo, no estado em que você está:
com todo o contexto carregado. O resultado é um texto que só funciona para quem
não precisa dele.

Duas correções baratas resolvem a maior parte disso. A primeira é escrever o
**porquê** junto do **como** — o comando sem o motivo é obedecido sem ser
entendido, e no primeiro desvio a pessoa trava. A segunda é documentar o
comportamento surpreendente de forma explícita, inclusive quando é feio:

> O endereço da API é definido em tempo de execução por `public/config.js`.
> Como esse arquivo sempre define o endereço, a variável `VITE_API_BASE_URL`
> do `.env` na prática não tem efeito.

Essa segunda frase é um desconforto admitido. Ela existe porque alguém —
provavelmente eu — vai editar o `.env`, não ver efeito nenhum e perder quarenta
minutos. Documentação honesta sobre o que não funciona vale mais que
documentação elegante sobre o que funciona.

## A documentação pode impor estrutura ao código

O caso que mais me surpreendeu foi o site de redes neurais. A disciplina tinha
quatro atividades, e o site precisava de uma seção por atividade. A solução foi
fazer do nome da pasta um **contrato**: cada atividade tem um slug — `data`,
`perceptron`, `mlp`, `vae` — e esse mesmo slug aparece nas quatro camadas do
repositório: no relatório, no código executável, no notebook e nos resultados.

O efeito colateral foi o interessante. Como a estrutura do site exigia essa
consistência, o código também ficou consistente — não por disciplina, mas
porque o inconsistente simplesmente não era publicável. A regra para adicionar
a próxima atividade virou uma frase: crie a pasta com o slug nos quatro lugares.

Daí a conclusão que dá título ao texto. Documentação tratada como produto —
com público definido, estrutura pensada e manutenção prevista — não é um custo
que se paga depois da entrega. Ela empurra o projeto para uma forma melhor
enquanto ele ainda está sendo construído.

## As três regras que sobraram

**Documente a decisão, não só o estado.** "Usamos SQLite" envelhece mal.
"Usamos SQLite porque roda offline no local do evento" continua útil — e diz
quando deixar de ser verdade.

**Um lugar por pergunta.** Se a mesma informação está em dois arquivos, uma das
cópias já está errada e você ainda não sabe qual.

**Se não dá para rodar a partir do documento, o documento está incompleto.**
O teste é literal: pegue uma máquina limpa e siga o texto. O primeiro ponto em
que você precisar adivinhar é o ponto que falta escrever.
