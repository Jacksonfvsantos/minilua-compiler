# MiniLua Compiler

## Sobre o projeto

O MiniLua Compiler é um projeto desenvolvido para a disciplina de Compiladores. Ele consiste na criação de um compilador simplificado, baseado em um subconjunto da linguagem Lua, utilizando Java.

O objetivo do projeto é colocar em prática os conceitos estudados durante a disciplina, desde a leitura do código-fonte até sua execução.

O compilador recebe um arquivo `.lua`, realiza as etapas de análise e transforma o programa em instruções que são executadas por uma máquina virtual desenvolvida no próprio projeto.

## Como funciona

O compilador possui algumas etapas, cada uma responsável por uma parte do processo:

1. **Lexer:** faz a leitura do código e identifica os elementos presentes, como palavras reservadas, números e operadores.
2. **Parser:** verifica se o código está escrito corretamente e organiza sua estrutura.
3. **AST:** representa a organização do programa em uma estrutura de árvore.
4. **Análise semântica:** verifica questões como variáveis não declaradas e incompatibilidade de tipos.
5. **Código intermediário (TAC):** transforma o programa em uma representação intermediária.
6. **Bytecode:** converte o código intermediário em instruções para a máquina virtual.
7. **Máquina virtual:** executa as instruções geradas pelo compilador.

## Funcionalidades

O MiniLua permite utilizar:

- Declaração de variáveis com `local`.
- Atribuição de valores.
- Operações matemáticas: `+`, `-`, `*` e `/`.
- Comparações: `==`, `~=`, `<`, `>`, `<=` e `>=`.
- Valores inteiros e booleanos (`true` e `false`).
- Estruturas condicionais `if`, `else` e `end`.
- Estruturas de repetição `while` e `do`.
- Comando `print()` para exibir valores.
- Comando `read()` para receber números inteiros digitados pelo usuário.
- Comentários utilizando `--`.

## Limitações

Como o projeto implementa apenas uma parte da linguagem Lua, alguns recursos não estão disponíveis.

Entre eles estão:

- Utilização de strings e números decimais.
- Criação de funções pelo usuário.
- Utilização de tabelas.
- Estrutura de repetição `for`.
- Operadores lógicos `and`, `or` e `not`.
- Comandos `return` e `break`.
- Utilização de vários argumentos em uma chamada de função.

O comando `print()` aceita apenas um argumento, e o `read()` não recebe argumentos.

## Tecnologias utilizadas

- Java 21
- Maven
- JUnit 5
- JaCoCo
- Apache NetBeans

## Organização do projeto

O projeto está organizado da seguinte maneira:

```text
minilua-compiler/
│
├── programas/
│   ├── exemplo.lua
│   ├── fatorial.lua
│   └── entrada_usuario.lua
│
├── src/
│   ├── main/
│   │   └── java/
│   └── test/
│       └── java/
│
├── pom.xml
├── .gitignore
└── README.md
```

A pasta `src/main/java` contém o código-fonte do compilador, enquanto `src/test/java` contém os testes automatizados.

A pasta `programas` reúne alguns arquivos `.lua` utilizados para demonstrar o funcionamento do projeto.

## Como executar o projeto

### Requisitos

Para executar o projeto, é necessário ter:

- JDK 21 instalado.
- Maven instalado.
- Um terminal ou ambiente de desenvolvimento Java.

### Compilando o projeto

Abra o terminal na pasta principal do projeto e execute:

```bash
mvn clean compile
```

### Executando um programa pelo terminal

Depois de compilar, execute o comando abaixo informando o arquivo `.lua` desejado:

```bash
java -cp target/classes com.mycompany.minilua.compiler.MiniluaCompiler programas/exemplo.lua
```

O compilador apresentará as etapas realizadas e, ao final, exibirá o resultado da execução.

### Executando pelo Apache NetBeans (via Arguments)

Também é possível executar e testar os arquivos `.lua` diretamente pela interface do Apache NetBeans sem precisar digitar comandos no terminal:

1. Clique com o botão direito sobre o projeto na aba **Projects** e selecione **Properties**.
2. No menu lateral esquerdo, acesse a categoria **Run**.
3. No campo **Arguments**, informe o caminho relativo do programa desejado:
   ```text
   programas/exemplo.lua
   ```
4. Clique em **OK** e execute o projeto pressionando **F6** (ou clicando em **Run Project**).

> **Dica:** Você pode criar perfis diferentes em **Configuration > New...** (por exemplo, `Exemplo`, `Fatorial` e `EntradaUsuario`), cada um apontando para o seu respectivo arquivo `.lua` em **Arguments**, permitindo alternar rapidamente entre os programas pela barra superior da IDE. Caso adapte o método `main` para iterar sobre `args`, também é possível informar múltiplos arquivos separados por espaço (ex.: `programas/exemplo.lua programas/fatorial.lua`).

### Programas disponíveis

Na pasta `programas`, estão disponíveis três exemplos:

| Arquivo | O que demonstra |
|---|---|
| `exemplo.lua` | Declaração de variáveis e operações matemáticas. |
| `fatorial.lua` | Utilização de repetição com `while` e operações matemáticas. |
| `entrada_usuario.lua` | Leitura de um número com `read()` e utilização de `if/else`. |

Para executar outro exemplo, basta substituir o nome do arquivo no comando ou no campo **Arguments**.

**Observação:** o programa `entrada_usuario.lua` precisa receber um número pelo teclado. Por isso, recomenda-se executá-lo em um terminal que permita entrada de dados, como o PowerShell ou o console integrado da IDE.

## Testes

O projeto possui testes automatizados para verificar o funcionamento das diferentes partes do compilador.

Para executar todos os testes, utilize:

```bash
mvn clean test
```

Também é possível gerar o relatório de cobertura dos testes com:

```bash
mvn clean verify
```

O relatório do JaCoCo ficará disponível em:

```text
target/site/jacoco/index.html
```

## Considerações finais

O desenvolvimento do MiniLua Compiler permitiu colocar em prática os principais conceitos estudados na disciplina de Compiladores.

Durante o projeto, foram trabalhadas etapas como análise léxica, análise sintática, análise semântica, geração de código e execução em uma máquina virtual.

Apesar de possuir algumas limitações em relação à linguagem Lua original, o projeto atende à proposta de implementar um compilador simplificado e demonstrar seu funcionamento por meio de programas de exemplo.