# Pesquisa Didática — Aula 2: Ambiente de Desenvolvimento, Dependências e Primeiro Servidor Flask

> **Público-alvo:** Alunos iniciantes e leigos em programação (sem conhecimento prévio técnico).  
> **Objetivo do material:** Servir de base didática completa, clara e confiável para a Aula 2 de Programação Web Back-end, explicando o que é um ambiente de desenvolvimento, como instalar o Python no Windows, como usar uma IDE e o terminal sem medo, como gerenciar bibliotecas com `pip`, `PyPI`, `requirements.txt` e `venv`, como criar e entender linha a linha o primeiro servidor com Flask em `localhost`, além de erros comuns, curiosidades numéricas com fontes e um quiz com 15 questões comentadas.

---

## Sumário

1. [O que é Ambiente de Desenvolvimento (IDE, Editor, Terminal, Interpretador)](#1-o-que-é-ambiente-de-desenvolvimento-ide-editor-terminal-interpretador)
2. [Instalação e Configuração do Python no Windows (PATH e Verificação de Versão)](#2-instalação-e-configuração-do-python-no-windows-path-e-verificação-de-versão)
3. [Recursos e Interfaces de uma IDE](#3-recursos-e-interfaces-de-uma-ide)
4. [Terminal sem Medo: Comandos Básicos (`cd`, `dir`/`ls`, `mkdir`, `python --version`)](#4-terminal-sem-medo-comandos-básicos-cd-dirls-mkdir-python---version)
5. [Bibliotecas e Gerenciamento de Dependências (`pip`, PyPI, `pip install`, `requirements.txt` e `venv`)](#5-bibliotecas-e-gerenciamento-de-dependências-pip-pypi-pip-install-requirementstxt-e-venv)
6. [O que é Framework, o que é o Flask e o "Olá, Mundo!" Linha a Linha](#6-o-que-é-framework-o-que-é-o-flask-e-o-olá-mundo-linha-a-linha)
7. [`localhost`, `127.0.0.1` e Portas](#7-localhost-127001-e-portas)
8. [Erros Comuns de Iniciantes e Como Resolver](#8-erros-comuns-de-iniciantes-e-como-resolver)
9. [Curiosidades e Números do Ecossistema Python e Flask](#9-curiosidades-e-números-do-ecossistema-python-e-flask)
10. [Quiz de Fixação: 15 Perguntas com Resposta e Explicação Simples](#10-quiz-de-fixação-15-perguntas-com-resposta-e-explicação-simples)
11. [Fontes Consultadas](#11-fontes-consultadas)

---

## 1. O que é Ambiente de Desenvolvimento (IDE, Editor, Terminal, Interpretador)

Na Aula 1, vimos que o Back-end funciona como a **cozinha** de um restaurante. Mas, antes de cozinhar qualquer prato, você precisa de uma **cozinha montada**: bancada limpa, fogão ligado, gaveta de utensílios e espaço para guardar os ingredientes.

Na programação, chamamos essa "cozinha montada" no seu computador de **Ambiente de Desenvolvimento**: o conjunto de programas e ferramentas instalados na sua máquina para que você consiga **escrever, organizar, testar e executar** códigos.

Para um aluno iniciante, quatro peças formam a base desse ambiente. Veja como cada uma funciona:

### A) O Editor de Código ("A bancada de preparo")
Um **editor de código** é o programa onde você digita as linhas do seu programa.
* Em teoria, você até conseguiria escrever Python no Bloco de Notas do Windows, mas seria como tentar cortar legumes no braço do sofá: desconfortável e fácil de errar.
* Um editor de código foi feito para programar: ele **colore as palavras** para facilitar a leitura, **numera as linhas**, **fecha parênteses e aspas automaticamente** e **sugere comandos** enquanto você digita.
* **Exemplo famoso:** **Visual Studio Code (VS Code)** — muito leve e personalizável por meio de extensões.

### B) A IDE (*Integrated Development Environment* — "A cozinha completa equipada")
**IDE** significa **Ambiente de Desenvolvimento Integrado**. Enquanto o editor de código foca principalmente em escrever o texto do programa (e ganha novos poderes com extensões), uma **IDE** já vem de fábrica com praticamente tudo integrado em uma única janela:
* Editor de código inteligente;
* Terminal embutido para executar comandos;
* Depurador (*debugger*) para investigar erros passo a passo;
* Gerenciador de pastas e projetos;
* Ferramentas extras (integração com banco de dados, controle de versão Git, testes, cliente de API etc.).
* **Exemplos:** **PyCharm** (muito popular para Python), **IDLE / Thonny** (simples, voltados a iniciantes) e ambientes completos didáticos como o **DEV CODE** (que reúne editor, terminal, explorador de arquivos, cliente de API e visualização de banco de dados no mesmo lugar).

### C) O Terminal ("O fogão onde tudo acontece")
O **Terminal** (também chamado de **Prompt de Comando / CMD**, **PowerShell** no Windows ou *Shell* no Linux/macOS) é uma janela baseada em texto onde você conversa diretamente com o sistema operacional digitando comandos, em vez de clicar com o mouse.
* É no terminal que você liga o servidor, instala bibliotecas novas, cria pastas rapidamente e vê mensagens de erro ou avisos do seu sistema.

### D) O Interpretador Python ("O chef que lê a receita e executa")
O computador não entende português e nem entende código Python diretamente no formato de texto humano; ele só entende sinais elétricos (zeros e uns).
* O **Interpretador Python** é o programa tradutor que **lê o seu arquivo `.py` linha por linha** e traduz cada instrução para que o computador consiga executá-la na hora.
* Sem o interpretador instalado, o seu arquivo Python é apenas um "papel com receita escrita" que ninguém sabe preparar.

### Resumo Visual Rápido

| Peça do Ambiente | Analogia da Cozinha | Papel Técnico |
| :--- | :--- | :--- |
| **Editor de Código** | A bancada organizada | Onde você escreve e edita os arquivos de código |
| **IDE** | A cozinha completa integrada | Junta editor, terminal, depurador e ferramentas em uma única tela |
| **Terminal** | O fogão / painel de controle | Onde você digita comandos para rodar programas e instalar pacotes |
| **Interpretador** | O chef tradutor | Lê o código Python e faz o computador executá-lo |

---

## 2. Instalação e Configuração do Python no Windows (PATH e Verificação de Versão)

Para programar em Python no Windows, não basta baixar a IDE: você precisa instalar o **interpretador oficial do Python**.

### Passo a passo da instalação no Windows
1. **Acesse o site oficial:** Vá em [python.org/downloads](https://www.python.org/downloads/) e clique no botão amarelo para baixar a versão estável mais recente para Windows.
2. **Execute o instalador:** Dê um duplo clique no arquivo `.exe` baixado.
3. **Atenção máxima à primeira tela — A caixinha do PATH:**
   Na parte inferior da primeira janela do instalador, existe uma caixa de seleção muito importante:
   > ☑️ **Add python.exe to PATH** *(ou "Add Python to PATH")*
   **Marque essa opção ANTES de clicar em "Install Now"!**
4. **Conclua a instalação:** Clique em **Install Now** e aguarde finalizar.

> **Nota sobre o lançador `py`:** De acordo com a documentação oficial do Python para Windows, o instalador também instala o **Python Launcher (`py`)**, um atalho especial que funciona no terminal do Windows mesmo quando existem várias versões de Python instaladas na máquina.

### Afinal, o que é esse tal de PATH? (Analogia Simples)
Imagine que você tem uma caixa de ferramentas guardada na prateleira do fundo da garagem. Se você pedir para alguém "me traga o martelo", a pessoa precisa saber em qual pasta/prateleira procurar.

No Windows, o **PATH** (ou *variável de ambiente Path*) é uma **lista de endereços favoritos** onde o sistema procura programas automaticamente sempre que você digita um comando no terminal.
* **Com o Python no PATH:** você pode abrir o terminal em qualquer pasta e digitar apenas `python --version` — o Windows consulta a lista do PATH, encontra o Python e roda na hora.
* **Sem o Python no PATH:** o Windows não faz ideia de onde o programa foi instalado e responde com um erro dizendo que `'python' não é reconhecido`.

### Como verificar se a instalação funcionou?
1. Abra o **Prompt de Comando** ou **PowerShell** (aperte a tecla `Windows`, digite `cmd` ou `PowerShell` e aperte `Enter`). *(Importante: se o terminal já estava aberto antes da instalação, feche e abra um novo).*
2. Digite um dos comandos abaixo e aperte `Enter`:
   ```cmd
   python --version
   ```
   *(Ou no Windows, caso `python` não responda, teste `py --version`).*
3. **Resultado esperado:** algo parecido com `Python 3.13.x` (o número da versão instalada). Se apareceu a versão, o Python está pronto para uso!

### E se eu esqueci de marcar o PATH na hora de instalar?
Você tem dois caminhos fáceis para resolver:
* **Jeito mais simples para iniciantes:** rodar o instalador novamente, escolher **Modify** (ou desinstalar e instalar de novo) e garantir que a opção **Add python.exe to PATH** esteja marcada.
* **Jeito manual nas Variáveis de Ambiente:**
  1. Aperte a tecla `Windows` e pesquise por **"Editar as variáveis de ambiente do sistema"** (*Edit the system environment variables*).
  2. Clique em **Variáveis de Ambiente...**.
  3. Em *Variáveis do usuário* (ou *do sistema*), selecione **`Path`** e clique em **Editar...**.
  4. Clique em **Novo** e adicione o caminho da pasta onde o Python foi instalado (em instalações padrão por usuário, costuma ficar em `%LocalAppData%\Programs\Python\Python3XX\`) e também a subpasta `\Scripts\` (onde fica o `pip`).
  5. Clique em **OK** em todas as janelas e **reinicie o terminal**.

---

## 3. Recursos e Interfaces de uma IDE

Quando um iniciante abre uma IDE pela primeira vez (seja o **VS Code**, o **PyCharm** ou um ambiente didático integrado como o **DEV CODE**), a tela cheia de botões pode intimidar. Mas tudo fica simples quando entendemos que a interface é dividida em poucos blocos lógicos:

```text
+-------------------------------------------------------------------------+
| Barra Superior: Menus (Arquivo, Editar, Executar) e Botão "Play" (Run)  |
+----------------+--------------------------------------------------------+
|                |  Abas dos arquivos abertos: [ app.py ] [ reqs.txt ]    |
|  EXPLORADOR    +--------------------------------------------------------+
|  DE ARQUIVOS   |                                                        |
|                |  EDITOR DE CÓDIGO                                      |
|  > meu-projeto |  1  from flask import Flask                            |
|    - app.py    |  2  app = Flask(__name__)                              |
|    - reqs.txt  |  3  ...                                                |
|    > .venv     |                                                        |
|                +--------------------------------------------------------+
|                |  TERMINAL INTEGRADO (e Saída / Depurador)              |
|                |  (.venv) C:\meu-projeto> flask run                     |
|                |   * Running on http://127.0.0.1:5000                   |
+----------------+--------------------------------------------------------+
| Barra de Status: Linha/Coluna | Versão do Python (.venv) | Erros/Avisos |
+-------------------------------------------------------------------------+
```

### Principais partes e recursos da interface
1. **Explorador de Arquivos (Painel Lateral / "A Despensa"):**
   Mostra todas as pastas e arquivos do seu projeto em formato de árvore. É por ali que você cria novos arquivos (como `app.py`), renomeia pastas e alterna entre os documentos do projeto.
2. **Editor de Código (Área Principal / "A Bancada"):**
   Onde você escreve o código. Possui recursos indispensáveis:
   * **Destaque de sintaxe (*Syntax Highlighting*):** pinta comandos, textos e números com cores diferentes para seus olhos baterem no código e já identificarem o que é o quê (e perceberem rapidamente se você esqueceu de fechar uma aspa!).
   * **Autocompletar (*IntelliSense / Autocomplete*):** conforme você digita, a IDE sugere o resto do comando, evitando erros de digitação.
   * **Numeração de linhas e sublinhado de erros:** mostra exatamente em qual linha está um problema (sublinhado em vermelho ou amarelo).
3. **Terminal Integrado ("O Fogão Embutido"):**
   Geralmente fica na parte de baixo da janela. Em vez de ficar alternando entre a IDE e outra janela preta separada, você digita comandos (`pip install`, `python app.py`, `flask run`) ali mesmo, já dentro da pasta certa do projeto.
4. **Depurador (*Debugger* — "A Lupa de Investigação"):**
   Permite colocar um ponto de parada (*breakpoint* — geralmente uma bolinha vermelha ao lado do número da linha, ou pressionando `F9` no VS Code) para pausar o programa no meio da execução e inspecionar o valor de cada variável passo a passo.
5. **Barra de Status e Ferramentas Extras:**
   * Na barra inferior, a IDE costuma exibir qual **interpretador Python** está selecionado (muito útil para conferir se o `.venv` está ativo!).
   * Ambientes modernos ou educacionais completos (como o **DEV CODE** ou IDEs com extensões) também oferecem abas integradas para **Cliente de API** (testar rotas sem precisar do navegador), **Visualizador de Banco de Dados** e **Controle de Versão (Git)**.

---

## 4. Terminal sem Medo: Comandos Básicos (`cd`, `dir`/`ls`, `mkdir`, `python --version`)

Muita gente trava ao ver uma tela preta piscando um cursor. Mas o terminal não é nada misterioso: ele faz **exatamente as mesmas coisas que você faz clicando com o mouse no Explorador de Arquivos** (abrir pastas, criar pastas, ver o que tem dentro), só que escrevendo ordens curtas.

Aqui estão os 4 comandos essenciais para sobreviver à Aula 2 (e a qualquer projeto Back-end):

### 1. `mkdir` (*Make Directory* — "Criar uma nova pasta")
Equivalente a clicar com o botão direito > *Novo > Pasta*.
```cmd
mkdir meu_primeiro_site
```
* Cria uma pasta chamada `meu_primeiro_site` dentro do local onde você está agora.
* *Dica:* Evite espaços e acentos em nomes de pastas de programação (use `meu_site` ou `meu-site` em vez de `Meu Site Programação`).

### 2. `cd` (*Change Directory* — "Entrar ou sair de uma pasta")
Equivalente a dar duplo clique para abrir uma pasta (ou clicar em "Voltar").
```cmd
cd meu_primeiro_site
```
* Entra na pasta `meu_primeiro_site`.
* Para **voltar uma pasta acima** (sair da pasta atual):
  ```cmd
  cd ..
  ```
* No Windows (`cmd`), se a pasta estiver em outro disco (como `D:`), use `/d`:
  ```cmd
  cd /d D:\Projetos\aula02
  ```

### 3. `dir` (CMD do Windows) e `ls` (PowerShell, Linux, macOS, Git Bash) — "Olhar o que tem dentro da pasta"
Equivalente a abrir a pasta e olhar a lista de arquivos e subpastas lá dentro.
* No **Prompt de Comando (`cmd`)** do Windows:
  ```cmd
  dir
  ```
* No **PowerShell** (Windows moderno), **Linux**, **macOS** ou **Git Bash**:
  ```bash
  ls
  ```
  *(No PowerShell do Windows, tanto `dir` quanto `ls` funcionam!).*

### 4. `python --version` — "Qual Python está instalado aqui?"
Pergunta ao terminal qual versão do interpretador Python está disponível.
```cmd
python --version
```
*(Ou `py --version` no Windows).*

### Tabela Resumo + Atalhos que Salvam Tempo

| Comando | O que faz na prática | Equivalente com o Mouse |
| :--- | :--- | :--- |
| `mkdir nome` | Cria uma pasta chamada `nome` | Botão direito > Nova Pasta |
| `cd nome` | Entra na pasta `nome` | Duplo clique na pasta |
| `cd ..` | Volta para a pasta anterior ("sobe um nível") | Botão "Voltar / Acima" |
| `dir` / `ls` | Lista arquivos e pastas do diretório atual | Olhar o conteúdo da pasta |
| `python --version` | Mostra a versão do Python instalada | Conferir programa instalado |
| `cls` (Win) / `clear` (Mac/Linux) | Limpa a sujeira visual da tela do terminal | — |

**Dois truques de ouro no terminal:**
* **Tecla `Tab`:** começou a digitar o nome de uma pasta (`cd meu_p...`)? Aperte `Tab` que o terminal completa o nome sozinho!
* **Seta para Cima (`↑`):** repete os últimos comandos que você já digitou, sem precisar escrever tudo de novo.

---

## 5. Bibliotecas e Gerenciamento de Dependências (`pip`, PyPI, `pip install`, `requirements.txt` e `venv`)

> *"Ninguém faz um bolo plantando o trigo."*

Se você quiser assar um bolo em casa, você não planta o trigo, colhe, mói a farinha e fabrica o fermento do zero. Você vai ao mercado e compra os ingredientes já prontos e testados para focar na receita do seu bolo.

Na programação é igual:

### O que são Bibliotecas (ou Pacotes)?
**Bibliotecas** (também chamadas de **pacotes** ou **dependências**) são conjuntos de códigos prontos, escritos e testados por outras pessoas programadoras, que você pode trazer para dentro do seu projeto para resolver problemas comuns (como criar um site, ler planilhas, enviar e-mails ou conectar a um banco de dados) sem precisar reinventar a roda.

### O que é o PyPI? ("O Supermercado Oficial")
O **PyPI** (*Python Package Index*, em [pypi.org](https://pypi.org/)) é o **repositório oficial e gratuito** de bibliotecas da comunidade Python. Pense nele como o grande "supermercado central" (ou a "loja de aplicativos") onde ficam armazenados centenas de milhares de pacotes Python publicados por desenvolvedores e empresas do mundo todo.

### O que é o `pip` e o comando `pip install`? ("O Entregador")
O **`pip`** (*Pip Installs Packages*) é o **gerenciador oficial de pacotes do Python** — ele já vem instalado junto com as versões modernas do Python.
* Se o **PyPI** é o supermercado, o **`pip`** é o **entregador**: você dá o comando no terminal, ele vai até o PyPI na internet, baixa o pacote escolhido (e tudo o que esse pacote precisa para funcionar) e instala no seu projeto.
* Exemplo para instalar o Flask:
  ```bash
  pip install flask
  ```
  *(Dica da documentação oficial do Python: em alguns computadores, usar `python -m pip install flask` ou `py -m pip install flask` garante que você está usando exatamente o `pip` do Python ativo).*

### O que é o Ambiente Virtual (`venv`)? ("Uma Cozinha Só Sua")
Imagine que você está preparando dois projetos diferentes no mesmo computador:
* O **Projeto A** (de 2023) precisa da biblioteca `X` na **versão 1.0**.
* O **Projeto B** (novo, de hoje) precisa da mesma biblioteca `X`, mas na **versão 2.0** (que mudou várias regras e quebra o Projeto A).

Se você instalar tudo direto no Python global do computador, um projeto vai atropelar o outro!

A solução nativa do Python é o **`venv`** (*Virtual Environment*, ou Ambiente Virtual).
* **Analogia:** em vez de misturar todos os ingredientes de todas as festas na mesma bancada gigante, o `venv` cria **uma cozinha isolada, fechada e exclusiva para cada projeto**. O que você instala dentro do `venv` do Projeto B não afeta o Projeto A e nem bagunça o sistema operacional.

#### Como usar o `venv` na prática (passo a passo dentro da pasta do projeto):
1. **Criar o ambiente virtual** (só precisa fazer uma vez por projeto):
   * No Windows:
     ```cmd
     python -m venv .venv
     ```
     *(ou `py -m venv .venv` — é convenção usar o nome `.venv` ou `venv`)*.
   * No macOS/Linux:
     ```bash
     python3 -m venv .venv
     ```
2. **Ativar o ambiente virtual** (sempre que for trabalhar no projeto):
   * No Windows (Prompt de Comando / CMD):
     ```cmd
     .venv\Scripts\activate
     ```
   * No Windows (PowerShell):
     ```powershell
     .venv\Scripts\Activate.ps1
     ```
   * No macOS/Linux:
     ```bash
     source .venv/bin/activate
     ```
   * **Como saber se deu certo?** O nome `(.venv)` aparece entre parênteses no começo da linha do terminal, assim:
     ```text
     (.venv) C:\Users\Aluno\meu-projeto>
     ```
3. **Desativar quando terminar** (opcional, ou basta fechar o terminal):
   ```bash
   deactivate
   ```

### O que é o `requirements.txt`? ("A Lista de Compras da Receita")
Quando você envia seu código para um colega, para o professor ou para um servidor na nuvem, você **não** envia a pasta `.venv` inteira (ela é pesada e cheia de arquivos de sistema). Em vez disso, você envia apenas uma **lista de compras** dizendo exatamente quais bibliotecas e versões aquele projeto usa. Essa lista é um arquivo de texto chamado **`requirements.txt`**.

* **Como gerar a lista** (a partir do que já está instalado no seu `.venv`):
  ```bash
  pip freeze > requirements.txt
  ```
  O conteúdo gerado fica parecido com:
  ```text
  blinker==1.9.0
  click==8.1.8
  Flask==3.1.0
  itsdangerous==2.2.0
  Jinja2==3.1.5
  Werkzeug==3.1.3
  ```
* **Como outra pessoa instala tudo igual no computador dela** (após criar e ativar o próprio `.venv`):
  ```bash
  pip install -r requirements.txt
  ```
  Com um único comando, o `pip` lê a lista de compras inteira e deixa a cozinha da outra pessoa idêntica à sua!

---

## 6. O que é Framework, o que é o Flask e o "Olá, Mundo!" Linha a Linha

### O que é um Framework?
Uma **biblioteca** é como uma ferramenta avulsa (uma batedeira, um termômetro) que você chama quando precisa.  
Já um **framework** é um **kit completo com estrutura e regras prontas** para construir um tipo de sistema — como um "chassi de carro" ou uma "cozinha profissional pré-montada" onde o fogão, a pia e a coifa já estão ligados, e você só precisa criar os pratos (as regras do seu negócio).

Sem um framework web, para fazer um servidor em Python do zero você teria que lidar manualmente com conexões de rede, interpretar texto bruto do protocolo HTTP, separar cabeçalhos, gerenciar rotas etc. O framework faz toda essa parte pesada e repetitiva por você.

### O que é o Flask?
O **Flask** é um **microframework web em Python** (mantido pela equipe da *Pallets Projects*, criado originalmente por Armin Ronacher em 2010).
* **Por que "micro"?** Não significa que ele é fraco ou só serve para brinquedos! "Micro" significa que o núcleo dele é **enxuto, simples e direto ao ponto**. Ele não força você a usar um banco de dados específico ou dezenas de ferramentas que você ainda não precisa. Conforme o projeto cresce, você adiciona apenas as extensões que desejar.
* **O que vem por baixo do capô:** o Flask se apoia em dois pilares famosos do Python:
  1. **Werkzeug:** cuida da comunicação HTTP (receber requisições do navegador, ler endereços/rotas e devolver respostas).
  2. **Jinja2:** motor de modelos (*templates*) que permite misturar HTML com dados vindos do Python para montar páginas dinâmicas.

### Primeiro Servidor: "Olá, Mundo!" em Flask — Explicado Linha a Linha

Crie um arquivo chamado **`app.py`** dentro da pasta do seu projeto (com o `.venv` ativado e o Flask instalado via `pip install flask`).

> ⚠️ **Regra importante da documentação oficial do Flask:** **NUNCA** dê ao seu arquivo o nome `flask.py`! Se fizer isso, o Python vai tentar importar o seu próprio arquivo em vez da biblioteca oficial do Flask e vai dar erro. Use sempre `app.py` (ou `main.py`).

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def ola_mundo():
    return "<h1>Olá, Mundo!</h1><p>Meu primeiro servidor Back-end está no ar!</p>"

if __name__ == "__main__":
    app.run(debug=True)
```

Vamos destrinchar **cada linha** sem pular nada:

1. **`from flask import Flask`**
   * *"Ei Python, vá lá no pacote `flask` que instalamos com o `pip` e traga a ferramenta principal chamada `Flask` (com F maiúsculo) para eu usar neste arquivo."*
2. **`app = Flask(__name__)`**
   * Aqui estamos **criando nossa aplicação web** (ligando o motor do restaurante) e guardando ela dentro de uma variável chamada `app`.
   * O `__name__` é uma variável especial automática do Python que diz ao Flask: *"esta aplicação mora exatamente neste arquivo/pasta aqui"*, ajudando o Flask a localizar outros arquivos do projeto no futuro.
3. **`@app.route("/")`**
   * Esse símbolo `@` é um **decorador** em Python. Pense nele como uma **placa de endereço ou botão de cardápio**: ele avisa ao servidor que, sempre que alguém acessar a rota `"/"` (a página inicial/raiz do site, logo depois do endereço principal), a função logo abaixo deve ser executada.
   * Se fosse `@app.route("/sobre")`, responderia quando o usuário acessasse `/sobre`.
4. **`def ola_mundo():`**
   * `def` vem de *define* (definir). Estamos criando uma **função** — um bloquinho de código com nome `ola_mundo` que guarda o que o servidor deve fazer quando alguém bater na rota `"/"`. Note os dois pontos `:` no final!
5. **`    return "<h1>Olá, Mundo!</h1><p>Meu primeiro servidor Back-end está no ar!</p>"`**
   * Repare nos **4 espaços no começo da linha** (indentação): isso mostra ao Python que esta linha está *dentro* da função `ola_mundo`.
   * A palavra `return` é a **Resposta (*Response*)** que o servidor envia de volta para o navegador do cliente. Aqui estamos devolvendo um pequeno texto HTML que o navegador vai exibir na tela.
6. **`if __name__ == "__main__":`**
   * É uma checagem padrão do Python que significa: *"Só execute o bloco abaixo se este arquivo tiver sido rodado diretamente no terminal (por exemplo, `python app.py`)"*.
7. **`    app.run(debug=True)`**
   * Liga o servidor web local para ficar escutando pedidos!
   * O `debug=True` ativa o **modo de desenvolvimento**: se você alterar o texto do código e salvar o arquivo, o servidor reinicia sozinho sem precisar parar e rodar de novo, além de mostrar mensagens de erro detalhadas caso algo falhe. *(Importante: nunca deixe `debug=True` em um site real aberto na internet por segurança, mas durante as aulas ele é ótimo!).*

#### Como rodar o servidor no terminal?
Você tem duas formas principais (com o `.venv` ativo na pasta do arquivo `app.py`):
* **Forma 1 (CLI oficial do Flask):**
  ```bash
  flask run
  ```
  *(Se o arquivo tiver outro nome, como `servidor.py`, use `flask --app servidor run`. Para ativar o modo debug pela CLI, use `flask run --debug`).*
* **Forma 2 (Executando direto com Python, quando há `app.run()` no final):**
  ```bash
  python app.py
  ```

No terminal aparecerá algo como:
```text
 * Serving Flask app 'app'
 * Running on http://127.0.0.1:5000
Press CTRL+C to quit
```
*(Para desligar o servidor no terminal, aperte **`Ctrl + C`**).*

---

## 7. `localhost`, `127.0.0.1` e Portas

Quando você roda o Flask e vê `Running on http://127.0.0.1:5000`, parece um código secreto. Mas é muito simples de entender se usarmos uma analogia de endereço residencial:

### `localhost` e `127.0.0.1` = "O endereço da sua própria casa"
Quando você acessa `google.com`, o seu navegador sai pela internet até os servidores do Google em outro lugar do mundo.
Já quando você digita **`http://localhost:5000`** ou **`http://127.0.0.1:5000`**:
* **`127.0.0.1`** é o **endereço IP de *loopback*** (retorno em laço). É uma regra universal das redes de computadores: qualquer pedido enviado para `127.0.0.1` **não sai para a internet** — o sistema operacional dá meia-volta e entrega o pedido para o **seu próprio computador**.
* **`localhost`** é apenas o **apelido amigável** (nome de *host*) que aponta exatamente para `127.0.0.1`. Em termos práticos de aula, escrever `localhost` ou `127.0.0.1` dá no mesmo: ambos significam *"aqui mesmo, nesta minha máquina"*.

> **Por que precisamos de um servidor local (`localhost`)?** Segundo a MDN Web Docs, apenas dar duplo clique em um arquivo `.html` (`file://`) não executa código Back-end em Python e faz vários recursos modernos da Web falharem. Rodar um servidor local simula um servidor real da internet dentro do seu próprio computador, com segurança e sem precisar pagar hospedagem enquanto você estuda.

### E o `:5000`? O que é uma Porta? = "O número do apartamento / ramal"
Imagine um grande prédio residencial (o seu computador, cujo endereço da rua é `127.0.0.1` / `localhost`). Dentro desse computador, vários programas diferentes podem usar a rede ao mesmo tempo:
* O servidor Flask do seu site;
* Um banco de dados;
* Um outro site de testes que você abriu em outra aula.

Para os pedidos não irem parar no programa errado, cada serviço fica esperando em uma **porta** numerada (de `0` a `65535`), exatamente como os números de apartamentos de um prédio ou ramais de telefone:
* O **Flask** usa por padrão a porta **`5000`** (`http://127.0.0.1:5000`);
* O servidor simples embutido do Python (`python -m http.server`) costuma usar a porta **`8000`**;
* Outros servidores locais costumam usar **`3000`** ou **`8080`**;
* Sites reais na internet usam nos bastidores a porta **`80`** (HTTP) ou **`443`** (HTTPS), que os navegadores escondem para facilitar.

Portanto, ler `http://127.0.0.1:5000/` significa apenas:  
*"Usando o protocolo web (`http://`), vá até o meu próprio computador (`127.0.0.1`) e bata na porta `5000`, onde o Flask está esperando!"*

---

## 8. Erros Comuns de Iniciantes e Como Resolver

> **Regra de ouro da programação:** Um erro em vermelho no terminal **não é uma bronca** — ele é **uma pista** que o computador deixou para te ajudar a encontrar o problema. Leia sempre a **última linha** da mensagem de erro primeiro!

Veja os 4 erros que mais acontecem na Aula 2 e exatamente como resolver cada um:

### Erro 1: `'python' não é reconhecido como um comando interno ou externo...`
*(No PowerShell aparece como `The term 'python' is not recognized...`)*.
* **Por que acontece?**
  1. Você instalou o Python no Windows, mas **esqueceu de marcar** a caixinha *"Add python.exe to PATH"*; **ou**
  2. Você acabou de instalar o Python, mas o terminal já estava aberto antes da instalação (o terminal antigo ainda não leu o PATH atualizado); **ou**
  3. O Python ainda não foi instalado na máquina.
* **Como resolver:**
  1. Primeiro, **feche o terminal** (ou a IDE) e abra de novo.
  2. Teste digitar `py --version` (muitas vezes o lançador `py` já funciona no Windows mesmo se `python` falhar).
  3. Se não funcionar, rode novamente o instalador do Python (`python.org`) marcando **Add python.exe to PATH** (ou adicione a pasta do Python manualmente nas Variáveis de Ambiente do Windows, como visto na Seção 2).

### Erro 2: `ModuleNotFoundError: No module named 'flask'`
* **Por que acontece?**
  O Python tentou executar `from flask import Flask`, mas não encontrou a biblioteca Flask naquela "cozinha". Os motivos mais comuns são:
  1. Você ainda não rodou `pip install flask`;
  2. Você instalou o Flask com o ambiente virtual **desativado** (ou em outro ambiente), e agora está rodando com o `.venv` ativo (ou vice-versa!);
  3. A IDE está apontando para um interpretador Python diferente do `.venv` onde você instalou o Flask;
  4. Erro de digitação no `import` (ex.: `import Flsk`).
* **Como resolver:**
  1. Confira no terminal se o `(.venv)` aparece no começo da linha. Se não aparecer, ative com `.venv\Scripts\activate` (Windows) ou `source .venv/bin/activate` (Mac/Linux).
  2. Com o `(.venv)` ativo, instale o pacote:
     ```bash
     pip install flask
     ```
  3. Confira o que está instalado com `pip list` (o nome `Flask` precisa aparecer na lista).
  4. Na IDE (como o VS Code), confira na barra inferior se o interpretador selecionado é o da pasta `.venv`.

### Erro 3: Porta já está em uso (`OSError: [WinError 10048]` / `Address already in use`)
Mensagem típica no Windows: `OSError: [WinError 10048] Only one usage of each socket address (protocol/network address/port) is normally permitted` (ou em Linux/Mac: `Address already in use`).
* **Por que acontece?**
  Já existe outro programa — quase sempre **outra aba do seu próprio servidor Flask que você esqueceu rodando** — ocupando o "apartamento" `5000`. Só pode haver um programa atendendo por porta ao mesmo tempo.
* **Como resolver (3 opções):**
  * **Opção A (Mais simples):** Procure outras abas de terminal abertas na sua IDE ou no Windows, clique nelas e aperte **`Ctrl + C`** para desligar o servidor antigo antes de ligar o novo.
  * **Opção B (Mudar de porta):** Rode o novo servidor em outra porta livre, como `5001` ou `8080`:
    * Pela CLI: `flask run --port 5001`
    * No código: `app.run(debug=True, port=5001)`
    *(Depois, lembre de acessar `http://127.0.0.1:5001` no navegador).*
  * **Opção C (Encerrar processo travado no Windows):**
    ```cmd
    netstat -ano | findstr :5000
    ```
    Pegue o último número da linha (o **PID**, ex: `12345`) e encerre com:
    ```cmd
    taskkill /F /PID 12345
    ```

### Erro 4: Erro de Indentação (`IndentationError` / `TabError`)
Exemplos: `IndentationError: expected an indented block` ou `IndentationError: unexpected indent` ou `TabError: inconsistent use of tabs and spaces in indentation`.
* **Por que acontece?**
  Diferente de outras linguagens que usam chaves `{ }` para agrupar blocos de código, o **Python usa os espaços em branco no início da linha (indentação)** para saber o que está *dentro* de uma função (`def`), de um `if`, etc.
  Se você esquecer de dar 4 espaços depois de uma linha terminada com dois pontos `:`, colocar espaços sobrando sem motivo, ou misturar a tecla `Tab` com barra de espaços manualmente, o Python recusa o arquivo antes mesmo de rodar.
* **Como resolver:**
  1. Leia o número da linha indicado na mensagem de erro.
  2. Verifique se a linha anterior termina com `:` — se terminar, a linha de baixo **precisa** estar recuada para a direita (padrão oficial do Python: **4 espaços**).
  3. Se a linha **não** pertence a nenhum bloco recuado, encoste ela totalmente na margem esquerda.
  4. Use sempre a tecla `Tab` dentro da IDE (a IDE converte `Tab` automaticamente em 4 espaços padronizados, evitando misturas).

### Bônus Rápido: Erro de permissão no PowerShell ao ativar o `venv`
No Windows, se ao rodar `.venv\Scripts\Activate.ps1` no PowerShell aparecer um erro vermelho sobre **"execução de scripts foi desabilitada neste sistema"**:
* **Como resolver:** você pode alternar o terminal integrado para **Prompt de Comando (cmd)** e rodar `.venv\Scripts\activate`, **ou** liberar apenas para o seu usuário atual rodando uma única vez no PowerShell:
  ```powershell
  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
  ```

---

## 9. Curiosidades e Números do Ecossistema Python e Flask

Para mostrar aos alunos que eles não estão aprendendo ferramentas obscuras, e sim o padrão da indústria mundial:

1. **Quase 1 milhão de pacotes no PyPI:**
   * O repositório oficial **PyPI** rastreia cerca de **944 mil+ pacotes Python** no total (com mais de **730 mil a 740 mil pacotes ativos** com versões publicadas).
   * Apenas no ano de **2025**, o PyPI entregou o volume impressionante de **804,97 bilhões de downloads de pacotes** — um salto de aproximadamente **50,6%** em relação ao ano anterior, impulsionado por aplicações web, nuvem e Inteligência Artificial. *(Fontes: PyPI Stats / piwheels / CommandLinux).*

2. **Popularidade gigantesca do Flask:**
   * O **Flask** registra cerca de **160 milhões a 165 milhões de downloads por mês** no PyPI (aproximadamente **38 milhões por semana** e **5,8 milhões por dia**). *(Nota didática: esse número inclui servidores automáticos e pipelines de nuvem além de downloads manuais de programadores, mostrando o quanto o Flask é utilizado em sistemas reais pelo mundo).* *(Fonte: PyPI Stats).*

3. **Python é o nº 1 do mundo no Índice TIOBE:**
   * No famoso **Índice TIOBE** (que mede a relevância e buscas por linguagens de programação no mundo), o Python ocupa a **1ª posição geral**.
   * Em **julho de 2025**, o Python quebrou um recorde histórico ao atingir **26,98%** de participação — a maior marca já alcançada por qualquer linguagem na história moderna do índice. Ao longo de **2026**, seguiu confortável no **1º lugar** (oscilando na faixa de **18% a 22,5%**, como ~22,49% em dezembro de 2026), à frente de gigantes clássicas como C, C++ e Java. *(Fonte: TIOBE Index).*

4. **Uso real no Stack Overflow Developer Survey:**
   * Na pesquisa global da comunidade **Stack Overflow** de **2025**, a adoção de Python entre desenvolvedores chegou a **57,9%** (crescendo 7 pontos percentuais em relação aos 51% de 2024), figurando no Top 4 geral de todas as tecnologias (atrás apenas de bases universais da Web como JavaScript, HTML/CSS e SQL).
   * Além disso, na pesquisa de **2026**, o Python apareceu como a linguagem líder absoluta no desenvolvimento com **Inteligência Artificial e agentes de código** (39% de uso específico nessa frente). *(Fonte: Stack Overflow Developer Survey).*

5. **Por que o nome "Flask" e por que começou como piada de 1º de Abril?**
   * Um fato curioso da história do Python: em 2010, o criador Armin Ronacher publicou uma brincadeira de 1º de Abril chamada *Denied* — um microframework em um único arquivo. A comunidade gostou tanto da ideia minimalista e prática que ele resolveu criar um projeto sério com a mesma filosofia, batizado de **Flask** (em referência ao frasco/garrafa, fazendo trocadilho com o framework Python *Bottle* que já existia). *(Fonte: Documentação e histórico oficial do Flask / Pallets Projects).*

---

## 10. Quiz de Fixação: 15 Perguntas com Resposta e Explicação Simples

### Pergunta 1
**Na analogia da cozinha, o que representa o *Editor de Código* (onde escrevemos os comandos Python)?**
- A) O fogão onde o prato é cozido.
- B) A bancada organizada onde preparamos a receita linha por linha.
- C) O supermercado onde compramos os ingredientes.
- D) O endereço da casa do cliente.

> **Resposta correta:** **B**  
> **Explicação simples:** O editor é a sua bancada de trabalho: ele deixa o código colorido e organizado para você escrever com conforto. O "fogão" é o terminal, e o "supermercado" é o PyPI.

---

### Pergunta 2
**Qual é a principal diferença entre um Editor de Código simples e uma IDE completa?**
- A) A IDE só funciona sem internet, enquanto o editor precisa de Wi-Fi.
- B) A IDE já reúne várias ferramentas integradas em uma única tela (editor, terminal, depurador, explorador de projeto etc.).
- C) O editor de código não consegue salvar arquivos `.py`.
- D) A IDE serve apenas para desenhar logotipos e telas no Photoshop.

> **Resposta correta:** **B**  
> **Explicação simples:** IDE significa *Ambiente de Desenvolvimento Integrado*: ela junta tudo o que você precisa para criar, testar e depurar projetos no mesmo lugar.

---

### Pergunta 3
**Para que serve o *Interpretador Python*?**
- A) Para traduzir o código Python linha por linha e fazer o computador executá-lo.
- B) Para colorir as palavras na tela do navegador.
- C) Para aumentar a velocidade da conexão Wi-Fi.
- D) Para apagar arquivos temporários do Windows.

> **Resposta correta:** **A**  
> **Explicação simples:** O computador não lê inglês nem Python diretamente. O interpretador age como um tradutor simultâneo entre o seu código e o processador.

---

### Pergunta 4
**Durante a instalação do Python no Windows, por que é tão importante marcar a opção *"Add python.exe to PATH"*?**
- A) Porque sem ela o Python não consegue fazer contas de multiplicação.
- B) Porque ela coloca o Python na "lista de endereços conhecidos" do Windows, permitindo rodar `python` de qualquer pasta no terminal.
- C) Porque ela instala automaticamente o Google Chrome no computador.
- D) Porque sem ela você não consegue usar mouse na IDE.

