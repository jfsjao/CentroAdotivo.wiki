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

Descrição do Padrão: A classe AnimalFactory é uma classe abstrata que define um método abstrato createAnimal, que é responsável por criar instâncias de objetos Animal. Subclasses dessa classe, como GatoFactory e CaoFactory, implementam esse método para criar instâncias específicas de gatos e cães, respectivamente.


```java
package org.example.Factory;

import org.example.Classes.Animal;

public class AnimalFactory {
    public Animal createAnimal(String id, String especie, String raca, int idade) {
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
    protected IAnimal animalDecorado; // Alterado de Animal para IAnimal

    public AnimalDecorator(IAnimal animal) { // Alterado de Animal para IAnimal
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
import org.example.Classes.Animal;

public class VaccinatedDecorator extends AnimalDecorator {

    public VaccinatedDecorator(Animal animal) {
        super(animal);
    }

    @Override
    public String getDescricao() {
        return super.getDescricao() + ", vacinado";
    }
}
// Na main
 // Decorando o cachorro como vacinado e garantindo que ainda é tratado como Animal
        Animal vaccinatedDog = new VaccinatedDecorator(dog);
```

### Padrão Strategy

Padrão Strategy: Utilizado para definir diferentes estratégias de correspondência entre animais e adotantes.
A estratégia Strategy é empregada para estabelecer um grupo de algoritmos, protegê-los em um invólucro e permitir sua substituição. Na situação em que nos encontramos, empregamos a interface MatchingStrategy para estabelecer um método de correspondência entre animais disponíveis para adoção e possíveis adotantes.

Descrição do Padrão: A interface MatchingStrategy possui a função match, a qual verifica se um animal disponível para adoção atende aos critérios de preferência de um adotante. A classe GestaoAdocao usa essa interface para fazer a ligação entre animais e adotantes, possibilitando a mudança dinâmica de algoritmos de correspondência.

```java
package org.example.Observer;

import org.example.Classes.Adotante;
import org.example.Classes.Animal;

public interface MatchingStrategy {
    boolean match(Animal animal, Adotante adotante);
}

package org.example.Classes;

import org.example.Firebase.AnimalFirebaseDAO;
import org.example.Notificador.AnimalAdocaoNotificador;
import org.example.Observer.MatchingStrategy;
import org.example.Classes.Animal;

import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;

public class GestaoAdocao {
    private AnimalAdocaoNotificador notificador;
    private AnimalFirebaseDAO animalDao;
    private Set<String> registeredIds = new HashSet<>();
    private Map<String, String> animalToAdotante = new HashMap<>();

    public GestaoAdocao(AnimalAdocaoNotificador notificador) {
        this.notificador = notificador;
        this.animalDao = new AnimalFirebaseDAO();
    }

    public void adicionarAnimal(Animal animal) {
        if (registerId(animal.getId())) {
            animalDao.create(animal.getId(), animal);
            notificador.novoAnimalDisponivel(animal.getDescricao());
        } else {
            System.err.println("Erro: ID do animal já está em uso.");
        }
    }

    public void realizarAdocao(Animal animal, Adotante adotante, MatchingStrategy strategy) {
        if (strategy.match(animal, adotante)) {
            System.out.println("Match realizado com sucesso entre " + adotante.getNome() + " e o animal: " + animal.getDescricao() + ".");
            if (canDelete(animal.getId())) {
                deletarAnimal(animal.getId());
            } else {
                System.err.println("Erro: Animal não pode ser excluído porque está vinculado.");
            }
        } else {
            System.out.println("Não foi possível realizar o match.");
        }
    }

    private boolean registerId(String id) {
        return registeredIds.add(id);
    }

    private void unregisterId(String id) {
        registeredIds.remove(id);
    }

    private boolean canDelete(String id) {
        return !animalToAdotante.containsKey(id);
    }

    public void linkAnimalAdotante(String animalId, String adotanteId) {
        animalToAdotante.put(animalId, adotanteId);
    }

    public void unlinkAnimalAdotante(String animalId) {
        animalToAdotante.remove(animalId);
    }

    public void deletarAnimal(String animalId) {
        if (canDelete(animalId)) {
            animalDao.delete(animalId);
            unregisterId(animalId);
            System.out.println("Animal deletado com sucesso.");
        } else {
            System.err.println("Não pode deletar animal, ainda está vinculado.");
        }
    }
}
```
### Padrão Visitor
O padrão Visitor pode ser aplicado para adicionar novas operações aos objetos Animal e Adotante sem modificar suas classes. Isso mantém o código aberto para extensão, permitindo que você adicione novas operações sem alterar a estrutura existente dos objetos.
```java
public interface Visitor {
    void visit(Animal animal);
    void visit(Adotante adotante);
}

public class AnimalDetailsPrinter implements Visitor {
    @Override
    public void visit(Animal animal) {
        System.out.println("Animal: " + animal.getEspecie() + ", Idade: " + animal.getIdade());
    }

    @Override
    public void visit(Adotante adotante) {
        System.out.println("Adotante: " + adotante.getNome() + ", Preferência de Espécie: " + adotante.getPreferenciaEspecie());
    }
}

public class Animal implements IAnimal {
    // Implementação existente

    public void accept(Visitor visitor) {
        visitor.visit(this);
    }
}

public class Adotante implements IAdotante {
    // Implementação existente

    public void accept(Visitor visitor) {
        visitor.visit(this);
    }
}

public class Main {
    public static void main(String[] args) {
        Animal dog = new Animal("001", "Cachorro", "Labrador", 5);
        Adotante adotante = new Adotante("002", "João", "Rua ABC, 123", "Cachorro");

        Visitor animalDetailsPrinter = new AnimalDetailsPrinter();

        dog.accept(animalDetailsPrinter);
        adotante.accept(animalDetailsPrinter);
    }
}


```



