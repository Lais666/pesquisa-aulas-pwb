# Pesquisa Didática — Aula 3: O Protocolo HTTP (Programação Web Back-end para Leigos)

> **Público-alvo:** Alunos iniciantes / leigos em Programação Web Back-end  
> **Objetivo:** Explicar de forma simples, visual, prática e tecnicamente precisa como funciona a comunicação na Web através do protocolo HTTP, preparando o aluno para consumir e construir APIs.

---

## Sumário

1. [O que é HTTP e suas Versões (HTTP/1.1, HTTP/2, HTTP/3 e HTTPS)](#1-o-que-é-http-e-suas-versões-http11-http2-http3-e-https)
2. [Métodos HTTP e Idempotência (GET, POST, PUT, DELETE, PATCH, OPTIONS)](#2-métodos-http-e-idempotência-get-post-put-delete-patch-options)
3. [Query Parameters vs. Body Parameters](#3-query-parameters-vs-body-parameters)
4. [Cabeçalhos HTTP (Headers)](#4-cabeçalhos-http-headers)
5. [Media Types / MIME Types (application, text, video, image, vnd)](#5-media-types--mime-types-application-text-video-image-vnd)
6. [Códigos de Status HTTP (1XX a 5XX) com Analogias](#6-códigos-de-status-http-1xx-a-5xx-com-analogias)
7. [Analogias Completas para Fixação (Correio e Restaurante)](#7-analogias-completas-para-fixação-correio-e-restaurante)
8. [APIs Públicas Gratuitas SEM Autenticação para Praticar](#8-apis-públicas-gratuitas-sem-autenticação-para-praticar)
9. [Curiosidades Históricas da Web (HTTP 418 e a Origem do 404)](#9-curiosidades-históricas-da-web-http-418-e-a-origem-do-404)
10. [Quiz de Revisão — 15 Perguntas com Resposta e Explicação](#10-quiz-de-revisão--15-perguntas-com-resposta-e-explicação)
11. [Fontes Confiáveis e URLs de Referência](#11-fontes-confiáveis-e-urls-de-referência)

---

## 1. O que é HTTP e suas Versões (HTTP/1.1, HTTP/2, HTTP/3 e HTTPS)

### O que é o protocolo HTTP?

**HTTP** é a sigla para **Hypertext Transfer Protocol** (*Protocolo de Transferência de Hipertexto*). De maneira bem simples, é o **"idioma universal" que os computadores, celulares e servidores usam para conversar na Web**.

Sempre que você digita um endereço no navegador, clica em um botão em um aplicativo ou consulta dados em uma API, acontece uma conversa dividida em duas etapas (modelo **Cliente-Servidor**):

1. **Requisição (*Request*):** O **Cliente** (navegador, aplicativo de celular, Postman ou outro sistema) envia um pedido para o servidor.
2. **Resposta (*Response*):** O **Servidor** (o computador remoto onde o site ou a API está rodando) processa o pedido e devolve uma resposta com os dados ou com uma mensagem explicando o que aconteceu.

#### Características essenciais para lembrar:
* **Camada de Aplicação:** Ele define as regras de como as mensagens são formatadas e entendidas pelos programas, rodando acima da camada de transporte da rede (TCP ou QUIC/UDP).
* **Stateless (Sem Estado):** Por padrão, o HTTP tem "memória curta". Cada requisição é independente — o servidor não lembra automaticamente quem fez a requisição anterior. Para criar login, carrinho de compras e sessões, os sistemas usam mecanismos extras enviados dentro do próprio HTTP, como **Cookies** e **Tokens** (ex.: `Authorization: Bearer ...`).

---

### A Evolução das Versões do HTTP

Assim como os carros e celulares evoluíram para ficarem mais rápidos e seguros, o HTTP também ganhou novas versões:

#### 1. HTTP/1.1 (O Clássico da Web — final dos anos 1990)
* **Como funciona:** As mensagens são enviadas em **texto legível por humanos** (o que facilita muito aprender e depurar). Introduziu as **conexões persistentes**, permitindo reutilizar a mesma conexão TCP para vários pedidos em vez de abrir e fechar uma nova conexão para cada imagem ou arquivo da página.
* **O grande problema (*Head-of-Line Blocking*):** No HTTP/1.1, os pedidos em uma mesma conexão precisam esperar na fila, um atrás do outro. Se uma imagem pesada demorar para carregar na frente da fila, ela trava os arquivos seguintes. Para driblar isso, os navegadores passaram a abrir várias conexões paralelas (geralmente até 6 por domínio).
* **Padronização moderna:** Suas regras atuais estão documentadas nas especificações **RFC 9110** (semântica geral) e **RFC 9112** (formato HTTP/1.1).

#### 2. HTTP/2 (Foco em Velocidade e Multiplexação — 2015, RFC 9113)
* **De onde veio:** Baseado no protocolo experimental **SPDY**, criado pelo Google.
* **Principais novidades:**
  * **Multiplexação:** Permite enviar e receber **vários pedidos e respostas ao mesmo tempo** dentro de uma única conexão TCP, sem que um arquivo trave o outro na fila da aplicação.
  * **Camada Binária (*Binary Framing*):** Em vez de texto puro, o HTTP/2 quebra as mensagens em pequenos blocos binários (0s e 1s), mais leves e fáceis para máquinas processarem.
  * **Compressão de Cabeçalhos (HPACK):** Evita ficar reenviando cabeçalhos repetidos (como `User-Agent` ou `Host`) por inteiro a cada pedido.
  * *Nota sobre Server Push:* O HTTP/2 previa o recurso *Server Push* (o servidor enviar arquivos antes mesmo de o cliente pedir), mas na prática os navegadores modernos removeram ou descontinuaram seu uso por ser difícil de otimizar.
* **O que ainda limitava o HTTP/2:** Ele resolveu o bloqueio no HTTP, mas continuou usando **TCP** por baixo dos panos. Se um único pacote de rede se perdesse no caminho (ex.: no Wi-Fi ou 4G), o TCP pausava tudo até recuperar aquele pacote, travando todos os fluxos simultâneos.

#### 3. HTTP/3 (A Geração Moderna sobre QUIC — 2022, RFC 9114)
* **A grande virada:** O HTTP/3 abandona o TCP e passa a rodar sobre o protocolo **QUIC**, construído em cima do **UDP**.
* **Principais vantagens:**
  * **Fim do bloqueio entre fluxos na rede:** Como o QUIC gerencia fluxos independentes nativamente, se um pacote de uma imagem falhar no 4G, o restante dos dados da página continua chegando sem travar.
  * **Conexão mais rápida:** Combina a abertura de conexão de transporte com a negociação de segurança criptográfica em menos viagens de ida e volta (*round trips*), acelerando muito o acesso em redes móveis instáveis.
  * **Criptografia nativa:** O HTTP/3 já nasce com **TLS 1.3** embutido diretamente no QUIC.

---

### E o HTTPS? É uma versão nova?

**Não!** **HTTPS** (*Hypertext Transfer Protocol Secure*) não é uma versão como HTTP/2 ou HTTP/3 — ele é o **mesmo protocolo HTTP trafegando dentro de um "túnel" criptografado**, usando **TLS** (*Transport Layer Security*, sucessor do antigo **SSL**).

Pense assim:
* **HTTP puro:** É como mandar um cartão-postal pelo correio. Qualquer pessoa no caminho que pegar o cartão consegue ler tudo o que está escrito (inclusive senhas e dados bancários).
* **HTTPS:** É colocar a mensagem dentro de um **cofre trancado** que só o destinatário certo consegue abrir.

O HTTPS garante **3 pilares de segurança**:
1. **Criptografia (Confidencialidade):** Quem interceptar o tráfego na rede só vê dados embaralhados.
2. **Integridade:** Garante que ninguém alterou o conteúdo da mensagem no meio do caminho.
3. **Autenticação:** Prova, por meio de certificados digitais, que você está falando mesmo com o servidor verdadeiro (ex.: o site oficial do seu banco) e não com um impostor.

#### Resumo Comparativo das Versões

| Característica | HTTP/1.1 | HTTP/2 | HTTP/3 |
| :--- | :--- | :--- | :--- |
| **Formato das mensagens** | Texto puro | Binário | Binário |
| **Transporte na rede** | TCP | TCP | QUIC (sobre UDP) |
| **Vários pedidos simultâneos na mesma conexão?** | Não (fila sequencial) | Sim (Multiplexação) | Sim (Fluxos independentes no QUIC) |
| **Compressão de cabeçalhos** | Não | Sim (HPACK) | Sim (QPACK) |
| **Segurança (TLS)** | Opcional (HTTPS) | Na prática exige TLS (HTTPS) | Obrigatória e embutida (TLS 1.3) |

---

## 2. Métodos HTTP e Idempotência (GET, POST, PUT, DELETE, PATCH, OPTIONS)

Os **métodos HTTP** (também chamados de **verbos HTTP**) indicam **qual ação o cliente quer realizar** sobre um recurso no servidor. Na especificação **RFC 9110**, eles também têm duas propriedades super importantes: **Segurança (*Safe*)** e **Idempotência**.

### Antes dos métodos: o que é "Seguro" e o que é "Idempotente"?

* **Método Seguro (*Safe*):** Significa que o pedido é **somente leitura**. O cliente não está pedindo para criar, alterar ou apagar nada no banco de dados (ex.: consultar um CEP ou ver o saldo da conta).
* **Método Idempotente (*Idempotent*):** Palavra assustadora, conceito simples! Uma operação é **idempotente** quando **executá-la 1 vez ou 10 vezes seguidas deixa o servidor exatamente no mesmo estado final**.
  * **Analogia do dia a dia (Idempotente):** Apertar o botão de chamar o elevador ou apertar o interruptor para **desligar** a luz. Se você apertar "desligar" uma vez, a luz apaga. Se apertar mais 5 vezes, a luz continua apagada — o resultado final no ambiente não mudou!
  * **Analogia do dia a dia (NÃO Idempotente):** Apertar o botão **"Fazer PIX de R$ 50"** ou **"Adicionar 1 item ao carrinho"**. Se você clicar 3 vezes por causa da internet lenta, você envia 3 pagamentos ou coloca 3 itens no carrinho. Cada repetição cria um novo efeito!
  * **Dica importante:** Idempotência fala sobre o **estado do servidor**, não necessariamente sobre o código de resposta. Por exemplo: deletar o usuário 10 na primeira vez pode retornar `204 No Content`, e tentar deletar o usuário 10 de novo pode retornar `404 Not Found` — mas nos dois casos o estado final do servidor é o mesmo: o usuário 10 não existe lá.

---

### Tabela Resumo dos Principais Métodos

| Método | O que faz | Seguro? | Idempotente? | Costuma ter Body na requisição? | Exemplo do dia a dia |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **GET** | Lê / busca dados | Sim | Sim | Não | Abrir o perfil de um usuário ou buscar produtos |
| **POST** | Cria algo novo / processa ação | Não | **Não** | Sim | Enviar formulário de cadastro ou fazer pedido |
| **PUT** | Substitui um recurso por completo | Não | Sim | Sim | Atualizar toda a ficha cadastral de um aluno |
| **PATCH** | Atualiza apenas parte de um recurso | Não | **Não*** | Sim | Mudar só a senha ou só a foto de perfil |
| **DELETE** | Remove um recurso | Não | Sim | Geralmente não | Excluir uma postagem ou cancelar um lembrete |
| **OPTIONS** | Pergunta o que é permitido fazer | Sim | Sim | Não | Navegador checando permissões (CORS) antes de enviar dados |

*\*Observação técnica: conforme a RFC 9110 / RFC 5789, `PATCH` não é garantidamente idempotente por definição (por exemplo, um patch que diz "some +10 ao saldo" muda o saldo a cada repetição), embora na prática muitos PATCHs que apenas sobrescrevem campos específicos (ex.: `{"nome": "Ana"}`) se comportem de forma idempotente.*

---

### Explicação Detalhada com Exemplos do Dia a Dia

1. **`GET` (Buscar / Ler)**
   * **Para que serve:** Pegar informações do servidor sem modificá-las.
   * **Exemplo:** Quando você abre `https://viacep.com.br/ws/01001000/json/` no navegador ou pesquisa um tênis numa loja online. Você pode atualizar a página 20 vezes (F5) que nada será cadastrado ou apagado.

2. **`POST` (Criar / Enviar para processamento)**
   * **Para que serve:** Enviar novos dados para o servidor criar um registro novo ou executar uma ação com efeitos colaterais (como enviar um e-mail ou cobrar um cartão).
   * **Exemplo:** Preencher o formulário de cadastro em uma rede social e clicar em "Criar conta". Se você enviar o mesmo `POST` duas vezes sem proteção, o sistema pode tentar criar dois cadastros ou dois pedidos iguais!
   * **Curiosidade prática de Back-end:** Em sistemas de pagamento, como a internet pode cair no meio de um `POST`, engenheiros usam uma **`Idempotency-Key`** (um código único enviado no cabeçalho). Assim, se o app tentar reenviar o mesmo pedido por falha de conexão, o servidor reconhece o código e não cobra o cliente duas vezes.

3. **`PUT` (Substituir por completo)**
   * **Para que serve:** Trocar um recurso inteiro pelos novos dados enviados (ou criá-lo naquele endereço exato se ainda não existir). Você precisa mandar o objeto completo, pois o que faltar pode ser apagado/sobrescrito.
   * **Exemplo:** Atualizar o endereço completo de entrega (CEP, rua, número, bairro, cidade, estado) na ficha do cliente. Se você enviar exatamente a mesma ficha inteira 5 vezes seguidas para `/clientes/42`, no final os dados do cliente 42 serão exatamente os mesmos.

4. **`PATCH` (Atualizar parcialmente)**
   * **Para que serve:** Alterar apenas um ou alguns campos específicos, sem precisar reenviar o objeto inteiro.
   * **Exemplo:** Trocar somente o número de telefone ou apenas o status de uma tarefa (`"concluida": true`) sem mandar nome, e-mail, CPF e endereço novamente.

5. **`DELETE` (Apagar / Remover)**
   * **Para que serve:** Excluir um recurso específico indicado na URL.
   * **Exemplo:** Clicar na lixeira de um comentário que você fez (`DELETE /comentarios/99`). Se você apagar uma vez, ele sumiu; se o pedido for repetido, ele continua apagado.

6. **`OPTIONS` (Consultar opções de comunicação)**
   * **Para que serve:** Perguntar ao servidor quais métodos HTTP e regras de acesso estão liberados para aquela URL (muito usado automaticamente pelos navegadores em requisições *CORS preflight* antes de fazer um `POST` ou `DELETE` para outro domínio).
   * **Exemplo do dia a dia:** É como ligar para uma loja antes de ir lá e perguntar: *"Vocês aceitam cartão, Pix e devolução?"*. Você não comprou nada ainda, só checou as regras da casa.

---

## 3. Query Parameters vs. Body Parameters

Quando o cliente envia uma requisição para o servidor, ele frequentemente precisa mandar informações extras (como "qual produto você quer filtrar?" ou "qual é o nome do usuário a cadastrar?"). Os dois jeitos mais comuns de enviar esses dados são **Query Parameters** e **Body Parameters** (além dos *Path Parameters*, que veremos rápido para você não confundir).

### 1. Query Parameters (Parâmetros de Consulta na URL)

Ficam **visíveis diretamente no final da URL**, começando com um ponto de interrogação (`?`) e separados pelo símbolo E comercial (`&`) no formato `chave=valor`.

* **Exemplo de URL:**
  ```text
  https://api.loja.com/produtos?categoria=tenis&ordenar=menor_preco&pagina=2
  ```
  Aqui temos três parâmetros: `categoria` (`tenis`), `ordenar` (`menor_preco`) e `pagina` (`2`).
* **Quando usar:** Principalmente em requisições **`GET`** para **filtrar, pesquisar, ordenar ou paginar** resultados.
* **Onde fica no Postman:** Na aba **Params** (ao preencher lá, o Postman monta a URL com `?` e `&` automaticamente).

### 2. Body Parameters / Request Body (Corpo da Requisição)

Ficam **dentro do "pacote" (corpo) da mensagem HTTP**, separados da URL e dos cabeçalhos.

* **Exemplo de Body em JSON:**
  ```json
  {
    "nome": "Maria Silva",
    "email": "maria@exemplo.com",
    "interesses": ["backend", "apis"]
  }
  ```
* **Quando usar:** Em requisições **`POST`**, **`PUT`** e **`PATCH`**, para **criar ou alterar** dados, enviar textos longos, estruturas complexas (listas, objetos dentro de objetos), senhas ou arquivos (fotos, PDFs).
* **Onde fica no Postman:** Na aba **Body** (normalmente escolhendo `raw` -> `JSON`, `form-data` ou `x-www-form-urlencoded`).

### 3. Bônus para não confundir: Path Parameters (Parâmetros de Rota)

Quando o identificador faz parte do próprio caminho da URL, como o `1` em `https://jsonplaceholder.typicode.com/posts/1` ou `pikachu` em `https://pokeapi.co/api/v2/pokemon/pikachu`, chamamos de **Path Parameter**. Ele aponta **qual recurso específico** você quer acessar, enquanto o Query Parameter **filtra ou ajusta** a busca.

---

### Comparação Direta: Query vs. Body

| Critério | Query Parameters | Body Parameters (Request Body) |
| :--- | :--- | :--- |
| **Onde viaja** | Colado no final da URL (`?chave=valor`) | Dentro do corpo da mensagem HTTP |
| **Visibilidade** | **Público na URL** (aparece na barra de endereço, histórico do navegador e logs) | **Não aparece na URL** (mas ainda precisa de HTTPS para viajar criptografado!) |
| **Métodos mais comuns** | `GET`, `DELETE` | `POST`, `PUT`, `PATCH` |
| **Complexidade dos dados** | Texto simples (pares chave-valor planos) | Dados ricos e aninhados (JSON, listas, arquivos binários) |
| **Limite de tamanho** | Limitado pelo tamanho máximo de URL que navegadores e servidores aceitam | Muito maior (suporta megabytes de dados ou uploads) |
| **Pode salvar nos Favoritos / Cache?** | Sim! Copiar a URL guarda os filtros | Não (o corpo não vai junto ao copiar só o link) |
| **Regra de ouro de segurança** | **NUNCA** envie senhas ou tokens secretos aqui | Use o Body (com HTTPS) ou cabeçalhos apropriados |

---

## 4. Cabeçalhos HTTP (Headers)

Os **Cabeçalhos HTTP (Headers)** são pares de `Nome: Valor` que funcionam como **metadados** da comunicação — ou seja, informações *sobre* o pedido ou *sobre* a resposta. Se uma requisição fosse uma caixa enviada pelo correio, o **Body** seria o objeto dentro da caixa, e os **Headers** seriam todas as etiquetas coladas por fora da caixa ("Frágil", "Destinatário", "Idioma", "Peso", "Remetente").

Abaixo estão os principais termos e cabeçalhos que todo aluno encontra ao abrir o DevTools do navegador (aba *Network*) ou o Postman:

### 1. `Host`
* **O que é:** Cabeçalho de requisição **obrigatório no HTTP/1.1**. Informa o nome de domínio (e opcionalmente a porta) do servidor que você quer acessar.
* **Por que existe:** Um único computador servidor (um único endereço IP) pode hospedar dezenas de sites diferentes ao mesmo tempo (*hospedagem virtual*). O cabeçalho `Host` diz ao servidor: *"Ei, sei que cheguei no seu IP, mas eu quero falar especificamente com o site `viacep.com.br`!"*.
* **Exemplo:**
  ```http
  Host: viacep.com.br
  ```

### 2. `Accept`
* **O que é:** Cabeçalho de requisição usado para **negociação de conteúdo**. O cliente avisa ao servidor **quais formatos de resposta** ele sabe ler e prefere receber.
* **Exemplo:**
  ```http
  Accept: application/json
  ```
  *(Se for um navegador abrindo uma página normal, costuma enviar algo como `Accept: text/html, application/xhtml+xml, application/xml;q=0.9, */*;q=0.8`.)*

### 3. `User-Agent`
* **O que é:** Cabeçalho de requisição que identifica **qual software cliente** está fazendo o pedido (navegador, sistema operacional, aplicativo, robô de busca ou Postman).
* **Para que serve:** Ajuda o servidor em estatísticas, compatibilidade e bloqueio de robôs abusivos (algumas APIs exigem um `User-Agent` preenchido para não bloquearem a requisição).
* **Exemplo:**
  ```http
  User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/120.0.0.0 Safari/537.36
  ```

### 4. `Request Method` (e o pseudo-cabeçalho `:method`)
* **Atenção didática muito importante!** Muita gente olha a aba **Network** do Google Chrome (DevTools) e vê `Request Method: GET` no topo, achando que ele é um cabeçalho comum como `Host` ou `Accept`. Mas há uma diferença técnica interessante:
  * **No HTTP/1.1:** O método **não é um cabeçalho**, ele vai logo na **primeira linha da requisição (*Request Line*)**, antes dos cabeçalhos: `GET /ws/01001000/json/ HTTP/1.1`.
  * **No Chrome DevTools:** A seção **General** exibe `Request Method` como um **resumo visual amigável** para o programador ver rapidamente qual foi o verbo usado, independente da versão do HTTP.
  * **No HTTP/2 e HTTP/3:** Como a primeira linha de texto foi eliminada pelo formato binário, o protocolo passou a enviar essa informação como um **pseudo-cabeçalho** (sempre começa com dois pontos): `:method: GET` (junto com `:path`, `:authority` e `:scheme`).

### 5. `Accept-Language`
* **O que é:** Cabeçalho de requisição que informa **qual idioma** o usuário prefere receber na resposta (usando códigos de idioma e região, além de pesos de preferência `q`).
* **Exemplo:**
  ```http
  Accept-Language: pt-BR, pt;q=0.9, en-US;q=0.8, en;q=0.7
  ```
  *(Tradução: "Prefiro Português do Brasil; se não tiver, serve Português; senão, Inglês americano; senão, qualquer Inglês".)*

### 6. `Content-Type`
* **O que é:** Cabeçalho de representação (pode aparecer tanto na **requisição** quanto na **resposta**). Ele diz **qual é o formato exato dos dados que estão viajando no Body**.
* **Por que é crucial no Back-end:** Se você mandar um JSON no Body de um `POST`, mas esquecer o `Content-Type` (ou mandar `text/plain`), o servidor Back-end pode não saber que aquilo é JSON e recusar ou falhar ao ler os dados!
* **Exemplo:**
  ```http
  Content-Type: application/json; charset=utf-8
  ```

### 7. `application/json`
* **O que é:** Não é o nome do cabeçalho em si, mas sim **o valor (MIME Type) mais usado em APIs modernas** dentro dos cabeçalhos `Content-Type` e `Accept`.
* **Significado:** Indica que o conteúdo segue o formato **JSON** (*JavaScript Object Notation*, padronizado na **RFC 8259**), que organiza dados em pares de `"chave": valor`, muito fácil de ler tanto por humanos quanto por qualquer linguagem de programação (JavaScript, Python, Java, C#, PHP, Go).

### 8. `Authorization` e o esquema `Bearer`
* **O que é `Authorization`:** Cabeçalho de requisição que carrega as **credenciais (provas de identidade)** do cliente para acessar rotas protegidas que exigem login/permissão.
* **O que é `Bearer` (RFC 6750):** É o esquema de autenticação mais comum em APIs modernas (especialmente com OAuth 2.0 e **JWT** — *JSON Web Token*). A palavra inglesa *Bearer* significa **"portador"**: quem estiver portando aquele token válido ganha acesso, como uma **pulseira VIP de show ou um crachá temporário**.
* **Exemplo:**
  ```http
  Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
  ```
  *(Outro esquema clássico é o `Basic`, que envia `usuario:senha` codificados em Base64 — hoje bem menos comum em apps modernos do que o `Bearer`.)*

### Exemplo Completo de Requisição HTTP/1.1 Juntando Tudo

```http
POST /api/alunos HTTP/1.1
Host: escola.exemplo.com
User-Agent: PostmanRuntime/7.36.0
Accept: application/json
Accept-Language: pt-BR
Content-Type: application/json
Authorization: Bearer meu-token-secreto-123

{
  "nome": "Lucas Andrade",
  "curso": "Programação Web Back-end"
}
```

---

## 5. Media Types / MIME Types (`application`, `text`, `video`, `image`, `vnd`)

Como o computador sabe que um monte de bytes vindos da internet deve ser aberto como página web, tocado como vídeo, exibido como foto ou baixado como arquivo PDF? **Não é pela extensão do arquivo (`.pdf`, `.jpg`)** — na Web, quem manda é o **MIME Type** (*Multipurpose Internet Mail Extensions*), oficialmente chamado de **Media Type** e registrado pela **IANA** (*Internet Assigned Numbers Authority*).

Toda vez que você vê um `Content-Type: image/png`, a estrutura é:
`tipo/subtipo` (e às vezes parâmetros extras, como `; charset=utf-8`).

Aqui estão as 5 categorias pedidas com exemplos reais usados no mercado:

### 1. `text` (Textos legíveis por humanos)
Dados compostos por texto que uma pessoa consegue abrir e ler em um editor de texto comum.
* `text/plain` — Texto puro sem formatação (`.txt`). É o padrão para arquivos de texto desconhecidos.
* `text/html` — Páginas Web escritas em HTML (`.html`, `.htm`).
* `text/css` — Folhas de estilo que deixam o site bonito (`.css`).
* `text/csv` — Planilhas simples com valores separados por vírgula (`.csv`).
* `text/calendar` — Arquivos de agenda/eventos iCalendar (`.ics`).

### 2. `application` (Dados estruturados para programas ou arquivos binários)
Dados feitos para serem processados por uma aplicação específica ou arquivos binários que não são apenas imagem/vídeo/áudio.
* `application/json` — Formato JSON usado pela imensa maioria das APIs REST (`.json`).
* `application/pdf` — Documentos portáteis Adobe PDF (`.pdf`).
* `application/zip` — Arquivos compactados ZIP (`.zip`).
* `application/octet-stream` — Dados binários genéricos/desconhecidos (`.bin`). Quando o servidor manda esse tipo, o navegador costuma baixar o arquivo em vez de tentar abri-lo na tela.
* `application/x-www-form-urlencoded` — Dados de formulários HTML tradicionais enviados no formato `chave=valor&outra=coisa`.

### 3. `image` (Imagens estáticas ou animadas)
* `image/jpeg` — Fotos e imagens comprimidas JPEG (`.jpg`, `.jpeg`).
* `image/png` — Imagens com transparência e alta nitidez PNG (`.png`).
* `image/gif` — Imagens animadas simples GIF (`.gif`).
* `image/webp` — Formato moderno WebP, mais leve para a Web (`.webp`).
* `image/svg+xml` — Imagens vetoriais baseadas em código XML (`.svg`) — não perdem qualidade ao dar zoom!

### 4. `video` (Arquivos de vídeo)
* `video/mp4` — Vídeos MP4 (`.mp4`), o formato mais compatível da Web.
* `video/webm` — Formato aberto WebM (`.webm`), muito usado em navegadores e streaming.
* `video/ogg` — Vídeos no contêiner aberto Ogg (`.ogv`).
* `video/x-msvideo` — Vídeos no formato clássico AVI (`.avi`).

### 5. `vnd` (Vendor-Specific — Formatos proprietários ou específicos de empresas/fornecedores)
O prefixo **`vnd.`** vem de *vendor* (fornecedor/fabricante). Ele aparece dentro do subtipo quando um formato pertence ou foi definido por uma empresa, organização ou padrão específico de API.
* `application/vnd.ms-excel` — Planilhas do Microsoft Excel antigo (`.xls`).
* `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` — Planilhas modernas do Microsoft Excel (`.xlsx`).
* `application/vnd.ms-powerpoint` — Apresentações antigas do PowerPoint (`.ppt`).
* `application/vnd.openxmlformats-officedocument.presentationml.presentation` — Apresentações modernas do PowerPoint (`.pptx`).
* `application/vnd.rar` — Arquivos compactados no formato proprietário RAR (`.rar`).
* `application/vnd.amazon.ebook` — Livros digitais do Kindle da Amazon (`.azw`).

---

## 6. Códigos de Status HTTP (1XX a 5XX) com Analogias

Quando o servidor responde, ele sempre manda um **número de 3 dígitos** chamado **Status Code**. Só pelo **primeiro dígito**, você já sabe o "humor" da resposta!

### Guia Rápido das 5 Famílias (Regra de Ouro para Leigos)

* **1XX — Informativo:** *"Recebi o começo, continua aí..."* (São raros de ver diretamente no dia a dia de APIs).
* **2XX — Sucesso:** *"Deu tudo certo!"*
* **3XX — Redirecionamento:** *"O que você quer não está aqui; vá para outro endereço ou use o que já tem guardado."*
* **4XX — Erro do Cliente:** *"A culpa foi do seu pedido!"* (Endereço errado, faltou senha, dados inválidos, sem permissão).
* **5XX — Erro do Servidor:** *"A culpa é minha (servidor)!"* (O código do Back-end quebrou, o banco caiu ou o servidor está lotado).

---

### Os 17 Códigos Mais Importantes Explicados com Analogias

#### Família 1XX (Informativos)
* **`100 Continue`** *(Continuar)*
  * **O que significa:** O servidor recebeu os cabeçalhos iniciais da requisição, conferiu que está tudo certo e avisa ao cliente: *"Pode mandar o corpo pesado (ex.: upload de um vídeo grande) agora!"*.
  * **Analogia:** Você liga para um amigo e pergunta *"Posso te mandar um áudio de 5 minutos agora?"*; ele responde *"Pode mandar!"* antes de você começar a gravar.

#### Família 2XX (Sucesso)
* **`200 OK`** *(Tudo certo)*
  * **O que significa:** Sucesso padrão. O servidor processou o pedido e devolveu o resultado (muito comum em `GET`).
  * **Analogia:** Você pede um café no balcão e o atendente entrega o café certinho na sua mão.
* **`201 Created`** *(Criado com sucesso)*
  * **O que significa:** O pedido deu certo e um **novo recurso foi criado** no servidor (muito comum após um `POST` de cadastro).
  * **Analogia:** Você preenche a ficha no cartório para fazer uma certidão de nascimento e o atendente responde: *"Pronto, seu registro novo acabou de ser criado com o número X!"*.
* **`204 No Content`** *(Sucesso, sem conteúdo)*
  * **O que significa:** A ação funcionou perfeitamente, mas o servidor não precisa devolver nada no corpo da resposta (muito comum após um `DELETE`).
  * **Analogia:** Você pede para o faxineiro jogar uma caixa velha fora. Ele joga e só faz um sinal de "joinha" 👍 — não tem nada para te devolver na mão.

#### Família 3XX (Redirecionamento)
* **`301 Moved Permanently`** *(Movido permanentemente)*
  * **O que significa:** A página ou rota mudou de endereço **para sempre**. Navegadores e buscadores (Google) devem atualizar seus links para o novo endereço.
  * **Analogia:** Sua padaria favorita fechou a loja da Rua A e colocou uma placa gigante: *"Nos mudamos EM DEFINITIVO para a Avenida B!"*.
* **`302 Found`** *(Encontrado / Redirecionamento temporário)*
  * **O que significa:** O recurso está em outro endereço **temporariamente**, mas no futuro você deve continuar tentando o endereço original.
  * **Analogia:** A entrada principal do prédio está em reforma hoje, então o porteiro coloca uma placa: *"Por enquanto, entre pela porta dos fundos"*.
* **`304 Not Modified`** *(Não modificado)*
  * **O que significa:** Usado para **cache** (economia de dados e velocidade). O cliente pergunta *"Esse arquivo mudou desde ontem?"* e o servidor responde: *"Não mudou nada, pode mostrar a cópia que você já tem salva aí!"*.
  * **Analogia:** Você passa na banca e pergunta ao jornaleiro se já saiu a edição nova da revista; ele responde *"Ainda é a mesma edição de ontem que você já tem em casa"*.

#### Família 4XX (Erros do Cliente)
* **`400 Bad Request`** *(Requisição inválida / malformada)*
  * **O que significa:** O servidor não entendeu o pedido ou encontrou dados inválidos enviados pelo cliente (ex.: JSON com vírgula faltando, campo obrigatório vazio, e-mail sem `@`).
  * **Analogia:** Você entrega um formulário todo rabiscado e ilegível no guichê, ou pede "uma pizza tamanho Azul". O atendente não consegue processar.
* **`401 Unauthorized`** *(Não autenticado)*
  * **O que significa:** Apesar do nome em inglês (*Unauthorized*), na prática significa **"Você não provou quem é"** (faltou fazer login, enviar o token ou o token venceu).
  * **Analogia:** Você tenta entrar numa festa fechada sem mostrar o convite nem documento. O segurança barra na porta: *"Quem é você? Cadê sua credencial?"*.
* **`403 Forbidden`** *(Proibido)*
  * **O que significa:** O servidor **sabe exatamente quem você é**, mas você **não tem permissão** para acessar aquilo.
  * **Analogia:** Você é funcionário comum da empresa e mostra seu crachá válido, mas tenta abrir a porta do cofre da diretoria. O sistema lê seu crachá e bloqueia: *"Sei que é o João, mas o João não pode entrar aqui!"*.
  * *(Resumo 401 vs. 403: **401 = Falta crachá** | **403 = Crachá errado para essa sala**).*
* **`404 Not Found`** *(Não encontrado)*
  * **O que significa:** O servidor está funcionando, mas não encontrou a página, rota ou item pedido (URL digitada errada ou ID inexistente).
  * **Analogia:** Você vai ao endereço certo do prédio, mas bate na porta da "Sala 999" e ela não existe no prédio.
* **`405 Method Not Allowed`** *(Método não permitido)*
  * **O que significa:** O endereço existe, mas você usou o verbo HTTP errado (ex.: tentou enviar um `DELETE` para uma rota que só aceita `GET`).
  * **Analogia:** Você chega no caixa eletrônico que **só faz saques** e tenta **depositar** um envelope nele. A máquina existe, mas aquela operação não é permitida ali.
* **`418 I'm a teapot`** *(Eu sou um bule de chá)*
  * **O que significa:** Código de brincadeira nascido em 1998 no protocolo fictício de cafeteiras (HTCPCP). Significa que você tentou mandar um **bule de chá** fazer **café**! Hoje é reservado na RFC 9110 e usado em *easter eggs* ou bloqueios bem-humorados de robôs.
  * **Analogia:** Você aperta o botão de "Café Expresso" num bule de chá inglês e ele responde ofendido: *"Com licença, eu sou um bule de chá, não faço café!"*.
* **`429 Too Many Requests`** *(Muitas requisições)*
  * **O que significa:** Você ultrapassou o limite de pedidos permitidos por segundo/minuto (*Rate Limiting*). Muito comum quando alunos colocam chamadas de API dentro de um `while` ou `for` infinito sem querer!
  * **Analogia:** Uma criança chamando *"Mãe! Mãe! Mãe! Mãe!"* 50 vezes em 10 segundos até a mãe falar: *"Para um pouco e respira antes de falar de novo!"*.

#### Família 5XX (Erros do Servidor)
* **`500 Internal Server Error`** *(Erro interno do servidor)*
  * **O que significa:** Erro genérico no código do Back-end. O pedido do cliente até parecia válido, mas alguma coisa quebrou lá dentro do servidor (ex.: erro de programação, divisão por zero, falha inesperada).
  * **Analogia:** Você fez o pedido certinho no restaurante, mas na hora de preparar, o cozinheiro derrubou a panela no chão e o fogão quebrou.
* **`502 Bad Gateway`** *(Gateway inválido)*
  * **O que significa:** Um servidor intermediário (proxy/gateway, como Cloudflare ou Nginx) repassou seu pedido para outro servidor lá atrás, mas recebeu uma resposta quebrada ou inválida dele.
  * **Analogia:** Você pergunta algo para a recepcionista (servidor da frente); ela liga para o gerente no almoxarifado (servidor de trás), mas a ligação está muda ou só faz ruído, e ela volta dizendo: *"Não consegui uma resposta válida lá de dentro"*.
* **`503 Service Unavailable`** *(Serviço indisponível)*
  * **O que significa:** O servidor está temporariamente fora do ar — geralmente por **manutenção programada** ou **sobrecarga extrema** (ex.: Black Friday ou venda de ingressos de show famoso).
  * **Analogia:** Você chega na loja, mas há uma placa na porta: *"Fechado temporariamente para manutenção / Lotação máxima, tente novamente mais tarde"*.

---

## 7. Analogias Completas para Fixação (Correio e Restaurante)

Para alunos leigos nunca mais esquecerem como todas as peças do HTTP se encaixam juntas, aqui estão duas analogias completas passo a passo:

### Analogia 1: O Sistema dos Correios (Carta e Encomenda)

Imagine que você (o **Cliente**) quer trocar informações com uma empresa em outra cidade (o **Servidor**):

* **URL (`https://...`):** É o **endereço completo do destinatário** (País, Cidade, Rua, Número, Sala). Sem endereço certo, dá erro `404`.
* **HTTPS:** É enviar a encomenda dentro de um **carro-forte blindado e lacrado**, em vez de um cartão-postal aberto que qualquer carteiro na rua pode ler.
* **Métodos HTTP:** É o **tipo de solicitação** no envelope:
  * `GET` = "Por favor, me mande uma cópia do documento X".
  * `POST` = "Aqui está um formulário preenchido para vocês cadastrarem".
  * `PUT` = "Substitua toda a minha ficha antiga por esta ficha nova completa".
  * `PATCH` = "Só risquem meu telefone antigo e anotem este número novo".
  * `DELETE` = "Podem destruir e jogar fora o arquivo X".
* **Headers (Cabeçalhos):** São as **etiquetas coladas por fora da caixa**:
  * `Host` = "Entregar especificamente para a empresa X dentro deste prédio comercial".
  * `Accept` = "Por favor, me responda por carta impressa (`application/json`), não em fita VHS".
  * `Accept-Language` = "Escreva a resposta em `pt-BR`".
  * `Content-Type` = "Atenção: dentro desta caixa há um objeto em formato JSON".
  * `Authorization: Bearer ...` = "Selo/chave especial provando que tenho autorização".
* **Body (Corpo):** É o **conteúdo físico que vai dentro da caixa** (o formulário preenchido, a foto, os dados JSON). No `GET`, o envelope vai vazio; no `POST`, vai recheado.
* **Status Code:** É o **carimbo de retorno dos Correios**:
  * `200` = Entregue e respondido com sucesso.
  * `301` = O destinatário mudou-se definitivamente de endereço.
  * `404` = Endereço não existe.
  * `503` = Agência fechada hoje para manutenção.

---

### Analogia 2: O Restaurante (Você, o Garçom e a Cozinha)

Esta é a analogia clássica de APIs e HTTP no mercado de tecnologia:

* **Você sentado na mesa = Cliente** (Navegador, App no celular, Frontend).
* **A Cozinha = Servidor Back-end + Banco de Dados** (onde as coisas são guardadas e preparadas, mas o cliente **não entra diretamente** por segurança e organização!).
* **O Garçom = Protocolo HTTP / API** (o mensageiro padronizado que entende o seu pedido, leva até a cozinha e traz o resultado de volta).
* **Os Métodos HTTP são suas ações com o garçom:**
  * `GET` = *"Garçom, me traz o cardápio (ou traz uma água)"*.
  * `POST` = *"Garçom, anota um pedido novo: 1 hambúrguer com batata"*.
  * `PUT` = *"Mudei de ideia, troca o prato inteiro por uma salada completa"*.
  * `PATCH` = *"No meu hambúrguer que já pedi, só troca o queijo por cheddar"*.
  * `DELETE` = *"Pode cancelar a sobremesa que pedi antes"*.
  * `OPTIONS` = *"Vocês aceitam vale-refeição e têm opção vegana?"*.
* **Os Cabeçalhos (Headers) são as preferências e regras do pedido:**
  * `Accept-Language: pt-BR` = *"Me atenda em português, por favor"*.
  * `Accept: application/json` = *"Quero a conta detalhada item por item, não só o valor riscado num guardanapo"*.
  * `Authorization: Bearer ...` = *"Aqui está minha pulseira VIP do camarote"*.
* **Os Status Codes são as respostas do garçom:**
  * `200 OK` = Garçom chega com o prato perfeito na mesa.
  * `201 Created` = Garçom volta da cozinha dizendo *"Pedido registrado na fila com a comanda #42!"*.
  * `400 Bad Request` = Você pede *"um suco de bife com chocolate sem açúcar mas bem doce"* — o garçom não consegue entender o pedido.
  * `401 Unauthorized` = Você tenta entrar na área VIP sem mostrar a pulseira.
  * `403 Forbidden` = Você mostra a pulseira normal, mas tenta entrar na cozinha dos chefs.
  * `404 Not Found` = *"Desculpe, esse prato não existe no cardápio (ou acabou hoje)"*.
  * `429 Too Many Requests` = Você fica estalando os dedos chamando o garçom 30 vezes por minuto e ele pede calma.
  * `500 Internal Server Error` = Deu problema na cozinha (acabou o gás / cozinheiro derrubou a panela).

---

## 8. APIs Públicas Gratuitas SEM Autenticação para Praticar

Uma das melhores formas de aprender HTTP na prática é testar APIs reais no navegador, no Postman/Insomnia ou via `fetch` no JavaScript. Todas as APIs abaixo são **gratuitas** e **não exigem chave de API (API Key) nem cadastro**.

### 1. ViaCEP (Consulta de CEP no Brasil)
Ótima para formulários de endereço e primeira aula de HTTP.
* **Método:** `GET`
* **URL exata de exemplo:**
  ```text
  https://viacep.com.br/ws/01001000/json/
  ```
* **O que retorna (JSON):**
  ```json
  {
    "cep": "01001-000",
    "logradouro": "Praça da Sé",
    "complemento": "lado ímpar",
    "unidade": "",
    "bairro": "Sé",
    "localidade": "São Paulo",
    "uf": "SP",
    "estado": "São Paulo",
    "regiao": "Sudeste",
    "ibge": "3550308",
    "gia": "1004",
    "ddd": "11",
    "siafi": "7107"
  }
  ```

---

### 2. BrasilAPI (Dados Públicos Brasileiros Unificados)
Projeto brasileiro *open source* super rápido que reúne CEP, bancos, CNPJ, feriados e municípios do IBGE.
* **Método:** `GET`
* **URL exata de exemplo 1 (CEP):**
  ```text
  https://brasilapi.com.br/api/cep/v1/01310100
  ```
* **O que retorna (JSON):**
  ```json
  {
    "cep": "01310100",
    "state": "SP",
    "city": "São Paulo",
    "neighborhood": "Bela Vista",
    "street": "Avenida Paulista",
    "service": "correios"
  }
  ```
* **URL exata de exemplo 2 (Municípios de SP):**
  ```text
  https://brasilapi.com.br/api/ibge/municipios/v1/SP
  ```
* **O que retorna (trecho do JSON):**
  ```json
  [
    {
      "nome": "Adamantina",
      "codigo_ibge": "3500105"
    },
    {
      "nome": "Adolfo",
      "codigo_ibge": "3500204"
    }
  ]
  ```

---

### 3. API de Localidades do IBGE (Governo Brasileiro)
API oficial do Instituto Brasileiro de Geografia e Estatística para listar estados, regiões e municípios do Brasil.
* **Método:** `GET`
* **URL exata de exemplo (Estado de São Paulo - código 35):**
  ```text
  https://servicodados.ibge.gov.br/api/v1/localidades/estados/35
  ```
  *(Para listar todos os estados: `https://servicodados.ibge.gov.br/api/v1/localidades/estados`)*
* **O que retorna (JSON):**
  ```json
  {
    "id": 35,
    "sigla": "SP",
    "nome": "São Paulo",
    "regiao": {
      "id": 3,
      "sigla": "SE",
      "nome": "Sudeste"
    }
  }
  ```

---

### 4. PokéAPI (Universo Pokémon)
Uma das APIs educativas mais amadas do mundo pelos alunos.
* **Método:** `GET`
* **URL exata de exemplo:**
  ```text
  https://pokeapi.co/api/v2/pokemon/ditto
  ```
  *(Também funciona por número ou outro nome, como `.../pokemon/1/` ou `.../pokemon/pikachu`.)*
* **O que retorna (trecho do JSON):**
  ```json
  {
    "id": 132,
    "name": "ditto",
    "base_experience": 101,
    "height": 3,
    "weight": 40,
    "abilities": [
      {
        "ability": {
          "name": "limber",
          "url": "https://pokeapi.co/api/v2/ability/7/"
        },
        "is_hidden": false,
        "slot": 1
      }
    ],
    "sprites": {
      "front_default": "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/132.png"
    }
  }
  ```

---

### 5. JSONPlaceholder (API Falsa para Testes de CRUD Completo)
Perfeita porque aceita não apenas `GET`, mas também simula `POST`, `PUT`, `PATCH` e `DELETE` (retornando códigos como `201 Created` e `200 OK` sem sujar um banco real!).
* **Método:** `GET` (ou `POST`, `PUT`, `PATCH`, `DELETE`)
* **URL exata de exemplo:**
  ```text
  https://jsonplaceholder.typicode.com/posts/1
  ```
* **O que retorna (JSON):**
  ```json
  {
    "userId": 1,
    "id": 1,
    "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
    "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
  }
  ```

---

### 6. Mais 4 APIs Divertidas Sem Autenticação (Bônus para Sala de Aula)

| API | Método | URL Exata de Exemplo | O que retorna |
| :--- | :--- | :--- | :--- |
| **Dog CEO API** | `GET` | `https://dog.ceo/api/breeds/image/random` | JSON com link de uma foto aleatória de cachorro (`{"message": "https://images.dog.ceo/...", "status": "success"}`) |
| **Cat Facts API** | `GET` | `https://catfact.ninja/fact` | JSON com uma curiosidade aleatória sobre gatos e o tamanho do texto (`{"fact": "...", "length": 90}`) |
| **Open-Meteo** | `GET` | `https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.41&current=temperature_2m,wind_speed_10m` | Previsão do tempo em JSON (ótima para ensinar **Query Parameters** na prática!) |
| **The Rick and Morty API** | `GET` | `https://rickandmortyapi.com/api/character/1` | JSON completo com dados e imagem do personagem Rick Sanchez |
| **HTTP Cats** | `GET` | `https://http.cat/404` | Retorna uma imagem divertida de gato ilustrando o status code HTTP pedido! |

---

## 9. Curiosidades Históricas da Web (HTTP 418 e a Origem do 404)

### 1. A História Épica do HTTP `418 I'm a teapot` ("Eu sou um bule de chá")

* **Como nasceu:** Em **1º de abril de 1998** (Dia da Mentira), a IETF publicou a **RFC 2324**, escrita de forma bem-humorada por **Larry Masinter**, definindo um protocolo fictício chamado **HTCPCP/1.0 (*Hyper Text Coffee Pot Control Protocol*)** — um protocolo para controlar e monitorar cafeteiras pela internet!
* **A piada:** Dentro dessa RFC, foi criado o código de erro **`418 I'm a teapot`**, dizendo que qualquer tentativa de mandar um bule de chá fazer café deve retornar o código 418 (e que o corpo da resposta *"PODE ser baixo e atarracado"*, em referência à cantiga infantil inglesa *"I'm a Little Teapot"*).
* **Quase foi apagado (Movimento `#Save418`):** Em **2017**, Mark Nottingham (presidente do grupo de trabalho de HTTP na IETF) propôs remover o código 418 de linguagens e bibliotecas como **Node.js** e **Go** para limpar os padrões. Um jovem programador de 15 anos, **Shane Brunswick**, criou o site **`save418.com`**, iniciando uma campanha viral com a hashtag **`#save418`**, defendendo que o 418 lembrava a todos que *"os processos por trás dos computadores ainda são feitos por seres humanos"*.
* **Final feliz na RFC 9110:** A comunidade venceu! Quando a especificação moderna **RFC 9110** foi publicada em junho de 2022, o código **418 foi oficialmente preservado como `Unused / Reserved` (Não utilizado / Reservado)** — garantindo que ninguém nunca possa usá-lo para outra coisa. Linguagens como **Go** (`http.StatusTeapot`), **Node.js** e bibliotecas **Python** mantêm o código como *easter egg*, o **Google** tem uma página especial em `google.com/teapot`, e o site **HTTP Cats** (`https://http.cat/418`) mostra um gatinho dentro de um bule!

### 2. O Mito vs. Realidade da Origem do Erro `404 Not Found`

* **A lenda urbana:** Circula há décadas na internet a história de que, no **CERN** (laboratório europeu na Suíça onde **Tim Berners-Lee** inventou a Web em 1989), existiria uma **"Sala 404"** onde ficava o servidor central e pessoas procuravam arquivos manualmente — quando não achavam, diziam *"Sala 404: arquivo não encontrado"*.
* **A verdade histórica:** Embora a história seja charmosa, **ela é falsa (um mito urbano)**! Não havia nenhuma "Sala 404" ligada a servidores da Web no CERN. Os códigos HTTP foram planejados de forma **lógica e sistemática em 3 dígitos**: o primeiro dígito `4` representa a classe de **erros do cliente** (`4xx`), e o `04` foi atribuído sequencialmente na arquitetura inicial do HTTP (ao lado de `400`, `401`, `402`, `403`), simplesmente para indicar que o recurso pedido não foi encontrado pelo servidor.

### 3. Dica Visual: O site `http.cat`

Para os alunos decorarem os códigos de status sem sofrimento, existe o projeto **`https://http.cat`**, que associa praticamente todos os códigos HTTP a fotos engraçadas de gatos expressando exatamente o sentimento daquele erro (por exemplo, `https://http.cat/200`, `https://http.cat/404`, `https://http.cat/418`, `https://http.cat/500`).

---

## 10. Quiz de Revisão — 15 Perguntas com Resposta e Explicação

Use este quiz em sala de aula (Kahoot, formulário ou debate em grupo) para testar os alunos:

---

### Pergunta 1
**O que significa dizer que o protocolo HTTP é *stateless* (sem estado)?**
- A) Ele só funciona quando o computador está sem internet.
- B) Cada requisição é independente e o servidor não guarda memória automática da requisição anterior.
- C) Ele não permite enviar arquivos ou imagens.
- D) Ele apaga o banco de dados depois de cada resposta.

> **Resposta correta:** **B**  
> **Explicação:** Por padrão, o HTTP trata cada pedido como se fosse o primeiro. Para lembrar que você está logado entre uma página e outra, aplicações usam Cookies ou Tokens (como `Authorization: Bearer ...`) enviados junto em cada requisição.

---

### Pergunta 2
**Qual foi o principal ganho de desempenho trazido pelo HTTP/2 em comparação ao HTTP/1.1?**
- A) Passar a usar apenas cartas físicas.
- B) Exigir que o usuário digite todas as senhas na URL.
- C) Multiplexação: enviar e receber vários arquivos ao mesmo tempo em uma única conexão, usando formato binário.
- D) Substituir totalmente a internet por Bluetooth.

> **Resposta correta:** **C**  
> **Explicação:** No HTTP/1.1, os pedidos em uma mesma conexão esperavam na fila (*head-of-line blocking*). O HTTP/2 trouxe a camada binária, compressão de cabeçalhos (HPACK) e multiplexação.

---

### Pergunta 3
**Qual é a principal diferença técnica do HTTP/3 em relação ao HTTP/1.1 e ao HTTP/2?**
- A) Ele volta a usar texto puro sem criptografia.
- B) Ele troca o transporte TCP pelo protocolo QUIC (sobre UDP), evitando que um pacote perdido trave todos os fluxos.
- C) Ele não usa códigos de status.
- D) Ele só funciona no navegador Internet Explorer.

