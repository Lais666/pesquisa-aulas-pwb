# Aula 4 — Programação Web Back-end

Pesquisa para alunos iniciantes, realizada em 9 de dezembro de 2026.

## Como usar este material

A Parte A é um mapa dos conceitos de orientação a objetos: reconhecer as ideias basta nesta aula. A prática principal está na Parte B, com JSON e Python. Os exemplos e as analogias são autorais; as referências técnicas estão indicadas por links e reunidas no final. Exemplos isolados podem reutilizar nomes de classes: execute cada bloco separadamente, exceto quando houver indicação de arquivos.

**Objetivos:** distinguir classe de objeto; reconhecer relações entre classes; ler JSON; converter dados entre texto JSON e estruturas Python; ler e gravar um arquivo JSON.

**Vocabulário inicial:** programa é uma sequência de instruções; variável é um nome associado a um valor; função reúne instruções para uma tarefa. No código, `print()` mostra algo na tela, `return` entrega um resultado e `#` inicia um comentário Python. A indentação, normalmente quatro espaços, delimita blocos. Back-end é a parte da aplicação executada no servidor; uma API é uma forma organizada de programas solicitarem serviços ou dados uns aos outros.

## Parte A — Orientação a objetos: somente uma visão geral

### 1. Definição de orientação a objetos

É uma maneira de organizar programas em entidades que reúnem informações e ações. **Analogia:** uma cafeteira tem informações, como a quantidade de água, e ações, como preparar café.

```python
class Cafeteira:
    def __init__(self):
        self.agua = 200

    def preparar(self):
        return "Café pronto"

maquina = Cafeteira()
print(maquina.agua)        # 200
print(maquina.preparar())  # Café pronto
```

