---
title: Construir um ERP do zero
---

# Construir um ERP do zero

<p class="lede">Como engenheiro de software fundador na Hunt Unique Treasures, desenhei e construí um ERP SaaS inteiro: arquitetura, modelagem de banco, backend, frontend e infraestrutura na AWS. O que a pilha completa ensina é diferente do que cada camada ensina sozinha.</p>

## O schema é a decisão que você não desfaz

Dá para trocar de framework de frontend num fim de semana. Dá para reescrever um
endpoint numa tarde. Não dá para mudar a modelagem do banco depois que existe
dado de cliente em cima dela — não sem uma migração que é, ela mesma, um
projeto com risco próprio.

Essa assimetria deveria mudar onde se gasta cuidado, e normalmente não muda. A
pressa pesa igual em toda tarefa, mas o custo de errar não é igual. Modelar
devagar e implementar rápido é quase sempre a ordem correta.

A pergunta que mais rendeu, ao modelar, não foi "quais campos essa entidade
tem?", e sim **"o que acontece com esse registro quando o mundo muda?"**. Um
produto sai de linha — ele é apagado ou marcado inativo? Se for apagado, as
vendas antigas apontam para o vazio e o relatório do ano passado muda sozinho.
No sistema de cantina que construí depois, essa lição já estava embutida:
produto tem estado ativo/inativo, e venda guarda o que foi vendido, não um
ponteiro para o que o produto é hoje.

## Multi-tenant é uma escolha de arquitetura, não um campo

A diferença entre um sistema e um SaaS é que o SaaS atende vários clientes que
não podem, em nenhuma circunstância, ver o dado um do outro.

Isso parece uma coluna `tenant_id` e um `WHERE`. Mas a coluna não é a parte
difícil: a parte difícil é que **um único `WHERE` esquecido vaza dado entre
clientes**, e esse bug não aparece em desenvolvimento, onde só existe um tenant.
A defesa precisa ser estrutural — o isolamento tem que estar numa camada que a
query individual não consiga contornar — e não depender de o programador
lembrar. Toda proteção que depende de lembrar falha na terça-feira cansada.

## Fazer tudo ensina onde as camadas mentem uma para a outra

A vantagem rara de construir a pilha inteira sozinho é que não há ninguém para
quem empurrar o problema. Quando o frontend fica lento, não existe "o backend
está devolvendo demais" como fim da conversa: você é o backend.

Foi assim que aprendi a reconhecer a classe de problema que nasce entre camadas
e não pertence a nenhuma delas. A tela pede uma lista com um dado que mora em
outra entidade; a API devolve a lista e o frontend busca o resto item a item;
ninguém errou, e mesmo assim a página faz sessenta requisições. Não é um bug do
backend nem do frontend. É um bug do contrato entre os dois — e só quem enxerga
os dois lados chama assim.

A infraestrutura fecha o ciclo. Decidir instância, banco gerenciado e
armazenamento na AWS ensina preço: cada escolha de arquitetura tem uma fatura
mensal, e descobrir isso depois de escrever o código é descobrir tarde.

## O que faria diferente

**Observabilidade antes de funcionalidade.** Log estruturado e um jeito de ver o
que o sistema está fazendo valem mais, no mês três, do que duas telas a mais.
Sistema que você não enxerga é sistema que você depura por adivinhação.

**Migração desde o primeiro dia.** Mesmo sozinho, mesmo com um ambiente só.
O momento em que o schema passa a mudar por script e não pela mão é o momento
em que o projeto deixa de ser pessoal.

**Dizer não a configuração.** Todo campo configurável é um caminho a mais a
testar e explicar. Em ERP, onde cada cliente tem uma particularidade, a pressão
por "deixa isso parametrizável" é constante — e cada cedida se paga em
complexidade para sempre.