> **Resposta correta:** **B**  
> **Explicação:** Mesmo com multiplexação, o HTTP/2 ainda sofria travamentos quando um pacote TCP se perdia. O HTTP/3 usa QUIC sobre UDP com fluxos independentes e TLS 1.3 integrado.

---

### Pergunta 4
**O que o HTTPS acrescenta ao protocolo HTTP?**
- A) Apenas velocidade de download 10x maior sem mudar nada na segurança.
- B) Criptografia, integridade dos dados e autenticação do servidor usando TLS.
- C) Um novo conjunto de métodos além de GET e POST.
- D) Acesso gratuito a qualquer API privada.

> **Resposta correta:** **B**  
> **Explicação:** O HTTPS é o HTTP trafegando dentro de uma camada criptografada (TLS), impedindo que terceiros leiam ou adulterem os dados no caminho e garantindo que o servidor é legítimo.

---

### Pergunta 5
**Na analogia do interruptor de luz ("apertar o botão de desligar 1 vez ou 5 vezes deixa a luz igualmente apagada"), qual conceito de HTTP estamos ilustrando?**
- A) Multiplexação.
- B) Negociação de conteúdo.
- C) Idempotência.
- D) Cacheamento.

> **Resposta correta:** **C**  
> **Explicação:** Um método é idempotente quando executá-lo múltiplas vezes com os mesmos dados produz o mesmo estado final no servidor que executá-lo uma única vez (como `GET`, `PUT` e `DELETE`).