> **Resposta correta:** **B**  
> **Explicação simples:** O PATH é a lista onde o Windows procura comandos digitados no terminal. Sem marcar essa opção, o terminal costuma dizer que `'python' não é reconhecido`.

---

### Pergunta 5
**Você abriu o terminal e quer descobrir se o Python está instalado e qual é a versão dele. Qual comando você deve digitar?**
- A) `mkdir python`
- B) `cd python`
- C) `python --version`
- D) `pip freeze`

> **Resposta correta:** **C**  
> **Explicação simples:** O comando `python --version` (ou `py --version` no Windows) pede para o Python mostrar na tela o número da versão instalada.

---

### Pergunta 6
**No terminal, você quer criar uma pasta chamada `aula02` e entrar dentro dela. Qual sequência de comandos faz isso?**
- A) `dir aula02` e depois `ls aula02`
- B) `mkdir aula02` e depois `cd aula02`
- C) `cd aula02` e depois `mkdir aula02`
- D) `pip install aula02` e depois `flask run`

> **Resposta correta:** **B**  
> **Explicação simples:** Primeiro criamos a pasta com `mkdir` (*Make Directory*) e depois entramos nela com `cd` (*Change Directory*).

---

### Pergunta 7
**Qual comando você usa no terminal para voltar uma pasta acima (sair da pasta atual para a pasta "mãe")?**
- A) `cd ..`
- B) `dir ..`
- C) `mkdir ..`
- D) `python --back`

