---
title: Projetos
---

# Projetos

<p class="lede">O trabalho profissional primeiro, depois a engenharia e a pesquisa que deixaram código aberto. Para cada um: o problema, a decisão que importou e onde está o código, quando é público.</p>

## Trabalho profissional

<div class="cards" markdown>

<div markdown>
### ERP SaaS — Hunt Unique Treasures
Engenheiro de software fundador. Desenhei e construí o produto do zero:
arquitetura do sistema, modelagem do banco, backend, frontend e infraestrutura
na AWS — a pilha inteira, sem ninguém para quem passar o problema.

As decisões que sustentaram o resto vieram cedo: isolamento entre clientes
tratado como camada de arquitetura e não como coluna no `WHERE`, e entidades
modeladas para o que acontece quando o mundo muda — produto sai de linha,
preço muda, venda antiga não pode se reescrever sozinha.

<p class="stack">Arquitetura · Modelagem de dados · Backend · Frontend · AWS</p>

Código fechado.
</div>

<div markdown>
### Camada
Posição atual. Engenharia de backend e plataforma: serviços em Python,
integrações entre sistemas, dado operacional e a infraestrutura que mantém
tudo de pé.

É onde a parte menos visível do ofício pesa mais — contratos entre serviços,
o que acontece quando uma integração externa falha no meio do caminho, e o
custo real de cada escolha de arquitetura.

<p class="stack">Python · PostgreSQL · AWS · Kubernetes</p>

Código fechado.
</div>

</div>

## Engenharia e pesquisa

<div class="cards" markdown>

<div markdown>
### Plataforma em microsserviços
Auth, Account, Order, Product, Exchange e um Gateway na frente — cada serviço
em seu próprio repositório, em Spring Boot. Um exercício sério de fronteira
entre sistemas: onde cada dado mora, quem pode perguntar o quê, e o que
acontece quando um serviço não responde.

<p class="stack">Java · Spring Boot · Kafka · Docker</p>

[Ver o repositório](https://github.com/EduardoTakeiYaginuma/Platform-Project)
</div>

<div markdown>
### Triagem de melanoma por imagem
Classificação binária de imagens dermatoscópicas — melanoma contra
não-melanoma — partindo de uma base de 7 classes. Pré-processamento centrado
na lesão, guiado por máscaras de segmentação; augmentation offline como etapa
de exportação separada, para que o experimento com e sem augmentation seja
comparável de verdade.

Com Gabriel Fernando Missaka Mendes, na disciplina de Inteligência Artificial
em Medicina e Saúde.

<p class="stack">Python · PyTorch · scikit-learn · Jupyter</p>

[Ver o repositório](https://github.com/EduardoTakeiYaginuma/skin-cancer-images-segmentation)
</div>

<div markdown>
### Redes neurais, do perceptron ao VAE
Quatro atividades da disciplina de Redes Neurais Artificiais e Deep Learning,
publicadas como site. O perceptron é escrito à mão sobre NumPy, sem
scikit-learn. Cada relatório cita resultados gerados por script versionado —
nenhum número é digitado à mão no texto.

<p class="stack">PyTorch · NumPy · MkDocs Material</p>

[Site publicado](https://eduardotakeiyaginuma.github.io/neural-networks/) ·
[Repositório](https://github.com/EduardoTakeiYaginuma/neural-networks)
</div>

<div markdown>
### MLOps: o modelo não é o entregável
Treinar é a parte fácil; o que se entrega é o pipeline que treina de novo,
avalia e publica sem intervenção manual. Três repositórios sobre essa mesma
ideia, do pipeline ao deploy.

<p class="stack">Python · CI/CD · Docker</p>

[Pipeline](https://github.com/EduardoTakeiYaginuma/ml-ops) ·
[Deploy](https://github.com/EduardoTakeiYaginuma/ml-ops-deploy)
</div>

</div>

## Fora do eixo

<div class="cards" markdown>

<div markdown>
### Cantina
Sistema de cantina com saldo pré-pago para eventos — acampamentos e
temporadas. Clientes com saldo, produtos e estoque, vendas avulsas, relatórios
por evento e trilha de auditoria: 164 endpoints, com o conceito de *evento
ativo* no centro do modelo.

Entrou aqui menos pela complexidade e mais pela documentação: instalação,
conceitos, referência da API e arquitetura em páginas separadas, não num
README que cresce para sempre.

<p class="stack">FastAPI · SQLAlchemy · SQLite · React · TypeScript</p>

[Backend](https://github.com/EduardoTakeiYaginuma/cantina-backend) ·
[Interface](https://github.com/EduardoTakeiYaginuma/cantina-swift-flow)
</div>

</div>