---

### Pergunta 6
**Qual método HTTP NÃO é idempotente por natureza e, se repetido duas vezes por falha de rede, pode criar dois cadastros ou cobrar um pagamento duas vezes?**
- A) `GET`
- B) `DELETE`
- C) `OPTIONS`
- D) `POST`

> **Resposta correta:** **D**  
> **Explicação:** O `POST` é usado para criar novos recursos ou disparar ações com efeitos colaterais. Sem proteções extras (como uma `Idempotency-Key`), repetir o mesmo `POST` repete o efeito.

---

### Pergunta 7
**Qual é a diferença prática entre `PUT` e `PATCH`?**
- A) `PUT` busca dados e `PATCH` apaga dados.
- B) `PUT` substitui o recurso inteiro, enquanto `PATCH` aplica uma atualização parcial (apenas alguns campos).
- C) `PUT` só funciona na URL e `PATCH` só funciona sem internet.
- D) Não existe diferença; os dois fazem exatamente a mesma coisa segundo a RFC.

> **Resposta correta:** **B**  
> **Explicação:** No `PUT`, você envia a representação completa do recurso para substituir a antiga; no `PATCH`, você envia só o que mudou (ex.: apenas o novo telefone do cliente).

---

### Pergunta 8
**Um aluno quer enviar uma senha e um objeto JSON complexo com listas aninhadas para cadastrar um usuário. Onde esses dados devem ir?**
- A) Nos Query Parameters da URL (`?senha=123`).
- B) No Request Body (Corpo da requisição), usando método `POST` e HTTPS.
- C) No cabeçalho `Accept-Language`.
- D) No nome do método HTTP.

