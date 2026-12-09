# Programação Web Back-end — Plano de 10 aulas (225h → 10 encontros)

**Público:** alunos leigos em programação (Técnico em Desenvolvimento de Sistemas).
**Ferramenta:** DEV CODE (IDE do prof. Igor — sem IA, sem copiar/colar, pergunta antes de executar).
Recursos do DEV CODE usados: Projeto Python / Projeto em branco + terminal (`pip install` liberado), **Cliente de API** (estilo Postman), **Banco de Dados** (MySQL/Postgres/Firebird), **Diagramas**, **GitHub** (push/publicar).
**Decisão (professora):** POO NÃO terá aula prática — apenas uma passada explicativa na Aula 04.
**Stack escolhida:** Python + Flask (sintaxe mais simples para leigos) + SQLite/MySQL.
**Regra de ouro:** uma metáfora do dia a dia por conceito (restaurante, correio, garçom), quiz a cada bloco, mão na massa no fim.

| # | Aula | Itens do plano de curso | Metáfora | Entrega prática no DEV CODE |
|---|------|------------------------|----------|-----------------------------|
| 1 | O que é Back-end? Cliente, servidor e a web | 1.1–1.3, 3.1, cap. técnica 4 | Restaurante: salão (front), cozinha (back), garçom (HTTP) | Instalar DEV CODE, criar projeto Python, primeiro `print` |
| 2 | Preparando o ambiente | 1.4 (instalação, recursos, dependências), cap. 5 | Caixa de ferramentas / receita com ingredientes | `pip install flask`, `requirements.txt`, rodar "Olá, servidor!" |
| 3 | HTTP de verdade: métodos, status e cabeçalhos | 3.2–3.6 | Correio: carta (requisição), envelope (cabeçalho), carimbo (status) | Testar APIs públicas no Cliente de API do DEV CODE |
| 4 | POO — passada rápida + JSON | 4 (visão geral), 5.1 diagrama de classes, 2.3 JSON | Forma de bolo (classe) × bolo (objeto) | **Só explicação**: classe, objeto, atributos, métodos, herança em 1 bloco; depois ler e escrever JSON |
| 5 | Web Services e REST | 2.1–2.2, 2.4 XML | Cardápio padronizado | Primeira API Flask devolvendo JSON (GET) |
| 6 | API completa: rotas e parâmetros | 3.3 na prática, cap. 6, 12 | Garçom que anota pedidos | GET/POST/PUT/DELETE em memória + testes no Cliente de API |
| 7 | MVC, design patterns e frameworks | 6, 7, cap. 6–8 | Restaurante organizado: cardápio, chef, garçom | Reorganizar a API em models/controllers/routes |
| 8 | Persistência: banco de dados e CRUD | 8.1–8.2, 8.7–8.8 | Arquivo de fichas da secretaria | CRUD completo com SQLite/MySQL (aba Banco de Dados) |
| 9 | Documentação, arquivos e notificações | 5.2 (Swagger/Postman/Insomnia), 8.3–8.6, cap. 10–11 | Manual de instruções | Upload de arquivo, relatório, docs Swagger |
| 10 | Projeto final e publicação | 9, cap. 12–14 | Inauguração do restaurante | API completa publicada (GitHub + Render/PythonAnywhere) |

**Socioemocionais (todas as aulas):** autogestão (checklists), pensamento analítico (quizzes), inteligência emocional (errar é parte — "erro é pista"), autonomia (desafios bônus).

## Padrão de cada aula (slide)
1. Capa animada + pergunta-gancho interativa
2. Roteiro do dia
3. Blocos de conteúdo (metáfora → conceito → exemplo) — **quiz ao fim de cada bloco**
4. Slide "impacto" a cada 4–6 slides
5. Mão na massa no DEV CODE (passo a passo)
6. Quiz final / revisão + encerramento

Specs individuais: `specs/aula-XX.md`. Pesquisas: `pesquisa-aulas-pwb/aula-XX/`.

## Revisão (pedido da prof.ª): uma aula por operação do CRUD, com banco Firebird + HTML/CSS, igual às aulas dela no Gamma

| Aula | Tema |
|---|---|
| 05 | **Read**: tabela LIVRO, fdb.connect, rota `/` com SELECT/fetchall, templates/livros.html (Jinja for), static/styles.css |
| 06 | **Create**: /novo + novo.html (form), /criar com request.form, INSERT, commit, flash, redirect, SECRET_KEY |
| 07 | **Update**: /editar/<id> GET+POST, editar.html com value preenchido, UPDATE, link Editar |
| 08 | **Delete**: /deletar/<id> POST, try/except/rollback/finally, botão Deletar no livros.html |
| 09 | **API JSON**: o mesmo CRUD com jsonify + Postman (deck antigo da aula 05 guardado em slides/aula-09-pwb) |
| 10 | **Projeto final**: MVC (config.py, main.py, view.py) e publicação |

Regras: código COMPLETO, aparecendo digitado passo a passo, com explicação fácil; nada de lista em memória para CRUD.

## Revisão 2 (API separada por operação — pedido da prof.ª)
| Aula | Tema |
|---|---|
| 09 | API: introdução (web service, REST, JSON) + GET /livros |
| 10 | API: POST /livros (request.get_json, 201/400) |
| 11 | API: PUT /livros/<id> (404) |
| 12 | API: DELETE /livros/<id> + CRUD da API completo |
| 13 | MVC + projeto final |
Cada aula: código completo digitado (main.py acumulando), comparação site × API, jogo do status, Postman simulado com a tabela LIVROS.

## Revisão 3 (MVC antes do POST — pedido da prof.ª)
| Aula | Tema |
|---|---|
| 09 | API: introdução + GET |
| 10 | MVC: config.py, main.py, models.py (só funções, sem classes/POO), view.py |
| 11 | API: POST (no view.py) |
| 12 | API: PUT (no view.py) |
| 13 | API: DELETE + CRUD da API + projeto final + publicar no GitHub |