> **Resposta correta:** **A**  
> **Explicação simples:** Os dois pontinhos `..` significam "pasta anterior / um nível acima". Então `cd ..` faz você voltar uma pasta.

---

### Pergunta 8
**O que são o `PyPI` e o `pip`, respectivamente?**
- A) Um navegador de internet e um antivírus.
- B) O "supermercado" oficial onde ficam os pacotes Python disponíveis e o "entregador" (comando) que baixa e instala esses pacotes no seu projeto.
- C) Duas linguagens de programação concorrentes do Python.
- D) Dois comandos para desligar o computador pelo terminal.

> **Resposta correta:** **B**  
> **Explicação simples:** O PyPI (`pypi.org`) guarda centenas de milhares de bibliotecas da comunidade, e o `pip` é a ferramenta que você chama no terminal (`pip install ...`) para buscá-las e instalá-las.

---

### Pergunta 9
**Por que programadores usam o ambiente virtual (`venv`) em vez de instalar todas as bibliotecas no sistema global?**
- A) Porque o `venv` deixa os textos da tela com letras maiores.
- B) Para isolar as bibliotecas de cada projeto ("cada projeto na sua própria cozinha"), evitando que versões diferentes de pacotes entrem em conflito entre si.
- C) Porque o Python proíbe criar pastas sem usar `venv`.
- D) Porque o `venv` transforma arquivos Python em aplicativos de celular automaticamente.

