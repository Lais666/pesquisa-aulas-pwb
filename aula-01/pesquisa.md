# Pesquisa Didática — Aula 1: Introdução à Programação Web Back-end

> **Público-alvo:** Alunos iniciantes e leigos em programação (sem conhecimento prévio técnico).  
> **Objetivo do material:** Servir de base didática completa, clara e confiável para a Aula 1 de Programação Web Back-end, reunindo conceitos fundamentais, história da Web, analogias do cotidiano, dados atuais com fontes e um quiz de fixação com 15 questões comentadas.

---

## Sumário

1. [O que é Back-end x Front-end](#1-o-que-é-back-end-x-front-end)
2. [Cliente e Servidor, Requisição e Resposta](#2-cliente-e-servidor-requisição-e-resposta)
3. [Definição, Histórico e Características da Web](#3-definição-histórico-e-características-da-web)
4. [O que faz um Desenvolvedor Back-end e Principais Linguagens](#4-o-que-faz-um-desenvolvedor-back-end-e-principais-linguagens)
5. [Analogias Simples para Alunos Leigos](#5-analogias-simples-para-alunos-leigos)
6. [Curiosidades e Números Impressionantes da Web](#6-curiosidades-e-números-impressionantes-da-web)
7. [Quiz de Fixação: 15 Perguntas com Resposta e Explicação Simples](#7-quiz-de-fixação-15-perguntas-com-resposta-e-explicação-simples)
8. [Fontes Consultadas](#8-fontes-consultadas)

---

## 1. O que é Back-end x Front-end

Quando abrimos um site ou aplicativo (como uma loja virtual, um banco digital ou uma rede social), tudo parece acontecer em uma única tela. Porém, nos bastidores da tecnologia, toda aplicação web moderna é dividida em duas grandes partes que trabalham em equipe: o **Front-end** e o **Back-end**.

### O que é Front-end? ("O lado da frente / A vitrine")
O **Front-end** (também chamado de *client-side*, ou "lado do cliente") é tudo aquilo que a pessoa usuária consegue **ver, ler, clicar e interagir diretamente na tela** do computador ou do celular.

* **Exemplos práticos:** cores, fontes, imagens, menus, botões de "Comprar", formulários de cadastro, animações e a organização visual da página.
* **Principais tecnologias base:**
  * **HTML:** cria a estrutura e o conteúdo da página (títulos, parágrafos, imagens, links).
  * **CSS:** cuida da aparência visual (cores, tamanhos, alinhamento, design responsivo para celular).
  * **JavaScript:** adiciona interatividade e movimento na tela (abrir um menu, validar se um campo ficou vazio antes de enviar).

### O que é Back-end? ("Os bastidores / O motor oculto")
O **Back-end** (também chamado de *server-side*, ou "lado do servidor") é a parte que **o usuário não vê**, mas que faz o sistema realmente funcionar, tomar decisões e guardar informações com segurança. Ele roda em computadores especiais chamados **servidores**, localizados à distância (em data centers ou na nuvem).

* **Exemplos práticos:** verificar se seu e-mail e senha estão corretos no login, checar se ainda existe um produto no estoque antes de aprovar a compra, calcular o valor do frete, registrar uma transferência via Pix e salvar seu pedido no banco de dados.
* **Principais tecnologias:** linguagens como JavaScript/Node.js, Python, Java, PHP e C#, além de bancos de dados (como PostgreSQL, MySQL e MongoDB).

### Como os dois trabalham juntos?
Imagine que você preencheu um formulário de login e clicou no botão **"Entrar"**:
1. O **Front-end** desenhou a tela bonitinha com os campos de e-mail, senha e o botão.
2. Ao clicar, o **Front-end** envia seus dados pela internet para o **Back-end**.
3. O **Back-end** recebe o pedido, criptografa/confere a senha no banco de dados e verifica as permissões.
4. O **Back-end** devolve uma resposta ("Pode entrar!" ou "Senha incorreta") para o **Front-end**, que atualiza a tela para você.

> **Nota sobre o Full Stack:** Você também ouvirá falar em profissional **Full Stack**. Esse termo define a pessoa desenvolvedora que conhece e trabalha tanto no **Front-end** quanto no **Back-end**, conseguindo atuar nas duas pontas do sistema.

### Quadro Comparativo Rápido

| Característica | Front-end (Lado do Cliente) | Back-end (Lado do Servidor) |
| :--- | :--- | :--- |
| **Onde roda?** | No navegador ou aplicativo do usuário | Em servidores remotos (data centers / nuvem) |
| **O usuário vê?** | Sim, é toda a interface visual | Não, opera nos bastidores |
| **Foco principal** | Aparência, usabilidade e interação | Regras de negócio, dados, segurança e desempenho |
| **Tecnologias clássicas** | HTML, CSS, JavaScript (React, Vue, Angular) | Node.js, Python, Java, PHP, C#, Bancos de Dados |

---

## 2. Cliente e Servidor, Requisição e Resposta

Para entender como um site sai de um computador lá do outro lado do mundo e aparece no seu celular em fração de segundo, precisamos entender o modelo fundamental da Web: a **Arquitetura Cliente-Servidor**.

### O que é o Cliente (*Client*)?
O **Cliente** é o programa ou dispositivo que **faz o pedido** de uma informação ou serviço.
* Na Web, o cliente mais comum é o **navegador** (*browser*), como Google Chrome, Mozilla Firefox, Safari ou Microsoft Edge.
* Aplicativos de celular (como o app do seu banco ou do iFood) também atuam como clientes quando pedem dados pela internet.

### O que é o Servidor (*Server*)?
O **Servidor** é um computador potente (ou um conjunto de milhares de computadores) que fica **ligado 24 horas por dia, 7 dias por semana**, conectado à internet, esperando pedidos para responder.
* Ele armazena os arquivos do site, executa o código de **Back-end** e conversa com os **bancos de dados**.
* Apesar do nome grandioso, tecnicamente um servidor também é um computador — só que preparado para atender milhares ou milhões de clientes ao mesmo tempo sem desligar.

### O Ciclo de Requisição e Resposta (*Request & Response*)
Toda comunicação na Web acontece como uma conversa de perguntas e respostas, seguindo um protocolo chamado **HTTP** (*Hypertext Transfer Protocol*, ou Protocolo de Transferência de Hipertexto):

```text
+-------------------+       1. Requisição (Request)        +--------------------+
|     CLIENTE       |  ----------------------------------> |      SERVIDOR      |
|   (Navegador /    |     "Me dê a página /produtos"       |  (Back-end + Banco |
|    App Mobile)    |  <---------------------------------- |     de Dados)      |
+-------------------+       2. Resposta (Response)         +--------------------+
                         "200 OK + HTML / dados JSON"
```

#### Passo 1: A Requisição (*Request*)
Quando você digita um endereço no navegador ou clica em um link, o **Cliente** envia uma **Requisição** ao servidor. Essa mensagem contém:
* **O endereço (URL):** o que ou qual página está sendo pedida.
* **Um método (verbo HTTP):** o que o cliente quer fazer. Os mais comuns no dia a dia são:
  * `GET`: "Quero buscar/ler uma informação" (ex.: abrir uma notícia ou ver a lista de produtos).
  * `POST`: "Estou enviando novos dados para você salvar ou processar" (ex.: enviar um formulário de cadastro ou fazer login).
  * `PUT` / `PATCH`: "Quero atualizar uma informação existente" (ex.: trocar a foto de perfil).
  * `DELETE`: "Quero apagar algo" (ex.: excluir um comentário).
* **Cabeçalhos (*Headers*) e corpo (*Body*):** informações extras (como idioma do navegador, cookies ou os dados de um formulário preenchido).

#### Passo 2: O Processamento no Servidor
O **Servidor** (Back-end) recebe a requisição, interpreta o pedido, aplica as regras de segurança, consulta ou grava informações no banco de dados e monta o resultado.

#### Passo 3: A Resposta (*Response*)
O **Servidor** envia de volta ao **Cliente** uma **Resposta**, que traz:
* **Código de Status (*Status Code*):** um número de 3 dígitos que resume o que aconteceu:
  * `200 OK`: Deu tudo certo! Aqui está o que você pediu.
  * `201 Created`: Um novo registro foi criado com sucesso (ex.: conta cadastrada).
  * `404 Not Found`: O endereço pedido não existe no servidor.
  * `401 / 403`: Você não tem permissão ou não está logado para ver isso.
  * `500 Internal Server Error`: Ocorreu uma falha inesperada lá no código do servidor.
* **Conteúdo (*Payload*):** pode ser uma página HTML completa, uma imagem ou dados puros organizados em formato **JSON** (muito usado quando um aplicativo ou site moderno conversa com uma API).

---

## 3. Definição, Histórico e Características da Web

### Definição: Internet x Web (Não são a mesma coisa!)
Para quem é iniciante, é muito comum usar "Internet" e "Web" como sinônimos, mas elas têm papéis diferentes:
* **Internet:** é a **infraestrutura física e lógica global** — os cabos submarinos, fibras ópticas, roteadores, antenas e redes que conectam bilhões de computadores no mundo todo. É como o sistema de **estradas e rodovias**.
* **Web (World Wide Web ou WWW):** é **um dos serviços que trafegam sobre a Internet** — o sistema de páginas, documentos interconectados por links (hipertexto), imagens, vídeos e aplicações que acessamos pelo navegador. Outros serviços que também usam a Internet (mas não são a Web em si) incluem e-mail (SMTP), jogos online e chamadas de voz/vídeo.

---

### Linha do Tempo: Como chegamos até o Back-end moderno?

#### 1. ARPANET (1969) — O berço da Internet
* Durante a Guerra Fria, a agência **DARPA** (ligada ao Departamento de Defesa dos EUA) financiou a **ARPANET**, a primeira rede operacional baseada em **comutação de pacotes** — uma técnica revolucionária que divide informações em pequenos pedaços ("pacotes") para viajarem pela rede e serem remontados no destino, garantindo que a comunicação sobrevivesse mesmo se parte da rede falhasse.
* Em **29 de outubro de 1969**, foi enviada a primeira mensagem entre computadores da UCLA e do Stanford Research Institute. A palavra pretendida era `"LOGIN"`, mas o sistema travou após as duas primeiras letras, enviando apenas **`"LO"`**.
* Nos anos 1970 e 1980, a adoção do conjunto de protocolos **TCP/IP** padronizou a comunicação entre redes diferentes, dando origem à **Internet** moderna.

#### 2. Tim Berners-Lee e o CERN (1989–1991) — O nascimento da Web
* Em **março de 1989**, o cientista da computação britânico **Tim Berners-Lee**, trabalhando no **CERN** (Organização Europeia para a Pesquisa Nuclear, na Suíça), percebeu que cientistas do mundo todo tinham enorme dificuldade para compartilhar documentos entre computadores diferentes.
* Ele escreveu a proposta *"Information Management: A Proposal"*, sugerindo um sistema global de **hipertexto** (documentos ligados uns aos outros por links). Com apoio do engenheiro belga **Robert Cailliau**, o projeto recebeu o nome **WorldWideWeb** em 1990.
* Para tornar a ideia real, Berners-Lee criou três pilares que sustentam a Web até hoje:
  1. **HTML** (*HyperText Markup Language*): a linguagem para estruturar as páginas.
  2. **URL / URI**: o sistema de endereços únicos para localizar cada recurso.
  3. **HTTP**: o protocolo de regras para pedir e entregar essas páginas pela rede.

#### 3. Os primeiros servidores e o primeiro site (1990–1994)
* No final de **1990**, em um computador **NeXT** no CERN, Tim Berners-Lee desenvolveu o **primeiro servidor web da história (`httpd`)** e o **primeiro navegador/editor (`WorldWideWeb`)**. A máquina ficou famosa por carregar um aviso manuscrito em vermelho: *"This machine is a server. DO NOT POWER IT DOWN!!"* ("Esta máquina é um servidor. NÃO DESLIGUE!!").
* Em **6 de agosto de 1991**, o primeiro site da história foi publicado abertamente na internet no endereço **`info.cern.ch`** — era uma página simples de texto explicando o que era a World Wide Web e como outras pessoas poderiam criar seus próprios servidores.
* Em **30 de abril de 1993**, o CERN tomou uma decisão histórica: colocou o código da Web em **domínio público** (gratuito e livre de royalties), permitindo que a tecnologia se espalhasse pelo planeta inteiro.
* Em **outubro de 1994**, Tim Berners-Lee fundou o **W3C (*World Wide Web Consortium*)** no MIT, para criar padrões abertos e garantir que a Web funcionasse igualmente em qualquer navegador ou dispositivo.

#### 4. A Web fica dinâmica: PHP (1995)
* Nos primeiros anos, a maioria dos sites era **estática**: páginas HTML prontas que mostravam exatamente o mesmo conteúdo para todo mundo, como um folheto impresso.
* Em **1995**, o programador **Rasmus Lerdorf** criou o **PHP** (inicialmente *Personal Home Page Tools*). O PHP popularizou a programação **no lado do servidor**: em vez de entregar uma página fixa, o servidor passou a **montar a página na hora**, consultando bancos de dados e personalizando o conteúdo para cada visitante. Esse modelo impulsionou a explosão de blogs, fóruns, lojas virtuais, o **WordPress** e até os primeiros anos do Facebook.

#### 5. JavaScript no servidor: Node.js (2009)
* Até 2009, o JavaScript era visto quase exclusivamente como uma linguagem de **Front-end** (rodava apenas dentro do navegador).
* Em **2009**, **Ryan Dahl** criou o **Node.js**, utilizando o rápido motor V8 do Google Chrome para executar JavaScript **fora do navegador, direto no servidor**.
* Isso provocou duas grandes mudanças: permitiu que equipes usassem **uma única linguagem (JavaScript)** tanto no Front-end quanto no Back-end, e popularizou um modelo **assíncrono e orientado a eventos**, excelente para lidar com muitas conexões simultâneas (como chats em tempo real e APIs rápidas).

#### 6. Era das APIs, Nuvem (*Cloud*) e *Serverless*
* **APIs (*Application Programming Interfaces*):** Hoje, um mesmo sistema precisa funcionar em sites, aplicativos Android/iOS, smart TVs e até relógios inteligentes. Por isso, o Back-end moderno costuma ser construído como uma **API** (frequentemente no padrão REST enviando dados em JSON), servindo como ponte padronizada para qualquer cliente que queira consumir aqueles dados.
* **Computação em Nuvem (*Cloud Computing*):** Antigamente, empresas precisavam comprar servidores físicos caros e mantê-los em salas refrigeradas próprias. Hoje, provedores como **AWS (Amazon Web Services)**, **Google Cloud**, **Microsoft Azure** e **IBM Cloud** alugam capacidade computacional pela internet sob demanda — você paga pelo que usa e pode aumentar sua estrutura em minutos se seu site viralizar.
* **Arquitetura *Serverless*:** A evolução mais recente permite que desenvolvedores subam apenas funções de código Back-end (como *AWS Lambda* ou *Cloudflare Workers*), e o provedor da nuvem gerencia, liga, desliga e escala os servidores automaticamente por trás dos panos.

---

### Características Fundamentais da Web

Para entender o comportamento da Web no dia a dia, três conceitos técnicos são essenciais (e bem fáceis de compreender):

#### 1. HTTP sem estado (*Stateless*)
Por definição, o protocolo **HTTP é *stateless* (sem estado)**. Isso significa que **o servidor não guarda memória automática de uma requisição para a outra**.
* Se você abrir a página inicial de uma loja e, 5 segundos depois, clicar na página de pagamento, para o HTTP puro você é um "desconhecido" nas duas vezes — a segunda requisição não sabe nada sobre a primeira.
* **Como os sites lembram que você está logado ou o que há no seu carrinho?** Usando mecanismos auxiliares criados sobre o HTTP, principalmente **Cookies** (pequenos arquivos/etiquetas guardados no navegador e enviados em cada nova requisição) e **Sessões / Tokens** no servidor.

#### 2. URL (*Uniform Resource Locator*)
A **URL** é o **endereço único** de qualquer página, imagem, vídeo ou endpoint de API na Web. Assim como um endereço postal completo permite localizar uma casa específica, a URL localiza um recurso específico. Veja suas partes:

```text
https://www.lojaexemplo.com.br/produtos/tenis?cor=azul#avaliacoes
\___/   \____________________/\______________/ \______/ \_________/
  |               |                  |             |         |
Protocolo     Domínio            Caminho       Parâmetros  Fragmento
(Esquema)    (Servidor)          (Path)         (Query)    (Âncora)
```

* **Protocolo (`https://`):** define as regras da conversa (`HTTPS` é a versão segura e criptografada do `HTTP`).
* **Domínio (`www.lojaexemplo.com.br`):** o nome amigável do servidor onde o site mora.
* **Caminho (`Path` - `/produtos/tenis`):** qual página ou recurso específico você quer dentro daquele servidor.
* **Parâmetros (`?cor=azul`):** filtros ou informações extras enviadas na URL.
* **Fragmento (`#avaliacoes`):** um atalho para rolar direto até uma parte específica da página.

#### 3. DNS (*Domain Name System*)
Computadores na rede não se encontram por nomes como `wikipedia.org` ou `alura.com.br`; eles se encontram por números chamados **Endereços IP** (por exemplo, `192.0.2.1` no padrão IPv4, ou sequências maiores no IPv6).
* Como seria impossível para seres humanos memorizarem sequências numéricas para cada site, foi criado o **DNS** — conhecido como a **"lista telefônica" ou "agenda de contatos" da Internet**.
* Quando você digita `www.google.com` no navegador, o **DNS** traduz esse nome legível para o **endereço IP** numérico do servidor correspondente em milissegundos, permitindo que o navegador faça a conexão correta.

---

## 4. O que faz um Desenvolvedor Back-end e Principais Linguagens

### O que faz um(a) Dev Back-end no dia a dia?
Se o Front-end cuida da experiência visual, a pessoa desenvolvedora **Back-end** é a arquiteta e engenheira dos bastidores. Suas responsabilidades principais incluem:

1. **Criar APIs e rotas de comunicação:** construir os "canais de atendimento" para que o site ou aplicativo móvel possa pedir e enviar informações ao servidor.
2. **Gerenciar Bancos de Dados:** planejar onde e como os dados ficam guardados (usuários, pedidos, mensagens, fotos), garantindo que sejam salvos sem duplicidade, encontrados rapidamente e não sejam perdidos.
3. **Implementar Regras de Negócio:** programar a inteligência do sistema — por exemplo, impedir uma venda se o estoque for zero, aplicar um cupom de desconto válido, calcular parcelas ou enviar uma notificação quando um boleto vence.
4. **Segurança e Autenticação:** proteger dados sensíveis, criptografar senhas (nunca guardar senhas em texto puro!), controlar quem pode acessar o quê (usuário comum x administrador) e defender o servidor contra ataques.
5. **Desempenho e Escalabilidade:** garantir que o sistema continue rápido e não "caia" quando milhares de pessoas acessarem ao mesmo tempo (como na Black Friday ou na abertura de inscrições de um concurso).
6. **Integrar Serviços Externos:** conectar o sistema a outros serviços especializados, como operadoras de cartão e Pix, serviços de envio de e-mail/SMS, mapas ou APIs de Inteligência Artificial.

---

### Principais Linguagens e Tecnologias do Back-end

Não existe uma única linguagem "melhor" para tudo; empresas escolhem conforme o tipo de projeto, equipe e necessidade de velocidade ou robustez. As principais no mercado são:

* **JavaScript / TypeScript (com Node.js):** muito popular em startups, sistemas em tempo real e equipes que querem usar a mesma linguagem no Front-end e no Back-end.
* **Python:** famosa pela sintaxe limpa e legível (ótima para iniciantes). Muito usada em Back-end web (frameworks Django e FastAPI), automação, ciência de dados e Inteligência Artificial.
* **Java:** extremamente robusta e consolidada em grandes empresas, bancos, sistemas corporativos de grande porte e APIs de alta escala (framework Spring Boot).
* **PHP:** veterana da Web (criada em 1995), ainda sustenta a maioria dos sites que usam linguagens de servidor, graças a ferramentas como WordPress e ao framework moderno Laravel.
* **C# (ecossistema .NET):** criada pela Microsoft, muito forte em ambientes corporativos, sistemas financeiros, APIs de alto desempenho e aplicações em nuvem Azure.
* **Go (Golang) e Ruby:** Go (criada pelo Google) vem crescendo muito em infraestrutura em nuvem e microsserviços ultrarrápidos; Ruby (com Ruby on Rails) é conhecida pela rapidez para tirar produtos do papel.
* **SQL (Structured Query Language):** embora não seja uma linguagem de programação geral como Python ou Java, o **SQL** é a linguagem universal para conversar com bancos de dados relacionais (MySQL, PostgreSQL, SQL Server) — praticamente todo dev Back-end precisa saber SQL.

---

## 5. Analogias Simples para Alunos Leigos

Para fixar os conceitos sem "tecniquês", estas quatro analogias funcionam muito bem em sala de aula:

### 1. A Analogia do Restaurante (Front-end, Back-end, API e Banco de Dados)
Esta é a analogia mais famosa e eficaz da programação web:
* **O Cliente na mesa** é o **Usuário** (com o navegador/aplicativo).
* **O Salão, a decoração e o Cardápio** são o **Front-end**: bonitos, organizados e feitos para o cliente escolher o que deseja com facilidade.
* **A Cozinha** é o **Back-end (Servidor)**: o cliente não entra lá e não vê como os pratos são cortados ou cozidos, mas é onde o trabalho pesado e as receitas (**regras de negócio**) acontecem.
* **A Geladeira e a Despensa** são o **Banco de Dados**: onde os ingredientes (dados) ficam armazenados de forma organizada e segura para serem buscados quando um pedido chega.
* **O Garçom** é a **API / HTTP**: ele não cozinha o prato nem escolhe a comida. Ele anota o pedido na mesa (**Requisição**), leva até a cozinha, espera o prato ficar pronto e traz de volta à mesa (**Resposta**). Se faltar um ingrediente na despensa, ele volta avisando o erro ("Desculpe, acabou!").

### 2. A Analogia da Lista Telefônica / Agenda do Celular (DNS e IP)
* Quando você quer ligar para sua mãe, você procura por **"Mãe"** nos contatos do celular, e não decora `11-98765-4321`.
* Na internet, os nomes de sites (`youtube.com`, `gov.br`) são os **nomes na agenda**, os números IP são os **telefones reais**, e o **DNS** é a própria agenda que traduz instantaneamente o nome para o número correto para a ligação ser completada.

### 3. A Analogia da Carta / Encomenda (URL)
Uma **URL** funciona exatamente como o endereço em uma carta:
* `https://` = o tipo de transporte/segurança (carro-forte lacrado vs. cartão-postal aberto).
* `www.loja.com.br` = a cidade e a rua principal (o prédio do servidor).
* `/eletronicos/fones` = o número do apartamento ou sala específica dentro do prédio.
* `?cor=preto` = uma observação no bilhete ("entregar apenas se for na cor preta").

### 4. A Analogia do Balcão com "Memória Curta" + Pulseira VIP (HTTP *Stateless* e Cookies)
Imagine uma lanchonete lotadíssima onde o atendente sofre de perda de memória instantânea a cada 10 segundos (**HTTP *Stateless***):
* Você pede um suco, paga e sai do balcão. Quando você volta 1 minuto depois para pedir um sanduíche e diz *"coloca na minha conta"*, o atendente responde: *"Quem é você? Nunca te vi na vida!"*
* Para resolver isso, na primeira vez que você se identifica, o atendente entrega uma **pulseira numerada** (**Cookie / Token de sessão**). Da próxima vez que você se aproximar, basta mostrar a pulseira no pulso que ele imediatamente consulta a ficha daquele número e lembra quem você é e o que já pediu.

---

## 6. Curiosidades e Números Impressionantes da Web

Estes dados reais ajudam o aluno a dimensionar o tamanho do mundo em que o Back-end opera:

1. **Mais de 1,39 bilhão a 1,54 bilhão de sites no mundo (mas a maioria dormindo!)**
   * Segundo a pesquisa mensal **Netcraft Web Server Survey**, existiam cerca de **1,39 bilhão** de sites/hostnames respondendo na internet em dezembro de 2025, chegando a cerca de **1,54 bilhão** em novembro de 2026.
   * **Curiosidade:** análises de mercado (como Siteefy e Netcraft) mostram que apenas cerca de **15% a 17%** desse total (entre **190 milhões e 235 milhões**) são sites realmente ativos com conteúdo regular — o restante são domínios registrados sem página, páginas estacionadas ou projetos abandonados.
   * *Fontes:* Netcraft (`netcraft.com`) e Siteefy (`siteefy.com`).

2. **Mais de 5 trilhões de buscas por ano no Google (~158.500 por segundo!)**
   * Em 2025, o Google divulgou oficialmente que processa **mais de 5 trilhões de buscas por ano** (um salto enorme frente aos 2 trilhões/ano informados em 2016).
   * Fazendo a conta: isso equivale a cerca de **14 bilhões de buscas por dia**, **9,5 milhões por minuto** e aproximadamente **158.500 requisições por segundo** — e cerca de **15% das buscas feitas todos os dias** são completamente inéditas, que o Google nunca tinha visto antes! Tudo isso exige uma infraestrutura Back-end gigantesca respondendo em milissegundos.
   * *Fontes:* Google Official Blog (`blog.google`) e Search Engine Land (`searchengineland.com`).

3. **Mais de 6 bilhões de pessoas conectadas no planeta**
   * Segundo a **UIT / ITU** (União Internacional de Telecomunicações, agência da ONU), cerca de **6,1 bilhões** de pessoas usavam a internet em 2025 (74% da população mundial), subindo para cerca de **6,3 bilhões** em 2026 (**76%** do planeta). Ainda assim, cerca de **2 bilhões** de pessoas seguem desconectadas.
   * *Fontes:* ITU (`itu.int`) e DataReportal (`datareportal.com`).

4. **O PHP, de 1995, ainda move a maior parte dos sites com Back-end identificável**
   * Mesmo tendo mais de 30 anos e enfrentando concorrentes modernos, o **PHP** ainda aparece em aproximadamente **67,7% a 74,5%** (variando entre 2025 e 2026) de todos os sites cuja linguagem de servidor pode ser detectada, impulsionado fortemente pelo **WordPress**.
   * *Fonte:* W3Techs (`w3techs.com`).

5. **As linguagens mais usadas por desenvolvedores no mundo**
   * No **Stack Overflow Developer Survey 2025**, as tecnologias no topo entre programadores do mundo inteiro foram **JavaScript (66,0%)**, **HTML/CSS (61,9%)**, **SQL (58,6%)** e **Python (57,9%)** — com Python saltando cerca de 7 pontos percentuais em relação a 2024 por causa da Inteligência Artificial e do Back-end.
   * *Fonte:* Stack Overflow Developer Survey 2025 (`survey.stackoverflow.co/2025/`).

6. **O bilhete de "NÃO DESLIGUE" no primeiro servidor da história**
   * O computador **NeXT** usado por Tim Berners-Lee no CERN em 1990 funcionava como o primeiro servidor web do planeta. Para evitar que algum colega ou faxineiro desligasse a máquina da tomada e "tirasse a Web inteira do ar", Berners-Lee colou uma etiqueta escrita à mão em vermelho: *"This machine is a server. DO NOT POWER IT DOWN!!"*
   * *Fonte:* CERN (`home.cern`).

7. **A primeira mensagem da Internet travou na segunda letra**
   * Quando a primeira mensagem da história da ARPANET foi enviada em 29 de outubro de 1969, os pesquisadores tentaram digitar `"LOGIN"`. O computador receptor travou após receber apenas `"L"` e `"O"`. Portanto, a primeira palavra transmitida na história da rede foi acidentalmente **`"LO"`**!
   * *Fonte:* Wikipédia / História da ARPANET (`pt.wikipedia.org/wiki/ARPANET`).

---

## 7. Quiz de Fixação: 15 Perguntas com Resposta e Explicação Simples

Use estas 15 perguntas ao final da Aula 1 (em dinâmica ao vivo, Kahoot ou exercício impresso) para verificar se a turma entendeu todos os conceitos centrais.

---

### Pergunta 1
**Qual é a principal diferença entre Front-end e Back-end em um site?**
- A) O Front-end funciona apenas em celulares e o Back-end apenas em computadores de mesa.
- B) O Front-end é a parte visual com a qual o usuário interage; o Back-end é a lógica oculta nos bastidores do servidor.
- C) O Front-end usa bancos de dados e o Back-end cuida apenas das cores e fontes.
- D) Não há diferença, os dois nomes significam a mesma coisa.

> **Resposta correta:** **B**  
> **Explicação simples:** O Front-end é tudo que você vê e clica na tela (botões, textos, cores). O Back-end é o "motor escondido" que roda no servidor, valida informações, aplica regras e conversa com o banco de dados.

---

### Pergunta 2
**Na analogia do restaurante, qual papel representa o Back-end?**
- A) A decoração das mesas e o cardápio impresso.
- B) O cliente sentado esperando a comida.
- C) A cozinha onde os pratos são preparados longe da vista do público.
- D) A placa luminosa na porta do restaurante.