> **Resposta correta:** **B**  
> **Explicação:** Query Parameters ficam expostos na barra de endereço, histórico e logs, além de terem limite de tamanho e aceitarem apenas texto simples. Dados sensíveis, grandes ou estruturados devem ir no Body sobre HTTPS.

---

### Pergunta 9
**Você enviou um JSON no Body de uma requisição `POST`, mas o servidor Back-end reclamou que não conseguiu ler os dados. Qual cabeçalho provavelmente faltou configurar corretamente?**
- A) `Accept-Language: pt-BR`
- B) `Content-Type: application/json`
- C) `User-Agent: Chrome`
- D) `Host: localhost`

> **Resposta correta:** **B**  
> **Explicação:** O cabeçalho `Content-Type` avisa ao receptor qual é o formato do conteúdo que está no Body. Sem `application/json`, o servidor pode tratar o texto como texto puro (`text/plain`).

---

### Pergunta 10
**Por que o campo `Request Method` aparece na aba *Network* do Chrome DevTools, mas não é um cabeçalho tradicional no HTTP/1.1?**
- A) Porque é um bug do navegador.
- B) Porque no HTTP/1.1 o método fica na primeira linha da requisição (*Request Line*), e o DevTools mostra `Request Method` como resumo visual; já no HTTP/2 e HTTP/3 ele vira o pseudo-cabeçalho `:method`.
- C) Porque só existe no método `DELETE`.
- D) Porque ele pertence à camada física dos cabos de rede.

