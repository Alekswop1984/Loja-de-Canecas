# Canecas Shop

[![CI](https://github.com/Alekswop1984/Loja-de-Canecas/actions/workflows/ci.yml/badge.svg)](https://github.com/Alekswop1984/Loja-de-Canecas/actions/workflows/ci.yml)

E-commerce de canecas personalizadas: catálogo, carrinho de compras e finalização de pedido com baixa de estoque. Construído em **Flask + PostgreSQL**, com arquitetura em camadas, 50 testes automatizados e execução em Docker.

**Aplicação online:** https://canecas-shop.onrender.com
*(plano gratuito — o primeiro acesso pode levar cerca de 1 minuto para "acordar" o servidor)*

---

## O que o sistema faz

**Catálogo** — vitrine de produtos com imagem e preço, e página de detalhe com as variantes de cada caneca (cor, modelo) e o estoque de cada uma.

**Carrinho** — adicionar, alterar quantidade, remover e esvaziar. O carrinho vive na sessão do navegador, em cookie assinado, sem exigir cadastro. Contador de itens visível em todas as páginas.

**Checkout** — formulário de endereço com validação no servidor, gravação do pedido e baixa automática de estoque, tudo em uma única transação. Tela de confirmação protegida por sessão, acessível só por quem finalizou a compra.

## Decisões técnicas

**Arquitetura em camadas.** Cada camada só conversa com a vizinha:

```
app.py + templates/     ->  Apresentação (rotas Flask e páginas Jinja2)
services/               ->  Negócio (carrinho, preços, estoque, validações)
database/               ->  Dados (conexão e SQL parametrizado)
tests/                  ->  Testes automatizados
```

**Regras de negócio como funções puras.** As funções de `services/` recebem o carrinho atual e devolvem um **novo** carrinho, sem depender do Flask nem da sessão. Isso permite testá-las isoladamente, sem subir servidor nem banco — é o que explica os 50 testes rodarem em segundos.

**`Decimal` para dinheiro.** Valores em reais nunca passam por `float`. Todo cálculo de preço, subtotal e total usa `Decimal` com arredondamento explícito, evitando os erros clássicos de ponto flutuante em somas de centavos.

**SQL parametrizado.** Todas as consultas usam placeholders do psycopg2, nunca concatenação de strings, prevenindo injeção de SQL.

**Transação única no checkout.** A criação do pedido, a inserção dos itens e a baixa de estoque acontecem na mesma transação: se qualquer passo falhar, nada é gravado.

**Estoque validado duas vezes.** Ao adicionar no carrinho e de novo no momento do checkout, porque o estoque pode mudar entre uma coisa e outra.

## Como executar

### Opção 1 — Python local + Postgres em Docker (mais rápido)

**1.** Suba um PostgreSQL:

```bash
docker run -d --name canecas-db \
  -e POSTGRES_USER=canecas -e POSTGRES_PASSWORD=canecas -e POSTGRES_DB=canecas \
  -p 5432:5432 postgres:16
```

**2.** Crie um arquivo `.env` na raiz:

```env
DATABASE_URL=postgresql://canecas:canecas@localhost:5432/canecas
SECRET_KEY=qualquer-coisa-para-desenvolvimento
```

**3.** Instale as dependências e rode:

```bash
pip install -r requirements.txt
flask --app app run --port 5000
```

**4.** Abra http://localhost:5000 — as tabelas e alguns produtos de exemplo são criados automaticamente na primeira execução.

### Opção 2 — tudo em Docker

```bash
docker network create canecas-net

docker run -d --name canecas-db --network canecas-net \
  -e POSTGRES_USER=canecas -e POSTGRES_PASSWORD=canecas -e POSTGRES_DB=canecas \
  postgres:16

docker build -t canecas-shop .

docker run --rm --network canecas-net -p 5000:5000 \
  -e DATABASE_URL=postgresql://canecas:canecas@canecas-db:5432/canecas \
  -e SECRET_KEY=qualquer-coisa-para-desenvolvimento \
  canecas-shop
```

> Aqui o host do banco é `canecas-db`, o nome do container, e não `localhost` — os dois containers se enxergam pela rede `canecas-net`.

### Banco em nuvem

Para apontar a um PostgreSQL gerenciado (Aiven, Neon, RDS), basta trocar a `DATABASE_URL` e acrescentar `?sslmode=require` ao final.

## Testes

50 testes cobrindo regras de carrinho e pedido, rotas HTTP de carrinho e checkout, e o catálogo:

```bash
pip install pytest
python -m pytest -q
```

A cada `push`, o GitHub Actions sobe um PostgreSQL temporário e roda a suíte completa — é o badge no topo deste arquivo.

## Rotas

| Método | Rota | Ação |
|--------|------|------|
| GET | `/` | Catálogo de produtos |
| GET | `/produto/<id>` | Detalhe do produto e suas variantes |
| GET | `/carrinho` | Carrinho com subtotais e total |
| POST | `/carrinho/adicionar/<id>` | Adiciona uma variante ao carrinho |
| POST | `/carrinho/atualizar/<id>` | Altera a quantidade de um item |
| POST | `/carrinho/remover/<id>` | Remove um item |
| POST | `/carrinho/limpar` | Esvazia o carrinho |
| GET | `/checkout` | Formulário de endereço e resumo |
| POST | `/checkout` | Grava o pedido e baixa o estoque |
| GET | `/pedido/<id>/confirmacao` | Confirmação do pedido |

## Stack

**Back-end:** Python 3.12, Flask 3.0.3, Gunicorn
**Banco:** PostgreSQL, acesso via psycopg2
**Front-end:** HTML5, CSS3, templates Jinja2
**Testes:** pytest
**Infra:** Docker, GitHub Actions, Render

---

Projeto acadêmico individual, desenvolvido para a disciplina de Software Product e entregue em etapas incrementais: catálogo, carrinho e checkout.

**Autor:** Alex Wagner Olímpio Pires