> **Resposta correta:** **C**  
> **Explicação simples:** O cliente não vê o que acontece dentro da cozinha, assim como o usuário não vê o código Back-end rodando no servidor. É na "cozinha" que o pedido é processado e montado usando os ingredientes da despensa (banco de dados).

---

### Pergunta 3
**Ainda na analogia do restaurante, quem faz o papel da API (ponte de comunicação entre cliente e servidor)?**
- A) O garçom, que leva o pedido até a cozinha e traz o prato pronto para a mesa.
- B) A geladeira onde ficam os alimentos.
- C) O cardápio de papel.
- D) O caixa registradora.

> **Resposta correta:** **A**  
> **Explicação simples:** A API funciona como o garçom: ela recebe a solicitação do Front-end (mesa), entrega para o Back-end (cozinha) e devolve a resposta pronta para quem pediu.

---

### Pergunta 4
**Na arquitetura Cliente-Servidor, quando você abre um navegador (como o Chrome) para acessar um site, o seu navegador está agindo como:**
- A) Servidor.
- B) Banco de Dados.
- C) Cliente.
- D) Protocolo DNS.

> **Resposta correta:** **C**  
> **Explicação simples:** O Cliente é quem inicia a conversa fazendo um pedido (requisição). Seu navegador ou app no celular é o Cliente; o computador distante que guarda o site e responde é o Servidor.