> **Resposta correta:** **B**  
> **Explicação simples:** Se um projeto antigo precisa da versão 1.0 de uma biblioteca e um projeto novo precisa da versão 2.0, o `venv` mantém cada um isolado na sua própria pasta sem quebrar o outro.

---

### Pergunta 10
**Para que serve o arquivo `requirements.txt` em um projeto Python?**
- A) Para guardar a senha do Wi-Fi da empresa.
- B) É a "lista de compras" com os nomes e versões exatas das bibliotecas do projeto, permitindo instalar tudo de uma vez em outro computador com `pip install -r requirements.txt`.
- C) Para substituir o código do `app.py`.
- D) Para traduzir o site para inglês automaticamente.

> **Resposta correta:** **B**  
> **Explicação simples:** Em vez de mandar a pasta `.venv` inteira para outra pessoa, você envia a lista `requirements.txt` (gerada com `pip freeze > requirements.txt`) para que ela recrie o mesmo ambiente facilmente.

---

### Pergunta 11
**Por que o Flask é chamado de *microframework*?**
- A) Porque ele só consegue criar sites com no máximo 3 linhas de código.
- B) Porque o núcleo dele é enxuto, simples e flexível, trazendo o essencial para web sem forçar ferramentas pesadas que você ainda não precisa.
- C) Porque ele só funciona em celulares pequenos.
- D) Porque ele não consegue conversar com bancos de dados.

