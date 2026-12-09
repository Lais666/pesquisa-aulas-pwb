# Programação Web Back-end — Plano de 10 aulas (225h → 10 encontros)

**Público:** alunos leigos em programação (Técnico em Desenvolvimento de Sistemas).
**Ferramenta:** DEV CODE (IDE do prof. Igor — sem IA, sem copiar/colar, pergunta antes de executar).
Recursos do DEV CODE usados: Projeto Python / Projeto em branco + terminal (`pip install` liberado), **Cliente de API** (estilo Postman), **Banco de Dados** (MySQL/Postgres/Firebird), **Diagramas**, **GitHub** (push/publicar).
**Stack escolhida:** Python + Flask (sintaxe mais simples para leigos) + SQLite/MySQL.
**Regra de ouro:** uma metáfora do dia a dia por conceito (restaurante, correio, garçom), quiz a cada bloco, mão na massa no fim.

| # | Aula | Itens do plano de curso | Metáfora | Entrega prática no DEV CODE |
|---|------|------------------------|----------|-----------------------------|
| 1 | O que é Back-end? Cliente, servidor e a web | 1.1–1.3, 3.1, cap. técnica 4 | Restaurante: salão (front), cozinha (back), garçom (HTTP) | Instalar DEV CODE, criar projeto Python, primeiro `print` |
| 2 | Preparando o ambiente | 1.4 (instalação, recursos, dependências), cap. 5 | Caixa de ferramentas / receita com ingredientes | `pip install flask`, `requirements.txt`, rodar "Olá, servidor!" |
| 3 | HTTP de verdade: métodos, status e cabeçalhos | 3.2–3.6 | Correio: carta (requisição), envelope (cabeçalho), carimbo (status) | Testar APIs públicas no Cliente de API do DEV CODE |
| 4 | Programação Orientada a Objetos I | 4.1–4.4, 4.3.4–4.3.6 | Forma de bolo (classe) × bolo (objeto) | Classe `Aluno` com atributos e métodos |
| 5 | POO II: herança, interface, polimorfismo, enum | 4.5–4.8, cap. 1, 2, 3 (clean code) | Família / controle remoto universal | Classes `Pessoa → Aluno/Professor` + diagrama de classes |
| 6 | Web Services, REST e JSON | 2.1–2.4 (REST, URL, JSON, XML) | Cardápio padronizado | Primeira API Flask devolvendo JSON |
| 7 | MVC, design patterns e frameworks | 6, 7, cap. 6–8 | Restaurante organizado: cardápio, chef, garçom | Reorganizar a API em models/controllers/routes |
| 8 | Persistência: banco de dados e CRUD | 8.1–8.2, 8.7–8.8 | Arquivo de fichas da secretaria | CRUD completo com SQLite/MySQL (aba Banco de Dados) |
| 9 | Documentação, arquivos e notificações | 5 (Swagger/Postman/Insomnia), 8.3–8.6, cap. 10–11 | Manual de instruções | Upload de arquivo, relatório, docs Swagger |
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