`class` apresenta um modelo; `self` representa a própria instância usada na chamada; `__init__` inicializa seus dados. O modelo reúne estado (`agua`) e comportamento (`preparar`). Referência: [tutorial de classes do Python](https://docs.python.org/3/tutorial/classes.html).

### 2. Pacotes e módulos

**Analogia:** um armário tem pastas; cada pasta agrupa documentos relacionados. Um módulo é normalmente um arquivo `.py`; um pacote organiza módulos e pode conter subpacotes. Isso organiza código, inclusive código sem orientação a objetos.

Crie esta estrutura de arquivos:

```text
projeto/
    principal.py
    loja/
        __init__.py
        produto.py
```

Conteúdo de `loja/produto.py`:

```python
class Produto:
    nome = "Caderno"
```

Conteúdo de `principal.py`:

```python
from loja.produto import Produto

print(Produto().nome)  # Caderno
```

`loja/__init__.py` pode ficar vazio neste exemplo de pacote regular. Existem também pacotes de namespace, sem esse arquivo, mas não é necessário estudá-los agora. Referência: [módulos e pacotes](https://docs.python.org/3/tutorial/modules.html).

### 3. Classes

Uma classe define características e comportamentos de um tipo de objeto. **Analogia:** uma ficha em branco estabelece os campos que cada cadastro deverá ter.

```python
class Aluno:
    def __init__(self, nome):
        self.nome = nome

print(Aluno("Lia").nome)  # Lia
```

A classe é o modelo; o nome informado é um dado de cada instância. Referência: [definições de classe](https://docs.python.org/3/reference/compound_stmts.html#class-definitions).

#### 3.1. Classe abstrata

É uma base que pode exigir operações das subclasses. **Analogia:** um formulário padrão exige uma assinatura, mas cada pessoa fornece a sua. Em Python, `ABC` e `@abstractmethod` permitem declarar essa exigência.

```python
from abc import ABC, abstractmethod

class Forma(ABC):
    @abstractmethod
    def area(self):
        pass

class Quadrado(Forma):
    def area(self):
        return 4

print(Quadrado().area())  # 4
```

`pass` marca um bloco sem ação. `Forma()` causaria `TypeError`: ainda há um método abstrato sem implementação concreta. Uma classe abstrata também pode conter métodos já implementados. Referência: [módulo abc](https://docs.python.org/3/library/abc.html).

#### 3.2. Classe interna ou aninhada

É uma classe declarada no corpo de outra. **Analogia:** uma ficha de endereço guardada dentro do modelo de cadastro de uma escola.

```python
class Escola:
    class Endereco:
        def __init__(self, rua):
            self.rua = rua

endereco = Escola.Endereco("Rua das Flores")
print(endereco.rua)
```

O aninhamento organiza nomes. A instância de `Endereco` não recebe automaticamente uma instância de `Escola`. Referência: [definições de classe](https://docs.python.org/3/reference/compound_stmts.html#class-definitions).

#### 3.3. Classe anônima: diferença entre linguagens

Em linguagens como Java, o termo designa uma classe sem nome declarado, criada para um uso localizado. **Analogia:** improvisar uma ferramenta para uma tarefa imediata.

Python não possui essa mesma sintaxe. Para demonstrar uma alternativa dinâmica, sem recomendar seu uso a iniciantes:

```python
aviso = type("AvisoTemporario", (), {"texto": "Olá"})()
print(aviso.texto)  # Olá
```

`type()` cria uma classe dinamicamente; `()` indica que não declaramos bases explícitas; o dicionário fornece um atributo; o último `()` cria a instância. A classe gerada **tem nome**, portanto este exemplo não é uma classe literalmente sem nome. Para código comum, prefira `class Aviso:`. `lambda` cria uma função, não uma classe. Referência: [função type](https://docs.python.org/3/library/functions.html#type).

### 4. Atributos

São informações associadas a objetos ou classes. **Analogia:** nome e preço são campos na etiqueta de um produto.

```python
class Produto:
    def __init__(self, nome, preco):
        self.nome = nome
        self.preco = preco

produto = Produto("Lápis", 2.50)
print(produto.nome)   # Lápis
print(produto.preco)  # 2.5
```

Aqui os atributos pertencem à instância. Um atributo declarado diretamente no corpo da classe, como `categoria = "Papelaria"`, pertence à classe e pode ser consultado pelas instâncias. Referência: [variáveis de classe e de instância](https://docs.python.org/3/tutorial/classes.html#class-and-instance-variables).

### 5. Métodos

São operações definidas na classe. **Analogia:** o botão de uma televisão aciona uma função do aparelho.

```python
class Televisao:
    def ligar(self):
        return "TV ligada"

tv = Televisao()
print(tv.ligar())
```

O ponto permite acessar a operação do objeto. Na chamada `tv.ligar()`, Python fornece a instância ao parâmetro `self`. Referência: [objetos método](https://docs.python.org/3/tutorial/classes.html#method-objects).

### 6. Encapsulamento e modificadores de acesso

Encapsular significa oferecer operações adequadas para usar os dados e preservar regras. **Analogia:** um caixa eletrônico oferece botões para depósitos; o cliente não precisa mexer nas peças internas.

| Nome | Interpretação em Python | Há bloqueio absoluto? |
| --- | --- | --- |
| `nome` | Parte pública da interface | Não |
| `_nome` | Convenção de uso não público | Não |
| `__nome` | Aciona transformação do nome, ou *name mangling* | Não |

```python
class Conta:
    def __init__(self):
        self._moeda = "BRL"
        self.__saldo = 0

    def depositar(self, valor):
        if valor <= 0:
            raise ValueError("Depósito deve ser positivo")
        self.__saldo += valor

    def consultar_saldo(self):
        return self.__saldo

conta = Conta()
conta.depositar(20)
print(conta.consultar_saldo())  # 20
```

`raise ValueError` comunica um valor inválido. Python não adota `public`, `protected` e `private` como palavras de declaração de acesso. `_` sinaliza uma convenção; `__saldo` vira aproximadamente `_Conta__saldo`, evitando especialmente colisões com subclasses. Isso não torna o valor secreto. Nomes como `__init__`, com sublinhados também no final, são métodos especiais e não seguem esse caso de transformação. Referência: [variáveis privadas](https://docs.python.org/3/tutorial/classes.html#private-variables).

### 7. Objetos

São entidades concretas criadas a partir de uma classe. **Analogia:** duas casas podem seguir a mesma planta e ter moradores diferentes.

```python
class Casa:
    def __init__(self, morador):
        self.morador = morador

casa_a = Casa("Ana")
casa_b = Casa("Beto")
print(casa_a.morador)  # Ana
print(casa_b.morador)  # Beto
```

Cada chamada cria uma instância com seu próprio atributo `morador`. Referência: [objetos instância](https://docs.python.org/3/tutorial/classes.html#instance-objects).

### 8. Interface

É o conjunto de operações que um componente oferece ou deve oferecer. **Analogia:** uma tomada estabelece como aparelhos podem se conectar, sem exigir o mesmo funcionamento interno.

Python não tem a palavra-chave `interface`. Uma classe abstrata pode representar um contrato; outra possibilidade é `Protocol`:

```python
from typing import Protocol

class Enviador(Protocol):
    def enviar(self, texto: str) -> str: ...

class Email:
    def enviar(self, texto: str) -> str:
        return "Email: " + texto

def notificar(canal: Enviador):
    print(canal.enviar("Bem-vindo"))

notificar(Email())  # Email: Bem-vindo
```

As anotações indicam tipos esperados; `...` marca a assinatura sem implementação neste contrato. `Email` oferece o método necessário sem herdar de `Enviador`. Verificadores de tipos podem conferir isso; anotações não obrigam essa validação durante a execução. Referência: [Protocol e tipagem estrutural](https://docs.python.org/3/library/typing.html#typing.Protocol).

### 9. Polimorfismo

É usar uma mesma operação com objetos que respondem de maneiras diferentes. **Analogia:** o comando “tocar” faz um piano e um violão produzirem sons próprios.

```python
class Piano:
    def tocar(self):
        return "Som de piano"

class Violao:
    def tocar(self):
        return "Som de violão"

for instrumento in [Piano(), Violao()]:
    print(instrumento.tocar())
```

O laço chama o mesmo nome de método. Python permite esse uso baseado no comportamento disponível, conhecido como *duck typing*, sem obrigar uma base comum. Referência: [glossário Python: duck typing](https://docs.python.org/3/glossary.html#term-duck-typing).

### 10. Enumerações

Agrupam opções nomeadas. **Analogia:** um semáforo tem estados identificados, como vermelho e verde.

```python
from enum import Enum

class StatusPedido(Enum):
    NOVO = "novo"
    ENVIADO = "enviado"

status = StatusPedido.NOVO
print(status.name)   # NOVO
print(status.value)  # novo
```

`name` é o nome do membro; `value` é o valor associado. Referência: [módulo enum](https://docs.python.org/3/library/enum.html).

### 11. Herança

Uma classe pode aproveitar e especializar outra. **Analogia:** uma bicicleta elétrica é um tipo de bicicleta, com recursos adicionais.

```python
class Bicicleta:
    def mover(self):
        return "Pedalando"

class BicicletaEletrica(Bicicleta):
    def carregar(self):
        return "Bateria carregada"

bike = BicicletaEletrica()
print(bike.mover())
print(bike.carregar())
```

A relação é “é um tipo de”. Herança também permite redefinir métodos. Referência: [herança em Python](https://docs.python.org/3/tutorial/classes.html#inheritance).

### 12. Agregação

Representa uma relação de todo e partes com independência conceitual das partes. **Analogia:** um time reúne jogadores; eles continuam existindo quando mudam de time.

```python
class Jogador:
    def __init__(self, nome):
        self.nome = nome

class Time:
    def __init__(self, jogador):
        self.jogador = jogador

jogador = Jogador("Lia")
time = Time(jogador)
print(time.jogador.nome)
```

O jogador é criado fora do time e entregue a ele. Essa é uma forma didática de mostrar independência; a intenção do modelo define a relação. Na UML, a agregação compartilhada tem semântica dependente do domínio, portanto não deve ser tratada como uma regra automática de memória. Referência: [OMG UML 2.5.1, seção 9.5, propriedades e agregação](https://www.omg.org/spec/UML/2.5.1/PDF).

### 13. Composição

É uma relação mais forte: o todo é responsável pelas partes no modelo. **Analogia:** um pedido contém seus itens; o item “duas canetas neste pedido” pertence àquele pedido, enquanto o produto caneta pode existir independentemente.

```python
class ItemPedido:
    def __init__(self, produto):
        self.produto = produto

class Pedido:
    def __init__(self):
        self.item = ItemPedido("Caneta")

pedido = Pedido()
print(pedido.item.produto)
```

Aqui o pedido cria sua parte. Em UML, uma parte composta pertence a no máximo um todo por vez, e a exclusão do todo implica a de suas partes ainda vinculadas. Python não possui um operador que imponha essa regra: criar internamente é apenas uma ilustração; referências externas podem manter objetos vivos. Referência: [OMG UML 2.5.1](https://www.omg.org/spec/UML/2.5.1/PDF).

### 14. Diagrama de classes UML

É um desenho que mostra classes, atributos, operações e relações. **Analogia:** uma planta baixa ajuda a entender uma construção antes de entrar nela.

```mermaid
classDiagram
    class Produto {
        +str nome
        +etiqueta() str
    }
    class ProdutoDigital
    class Catalogo
    class Pedido
    class ItemPedido
    Produto <|-- ProdutoDigital : herança
    Catalogo "1" o-- "0..*" Produto : agregação
    Pedido "1" *-- "0..*" ItemPedido : composição
```

Leitura: triângulo aponta para a classe geral; losango vazio marca agregação; losango preenchido marca composição. O losango fica no lado do todo. `0..*` significa zero ou muitos. O `+` indica público; `-` indica privado e `#`, protegido na notação UML. Ao mapear para Python, considere as convenções de nomes, sem supor bloqueio de acesso.

Exemplo mínimo correspondente à classe principal do desenho:

```python
class Produto:
    def __init__(self, nome):
        self.nome = nome

    def etiqueta(self):
        return self.nome

print(Produto("Livro").etiqueta())
```

Mesmo sem renderização Mermaid, leia o desenho assim: `ProdutoDigital` herda de `Produto`; `Catalogo` agrega produtos; `Pedido` compõe itens. Referência normativa: [especificação UML da OMG](https://www.omg.org/spec/UML/2.5.1).

## Parte B — JSON

### 1. O que é e por que aparece no back-end?

JSON significa **JavaScript Object Notation**. É um formato textual para representar e trocar dados entre sistemas. Não é uma linguagem de programação, um banco de dados nem um objeto Python. Apesar do nome, pode ser utilizado por programas de várias linguagens. Referência: [JSON.org](https://json.org/json-en.html).

**Analogia:** pessoas que falam idiomas diferentes podem preencher um formulário combinado. O servidor pode usar Python e o navegador, JavaScript; ambos entendem a estrutura transmitida.

Exemplo de resposta de uma API de produtos:

```json
{
  "id": 1,
  "nome": "Caderno",
  "preco": 18.5,
  "disponivel": true
}
```

Fluxo: o navegador solicita um produto; o servidor consulta os dados; converte uma estrutura em texto JSON; o navegador interpreta o texto e apresenta o resultado. JSON carrega dados, enquanto o código decide o que fazer com eles. Referência: [MDN — Trabalhando com JSON](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/JSON).

### 2. História: Douglas Crockford e os padrões

Douglas Crockford teve papel central na divulgação e formalização do JSON, derivado da notação de objetos do JavaScript. Ele é o autor da RFC 4627, publicada em julho de 2006, que descreveu o formato e registrou o tipo de mídia `application/json`. Referência histórica primária: [RFC 4627](https://www.rfc-editor.org/rfc/rfc4627).

Depois vieram a RFC 7159, em março de 2014, e a RFC 8259, em dezembro de 2017, editada por Tim Bray. Esta última é um padrão da Internet, também identificado como STD 90. JSON também é especificado pela ECMA-404; os documentos mantêm a mesma gramática. A RFC 4627 serve para história, não como regra atual para limitar os valores da raiz. Referências: [RFC 7159](https://www.rfc-editor.org/rfc/rfc7159), [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) e [ECMA-404](https://ecma-international.org/publications-and-standards/standards/ecma-404/).

### 3. Sintaxe: pontuação com função

Pense em uma ficha de cadastro: cada campo tem um nome e um conteúdo.

```json
{"nome": "Lia", "idade": 19}
```

| Símbolo | Uso | Analogia |
| --- | --- | --- |
| `{ }` | Delimita um objeto | Uma ficha com campos |
| `[ ]` | Delimita um array | Uma lista em sequência |
| `:` | Separa nome e valor | “Campo: conteúdo” |
| `,` | Separa membros ou elementos | Separador entre registros |
| `" "` | Delimita strings e nomes de propriedades | Rótulos e textos |

Os nomes de propriedades são strings entre aspas duplas. Valores podem conter objetos e arrays aninhados. Espaços e quebras de linha entre elementos da sintaxe ajudam a leitura; dentro de strings, espaços fazem parte do conteúdo. Referência: [JSON.org — gramática](https://json.org/json-en.html).

### 4. Os seis tipos de valores

| Tipo JSON | Significado e analogia | Exemplo JSON | Conversão usual para Python |
| --- | --- | --- | --- |
| string | Texto, como o nome em um crachá | `"Lia"` | `str` |
| number | Quantidade, como uma medida | `19`, `1.75`, `2e3` | `int` ou `float` |
| boolean | Sim/não, como um interruptor | `true`, `false` | `True`, `False` |
| null | Ausência de valor, como campo ainda não preenchido | `null` | `None` |
| object | Campos nomeados, como uma ficha | `{"nome": "Lia"}` | `dict` |
| array | Valores em sequência, como uma fila | `["Lia", "Caio"]` | `list` |

`null`, `false`, `0` e `""` têm significados diferentes. JSON tem um tipo numérico; a distinção entre inteiro e ponto flutuante aparece no uso pela linguagem. Referências: [ECMA-404](https://ecma-international.org/publications-and-standards/standards/ecma-404/) e [conversões no módulo json](https://docs.python.org/3/library/json.html#json-to-py-table).

Exemplo com todos os tipos:

```json
{
  "nome": "Lia",
  "idade": 19,
  "matriculada": true,
  "apelido": null,
  "endereco": {"cidade": "Recife"},
  "disciplinas": ["Python", "Web"]
}
```

Números usam ponto decimal; `18,50` não representa um único número. `01`, `+2`, `NaN` e `Infinity` não são números JSON válidos. Strings aceitam escapes como `\"` para aspas internas e `\n` para quebra de linha. Referência: [RFC 8259, seções 6 e 7](https://www.rfc-editor.org/rfc/rfc8259#section-6).

### 5. Formatação: compacto ou legível

Estas duas representações guardam os mesmos dados:

```json
{"nome":"Caderno","preco":18.5}
```

```json
{
  "nome": "Caderno",
  "preco": 18.5
}
```

Use indentação consistente para estudo e revisão. A versão compacta economiza caracteres. Não remova espaços de dentro das strings: `"Ana Maria"` é diferente de `"AnaMaria"`. Referência: [MDN — sintaxe JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON).

### 6. Coleção de objetos

**Analogia:** cada objeto é uma ficha de aluno; o array é a pasta ordenada dessas fichas.

```json
[
  {"id": 1, "nome": "Lia"},
  {"id": 2, "nome": "Caio"}
]
```

Também é possível colocar a coleção em uma propriedade:

```json
{
  "turma": "Web",
  "alunos": [
    {"id": 1, "nome": "Lia"},
    {"id": 2, "nome": "Caio"}
  ]
}
```

Objetos soltos em sequência, como `{"id": 1}{"id": 2}`, não formam um documento JSON único. Arrays preservam a ordem e podem misturar tipos, embora uma coleção de registros parecidos costume facilitar o consumo de uma API. Referência: [MDN — arrays e objetos JSON](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/JSON).

### 7. Erros comuns e correções

Os exemplos da coluna central são **inválidos**, apresentados intencionalmente para diagnóstico.

| Erro | Inválido | Correção |
| --- | --- | --- |
| Vírgula sobrando | `{"nome": "Lia",}` | `{"nome": "Lia"}` |
| Aspas simples | `{'nome': 'Lia'}` | `{"nome": "Lia"}` |
| Comentário | `{"idade": 19 /* anos */}` | `{"idade": 19}` |
| Chave sem aspas | `{nome: "Lia"}` | `{"nome": "Lia"}` |
| Booleano Python | `{"ativo": True}` | `{"ativo": true}` |
| Nulo Python | `{"apelido": None}` | `{"apelido": null}` |
| Aspas tipográficas | `{“nome”: “Lia”}` | `{"nome": "Lia"}` |
| Falta de separador | `{"a": 1 "b": 2}` | `{"a": 1, "b": 2}` |

Não há comentários `//`, `/* ... */` ou `#` no JSON padrão. Comentários Python podem aparecer fora da string que contém o JSON. Evite nomes repetidos em um objeto: leitores podem tratá-los de maneiras diferentes. Referências: [MDN — erros de JSON.parse](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors/JSON_bad_parse) e [RFC 8259, seção 4](https://www.rfc-editor.org/rfc/rfc8259#section-4).

### 8. JSON x XML

XML é uma linguagem de marcação que representa informações usando elementos delimitados por tags. JSON organiza valores em objetos e arrays.

Mesmo cadastro em JSON:

```json
{"nome": "Lia", "idade": 19}
```

Em XML:

```xml
<aluno>
  <nome>Lia</nome>
  <idade>19</idade>
</aluno>
```

| Aspecto | JSON | XML |
| --- | --- | --- |
| Estrutura | Pares nome/valor e arrays | Elementos, atributos e texto |
| Valores básicos | Números, booleanos e nulo na própria sintaxe | Texto; tipos podem ser definidos por um esquema |
| Coleção | Array explícito | Elementos repetidos, conforme o modelo |
| Comentários | Não admite | Admite `<!-- comentário -->` |
| Documentos com texto e marcação misturados | Exige uma modelagem própria | Suporte natural a conteúdo misto |
| Tamanho neste exemplo | Menos caracteres | Mais caracteres por causa das tags |

JSON pode ser conveniente para dados de APIs; XML é útil em documentos e integrações que dependem de seus recursos. Não existe garantia universal de que JSON será sempre menor ou mais rápido: estrutura, bibliotecas e compressão influenciam o resultado. Referências primárias: [JSON.org](https://json.org/json-en.html) e [W3C — XML 1.0](https://www.w3.org/TR/xml/).

### 9. Em Python: o que é um dict?

`dict` é um dicionário: uma estrutura em memória que associa chaves a valores. **Analogia:** uma agenda permite procurar um telefone pelo nome.

```python
aluno = {"nome": "Lia", "ativo": True, "apelido": None}
print(aluno["nome"])  # Lia
aluno["idade"] = 19
print(aluno["idade"])  # 19
```

A aparência lembra JSON, mas esse bloco é Python. Um `dict` permite recursos que JSON não representa diretamente, como chaves de determinados tipos não textuais. Para intercâmbio, use chaves string. `str(aluno)` não é uma forma correta de produzir JSON. Referência: [dicionários no tutorial Python](https://docs.python.org/3/tutorial/datastructures.html#dictionaries).

### 10. Conversão entre estruturas e texto

Serializar é transformar dados em uma representação que pode ser transmitida ou salva. Desserializar é interpretar essa representação para obter estruturas utilizáveis pelo programa. **Analogia:** preencher uma ficha para enviá-la e depois ler seus campos no destino.

| Função | Entrada | Resultado |
| --- | --- | --- |
| `json.dumps(dados)` | Estrutura Python compatível | String com texto JSON |
| `json.loads(texto)` | Texto JSON | Estrutura Python correspondente |
| `json.dump(dados, arquivo)` | Dados e arquivo aberto para escrita | Escreve JSON no arquivo |
| `json.load(arquivo)` | Arquivo aberto para leitura | Estrutura Python correspondente |

O `s` é um lembrete de **string**. `dump()` escreve e retorna `None`; `load()` recebe o arquivo aberto, não o nome do caminho. Referência: [API oficial de json](https://docs.python.org/3/library/json.html#basic-usage).

#### 10.1. json.dumps: Python → texto JSON

```python
import json

dados = {"nome": "João", "ativo": True, "apelido": None}
texto = json.dumps(dados, ensure_ascii=False, indent=2)
print(type(texto).__name__)  # str
print(texto)
```

Saída JSON:

```json
{
  "nome": "João",
  "ativo": true,
  "apelido": null
}
```

`indent=2` melhora a leitura. `ensure_ascii=False` mantém caracteres como `ã` visíveis; escapes Unicode também seriam válidos. Para saída numérica estrita, use `allow_nan=False`. Referência: [json.dumps](https://docs.python.org/3/library/json.html#json.dumps).

#### 10.2. json.loads: texto JSON → Python

```python
import json

texto = '{"nome": "Lia", "ativo": true, "apelido": null}'
dados = json.loads(texto)
print(dados["nome"])     # Lia
print(dados["ativo"])    # True
print(dados["apelido"])  # None
```

As aspas simples externas delimitam a string **Python**; as aspas duplas internas pertencem ao conteúdo **JSON**. Conforme o valor da raiz, `loads()` pode retornar um `dict`, uma `list`, um número ou outro valor correspondente. Referência: [json.loads](https://docs.python.org/3/library/json.html#json.loads).

#### 10.3. Coleção recebida em JSON

```python
import json

texto = '[{"nome": "Lia"}, {"nome": "Caio"}]'
alunos = json.loads(texto)
for aluno in alunos:
    print(aluno["nome"])
```

A estrutura externa é uma lista Python; cada elemento é um dicionário. Saída: `Lia` e `Caio`, em linhas separadas.

### 11. Arquivos: json.dump e json.load

Execute este bloco completo em uma pasta onde possa criar `alunos.json`. O modo `w` cria o arquivo ou substitui seu conteúdo anterior; `r` abre para leitura. `with` fecha o arquivo ao terminar o bloco.

```python
import json

alunos = [
    {"nome": "Lia", "ativo": True},
    {"nome": "João", "ativo": False}
]

with open("alunos.json", "w", encoding="utf-8") as arquivo:
    json.dump(alunos, arquivo, ensure_ascii=False, indent=2,
              allow_nan=False)

with open("alunos.json", "r", encoding="utf-8") as arquivo:
    recuperados = json.load(arquivo)

print(recuperados[0]["nome"])  # Lia
print(recuperados == alunos)   # True
```

O índice `0` seleciona o primeiro aluno; `["nome"]` acessa o campo. O caminho relativo usa a pasta de execução do programa. Não faça vários `dump()` consecutivos no mesmo arquivo esperando um documento único: reúna os registros em uma lista e grave essa lista. Referência: [Python — leitura e escrita de JSON](https://docs.python.org/3/tutorial/inputoutput.html#saving-structured-data-with-json).

### 12. Interpretando falhas sem assustar o aluno

```python
import json

try:
    json.loads('{"nome": "Lia",}')
except json.JSONDecodeError as erro:
    print("JSON inválido:", erro.msg)
    print("Linha:", erro.lineno, "Coluna:", erro.colno)
```

`try` tenta executar; `except` trata a falha indicada. O texto tem vírgula sobrando. Em arquivos, `FileNotFoundError` significa caminho inexistente; `PermissionError`, falta de permissão. Esses casos não são erros de sintaxe JSON. Interpretar JSON também não garante que os campos tenham os valores esperados: uma idade negativa pode ser sintaticamente válida e inadequada para o cadastro. Referência: [JSONDecodeError](https://docs.python.org/3/library/json.html#json.JSONDecodeError).

### 13. Ponte entre orientação a objetos e JSON

Um objeto de uma classe própria não vira JSON automaticamente. Escolha os campos que devem ser transmitidos:

```python
import json

class Produto:
    def __init__(self, nome):
        self.nome = nome

produto = Produto("Caneta")
dados = {"nome": produto.nome}
texto = json.dumps(dados, ensure_ascii=False)
print(texto)  # {"nome": "Caneta"}
```

`json.dumps(produto)` sem adaptação causaria `TypeError`. O JSON leva os dados selecionados; não leva os métodos da classe nem recria automaticamente uma instância de `Produto`. Referência: [JSONEncoder e tipos suportados](https://docs.python.org/3/library/json.html#json.JSONEncoder).

## Curiosidades com fonte

1. **O nome não obriga o uso de JavaScript.** A proposta é intercâmbio independente de linguagem. [JSON.org](https://json.org/json-en.html).
2. **Um documento pode conter apenas `42`, `true` ou `"oi"`.** A raiz não precisa ser objeto ou array; contratos de APIs podem impor uma estrutura específica. [RFC 8259, seção 2](https://www.rfc-editor.org/rfc/rfc8259#section-2).
3. **JSON não tem tipo data.** Uma data como `"2026-12-09"` é uma string cuja interpretação deve ser combinada pela aplicação. [MDN — JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON).
4. **Objeto não tem ordem semântica de campos; array tem ordem.** Não dependa de a propriedade `nome` aparecer antes de `idade`. [RFC 8259, seções 4 e 5](https://www.rfc-editor.org/rfc/rfc8259#section-4).
5. **O módulo Python é um pouco permissivo por padrão.** Pode aceitar nomes repetidos, preservando o último valor, e valores especiais como `NaN`. Aceitação por uma biblioteca não prova conformidade com o padrão. [Python — conformidade e interoperabilidade](https://docs.python.org/3/library/json.html#standard-compliance-and-interoperability).
6. **UTF-8 é a codificação exigida para intercâmbio JSON fora de ecossistemas fechados.** Isso ajuda sistemas distintos a interpretar acentos de maneira compatível. [RFC 8259, seção 8.1](https://www.rfc-editor.org/rfc/rfc8259#section-8.1).
7. **“Privado” em Python não é um cofre.** O mecanismo de dois sublinhados busca evitar conflitos de nomes, especialmente em subclasses. [Python — variáveis privadas](https://docs.python.org/3/tutorial/classes.html#private-variables).

## Quiz — 15 perguntas com resposta e explicação

### 1. A classe é uma casa pronta ou a planta da casa?

**Resposta:** a planta. **Explicação:** a classe define o modelo; objetos são instâncias concretas que podem ter dados diferentes.

### 2. Em `produto.nome` e `produto.etiqueta()`, qual é atributo e qual é método?

**Resposta:** `nome` é atributo; `etiqueta()` chama um método. **Explicação:** o atributo guarda informação; o método executa uma operação.

### 3. `_saldo` e `__saldo` garantem que ninguém acesse o valor?

**Resposta:** não. **Explicação:** um sublinhado sinaliza uso não público; dois acionam transformação do nome. Nenhum oferece sigilo absoluto.

### 4. Uma classe com método abstrato ainda não implementado pode ser instanciada?

**Resposta:** não, quando declarada pelo mecanismo `ABC`/`abstractmethod`. **Explicação:** é necessário fornecer uma implementação concreta dos métodos abstratos antes de instanciar a classe.

### 5. Piano e violão têm `tocar()`, com resultados diferentes. Qual conceito aparece?

**Resposta:** polimorfismo. **Explicação:** a mesma operação é utilizada com comportamentos próprios de cada objeto; em Python isso pode ocorrer sem herança comum.

### 6. Jogadores independentes reunidos em um time ilustram agregação ou composição?

**Resposta:** agregação. **Explicação:** o exemplo trata os jogadores como entidades independentes do time. Já os itens pertencentes a um pedido ilustram composição no modelo adotado.

### 7. Uma bicicleta elétrica “é um tipo de” bicicleta. Que relação isso sugere?

**Resposta:** herança. **Explicação:** a classe especializada pode aproveitar comportamentos da classe geral e acrescentar outros.

### 8. JSON só pode ser utilizado por JavaScript?

**Resposta:** não. **Explicação:** sua sintaxe tem origem no JavaScript, mas o formato é independente de linguagem; Python oferece o módulo `json`.

### 9. Qual é válido: `{'nome': 'Lia'}` ou `{"nome": "Lia"}`?

**Resposta:** o segundo. **Explicação:** JSON exige aspas duplas nos nomes e nas strings. O primeiro pode representar um dicionário no código Python.

### 10. O que há de errado em `{"ativo": true,}`?

**Resposta:** a vírgula antes de `}`. **Explicação:** vírgulas separam membros; não podem aparecer depois do último membro.

### 11. Para que servem `{}` e `[]` em JSON?

**Resposta:** `{}` delimita objeto; `[]` delimita array. **Explicação:** objeto reúne campos nomeados; array reúne valores em sequência. Uma coleção de alunos pode ser um array de objetos.

### 12. Como `true`, `false` e `null` são representados após a leitura em Python?

**Resposta:** `True`, `False` e `None`. **Explicação:** a biblioteca converte os literais do formato para os valores correspondentes da linguagem.

### 13. Qual função transforma um dict em string JSON: dumps ou loads?

**Resposta:** `json.dumps()`. **Explicação:** `dumps` serializa para texto; `loads` interpreta texto JSON e devolve estruturas Python.

### 14. Para salvar e depois ler dados usando arquivos abertos, quais funções utilizar?

**Resposta:** `json.dump(dados, arquivo)` e `json.load(arquivo)`. **Explicação:** as versões sem `s` trabalham com o arquivo; as versões com `s` trabalham com texto em memória.

### 15. JSON aceita comentários? XML aceita? Isso torna um deles sempre melhor?

**Resposta:** JSON padrão não aceita; XML aceita; nenhum é sempre melhor. **Explicação:** a escolha depende da estrutura e dos requisitos. JSON é conveniente para muitos dados de APIs; XML também oferece recursos voltados a documentos e marcação.

## Atividade prática de fechamento

Monte uma lista de dois produtos em Python, cada um com `nome`, `preco` e `disponivel`. Converta para JSON legível; grave em `produtos.json`; leia o arquivo e mostre o nome do primeiro produto. Antes de executar, identifique quais valores serão `true` ou `false` no arquivo. Use os blocos da Parte B como guia.

**Critério de conclusão:** o arquivo deve ser JSON válido e a leitura deve recuperar uma lista com dois dicionários. A distinção a reter é: classe modela, objeto existe no programa, dicionário organiza dados em memória e JSON representa dados em texto.

## Fontes e URLs

Consulta realizada em **09/12/2026**. A pesquisa prioriza especificações e documentação oficial para as regras técnicas. Os portais educacionais solicitados foram localizados como apoio e leitura complementar; as definições normativas foram conferidas nas fontes primárias, inclusive quando artigos antigos simplificam os tipos ou apresentam aspas tipográficas.

### Documentação e padrões usados na fundamentação

1. **Python — Classes.** Classes, instâncias, atributos, métodos, herança e encapsulamento. https://docs.python.org/3/tutorial/classes.html
2. **Python — Modules.** Módulos e pacotes. https://docs.python.org/3/tutorial/modules.html
3. **Python — abc.** Classes abstratas. https://docs.python.org/3/library/abc.html
4. **Python — enum.** Enumerações. https://docs.python.org/3/library/enum.html
5. **Python — Built-in functions / type.** Criação dinâmica de classes. https://docs.python.org/3/library/functions.html#type
6. **Python — Compound statements / class definitions.** Definição e aninhamento de classes. https://docs.python.org/3/reference/compound_stmts.html#class-definitions
7. **Python — typing.Protocol.** Contratos estruturais e anotações. https://docs.python.org/3/library/typing.html#typing.Protocol
8. **Python — json.** Conversões, arquivos, erros e interoperabilidade. https://docs.python.org/3/library/json.html
9. **Python — Input and Output.** Serialização em arquivos. https://docs.python.org/3/tutorial/inputoutput.html#saving-structured-data-with-json
10. **Python — Data Structures / Dictionaries.** Dicionários. https://docs.python.org/3/tutorial/datastructures.html#dictionaries
11. **Python — Glossary / duck typing.** Uso baseado em comportamento. https://docs.python.org/3/glossary.html#term-duck-typing
12. **JSON.org — Introducing JSON.** Estruturas e gramática do formato. https://json.org/json-en.html
13. **IETF / RFC Editor — RFC 8259, Tim Bray, dezembro de 2017.** Padrão JSON, sintaxe e interoperabilidade. https://www.rfc-editor.org/rfc/rfc8259
14. **IETF / RFC Editor — RFC 4627, Douglas Crockford, julho de 2006.** Referência histórica, atualmente obsoleta. https://www.rfc-editor.org/rfc/rfc4627
15. **IETF / RFC Editor — RFC 7159, março de 2014.** Etapa histórica da padronização, substituída pela RFC 8259. https://www.rfc-editor.org/rfc/rfc7159
16. **Ecma International — ECMA-404.** Sintaxe do formato de intercâmbio JSON. https://ecma-international.org/publications-and-standards/standards/ecma-404/
17. **MDN — Working with JSON.** Aplicações web, objetos e arrays. https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/JSON
18. **MDN — JSON.** Visão de referência e diferenças em relação a valores JavaScript. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON
19. **MDN — SyntaxError: JSON.parse: bad parsing.** Diagnóstico dos erros de sintaxe apresentados. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors/JSON_bad_parse
20. **OMG — UML 2.5.1.** Página oficial da especificação. https://www.omg.org/spec/UML/2.5.1
21. **OMG — UML 2.5.1, documento normativo.** Relações, propriedades e notação de classes. https://www.omg.org/spec/UML/2.5.1/PDF
22. **W3C — XML 1.0, quinta edição.** Elementos, atributos, comentários e conteúdo misto. https://www.w3.org/TR/xml/

### Leituras complementares dos portais solicitados

23. **Alura — O que é JSON: saiba como funciona o formato JSON, exemplos e como utilizar.** Introdução em português. https://www.alura.com.br/artigos/o-que-e-json
24. **Alura — Como funciona a API pública da Alura?** Exemplo real de disponibilização de dados JSON. https://suporte.alura.com.br/como-funciona-a-api-p%C3%BAblica-da-alura
25. **DevMedia — JSON Tutorial.** Introdução e comparação com XML; conferir a sintaxe com a RFC e evitar as aspas tipográficas de algumas listagens. https://www.devmedia.com.br/json-tutorial/25275
26. **Real Python — Working With JSON Data in Python.** Tutorial complementar de serialização e uso de arquivos. https://realpython.com/python-json/
27. **freeCodeCamp — Python Read JSON File – How to Load JSON from a File and Parse Dumps.** Exemplos adicionais das operações de leitura e escrita. https://www.freecodecamp.org/news/python-read-json-file-how-to-load-json-from-a-file-and-parse-dumps