> **Resposta correta:** **B**  
> **Explicação:** O DevTools agrupa informações de resumo na seção *General* (`Request URL`, `Request Method`, `Status Code`) independentemente da versão do protocolo, enquanto no HTTP/2+ existem os pseudo-cabeçalhos iniciados com dois pontos (`:method`).

---

### Pergunta 11
**Em uma API protegida, o cliente precisa enviar o cabeçalho `Authorization: Bearer xyz123`. O que significa a palavra `Bearer`?**
- A) Que a senha está criptografada em texto simples do usuário e senha.
- B) Que o servidor deve traduzir a página para o inglês.
- C) "Portador": quem estiver de posse daquele token válido tem direito de acesso ao recurso.
- D) Que o arquivo enviado é uma imagem vetorial.

> **Resposta correta:** **C**  
> **Explicação:** Conforme a RFC 6750, um *Bearer Token* é uma credencial baseada em posse: quem porta o token (como uma pulseira VIP) consegue acessar a rota protegida até o token expirar ou ser revogado.

---

### Pergunta 12
**Para que serve o prefixo `vnd.` em um MIME Type como `application/vnd.ms-excel`?**
- A) Indica que o arquivo é um vídeo de alta definição (*Video Network Definition*).
- B) Indica que é um formato proprietário ou específico de um fornecedor/empresa (*vendor*).
- C) Indica que o arquivo foi deletado do servidor.
- D) Indica que o arquivo só pode ser aberto no Linux.