> **Resposta correta:** **B**  
> **Explicação simples:** "Micro" no Flask não significa fraco — significa minimalista e livre de excessos. Ele resolve a base da Web (rotas, requisições e respostas) e deixa você adicionar extensões conforme o projeto cresce.

---

### Pergunta 12
**No código Flask abaixo, o que faz a linha `@app.route("/")`?**
```python
@app.route("/")
def ola_mundo():
    return "Olá, Mundo!"
```
- A) Apaga todos os arquivos da pasta raiz do computador.
- B) Define que, quando alguém acessar o endereço inicial `"/"` do servidor, a função `ola_mundo` logo abaixo será executada.
- C) Instala o Flask automaticamente pela internet.
- D) Muda a cor do texto para vermelho.

> **Resposta correta:** **B**  
> **Explicação simples:** `@app.route("/")` funciona como a placa de endereço de uma sala: ela liga o caminho da URL (aqui, a página inicial `/`) à função Python que gera a resposta.

---

### Pergunta 13
**Você rodou seu servidor Flask e o terminal mostrou `Running on http://127.0.0.1:5000`. O que significam `127.0.0.1` (ou `localhost`) e `:5000`?**
- A) Um site hospedado nos Estados Unidos na porta de saída 5000.
- B) `127.0.0.1` / `localhost` é o endereço do seu próprio computador ("sua casa"), e `:5000` é a porta ("o número do apartamento") onde o Flask está escutando pedidos.
- C) A quantidade de pessoas online no site naquele segundo.
- D) A senha de administrador que você precisa digitar no navegador.