## Princípios de Projeto

### Princípio da Responsabilidade Única (Single Responsibility Principle - SRP)

A classe Adotante e a interface IAdotante  seguem o SRP, pois cada uma delas tem uma única responsabilidade: a classe Adotante encapsula os detalhes de um adotante, enquanto a interface IAdotante define a interface para interagir com um adotante.

```java
package org.example.Classes;

import org.example.Interface.IAdotante;

public class Adotante implements IAdotante {
    private String id;
    private String nome;
    private String endereco;
    private String preferenciaEspecie;

    public Adotante() {
        // Construtor padrão necessário para Firebase
    }

    public Adotante(String id, String nome, String endereco, String preferenciaEspecie) {
        this.id = id;
        this.nome = nome;
        this.endereco = endereco;
        this.preferenciaEspecie = preferenciaEspecie;
    }

    @Override
    public String getId() {
        return id;
    }

    @Override
    public void setId(String id) {
        this.id = id;
    }

    @Override
    public String getNome() {
        return nome;
    }

    @Override
    public void setNome(String nome) {
        this.nome = nome;
    }

    @Override
    public String getEndereco() {
        return endereco;
    }

    @Override
    public void setEndereco(String endereco) {
        this.endereco = endereco;
    }

    @Override
    public String getPreferenciaEspecie() {
        return preferenciaEspecie;
    }

    @Override
    public void setPreferenciaEspecie(String preferenciaEspecie) {
        this.preferenciaEspecie = preferenciaEspecie;
    }
}

package org.example.Interface;

public interface IAdotante {
    String getId();
    void setId(String id);
    String getNome();
    void setNome(String nome);
    String getEndereco();
    void setEndereco(String endereco);
    String getPreferenciaEspecie();
    void setPreferenciaEspecie(String preferenciaEspecie);
}
```

### Princípio da Substituição de Liskov (Liskov Substitution Principle - LSP)

Ao implementar a interface IAnimal, a classe Animal está em conformidade com o LSP, pois qualquer código que funcione com um objeto do tipo IAnimal também funcionará com um objeto do tipo Animal, assumindo que Animal implementa corretamente todos os métodos definidos na interface.