> **Resposta correta:** **B**  
> **Explicação:** Na padronização de Media Types da IANA, `vnd.` significa *vendor* e identifica formatos controlados por empresas ou organizações específicas, como `.xls`, `.xlsx`, `.pptx` e `.rar`.

---

### Pergunta 13
**Qual é a diferença exata entre os códigos de status `401 Unauthorized` e `403 Forbidden`?**
- A) `401` é erro do servidor e `403` é erro do cliente.
- B) `401` significa que o cliente não se autenticou ("quem é você? falta login/token"); `403` significa que o servidor sabe quem é o cliente, mas ele não tem permissão para acessar aquele recurso.
- C) `401` significa "página movida para sempre" e `403` significa "página não encontrada".
- D) Não há diferença; ambos significam que o servidor caiu.

> **Resposta correta:** **B**  
> **Explicação:** Na analogia do prédio: `401` é tentar entrar sem crachá/identificação; `403` é ter crachá válido de visitante, mas tentar entrar na sala restrita da diretoria.

---

### Pergunta 14
**Um aluno criou um laço de repetição (`for` / `while`) sem pausa para consultar a PokéAPI 500 vezes por segundo e a API começou a bloquear seus pedidos. Qual código de status ele provavelmente recebeu?**
- A) `201 Created`
- B) `304 Not Modified`
- C) `429 Too Many Requests`
- D) `502 Bad Gateway`