> **Resposta correta:** **B**  
> **Explicação simples:** O tráfego para `localhost` ou `127.0.0.1` não sai para a internet: volta para a sua própria máquina, na porta `5000` ocupada pelo servidor Flask.

---

### Pergunta 14
**Ao rodar `python app.py`, aparece o erro `ModuleNotFoundError: No module named 'flask'`. Qual é a causa mais provável?**
- A) Você esqueceu de ligar o monitor.
- B) O Flask não foi instalado com `pip install flask` dentro do ambiente Python/`venv` que você está usando agora (ou você esqueceu de ativar o `.venv`).
- C) A porta 5000 está ocupada por outro programa.
- D) Você colocou 4 espaços antes do `return`.

> **Resposta correta:** **B**  
> **Explicação simples:** Esse erro significa "não achei o módulo `flask`". Conferir se o `(.venv)` está ativo e rodar `pip install flask` resolve quase 100% dos casos.

---

### Pergunta 15
**Você deixou uma aba do terminal com o servidor Flask rodando e tentou abrir outro servidor Flask em uma segunda aba. Apareceu `Address already in use` / `WinError 10048`. O que aconteceu e como resolver?**
- A) O Python estragou e precisa formatar o Windows.
- B) A porta `5000` já está ocupada pelo primeiro servidor; basta parar o primeiro com `Ctrl + C` ou rodar o segundo em outra porta (ex.: `flask run --port 5001`).
- C) O arquivo precisa ser renomeado para `flask.py`.
- D) Faltou criar o arquivo `requirements.txt`.

