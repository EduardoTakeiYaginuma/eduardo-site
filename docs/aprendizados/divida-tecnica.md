---
title: Dívida técnica não é bagunça
---

# Dívida técnica não é bagunça

<p class="lede">A pesquisa acadêmica que fiz sobre gestão de dívida técnica me deixou com uma distinção que uso toda semana: existe dívida contraída e existe dívida acumulada, e tratar as duas igual é o erro mais caro.</p>

## A metáfora é literal

Dívida técnica é um empréstimo. Você antecipa valor — entrega hoje o que
entregaria em três semanas — e paga juros depois, na forma de cada mudança
futura naquele trecho custar mais do que deveria.

A metáfora costuma ser usada como sinônimo educado de código ruim. Não é isso.
Um empréstimo tem três propriedades que bagunça não tem: foi uma **decisão**,
tem um **valor conhecido** e tem um **plano de pagamento**. Código ruim por
descuido não tem nenhuma das três. Chamar os dois de dívida técnica faz com que
ninguém consiga decidir o que atacar primeiro.

## O que separa um do outro

A pergunta que separa é simples: **alguém escreveu em algum lugar por que foi
assim?**

Quando a resposta é sim — um comentário, um ADR, uma linha no PR — você tem
dívida contraída. Ela é rastreável, o motivo pode ter expirado, e quitá-la é um
trabalho delimitado. Quando a resposta é não, você não tem dívida: tem erosão.
E erosão não se paga, se escava.

Na prática isso virou uma regra pessoal. Quando atalho um caminho, eu escrevo o
atalho junto com o código, na forma mais barata possível:

```python
# SQLite here, not Postgres: the system runs offline at the event site, on one
# machine, and a single file is the whole backup story. Revisit when more than
# one terminal needs to sell at the same time.
DATABASE_URL = "sqlite:///./data/cantina.db"
```

Custa quinze segundos. Seis meses depois é a diferença entre "por que isso está
assim?" e "a condição mudou, dá para trocar".

## Juros compostos são o argumento real

A razão pela qual dívida técnica merece gestão, e não só reclamação, é que ela
não cresce de forma linear.

Um atalho isolado custa um pouco em cada mudança daquele arquivo. O problema é
que o próximo atalho é tomado *em cima* do primeiro — e agora a área afetada é
maior, o teste é mais difícil de escrever, e a refatoração precisa desfazer
duas coisas em vez de uma. É por isso que times competentes acordam num sistema
que ninguém quis construir: nenhuma decisão individual foi absurda.

A consequência prática é que o momento de pagar é mais cedo do que a intuição
sugere. Não porque a limpeza seja virtuosa, mas porque o preço sobe sozinho
enquanto você não paga.

## O que de fato mudou na minha prática

**Dívida sem data é dívida esquecida.** Um `TODO` sem condição de disparo nunca
é cumprido. Um `TODO` com condição — "quando houver mais de um terminal" — é
acionado pela realidade, não pela culpa.

**Nem toda dívida deve ser paga.** Código em módulo estável, que ninguém toca há
um ano, tem juros próximos de zero, por mais feio que seja. Refatorar ali é
gasto sem retorno. A dívida que importa é a que fica no caminho do que você vai
construir no próximo trimestre.

**O inventário vale mais que o conserto.** Saber onde a dívida está, e por quê,
dá a um time o poder de escolher. Sem esse mapa, toda discussão de refatoração
vira preferência estética — e preferência estética perde para prazo, sempre e
com razão.