> **Resposta correta:** **C**  
> **Explicação:** O código `429 Too Many Requests` indica *Rate Limiting* — o cliente enviou pedidos demais em um curto intervalo de tempo e precisa diminuir o ritmo.

---

### Pergunta 15
**Sobre as curiosidades do HTTP: qual afirmação é VERDADEIRA?**
- A) O erro `404 Not Found` recebeu esse número por causa da famosa "Sala 404" onde ficavam os servidores do CERN.
- B) O código `418 I'm a teapot` foi criado em 1998 na RFC 2324 como uma brincadeira de 1º de abril sobre cafeteiras e hoje está reservado oficialmente na RFC 9110.
- C) O erro `500 Internal Server Error` significa que o aluno digitou a URL errada no navegador.
- D) O código `204 No Content` indica que o servidor falhou e não conseguiu processar o pedido.

> **Resposta correta:** **B**  
> **Explicação:** A história da "Sala 404" do CERN é um mito urbano; os códigos foram numerados por faixas lógicas (`4xx` = erro do cliente). Já o `418 I'm a teapot` nasceu na RFC 2324 (HTCPCP) em 1º de abril de 1998 e sobreviveu graças ao movimento `#Save418`, sendo reservado como *Unused* na RFC 9110.

---

## 11. Fontes Confiáveis e URLs de Referência