---

### Pergunta 5
**O que significa o código de resposta HTTP `404 Not Found` quando você tenta abrir um link?**
- A) O pagamento foi aprovado com sucesso.
- B) A página ou recurso pedido não foi encontrado no servidor.
- C) O seu computador está sem energia elétrica.
- D) A senha digitada é muito curta.

> **Resposta correta:** **B**  
> **Explicação simples:** Quando o servidor recebe uma requisição para um endereço que não existe (ou foi apagado), ele responde com o status `404`. Já quando dá tudo certo, o código mais comum é `200 OK`.

---

### Pergunta 6
**Qual a diferença correta entre "Internet" e "Web (World Wide Web)"?**
- A) São exatamente a mesma coisa, apenas em idiomas diferentes.
- B) A Web veio primeiro em 1969, e a Internet foi inventada só em 1995.
- C) A Internet é a rede física/infraestrutura que conecta computadores; a Web é o serviço de páginas e links que roda sobre ela.
- D) A Internet só funciona com cabos e a Web só funciona por Wi-Fi.

> **Resposta correta:** **C**  
> **Explicação simples:** Pense na Internet como as estradas e rodovias do planeta, e na Web como um dos serviços (como os caminhões de entrega de páginas) que circulam nessas estradas. E-mail e jogos online também usam a Internet sem serem sites da Web.

