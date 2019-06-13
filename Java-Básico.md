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

São comportamentos de um objeto.

```java
public void liga(){
   ligado = true;
}

public boolean estaEmMovimento(){
   return valocidadeAtual > 0;   
} 
```