Todas as informações deste material foram baseadas e verificadas nas seguintes documentações oficiais, especificações técnicas e portais educacionais reconhecidos:

1. **MDN Web Docs — Visão geral do HTTP (PT-BR):**  
   https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Overview
2. **MDN Web Docs — HTTP Reference & Guides (EN):**  
   https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference
3. **MDN Web Docs — Métodos de requisição HTTP (PT-BR):**  
   https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Methods
4. **MDN Web Docs — Códigos de status de respostas HTTP (PT-BR):**  
   https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Status
5. **MDN Web Docs — HTTP Headers Reference (EN):**  
   https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers
6. **MDN Web Docs — MIME Types / Media Types (EN):**  
   https://developer.mozilla.org/en-US/docs/Web/HTTP/MIME_types
7. **IETF / RFC Editor — RFC 9110: HTTP Semantics (Semântica, Métodos, Idempotência, Status 418):**  
   https://www.rfc-editor.org/info/rfc9110
8. **IETF / RFC Editor — RFC 9112 (HTTP/1.1), RFC 9113 (HTTP/2) e RFC 9114 (HTTP/3):**  
   https://www.rfc-editor.org/info/rfc9112  
   https://www.rfc-editor.org/info/rfc9113  
   https://www.rfc-editor.org/info/rfc9114
9. **IETF / RFC Editor — RFC 2324: Hyper Text Coffee Pot Control Protocol (HTCPCP/1.0 - HTTP 418):**  
   https://www.rfc-editor.org/info/rfc2324
10. **IETF / RFC Editor — RFC 8259 (JSON / `application/json`) e RFC 6750 (Bearer Token Usage):**  
    https://www.rfc-editor.org/info/rfc8259  
    https://www.rfc-editor.org/info/rfc6750
11. **IANA — Official Media Types Registry:**  
    https://www.iana.org/assignments/media-types/media-types.xhtml
12. **Chrome DevTools Documentation — Network Panel:**  
    https://developer.chrome.com/docs/devtools/network
13. **Postman Learning Center — Parameters, Body Data & Request Headers:**  
    https://learning.postman.com/docs/use/send-requests/create-requests/parameters/  
    https://learning.postman.com/docs/use/send-requests/create-requests/request-headers/
14. **Alura Artigos — Protocolo HTTP, Métodos e Status Codes:**  
    https://www.alura.com.br/artigos/o-que-e-http  
    https://www.alura.com.br/artigos/metodos-de-requisicao-do-http
15. **freeCodeCamp News — HTTP Protocol Overview & Methods:**  
    https://www.freecodecamp.org/news/what-is-http-protocol-overview-for-beginners/  
    https://www.freecodecamp.org/news/learn-http-methods-get-post-delete-update-leaflet/
16. **HTTP Cats (Referência Visual de Status Codes):**  
    https://http.cat
17. **Wikipedia — HTTP 404 (Mito da Sala 404 vs. História) e HTCPCP:**  
    https://en.wikipedia.org/wiki/HTTP_404  
    https://en.wikipedia.org/wiki/Hyper_Text_Coffee_Pot_Control_Protocol
18. **Documentação Oficial das APIs Públicas Testáveis:**  
    * ViaCEP: https://viacep.com.br/  
    * BrasilAPI: https://brasilapi.com.br/  
    * IBGE Serviço de Dados: https://servicodados.ibge.gov.br/api/docs/  
    * PokéAPI: https://pokeapi.co/docs/v2.html  
    * JSONPlaceholder: https://jsonplaceholder.typicode.com/  
    * Dog CEO API: https://dog.ceo/dog-api/  
    * Cat Facts API: https://catfact.ninja/  
    * Open-Meteo: https://open-meteo.com/  
    * The Rick and Morty API: https://rickandmortyapi.com/