---

### Pergunta 7
**Qual foi o papel da ARPANET (1969) na história da computação?**
- A) Foi o primeiro navegador com imagens coloridas do mundo.
- B) Foi a rede pioneira nos EUA (comutação de pacotes) que deu origem à Internet moderna.
- C) Foi a primeira linguagem de programação criada para fazer lojas virtuais.
- D) Foi o primeiro smartphone lançado antes do iPhone.

> **Resposta correta:** **B**  
> **Explicação simples:** A ARPANET, financiada pelo governo norte-americano em 1969, provou que computadores distantes podiam trocar dados divididos em pacotes, sendo a "avó" da Internet que usamos hoje.

---

### Pergunta 8
**Quem inventou a World Wide Web (HTML, HTTP e URL) e colocou o primeiro site no ar em agosto de 1991?**
- A) Bill Gates, na Microsoft.
- B) Steve Jobs, na Apple.
- C) Tim Berners-Lee, no CERN (Suíça).
- D) Mark Zuckerberg, em Harvard.

> **Resposta correta:** **C**  
> **Explicação simples:** Tim Berners-Lee criou a Web no CERN para ajudar cientistas a compartilhar documentos. Em 6 de agosto de 1991, publicou o primeiro site da história (`info.cern.ch`), e em 1993 o CERN liberou a tecnologia gratuitamente ao público.

