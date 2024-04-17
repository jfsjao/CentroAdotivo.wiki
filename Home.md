<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

</head>
<body>

<h1>Desenvolvimento de um Sistema de Centro de Adoção de Animais</h1>

<h2>Introdução</h2>
<p>
    O presente trabalho tem como objetivo desenvolver uma aplicação orientada a objetos para um sistema de gerenciamento de um centro de adoção, visando a gestão eficiente de contas e transações.
É com grande entusiasmo que apresentamos nosso trabalho final, focado no desenvolvimento de um sistema integrado para centros de adoção de animais. Nosso projeto visa modernizar e otimizar a gestão de adoções, integrando eficiência operacional e preocupações com o bem-estar dos animais.

Ao longo deste trabalho, exploramos a implementação de um sistema de banco de dados personalizado, adaptado às necessidades específicas dos centros de adoção. Nosso objetivo é simplificar processos administrativos, como o cadastro de animais e adotantes, e promover uma experiência mais fluida e transparente para todos os envolvidos no processo de adoção.

Além disso, enfatizamos a importância da segurança e integridade dos dados, garantindo que informações sensíveis estejam protegidas contra acessos não autorizados. Nosso sistema incorpora práticas robustas de segurança cibernética, alinhadas com as melhores práticas da indústria de tecnologia da informação.

Durante esta apresentação, destacaremos os principais aspectos do nosso sistema, desde sua arquitetura até suas funcionalidades principais, demonstrando como ele pode contribuir significativamente para a eficiência e responsabilidade dos centros de adoção de animais.

</p>

## Objetivos

Com base em padrões e princípios de projeto amplamente aceitos na área de software, nossa meta é assegurar a qualidade, flexibilidade e facilidade de manutenção do sistema de adoção de animais. Utilizando padrões como Factory Method, Decorator , Observer e outros, pretendemos favorecer uma arquitetura modular e extensível, simplificando a adição de novas funcionalidades e acomodando alterações futuras de forma eficaz. Adicionalmente, utilizamos princípios de design robustos, como o princípio SOLID, para assegurar coesão, acoplamento mínimo e reutilização de código, o que auxilia na construção de um sistema resistente e expansível.



## Requisitos Opcionais e Telas do Sistema

Esta seção apresenta alguns requisitos opcionais do sistema e inclui alguns prints de tela para ilustrar a aparência e as funcionalidades principais.

### LOGO