```java
package org.example.Interface;

public interface IAnimal {
    String getId();
    void setId(String id);
    String getEspecie();
    void setEspecie(String especie);
    String getRaca();
    void setRaca(String raca);
    int getIdade();
    void setIdade(int idade);
    String getDescricao();
}
Animal.java:
package org.example.Classes;

import org.example.Interface.IAnimal;

public class Animal implements IAnimal {
    private String id;
    private String especie;
    private String raca;
    private int idade;
    private String descricao;

    // Implementação dos métodos da interface
    @Override
    public String getId() {
        return id;
    }

    @Override
    public void setId(String id) {
        this.id = id;
    }

    @Override
    public String getEspecie() {
        return especie;
    }

    @Override
    public void setEspecie(String especie) {
        this.especie = especie;
    }

    @Override
    public String getRaca() {
        return raca;
    }

    @Override
    public void setRaca(String raca) {
        this.raca = raca;
    }

    @Override
    public int getIdade() {
        return idade;
    }

    @Override
    public void setIdade(int idade) {
        this.idade = idade;
    }

    @Override
    public String getDescricao() {
        return descricao;
    }

    // Implementação do construtor e outros métodos necessários
}
```
### Princípio de Inversão de Dependências (DIP)
A classe AdotanteFirebaseDAO depende de abstrações (FirebaseDAO<Adotante>) em vez de concretizações (AdotanteFirebaseDAO). Isso significa que ela não depende diretamente de implementações específicas, o que torna o código mais flexível e fácil de modificar ou estender.
```java
package org.example.Firebase;

import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.ValueEventListener;
import org.example.Classes.Adotante;
import org.example.Interface.IAdotante;
import java.util.function.Consumer;

public class AdotanteFirebaseDAO implements FirebaseDAO<Adotante> {
    private DatabaseReference dbRef = FirebaseDatabase.getInstance().getReference("adotantes");

    @Override
    public void create(String key, Adotante data) {
        dbRef.child(key).setValue(data, (databaseError, databaseReference) -> {
            if (databaseError != null) {
                System.err.println("Data could not be saved: " + databaseError.getMessage());
            } else {
                System.out.println("Data saved successfully.");
            }
        });
    }

    @Override
    public void read(String key, Consumer<Adotante> callback) {
        dbRef.child(key).addListenerForSingleValueEvent(new ValueEventListener() {
            @Override
            public void onDataChange(DataSnapshot dataSnapshot) {
                Adotante adotante = dataSnapshot.getValue(Adotante.class);
                if (adotante != null) {
                    callback.accept(adotante);
                } else {
                    System.err.println("Failed to read data: Adotante not found.");
                }
            }

            @Override
            public void onCancelled(DatabaseError databaseError) {
                System.err.println("Failed to read data: " + databaseError.getMessage());
            }
        });
    }

    @Override
    public void update(String key, Adotante data) {
        dbRef.child(key).setValue(data, (databaseError, databaseReference) -> {
            if (databaseError != null) {
                System.err.println("Data could not be updated: " + databaseError.getMessage());
            } else {
                System.out.println("Data updated successfully.");
            }
        });
    }

    @Override
    public void delete(String key) {
        dbRef.child(key).removeValue((databaseError, databaseReference) -> {
            if (databaseError != null) {
                System.err.println("Data could not be deleted: " + databaseError.getMessage());
            } else {
                System.out.println("Data deleted successfully.");
            }
        });
    }
}
```
### Princípio de Segregação de Interface (Interface Segregation Principle - ISP)
A interface FirebaseDAO<Adotante> é projetada de forma que ela fornece apenas os métodos necessários para gerenciar objetos Adotante no Firebase. Isso significa que os clientes da interface não são forçados a depender de métodos que não usam, o que torna o código mais modular e fácil de manter.
```java
public class AdotanteFirebaseDAO implements FirebaseDAO<Adotante> {
    private DatabaseReference dbRef = FirebaseDatabase.getInstance().getReference("adotantes");

    @Override
    public void create(String key, Adotante data) {
        dbRef.child(key).setValue(data, (databaseError, databaseReference) -> {
            if (databaseError != null) {
                System.err.println("Data could not be saved: " + databaseError.getMessage());
            } else {
                System.out.println("Data saved successfully.");
            }
        });
    }

    @Override
    public void read(String key, Consumer<Adotante> callback) {
        dbRef.child(key).addListenerForSingleValueEvent(new ValueEventListener() {
            @Override
            public void onDataChange(DataSnapshot dataSnapshot) {
                Adotante adotante = dataSnapshot.getValue(Adotante.class);
                if (adotante != null) {
                    callback.accept(adotante);
                } else {
                    System.err.println("Failed to read data: Adotante not found.");
                }
            }

            @Override
            public void onCancelled(DatabaseError databaseError) {
                System.err.println("Failed to read data: " + databaseError.getMessage());
            }
        });
    }

    @Override
    public void update(String key, Adotante data) {
        dbRef.child(key).setValue(data, (databaseError, databaseReference) -> {
            if (databaseError != null) {
                System.err.println("Data could not be updated: " + databaseError.getMessage());
            } else {
                System.out.println("Data updated successfully.");
            }
        });
    }

    @Override
    public void delete(String key) {
        dbRef.child(key).removeValue((databaseError, databaseReference) -> {
            if (databaseError != null) {
                System.err.println("Data could not be deleted: " + databaseError.getMessage());
            } else {
                System.out.println("Data deleted successfully.");
            }
        });
    }
}
```