> **Resposta correta:** **B**  
> **Explicação simples:** Só um programa pode atender em cada porta por vez. Desligar o servidor antigo com `Ctrl + C` (ou escolher outra porta como `5001`) resolve o conflito na hora. *(E lembre-se: nunca renomeie seu arquivo para `flask.py`, pois isso gera conflito com a própria biblioteca Flask!).*

---

## 11. Fontes Consultadas

1. **Python Official Documentation** — *Using Python on Windows (instalação, PATH e launcher `py`)*:  
   https://docs.python.org/3/using/windows.html
2. **Python Official Documentation** — *`venv` — Creation of virtual environments*:  
   https://docs.python.org/3/library/venv.html
3. **Python Official Documentation** — *Errors and Exceptions* e *Built-in Exceptions (`IndentationError`, `ModuleNotFoundError`)*:  
   https://docs.python.org/3/tutorial/errors.html  
   https://docs.python.org/3/library/exceptions.html
4. **Python Packaging Authority (PyPA)** — *Installing Packages* e *Installing using pip and virtual environments*:  
   https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/
5. **pip Official Documentation (PyPA)** — *User Guide & Requirements Files*:  
   https://pip.pypa.io/en/stable/user_guide/
6. **Flask Official Documentation (Pallets Projects)** — *Installation* e *Quickstart (A Minimal Application)*:  
   https://flask.palletsprojects.com/en/stable/installation/  
   https://flask.palletsprojects.com/en/stable/quickstart/