![image](https://github.com/jfsjao/Centro-de-Adocao/assets/129016141/122de72e-b3e7-4495-a3ac-48efb7d720d5)




## Padrões de Projeto

Nesta seção, descreveremos os padrões de projeto utilizados no contexto do software e forneceremos um snippet de código que os utiliza.

### Padrão Observer

O padrão Observer é utilizado para notificar os adotantes sobre novos animais disponíveis para adoção. Ele estabelece uma relação de um-para-muitos entre objetos, de forma que quando um objeto sofre uma alteração, todos os seus observadores são avisados e atualizados automaticamente.

Descrição do Padrão: A interface Observer possui o método `update`, que é acionado quando o objeto observável sofre alterações em seu estado. A interface Subject define os métodos para inclusão, exclusão e notificação de observadores. A classe `AnimalAdocaoNotificador` age como o subject, enquanto a classe `Adotante` age como observer, sendo informada sobre a disponibilidade de novos animais para adoção.

```java
package org.example.Observer;

public interface Observer {
    void update(String message);
}

package org.example.Observer;


public interface Subject {
    void addObserver(Observer o);
    void removeObserver(Observer o);
    void notifyObservers(String message);
}

package org.example.Notificador;

import org.example.Observer.Observer;
import org.example.Observer.Subject;
import java.util.ArrayList;
import java.util.List;

public class AnimalAdocaoNotificador implements Subject {
    private List<Observer> observers = new ArrayList<>();

    @Override
    public void addObserver(Observer o) {
        if (!observers.contains(o)) {
            observers.add(o);
        }
    }

    @Override
    public void removeObserver(Observer o) {
        observers.remove(o);
    }

    @Override
    public void notifyObservers(String message) {
        for (Observer observer : observers) {
            observer.update(message);
        }
    }

    // Método auxiliar para adicionar a funcionalidade específica de notificação de novos animais
    public void novoAnimalDisponivel(String descricaoAnimal) {
        notifyObservers("Novo animal disponível para adoção: " + descricaoAnimal);
    }
}
```

### Padrão Factory Method

Padrão Factory Method: Utilizado na criação de objetos do tipo Animal de forma flexível.
A utilização do padrão Factory Method é para encapsular a criação de objetos em uma hierarquia de classes. Ele estabelece uma estrutura para produzir um objeto, porém delega às subclasses a decisão sobre qual classe instanciar. Dentro do nosso software, empregamos a classe AnimalFactory para gerar objetos do tipo Animal.

Descrição do Padrão: A classe AnimalFactory é uma classe abstrata que define um método abstrato criarAnimal, que é responsável por criar instâncias de objetos Animal. A classe AdotanteFactory é utilizada na criação flexível de objetos do tipo Adotante. Ela segue o padrão Factory Method, que encapsula a criação de objetos em uma hierarquia de classes. Essa classe abstrata define um método estático criarAdotante, responsável por criar instâncias de objetos Adotante. Como parte da estrutura do padrão, subclasses podem ser criadas para gerar instâncias específicas de Adotante, caso necessário.


```java
package org.example.Factory;

import org.example.Classes.Animal;

public class AnimalFactory {

    public static Animal criarAnimal(String id, String especie, String raca, int idade) {
        return new Animal(id, especie, raca, idade);
    }
}

package org.example.Factory;


import org.example.Classes.Adotante;

public class AdotanteFactory {

    public static Adotante criarAdotante(String id, String nome, String endereco, String preferenciaEspecie) {
        return new Adotante(id, nome, endereco, preferenciaEspecie);
    }
}

```

### Padrão Decorator

Padrão Decorator: Aplicado para adicionar funcionalidades adicionais aos objetos Animal, como vacinas e treinamento.
O padrão Decorator é utilizado para adicionar responsabilidades adicionais a um objeto de forma dinâmica. Ele permite estender as funcionalidades de um objeto sem alterar sua estrutura. No nosso contexto, utilizamos os decoradores TreinamentoDecorator e VacinaDecorator para adicionar funcionalidades de treinamento e vacinação aos objetos Animal.

Descrição do Padrão: A classe AnimalDecorator, que é abstrata, segue a interface IAnimal e tem um IAnimal como seu atributo. Classes TreinamentoDecorator e VacinaDecorator adicionam funcionalidades específicas de treinamento e vacinação aos objetos Animal decorados, estendendo a classe AnimalDecorator.


```java
package org.example.Decorator;

import org.example.Interface.IAnimal;

public abstract class AnimalDecorator implements IAnimal {
    protected IAnimal animalDecorado;

    public AnimalDecorator(IAnimal animal) {
        this.animalDecorado = animal;
    }

    @Override
    public String getId() {
        return animalDecorado.getId();
    }

    @Override
    public void setId(String id) {
        animalDecorado.setId(id);
    }

    @Override
    public String getEspecie() {
        return animalDecorado.getEspecie();
    }

    @Override
    public void setEspecie(String especie) {
        animalDecorado.setEspecie(especie);
    }

    @Override
    public String getRaca() {
        return animalDecorado.getRaca();
    }

    @Override
    public void setRaca(String raca) {
        animalDecorado.setRaca(raca);
    }

    @Override
    public int getIdade() {
        return animalDecorado.getIdade();
    }

    @Override
    public void setIdade(int idade) {
        animalDecorado.setIdade(idade);
    }

    @Override
    public String getDescricao() {
        return animalDecorado.getDescricao();
    }
}

package org.example.Decorator;

import org.example.Interface.IAnimal;

public class VaccinatedDecorator extends AnimalDecorator {

    public VaccinatedDecorator(IAnimal animal) {
        super(animal);
    }

    @Override
    public String getDescricao() {
        return super.getDescricao() + ", vacinado";
    }
}
```

### Padrão Strategy

Padrão Strategy: Utilizado para definir diferentes estratégias de correspondência entre animais e adotantes.
A estratégia Strategy é empregada para estabelecer um grupo de algoritmos, protegê-los em um invólucro e permitir sua substituição. Na situação em que nos encontramos, empregamos a interface MatchingStrategy para estabelecer um método de correspondência entre animais disponíveis para adoção e possíveis adotantes.

Descrição do Padrão: A interface MatchingStrategy possui a função match, a qual verifica se um animal disponível para adoção atende aos critérios de preferência de um adotante. A classe GestaoAdocao usa essa interface para fazer a ligação entre animais e adotantes, possibilitando a mudança dinâmica de algoritmos de correspondência.

```java
package org.example.Observer;

import org.example.Interface.IAnimal;
import org.example.Classes.Adotante;

public interface MatchingStrategy {
    boolean match(IAnimal animal, Adotante adotante);
}

```

### Padrão Singleton

Padrão Singleton: Utilizado para garantir uma única instância de uma classe em toda a aplicação.
O padrão Singleton é adotado para criar uma única instância de uma classe e fornecer um ponto de acesso global a essa instância. Na prática, isso significa que a classe tem um construtor privado e gerencia sua própria instância única.

Descrição do Padrão: A classe Singleton possui um atributo privado que armazena sua única instância. Essa classe também fornece um método público estático, geralmente chamado getInstance, que é responsável por criar essa instância, se ainda não existir, e retorná-la sempre que solicitado. Isso garante que a instância seja criada apenas uma vez, no primeiro acesso, e que todas as subsequentes chamadas ao método getInstance retornem a mesma instância. A implementação típica do Singleton também é projetada para ser segura em ambientes de múltiplas threads, onde várias threads podem tentar criar a instância ao mesmo tempo. Isso é geralmente alcançado sincronizando o método ou usando inicialização estática de instância.

```java
private static GestaoAdocao instance;  // Única instância

    private List<Observer> observers = new ArrayList<>();
    private List<IAnimal> animaisDisponiveis = new ArrayList<>();
    private List<String> animalToAdotante = new ArrayList<>();

    private GestaoAdocao() {}

    public static synchronized GestaoAdocao getInstance() {
        if (instance == null) {
            instance = new GestaoAdocao();
        }
        return instance;
    }

```


## Princípios de Projeto

### Princípio da Responsabilidade Única (Single Responsibility Principle - SRP) & Princípio Aberto-Fechado (OCP)

Cada método na classe Adotante tem uma única responsabilidade bem definida. Por exemplo, os métodos getNome(), getEndereco(), getPreferenciaEspecie() e getId() têm a responsabilidade de retornar informações específicas sobre o adotante. O método setEndereco() é responsável por atualizar o endereço do adotante. Isso promove a coesão e facilita a manutenção da classe.
A classe Adotante está aberta para extensão, mas fechada para modificação. Isso significa que, se desejarmos adicionar novos comportamentos ou funcionalidades para a classe Adotante, podemos fazer isso estendendo a classe ou implementando novas interfaces, sem precisar modificar o código existente.



### Princípio da Substituição de Liskov (Liskov Substitution Principle - LSP)

Ao implementar a interface IAnimal, a classe Animal está em conformidade com o LSP, pois qualquer código que funcione com um objeto do tipo IAnimal também funcionará com um objeto do tipo Animal, assumindo que Animal implementa corretamente todos os métodos definidos na interface.


### Princípio de Inversão de Dependências (DIP)
A classe GestaoAdocao depende da abstração Observer (interface), e não de implementações concretas. Isso é uma aplicação do Princípio de Inversão de Dependências, que sugere que as classes de alto nível não devem depender de classes de baixo nível, mas de abstrações.


<h2>Conclusão</h2>
<p>
    A criação do sistema de gerenciamento de adoção de animais foi um desafio recompensador, no qual utilizamos diversos padrões e princípios de design para desenvolver uma solução eficaz e resistente. Durante este estudo, investigamos a relevância de padrões de design como Observer, Factory Method, Decorator e Strategy, os quais auxiliaram na criação de uma arquitetura flexível e de fácil manutenção. Também enfatizamos a utilização dos princípios de design, como o Princípio da Única Responsabilidade, Princípio Aberto-Fechado e Princípio da Inversão de Dependência, os quais auxiliaram na criação de um código coeso e de excelente qualidade. Apesar de termos enfrentado dificuldades durante o processo de evolução, como a complexidade de certos padrões e a exigência de melhorar o desempenho, essas barreiras nos deram chances de aprendizado e crescimento.
Resumidamente, este projeto não apenas nos deu a oportunidade de colocar em prática o que aprendemos em aula, mas também nos motivou a descobrir novas ideias e métodos de design de software. Temos certeza de que o sistema que criamos para a adoção de animais é robusto e flexível, suprindo as demandas dos utilizadores e promovendo o bem-estar dos animais.

</p>


<h2>Autores</h2>
<ul>
    <li><strong>Ian Seki</strong> </li>
    <li><strong>João Felipe</strong> </li>
    <li><strong>Lívia</strong> </li>
   <li><strong>Marcelo Augusto</strong> </li>

</ul>
</body>

</html>


