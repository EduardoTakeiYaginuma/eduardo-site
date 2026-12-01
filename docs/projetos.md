---
title: Projetos
---

# Projetos

<p class="lede">Oito projetos que representam o que faço. Para cada um: o problema, a decisão técnica que importou e onde está o código.</p>

## Em produção

<div class="cards" markdown>

<div markdown>
### Cantina
Sistema de cantina com saldo pré-pago para eventos — acampamentos e temporadas.
Clientes com saldo, produtos e estoque, vendas avulsas, relatórios por evento e
trilha de auditoria. São 164 endpoints sob `/api/v1`, com expiração de sessão
por ociosidade e o conceito de *evento ativo* no centro do modelo.

A documentação não está no README: está numa wiki com instalação, conceitos,
referência da API e arquitetura em páginas separadas.

<p class="stack">FastAPI · SQLAlchemy · SQLite · Python 3.11 · Docker</p>

[Backend](https://github.com/EduardoTakeiYaginuma/cantina-backend) ·
[Interface](https://github.com/EduardoTakeiYaginuma/cantina-swift-flow)
</div>

<div markdown>
### Cantina — interface
O outro lado do mesmo sistema. Barra lateral que expande no hover no desktop,
barra inferior com menu "Mais" no celular: duas navegações de verdade, não uma
só encolhida.

A decisão incomum é o endereço da API ser resolvido em tempo de execução por um
`public/config.js` gerado na subida do container — o que permite abrir o sistema
do celular, pelo IP da rede local, sem rebuild.

<p class="stack">React · TypeScript · Vite · shadcn/ui · Tailwind</p>

[Ver o repositório](https://github.com/EduardoTakeiYaginuma/cantina-swift-flow)
</div>

<div markdown>
### denós
Aplicação mobile-first que roda no navegador. O detalhe de engenharia é o modo
de demonstração: com ele ligado, campo vazio não trava o fluxo, então dá para
percorrer login → cadastro → criação em uma apresentação ao vivo — mas o que for
de fato digitado continua validado, e a validação pode ser mostrada na hora.

<p class="stack">React · TypeScript · Vite · Tailwind 4</p>

[Ver o repositório](https://github.com/EduardoTakeiYaginuma/denos)
</div>

</div>

## Engenharia e arquitetura

<div class="cards" markdown>

<div markdown>
### Plataforma em microsserviços
Auth, Account, Order, Product, Exchange e um Gateway na frente — cada serviço em
seu próprio repositório, em Spring Boot. Um exercício sério de fronteira entre
sistemas: onde cada dado mora, quem pode perguntar o quê, e o que acontece
quando um serviço não responde.

<p class="stack">Java · Spring Boot · Kafka · Docker</p>

[Ver o repositório](https://github.com/EduardoTakeiYaginuma/Platform-Project)
</div>

<div markdown>
### TMDB — busca e avaliação de filmes
Aplicação full-stack sobre a API pública do TMDB. Frontend React com Zustand
para estado e React Router; backend Flask com cache, serialização por Marshmallow
e SQLite persistido em volume Docker. Sobe inteiro com um `docker compose up`.

<p class="stack">React · TypeScript · Zustand · Flask · SQLite · Docker Compose</p>

[Case](https://github.com/EduardoTakeiYaginuma/TMDB-case) ·
[API](https://github.com/EduardoTakeiYaginuma/TMDB-api) ·
[UI](https://github.com/EduardoTakeiYaginuma/TMDB-ui)
</div>

<div markdown>
### Dashboard de custos AWS
Frontend e backend separados para visualizar gasto de nuvem. Projeto de
infraestrutura olhando para si mesma: a conta da AWS vira dado, e o dado vira
decisão de arquitetura.

<p class="stack">TypeScript · AWS</p>

[Frontend](https://github.com/EduardoTakeiYaginuma/aws-dashboard-front) ·
[Backend](https://github.com/EduardoTakeiYaginuma/aws-dashboard-backend)
</div>

</div>

## Machine learning e pesquisa

<div class="cards" markdown>

<div markdown>
### Triagem de melanoma por imagem
Classificação binária de imagens dermatoscópicas — melanoma contra
não-melanoma — partindo de uma base de 7 classes. Pré-processamento centrado na
lesão, guiado por máscaras de segmentação; augmentation offline como etapa de
exportação separada, para que o experimento com e sem augmentation seja
comparável de verdade.

Com Gabriel Fernando Missaka Mendes, na disciplina de Inteligência Artificial em
Medicina e Saúde.

<p class="stack">Python · PyTorch · scikit-learn · Jupyter</p>

[Ver o repositório](https://github.com/EduardoTakeiYaginuma/skin-cancer-images-segmentation)
</div>

<div markdown>
### Redes neurais, do perceptron ao VAE
Quatro atividades da disciplina de Redes Neurais Artificiais e Deep Learning,
publicadas como site. O perceptron é escrito à mão sobre NumPy, sem
scikit-learn. Cada relatório cita resultados gerados por script versionado —
nada de número digitado na mão no texto.

<p class="stack">PyTorch · NumPy · MkDocs Material</p>

[Site publicado](https://eduardotakeiyaginuma.github.io/neural-networks/) ·
[Repositório](https://github.com/EduardoTakeiYaginuma/neural-networks)
</div>

<div markdown>
### MLOps: modelo não é entregável
Três repositórios sobre a mesma ideia — `ml-ops`, `ml-ops-deploy` e
`ml-ops-CICD-class`. Treinar é a parte fácil; o que se entrega é o pipeline que
treina de novo, avalia e publica sem intervenção manual.

<p class="stack">Python · CI/CD · Docker</p>

[Pipeline](https://github.com/EduardoTakeiYaginuma/ml-ops) ·
[Deploy](https://github.com/EduardoTakeiYaginuma/ml-ops-deploy)
</div>

</div>

!!! note "Trabalho não público"
    Parte do que construo é de repositório privado e não aparece aqui. Se for
    relevante para uma conversa específica, peça.