7. **MDN Web Docs (Mozilla)** — *How do you set up a local testing server? (`localhost`, `127.0.0.1` e portas)*:  
   https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Tools_and_setup/set_up_a_local_testing_server
8. **Microsoft Learn** — *Windows Commands (`cd`, `dir`, `mkdir`)*:  
   https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cd  
   https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dir  
   https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/mkdir
9. **Visual Studio Code Documentation** — *Getting Started with Python in VS Code (editor, terminal e debugger)*:  
   https://code.visualstudio.com/docs/python/python-tutorial
10. **Real Python** — *Python Virtual Environments: A Primer* e *Python IDEs and Code Editors (Guide)*:  
    https://realpython.com/python-virtual-environments-a-primer/  
    https://realpython.com/python-ides-code-editors-guide/
11. **Alura (BR)** — *O que é IDE?* e *Ambientes virtuais em Python*:  
    https://www.alura.com.br/artigos/o-que-e-ide  
    https://www.alura.com.br/artigos/ambientes-virtuais-em-python
12. **freeCodeCamp** — *How to Build a Web App with Python and Flask* (ambiente virtual, `pip` e servidor básico):  
    https://www.freecodecamp.org/news/how-to-build-a-web-application-using-flask-and-deploy-it-to-the-cloud-3551c985e492/
13. **PyPI & PyPI Stats** — *Python Package Index* e *Estatísticas de downloads do Flask*:  
    https://pypi.org/  
    https://pypistats.org/packages/flask
14. **TIOBE Software** — *TIOBE Index (ranking e histórico de popularidade do Python 2025–2026)*:  
    https://www.tiobe.com/tiobe-index/
15. **Stack Overflow** — *Developer Survey (2025 / 2026 — adoção de Python e uso em IA)*:  
    https://survey.stackoverflow.co/2025/