---

### Pergunta 9
**Por que o lançamento do PHP (1995) foi um marco importante para o Back-end?**
- A) Porque permitiu criar páginas dinâmicas no servidor em vez de mostrar sempre o mesmo conteúdo fixo.
- B) Porque substituiu a necessidade de ter internet para abrir sites.
- C) Porque inventou as telas sensíveis ao toque.
- D) Porque eliminou todas as outras linguagens de programação do mundo.

> **Resposta correta:** **A**  
> **Explicação simples:** Antes de linguagens como o PHP, a maioria dos sites era estática (igual para todo mundo). O PHP popularizou a geração de páginas dinâmicas no servidor, conectando sites a bancos de dados — base de plataformas como o WordPress.

---

### Pergunta 10
**Qual foi a grande inovação trazida pelo Node.js em 2009?**
- A) Criou o primeiro cabo submarino de fibra óptica.
- B) Levou o JavaScript, que antes só rodava no navegador (Front-end), para rodar também no servidor (Back-end).
- C) Proibiu o uso de HTML nos sites modernos.
- D) Inventou o sistema de endereços IP.

> **Resposta correta:** **B**  
> **Explicação simples:** Até 2009, JavaScript vivia preso dentro do navegador. Com o Node.js, programadores passaram a poder usar JavaScript tanto no Front-end quanto no Back-end, além de ganhar alto desempenho para aplicações em tempo real.

