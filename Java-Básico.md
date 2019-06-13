### O que é uma Classe?
É uma descrição/template/esqueleto que define características (atributos) e comportamentos (métodos) de um Objeto.

```java
public class Carro {
   // code
}
```
### O que é um Objeto?
Objeto é instância, ou exemplo, de uma Classe. É possível criar milhares de Objetos dado uma classe.

```java
Carro carro = new Carro();
Carro outroCarro = new Carro();
```
### O que são atributos?

São características de um Objeto.

```java
public class Carro {
   private String modelo;
   private String cor;
   private boolean ligado;
   private double velocidadeAtual;
}
```

### O que são Métodos?

São comportamentos de um objeto. Podem ou não retornar valores. E podem receber N argumentos (parâmetros).

```java
public void liga(){
   ligado = true;
}

public boolean estaEmMovimento(){
   return valocidadeAtual > 0;   
} 

public void pinta(String novaCor){
   cor = novaCor;  
} 
```
### Tipos de dados

Usado para definir o tipo do atributo;
Usado para definir o tipo do retorno de um método;
Usado para definir o tipo dos argumentos de um método;

```java
boolean // pode ser true ou false
char    // Character (Letra). 'A', 'B', 'Z', '0'
int     // Inteiro de 32 bits
long    // Inteiro de 64 bits
float   // Ponto flutuante de 32 bits
double  // Ponto flutuante de 64 bits
String  // Conjunto de characteres (palavras). 
// Não é um tipo primitivo e sim uma Classe default do Java!
```
### Operações aritméticas
```java
int adicao = 1 + 2; // resultado 3
int subtracao = 10 - 2; // resultado 8
int multiplicacao = 10 * 3; // resultado 30
int divisao = 30 / 3; // resultado 10
int resto = 30 % 4;  // resultado 2
```
Algumas dicas:
```java
int x = 0;
x++; // é a mesma operação que x = x + 1;

int y = 10;
y--; // é a mesma operação que y = y - 1;
```

### Operações lógicas
```java
boolean igual = 1 == 1; // resultado true
boolean diferente = 1 != 1; // resultado false
boolean maior = 10 > 2; // resultado true;
boolean menor = 2 < 10; // resultado true;
boolean maiorOuIgual = 10 >= 21; // resultado false;
boolean menorOuIgual = 10 <= 10; // resultado true;
```

### Estruturas de decisão

#### if
A estrutura de decisão if é utilizada para impor uma ou mais condições que deverão ser verdadeiras para a execução de um bloco de código.
```java
boolean condicao = 10 != 20;
if(condicao){
    // code
}
```