<h2>Framework</h2>
<p>
    Framework Utilizado: Firebase
Por que decidimos utilizar o Firebase?
O Firebase oferece uma ampla gama de ferramentas e recursos que podem acelerar o desenvolvimento de aplicativos e melhorar a experiência do usuário. No entanto, os desenvolvedores devem estar cientes das desvantagens, como a complexidade da estimativa de cobrança e a limitação de suporte para bancos de dados SQL, ao escolher o Firebase para seus projetos.

</p>

<h2>Código de Exemplo</h2>
<p>
    Aqui está um trecho de código que ilustra a utilização do Framework
</p>

<pre><code>
// Exemplo de uso do JDBC para conectar e interagir com o banco de dados SQLite
package org.example.Firebase;


import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import java.util.function.Consumer;

public interface FirebaseDAO<T> {
    DatabaseReference dbRef = FirebaseDatabase.getInstance().getReference();

    void create(String key, T data);
    void read(String key, Consumer<T> callback);
    void update(String key, T data);
    void delete(String key);
}


import java.io.IOException;
import java.io.InputStream;

public class FirebaseInit {
    public static void initialize() {
        try (InputStream serviceAccount = FirebaseInit.class.getClassLoader().getResourceAsStream("CentroAdotivo.json")) {  // Corrigi o nome do arquivo
            if (serviceAccount == null) {
                System.err.println("Não foi possível encontrar o arquivo CentroAdotivo.json");
                return;
            }

            FirebaseOptions options = new FirebaseOptions.Builder()
                    .setCredentials(GoogleCredentials.fromStream(serviceAccount))
                    .setDatabaseUrl("https://centro-de-adocao-default-rtdb.firebaseio.com/")  // Certifique-se de que a URL está correta
                    .build();

            if (FirebaseApp.getApps().isEmpty()) {  // Verifica se já foi inicializado
                FirebaseApp.initializeApp(options);
            }
            System.out.println("Firebase initialized successfully.");
        } catch (IOException e) {
            System.err.println("Falha ao inicializar o Firebase: " + e.getMessage());
        }
    }
}

</code></pre>

<h2>Vantagens e Desvantagens</h2>
<p>Vantagens:
Plano Gratuito: O Firebase oferece um plano gratuito que pode ser suficiente para muitos projetos iniciais ou pequenos, permitindo que os desenvolvedores começem sem custo inicial.

Desvantagens:
Manipulação de Propriedades ACID: O Firebase não suporta completamente as propriedades ACID (Atomicidade, Consistência, Isolamento, Durabilidade), o que pode ser um problema para aplicações que requerem transações complexas .

</p>


<h2>Conclusão</h2>
<p>
    A criação do sistema de gerenciamento de adoção de animais foi um desafio recompensador, no qual utilizamos diversos padrões e princípios de design para desenvolver uma solução eficaz e resistente. Durante este estudo, investigamos a relevância de padrões de design como Observer, Factory Method, Decorator, Singleton e Strategy, os quais auxiliaram na criação de uma arquitetura flexível e de fácil manutenção. Também enfatizamos a utilização dos princípios de design, como o Princípio da Única Responsabilidade, Princípio Aberto-Fechado e Princípio da Inversão de Dependência, os quais auxiliaram na criação de um código coeso e de excelente qualidade.
A decisão de utilizar o framework JDBC para conectar com o banco de dados foi crucial, garantindo uma integração segura e confiável com o sistema, possibilitando operações eficazes de CRUD e assegurando a proteção dos dados. Apesar de termos enfrentado dificuldades durante o processo de evolução, como a complexidade de certos padrões e a exigência de melhorar o desempenho, essas barreiras nos deram chances de aprendizado e crescimento.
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