---

### Pergunta 11
**O que significa dizer que o protocolo HTTP é "sem estado" (*stateless*)?**
- A) Que ele só funciona fora do Brasil.
- B) Que o servidor não guarda memória automática das requisições anteriores do mesmo usuário.
- C) Que ele apaga todos os arquivos do computador quando você fecha a aba.
- D) Que ele nunca aceita senhas ou cadastros.

> **Resposta correta:** **B**  
> **Explicação simples:** Cada pedido HTTP é tratado pelo servidor como se fosse o primeiro. É por isso que os sites usam **Cookies** ou **Tokens** (como uma pulseira de identificação) para lembrar que você já fez login ou adicionou itens ao carrinho.

---

### Pergunta 12
**Para que serve o DNS (*Domain Name System*) na Web?**
- A) Para traduzir nomes de sites fáceis para humanos (como `google.com`) em endereços numéricos IP que os computadores entendem.
- B) Para deixar as cores do site mais bonitas no celular.
- C) Para compactar vídeos e deixá-los em alta definição.
- D) Para impedir que qualquer pessoa crie um site novo.

> **Resposta correta:** **A**  
> **Explicação simples:** O DNS é a "agenda telefônica" da internet. Você digita o nome do site que lembra facilmente, e o DNS descobre o número IP exato do servidor onde esse site está hospedado.

