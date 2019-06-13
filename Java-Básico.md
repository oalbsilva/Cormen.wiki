### O que é uma Classe?
É uma descrição/template/esqueleto que define características (atributos) e comportamentos (métodos) de um Objeto.

```java
public class Personagem {
   // code
}
```
### O que é um Objeto?
Objeto é instância, ou exemplo, de uma Classe. É possível criar milhares de Objetos dado uma classe.

```java
Personagem personagem = new Personagem();
```
### O que são atributos?

São características de um Objeto.

```java
public class Personagem {
   private String nome;
   private String vocacao;
   private int magicLevel;
   private int level;
}
```

### O que são Métodos?

São comportamentos de um objeto.

```java
public int curar(){
   int totalCurado = (level*0.2)+(magicLevel*7.95)+51;
   return totalCurado;
}
```