---

### Pergunta 13
**Em uma URL como `https://www.escola.com.br/cursos/backend`, o que representa a parte `/cursos/backend`?**
- A) O protocolo de segurança usado na rede.
- B) O caminho (*path*) que aponta para um recurso ou página específica dentro do servidor.
- C) A senha do administrador do site.
- D) A velocidade da internet do usuário.

> **Resposta correta:** **B**  
> **Explicação simples:** O domínio (`www.escola.com.br`) leva você até o "prédio" (servidor), e o caminho (`/cursos/backend`) indica em qual "sala" ou página específica dentro daquele servidor está o conteúdo que você quer abrir.

---

### Pergunta 14
**Qual das tarefas abaixo NÃO é uma responsabilidade típica de quem desenvolve Back-end?**
- A) Criar APIs para o aplicativo e o site conversarem com o servidor.
- B) Proteger senhas no banco de dados e validar regras de negócio (como checar estoque).
- C) Escolher a paleta de cores, tipografia e animações dos botões na tela do usuário.
- D) Integrar o sistema com serviços de pagamento (como Pix e cartão).

> **Resposta correta:** **C**  
> **Explicação simples:** Cores, tipografia, layout visual e animações na tela são tarefas de **Design / Front-end**. O Back-end cuida de dados, segurança, regras de negócio, APIs e integrações no servidor.

---

### Pergunta 15
**Qual tecnologia é considerada a linguagem universal para consultar e organizar dados em bancos de dados relacionais (como PostgreSQL e MySQL) no Back-end?**
- A) CSS
- B) SQL
- C) HTML
- D) Photoshop

> **Resposta correta:** **B**  
> **Explicação simples:** HTML e CSS estruturam e estilizam páginas no Front-end; já o **SQL** (*Structured Query Language*) é a linguagem usada nos bastidores para buscar, inserir, atualizar e organizar dados em bancos de dados relacionais.

---

## 8. Fontes Consultadas

1. **MDN Web Docs (Mozilla)** — *Overview of HTTP*:  
   https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
2. **MDN Web Docs (Mozilla)** — *Client-server overview*:  
   https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps/Client-Server_overview
3. **MDN Web Docs (Mozilla)** — *What is a URL?*:  
   https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/What_is_a_URL
4. **MDN Web Docs (Mozilla)** — *What is a Domain Name?*:  
   https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/What_is_a_domain_name
5. **Alura (BR)** — *O que é Front-end e Back-end?*:  
   https://www.alura.com.br/artigos/o-que-e-front-end-e-back-end
6. **Alura (BR)** — *API: o que é e para que serve?*:  
   https://www.alura.com.br/artigos/api
7. **CERN** — *The birth of the Web*:  
   https://home.cern/science/computing/birth-web
8. **CERN** — *Primeiro site da história (recriação oficial)*:  
   https://info.cern.ch/
9. **W3C (World Wide Web Consortium)** — *A Little History of the World Wide Web*:  
   https://www.w3.org/History.html
10. **Wikipédia em Português** — *ARPANET*:  
    https://pt.wikipedia.org/wiki/ARPANET
11. **Wikipédia em Português** — *World Wide Web*:  
    https://pt.wikipedia.org/wiki/World_Wide_Web
12. **Wikipédia em Português** — *PHP* e *Node.js*:  
    https://pt.wikipedia.org/wiki/PHP  
    https://pt.wikipedia.org/wiki/Node.js
13. **Wikipédia em Português** — *Modelo cliente–servidor*:  
    https://pt.wikipedia.org/wiki/Modelo_cliente%E2%80%93servidor
14. **freeCodeCamp** — *Learn API Fundamentals and Architecture – A Beginner-Friendly Guide* (analogia do restaurante):  
    https://www.freecodecamp.org/news/learn-api-fundamentals-and-architecture-a-beginner-friendly-guide/
15. **Amazon Web Services (AWS)** — *O que é o DNS?* / *O que é uma API?* / *O que é a computação em nuvem?*:  
    https://aws.amazon.com/pt/what-is/dns/  
    https://aws.amazon.com/what-is/api/  
    https://aws.amazon.com/pt/what-is/cloud-computing/
16. **IBM Brasil** — *O que é DNS?*:  
    https://www.ibm.com/br-pt/topics/dns
17. **Cloudflare Learning Center** — *What is DNS?* e *What is HTTP?*:  
    https://www.cloudflare.com/learning/dns/what-is-dns/  
    https://www.cloudflare.com/learning/ddos/glossary/hypertext-transfer-protocol-http/
18. **Netcraft** — *Web Server Survey* (dezembro de 2025 e novembro de 2026):  
    https://www.netcraft.com/blog/december-2025-web-server-survey  
    https://www.netcraft.com/blog/november-2026-web-server-survey
19. **Siteefy** — *How Many Websites Are There?*:  
    https://siteefy.com/how-many-websites-are-there/
20. **Google Official Blog / Search Engine Land** — *Divulgação de mais de 5 trilhões de buscas anuais no Google (2025)*:  
    https://blog.google/  
    https://searchengineland.com/
21. **W3Techs** — *Usage statistics of server-side programming languages for websites*:  
    https://w3techs.com/technologies/overview/programming_language
22. **Stack Overflow** — *2025 Developer Survey*:  
    https://survey.stackoverflow.co/2025/
23. **ITU (International Telecommunication Union)** — *ICT Data & Statistics*:  
    https://www.itu.int/en/ITU-D/Statistics/
