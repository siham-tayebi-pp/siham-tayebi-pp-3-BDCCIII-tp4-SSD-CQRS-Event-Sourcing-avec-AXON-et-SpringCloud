# Compte rendu TP : Event Sourcing et CQRS avec Spring Boot et Axon

**Nom / Prénom :** SIHAM TAYEBI
**Filière / Groupe :** BDCCII
**Module :** Architectures pilotées par les événements (Event-Driven Architecture)

> **Package de base :** l'exemple utilise `com.example.eventsourcing`. Il faut le remplacer par le package du projet.

---

## 1. Objectif du TP

Ce TP est la suite du cours sur **Event Sourcing** et **CQRS**. Il utilise **Spring**, **Axon Framework** et, à la fin, **Axon Server**.

**Application :** gestion de comptes bancaires. L'application permet d'ajouter, d'activer, de créditer, de débiter et de suspendre un compte, puis de consulter le compte, ses opérations et son historique en temps réel.

**Architecture :** un microservice divisé en deux parties.

| Partie | Rôle | Stockage |
|---|---|---|
| **Command** (écriture) | Ajout, activation, crédit, débit, changement de statut | **Event Store** |
| **Query** (lecture) | Consultation des comptes et des opérations | **Base relationnelle** |

Un exemple complet, avec backend et frontend Angular, est disponible sur le dépôt GitHub du cours.

### Rappel du principe

1. **Fonction de décision** : le `@CommandHandler` de l'agrégat vérifie les **règles métier**, puis publie des événements.
2. **Fonction d'évolution** : le `@EventSourcingHandler` de l'agrégat reçoit chaque événement et **met à jour l'état** de l'agrégat.

```
Requête HTTP → Controller → CommandGateway.send(commande)
  → Agrégat (@CommandHandler : règles métier)
  → AggregateLifecycle.apply(événement)
  → Event Store
  → @EventSourcingHandler (mise à jour de l'état de l'agrégat)
  → @EventHandler côté Query (projection dans la base de lecture)
```

---

## 2. Création du projet

Le projet est créé avec Spring Initializr, en **Java 21**, sous le nom `secure-event-sourcing-cqrs-axon`. Dépendances de départ : **Spring Web**, **Lombok**, **Spring Data JPA**, **H2** et **PostgreSQL**. Version de Spring Boot : **3.4.3**.

![img.png](images/img.png)

### Problème Lombok

Avec les versions récentes de Spring Boot, il faut **indiquer la version de Lombok** dans le `pom.xml`, en utilisant celle proposée par l'IDE. Dans la démo, la version est **1.18.34** (transcrite « 1.8.34 » dans les notes). Il faut ensuite actualiser Maven.

### Dépendances ajoutées dans le `pom.xml`

```xml
<!-- Axon Framework : implémente Event Sourcing et CQRS -->
<dependency>
    <groupId>org.axonframework</groupId>
    <artifactId>axon-spring-boot-starter</artifactId>
    <version>4.10.3</version>
    <!-- Exclusion : on n'utilise PAS Axon Server pour l'instant -->
    <exclusions>
        <exclusion>
            <groupId>org.axonframework</groupId>
            <artifactId>axon-server-connector</artifactId>
        </exclusion>
    </exclusions>
</dependency>

        <!-- Documentation Swagger (version indiquée sur le site springdoc) -->
<dependency>
<groupId>org.springdoc</groupId>
<artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
<version><!-- version du site springdoc --></version>
</dependency>
```

L'**exclusion** de `axon-server-connector` signifie : « ne cherche pas à te connecter à Axon Server au démarrage ». Pour l'instant, on utilise l'implémentation fournie par le framework, avec l'Event Store dans la base de données. On passera à Axon Server à la fin du TP.

### Port

```properties
server.port=8066
```

---

## 3. Organisation en packages

```
com.example.eventsourcing
├── commands
│   ├── controllers
│   ├── dto
│   ├── commands
│   ├── aggregates
│   └── ...
├── events          (utilisé par Command ET Query)
├── enums           (AccountStatus : commun)
└── query
    ├── entities
    ├── repository
    ├── handlers
    ├── queries
    ├── dto
    └── controllers
```

**Remarque :** techniquement, les packages `commands` et `query` peuvent être deux projets séparés (deux microservices). Il faudrait alors partager les éléments communs, comme les événements et l'enum. Ici, on reste dans un seul projet.

---

## 4. Partie COMMAND (écriture)

On avance étape par étape.

### 4.1 DTO de la requête (package `commands.dto`)

Chaque requête a son propre DTO. On utilise des `record` :

```java
public record AddNewAccountRequestDTO(double initialBalance, String currency) {}
```

### 4.2 La commande (package `commands.commands`)

Une commande est un **objet immuable** : des getters uniquement, et un constructeur avec paramètres. Son identifiant représente l'**ID de l'agrégat** (l'ID du compte). Il est annoté **`@TargetAggregateIdentifier`** :

```java
import lombok.AllArgsConstructor;
import lombok.Getter;
import org.axonframework.modelling.command.TargetAggregateIdentifier;

@Getter
@AllArgsConstructor
public class AddAccountCommand {
    @TargetAggregateIdentifier
    private String id;
    private double initialBalance;
    private String currency;
}
```

> **Attention :** dans la **commande**, on utilise `@TargetAggregateIdentifier`. Dans l'**agrégat**, on utilise `@AggregateIdentifier`. Ce sont deux annotations différentes.

### 4.3 Le contrôleur (package `commands.controllers`)

On injecte **`CommandGateway`**, fourni par Axon, par le constructeur. La méthode `send()` envoie la commande dans le bus de commandes. Le traitement est **asynchrone** : on retourne un `CompletableFuture`, ici l'ID de l'agrégat, qui est un `String`.

```java
import org.axonframework.commandhandling.gateway.CommandGateway;
import org.springframework.web.bind.annotation.*;
import java.util.UUID;
import java.util.concurrent.CompletableFuture;

@RestController
@RequestMapping("/commands")
public class AccountCommandController {

    private CommandGateway commandGateway;

    public AccountCommandController(CommandGateway commandGateway) {
        this.commandGateway = commandGateway;
    }

    @PostMapping("/account/add")
    public CompletableFuture<String> addNewAccount(@RequestBody AddNewAccountRequestDTO request) {
        return commandGateway.send(new AddAccountCommand(
                UUID.randomUUID().toString(),   // ID généré à la création du compte
                request.initialBalance(),
                request.currency()
        ));
    }
}
```

### 4.4 Premier test : erreur « no handler »

On démarre l'application sur le port 8066, puis on ouvre Swagger : `http://localhost:8066/swagger-ui.html`. On teste avec un solde initial de **12000** et la devise **MAD**.

Résultat : **erreur 500**. Dans la console serveur, le message indique qu'**aucun handler ne traite cette commande**. La commande est bien envoyée, mais aucun agrégat n'est abonné pour la traiter.

📸 **[TEST 1]** : Swagger avec l'erreur 500, et la console avec le message « no handler ».

![img_2.png](images/img_2.png)

### 4.5 Gestion d'exception (voir le message dans Swagger)

On ajoute au contrôleur :

```java
@ExceptionHandler(Exception.class)
public ResponseEntity<String> exceptionHandler(Exception exception) {
    return new ResponseEntity<>(exception.getMessage(), HttpStatus.INTERNAL_SERVER_ERROR);
}
```

Dans la démo, le prof retourne simplement `exception.getMessage()`, qui est une `String`. Le message d'erreur s'affiche alors lisiblement dans Swagger.

📸 **[TEST 2]** : Swagger affiche maintenant le message d'erreur lisible (« no handler »).

![img_1.png](images/img_1.png)

### 4.6 L'enum `AccountStatus` (package commun)

```java
public enum AccountStatus {
    CREATED, SUSPENDED, ACTIVATED, BLOCKED
}
```

### 4.7 Les événements (package `events`)

Les événements sont **immuables**, comme les commandes : des getters et un constructeur avec paramètres, ou un `record`. Ils sont utilisés côté Command (publication) **et** côté Query (projection).

```java
@Getter
@AllArgsConstructor
public class AccountCreatedEvent {
    private String accountId;
    private double initialBalance;
    private AccountStatus status;
    private String currency;
}
```

### 4.8 L'agrégat (package `commands.aggregates`)

L'agrégat est annoté **`@Aggregate`**. Il représente l'**état courant** du compte. Dans un premier temps, il gère uniquement la création du compte.

```java
import lombok.extern.slf4j.Slf4j;
import org.axonframework.commandhandling.CommandHandler;
import org.axonframework.eventsourcing.EventSourcingHandler;
import org.axonframework.modelling.command.AggregateIdentifier;
import org.axonframework.modelling.command.AggregateLifecycle;
import org.axonframework.spring.stereotype.Aggregate;

@Aggregate
@Slf4j
public class AccountAggregate {

    @AggregateIdentifier
    private String accountId;
    private double balance;
    private AccountStatus status;

    // Constructeur sans paramètre : obligatoire pour Axon, on n'y touche pas
    public AccountAggregate() {}

    // --- Fonction de décision ---
    @CommandHandler
    public AccountAggregate(AddAccountCommand command) {
        log.info("AddAccountCommand received");
        // Règle métier
        if (command.getInitialBalance() <= 0)
            throw new IllegalArgumentException("Balance must be positive");
        // Émission de l'événement
        AggregateLifecycle.apply(new AccountCreatedEvent(
                command.getId(),
                command.getInitialBalance(),
                AccountStatus.CREATED,   // règle métier : un compte créé est à l'état CREATED
                command.getCurrency()
        ));
    }

    // --- Fonction d'évolution ---
    @EventSourcingHandler
    public void on(AccountCreatedEvent event) {
        log.info("AccountCreatedEvent occurred");
        this.accountId = event.getAccountId();
        this.balance = event.getInitialBalance();
        this.status = event.getStatus();
    }
}
```

### 4.9 Deuxième erreur : l'ID de l'agrégat ne peut pas être nul

Si on **oublie `@AggregateIdentifier`** sur `accountId`, Axon affiche l'erreur « l'ID de l'agrégat ne peut pas être nul ». C'est grâce à `@TargetAggregateIdentifier` (dans la commande) et à `@AggregateIdentifier` (dans l'agrégat) qu'Axon fait correspondre l'ID de la commande avec le `accountId` de l'agrégat. Après correction, l'opération passe et l'ID du compte est retourné.

📸 **[TEST 3]** : Swagger avec la réponse OK (ID du compte retourné).

![img_3.png](images/img_3.png)

### 4.10 Inspection de l'Event Store avec H2

Configuration H2 temporaire, avec la console activée :

```properties
spring.datasource.url=jdbc:h2:mem:account_db
spring.h2.console.enabled=true
```

La console est accessible à `http://localhost:8066/h2-console`. Axon a créé plusieurs tables, qui constituent sa partie interne. Les événements se trouvent dans la table **`DOMAIN_EVENT_ENTRY`**. Elle contient : l'identifiant de l'agrégat, l'identifiant de l'événement, le type du payload (`AccountCreatedEvent`), le payload, le timestamp (automatique), le type de l'agrégat (`AccountAggregate`) et les métadonnées.

![img_4.png](images/img_4.png)

Par défaut, le payload est sérialisé en **XML**. Pour le sérialiser en **JSON** avec **Jackson**, on ajoute ces propriétés dans `application.properties` (copiées du dépôt GitHub du cours) :

```properties
axon.serializer.general=jackson
axon.serializer.events=jackson
axon.serializer.messages=xstream
```

Avec H2, le payload s'affiche en binaire, et les données sont perdues à chaque redémarrage. On passe donc à PostgreSQL.

On relance l'application et on ajoute un nouveau compte :

![img_5.png](images/img_5.png)

On consulte la table. Après le nouveau test, l'événement apparaît dans la table :

![img_6.png](images/img_6.png)

📸 **[TEST 4]** : console H2, table `DOMAIN_EVENT_ENTRY` avec l'événement.

---

## 5. Passage à PostgreSQL (Docker)

### 5.1 `docker-compose.yml`

Ce fichier est repris du dépôt GitHub du cours. On **retire la partie Axon Server** pour l'instant : elle sera ajoutée à la dernière étape. Il contient deux services, PostgreSQL et pgAdmin, avec un réseau et des volumes.

```yaml
services:
  postgres:
    image: postgres
    container_name: event-sourcing-account-db
    environment:
      POSTGRES_DB: event_sourcing_account_db
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: 1234
    ports:
      - "5432:5432"
    volumes:
      - event-sourcing-account-data:/var/lib/postgresql/data
    networks:
      - account-net

  pgadmin:
    image: dpage/pgadmin4
    container_name: event-sourcing-account-pgadmin
    environment:
      PGADMIN_DEFAULT_EMAIL: <ton-email>
      PGADMIN_DEFAULT_PASSWORD: <mot-de-passe>
    ports:
      - "8088:80"
    volumes:
      - event-sourcing-account-pgadmin-data:/var/lib/pgadmin
    networks:
      - account-net

volumes:
  event-sourcing-account-data:
  event-sourcing-account-pgadmin-data:

networks:
  account-net:
```

> Les noms exacts des conteneurs et des volumes, ainsi que l'e-mail et le mot de passe de pgAdmin, sont à adapter à votre fichier. Le prof a aussi corrigé un oubli : le **nom du réseau** (`account-net`) manquait.

Lancement depuis le dossier du fichier : `docker compose up`.

### 5.2 Configuration du DataSource

On met la configuration H2 en commentaire, et on utilise PostgreSQL :

```properties
server.port=8066

spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/event_sourcing_account_db}
spring.datasource.username=admin
spring.datasource.password=1234
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=create
spring.jpa.show-sql=true
```

- `${DB_URL:...}` : si la variable d'environnement `DB_URL` n'existe pas, la valeur par défaut (`localhost`) est utilisée. Dans un `docker-compose`, on pourra remplacer `localhost` par le **nom du conteneur**.
- `ddl-auto=create` recrée la base à chaque démarrage. On passera à **`update`** plus tard (voir la section 8.4).

### 5.3 Consulter la base

Il y a deux moyens :

1. **IntelliJ, onglet Database** : nouvelle connexion PostgreSQL (localhost, port 5432, utilisateur `admin`, mot de passe `1234`, nom de la base). Le prof a eu un problème de connexion, dû à un mauvais nom de base. On vérifie avec `docker ps`, puis on lance « Test connection ».
2. **pgAdmin** (`http://localhost:8088`) : on crée un serveur dont le **host name est le nom du conteneur** (pgAdmin tourne lui-même dans un conteneur), puis on indique la base, l'utilisateur `admin` et le mot de passe `1234`.

On retrouve la table `domain_event_entry`, vide au départ. Après la création d'un compte, elle contient l'événement `AccountCreatedEvent`.

Test de la connexion avec la base :

![img_07.png](images/img_07.png)

📸 **[TEST 5]** : `docker ps` avec PostgreSQL et pgAdmin démarrés.

![img_7.png](images/img_7.png)

On a relancé l'application, puis on observe la table : elle est vide, aucun événement n'y figure.

![img_8.png](images/img_8.png)

On ajoute un autre compte :

![img_08.png](images/img_08.png)

On voit l'opération dans la table `event entry` :

![img_09.png](images/img_09.png)

On voit l'événement par identifiant depuis Swagger :

![img_9.png](images/img_9.png)

---

## 6. Endpoint de test pour lire les événements

Pour consulter les événements d'un compte, **uniquement pour tester** (ce n'est pas une commande), on injecte `EventStore` dans le contrôleur de commandes :

```java
private CommandGateway commandGateway;
private EventStore eventStore;

public AccountCommandController(CommandGateway commandGateway, EventStore eventStore) {
    this.commandGateway = commandGateway;
    this.eventStore = eventStore;
}

@GetMapping("/events/{accountId}")
public Stream<?> eventStore(@PathVariable String accountId) {
    return eventStore.readEvents(accountId).asStream();
}
```

**Test :** on copie l'**aggregate identifier** depuis la base, puis on appelle `/commands/events/{accountId}`. On obtient le type de l'agrégat, l'identifiant de l'événement, le timestamp, le payload (`accountId`, solde initial, statut, devise) et les métadonnées.

On voit l'événement dans la table depuis IntelliJ :

![img_09.png](images/img_09.png)

📸 **[TEST 7]** : Swagger, résultat de `GET /commands/events/{accountId}`.

![img_010.png](images/img_010.png)

---

## 7. Autres opérations (même procédure à chaque fois)

Le prof insiste : une fois la première opération faite, **toutes les autres suivent la même procédure**. Le copier-coller est nombreux, et c'est un inconvénient de ce pattern.

**Procédure :**
1. Créer le **DTO** de la requête.
2. Ajouter la méthode au **contrôleur**, qui envoie la commande.
3. Créer la **commande**.
4. Créer le **`@CommandHandler`** dans l'agrégat, avec les règles métier.
5. Créer l'**événement**.
6. Créer le **`@EventSourcingHandler`** dans l'agrégat.

### 7.1 Créditer un compte

**DTO**

```java
public record CreditAccountRequestDTO(String accountId, double amount, String currency) {}
```

**Commande**

```java
@Getter
@AllArgsConstructor
public class CreditAccountCommand {
    @TargetAggregateIdentifier
    private String id;
    private double amount;
    private String currency;
}
```

**Contrôleur** (ici l'ID n'est pas généré : il vient de la requête)

```java
@PostMapping("/account/credit")
public CompletableFuture<String> creditAccount(@RequestBody CreditAccountRequestDTO request) {
    return commandGateway.send(new CreditAccountCommand(
            request.accountId(),
            request.amount(),
            request.currency()
    ));
}
```

**Événement**

```java
@Getter
@AllArgsConstructor
public class AccountCreditedEvent {
    private String accountId;
    private double amount;
    private String currency;
}
```

**Dans l'agrégat.** Ce n'est plus un constructeur, mais une méthode `void` :

```java
@CommandHandler
public void handle(CreditAccountCommand command) {
    log.info("CreditAccountCommand received");
    if (!status.equals(AccountStatus.ACTIVATED))
        throw new RuntimeException("Account " + accountId + " is not activated");
    if (command.getAmount() <= 0)
        throw new IllegalArgumentException("Amount should be positive");
    AggregateLifecycle.apply(new AccountCreditedEvent(
            command.getId(),
            command.getAmount(),
            command.getCurrency()
    ));
}

@EventSourcingHandler
public void on(AccountCreditedEvent event) {
    log.info("AccountCreditedEvent occurred");
    this.balance += event.getAmount();   // le statut ne change pas
}
```

**Remarque :** la devise est enregistrée dans l'événement, mais elle n'est pas utilisée dans la logique.

### 7.2 Activer un compte (une commande, deux événements)

L'idée est que, dès qu'un compte est créé, il est **automatiquement activé**. Le prof rappelle qu'une commande peut produire **une liste d'événements**.

**Nouvel événement**

```java
@Getter
@AllArgsConstructor
public class AccountActivatedEvent {
    private String accountId;
    private AccountStatus status;
}
```

**Dans le `@CommandHandler` de création**, on émet un second événement juste après le premier :

```java
AggregateLifecycle.apply(new AccountCreatedEvent(
        command.getId(), command.getInitialBalance(), AccountStatus.CREATED, command.getCurrency()));

AggregateLifecycle.apply(new AccountActivatedEvent(command.getId(), AccountStatus.ACTIVATED));
```

On redémarre, on crée un compte (23000 MAD) et on consulte les événements : il y en a **deux** dans l'Event Store.

#### Problème rencontré : oubli du `@EventSourcingHandler`

Lorsqu'on crédite le compte, on obtient l'erreur « **Account ... is not activated** ».

**Cause :** `AccountActivatedEvent` a bien été **enregistré**, mais son `@EventSourcingHandler` a été **oublié**. L'agrégat n'a donc jamais mis à jour son état : pour lui, le compte restait `CREATED`.

**Correction :**

```java
@EventSourcingHandler
public void on(AccountActivatedEvent event) {
    log.info("AccountActivatedEvent occurred");
    this.accountId = event.getAccountId();
    this.status = event.getStatus();
}
```

Après redémarrage et création d'un nouveau compte, il y a bien 2 événements, et le crédit passe (200 OK). On peut créditer plusieurs fois.

📸 **[TEST 8]** : l'erreur « aggregate was not found in the event store » (avant correction).

![img_10.png](images/img_10.png)

Après correction, on voit les événements `created` et `activated` :

![img_10'.png](images/img_10%27.png)

On revoit les événements du compte par son identifiant, depuis Swagger :

![img_010.png](images/img_010.png)

On ajoute les classes et le code du crédit et du débit, puis on refait les tests :

📸 **[TEST 9]** : la liste des événements d'un compte après correction (created, activated, credited…).

![img_11.png](images/img_11.png)

![img_012'.png](images/img_012%27.png)

On reconsulte les événements :

![img_11''.png](images/img_11%27%27.png)

On se connecte ensuite à pgAdmin (`http://localhost:8088/browser/`) :

![img_011.png](images/img_011.png)

![img_011'.png](images/img_011%27.png)

On voit l'Event Store depuis pgAdmin, et toutes les opérations sont bien enregistrées :

![img_11''.png](images/img_11%27%27.png)

### 7.3 Débiter un compte

La structure est la même que pour le crédit (copier-coller) :

```java
public record DebitAccountRequestDTO(String accountId, double amount, String currency) {}

@Getter
@AllArgsConstructor
public class DebitAccountCommand {
    @TargetAggregateIdentifier
    private String id;
    private double amount;
    private String currency;
}

@Getter
@AllArgsConstructor
public class AccountDebitedEvent {
    private String accountId;
    private double amount;
    private String currency;
}
```

**Contrôleur**

```java
@PostMapping("/account/debit")
public CompletableFuture<String> debitAccount(@RequestBody DebitAccountRequestDTO request) {
    return commandGateway.send(new DebitAccountCommand(
            request.accountId(), request.amount(), request.currency()));
}
```

**Agrégat.** Les règles métier sont : compte activé, **solde suffisant**, montant positif.

```java
@CommandHandler
public void handle(DebitAccountCommand command) {
    log.info("DebitAccountCommand received");
    if (!status.equals(AccountStatus.ACTIVATED))
        throw new RuntimeException("Account " + accountId + " is not activated");
    if (balance < command.getAmount())
        throw new RuntimeException("Balance not sufficient Exception");
    if (command.getAmount() <= 0)
        throw new IllegalArgumentException("Amount should be positive");
    AggregateLifecycle.apply(new AccountDebitedEvent(
            command.getId(), command.getAmount(), command.getCurrency()));
}

@EventSourcingHandler
public void on(AccountDebitedEvent event) {
    log.info("AccountDebitedEvent occurred");
    this.balance -= event.getAmount();
}
```

**Tests :** sur un compte à 50000 MAD, on enchaîne un crédit de 3000, un débit de 3000, un crédit de 2000 et un débit de 5000. Les événements apparaissent dans l'ordre. Un débit de **60000**, supérieur au solde, est refusé (« balance not sufficient ») et **aucun événement n'est ajouté** à l'Event Store. Les règles métier fonctionnent donc.

Crédits :

![img_012.png](images/img_012.png)

![img_12''.png](images/img_12%27%27.png)

Débits :

![img_12'.png](images/img_12%27.png)

📸 **[TEST 10]** : événements d'un compte après plusieurs crédits et débits.

![img_12.png](images/img_12.png)

![img_012'.png](images/img_012%27.png)

📸 **[TEST 11]** : le refus du débit de 60000 (solde insuffisant).

![img_13.png](images/img_13.png)

### 7.4 Changer le statut d'un compte

L'endpoint utilise **`@PutMapping`** :

```java
public record UpdateAccountStatusRequestDTO(String accountId, AccountStatus status) {}

@Getter
@AllArgsConstructor
public class UpdateAccountStatusCommand {
    @TargetAggregateIdentifier
    private String id;
    private AccountStatus status;
}

@Getter
@AllArgsConstructor
public class AccountStatusUpdatedEvent {
    private String accountId;
    private AccountStatus status;
}
```

**Contrôleur**

```java
@PutMapping("/account/updateStatus")
public CompletableFuture<String> updateStatus(@RequestBody UpdateAccountStatusRequestDTO request) {
    return commandGateway.send(new UpdateAccountStatusCommand(
            request.accountId(), request.status()));
}
```

**Agrégat.** Règle métier : le compte ne doit pas déjà avoir le statut demandé.

```java
@CommandHandler
public void handle(UpdateAccountStatusCommand command) {
    log.info("UpdateAccountStatusCommand received");
    if (this.status.equals(command.getStatus()))
        throw new RuntimeException("This account is already in " + command.getStatus() + " status");
    AggregateLifecycle.apply(new AccountStatusUpdatedEvent(
            command.getId(), command.getStatus()));
}

@EventSourcingHandler
public void on(AccountStatusUpdatedEvent event) {
    log.info("AccountStatusUpdatedEvent occurred");
    this.status = event.getStatus();
}
```

**Test :** on passe le compte en `SUSPENDED`, et l'événement est ajouté. Un crédit ou un débit déclenche alors « not activated », ce qui montre que la règle métier fonctionne. On repasse le compte en `ACTIVATED`, et le débit fonctionne à nouveau.

Événement `AccountStatusUpdatedEvent` :

![img_14.png](images/img_14.png)

Les événements, avec la suspension ajoutée :



📸 **[TEST 12]** : l'événement `AccountStatusUpdatedEvent` (SUSPENDED) dans l'Event Store.
![img_14'''.png](images/img_14%27%27%27.png)
📸 **[TEST 13]** : le refus d'un crédit ou d'un débit sur un compte suspendu.

Test du crédit sur un compte suspendu :

![img_15.png](images/img_15.png)

Test du débit : la requête échoue aussi.

![img_14''.png](images/img_14%27%27.png)

On réactive le compte après l'avoir suspendu :

![img_16'.png](images/img_16%27.png)

On consulte les événements, et on voit que le compte est de nouveau actif :

![img_16''.png](images/img_16%27%27.png)

On refait le crédit, qui fonctionne :

![img_16'''.png](images/img_16%27%27%27.png)

Puis le débit :

![img_16''''.png](images/img_16%27%27%27%27.png)

Les événements montrent bien le changement, puisque le compte est de nouveau actif :

![img_16'''''.png](images/img_16%27%27%27%27%27.png)

On consulte les événements dans l'Event Store, depuis pgAdmin :

![img_16.png](images/img_16.png)

### 7.5 Agrégat complet (récapitulatif)

```java
@Aggregate
@Slf4j
public class AccountAggregate {

    @AggregateIdentifier
    private String accountId;
    private double balance;
    private AccountStatus status;

    public AccountAggregate() {}

    @CommandHandler
    public AccountAggregate(AddAccountCommand command) {
        log.info("AddAccountCommand received");
        if (command.getInitialBalance() <= 0)
            throw new IllegalArgumentException("Balance must be positive");
        AggregateLifecycle.apply(new AccountCreatedEvent(
                command.getId(), command.getInitialBalance(), AccountStatus.CREATED, command.getCurrency()));
        AggregateLifecycle.apply(new AccountActivatedEvent(command.getId(), AccountStatus.ACTIVATED));
    }

    @EventSourcingHandler
    public void on(AccountCreatedEvent event) {
        log.info("AccountCreatedEvent occurred");
        this.accountId = event.getAccountId();
        this.balance = event.getInitialBalance();
        this.status = event.getStatus();
    }

    @EventSourcingHandler
    public void on(AccountActivatedEvent event) {
        log.info("AccountActivatedEvent occurred");
        this.accountId = event.getAccountId();
        this.status = event.getStatus();
    }

    @CommandHandler
    public void handle(CreditAccountCommand command) { /* voir 7.1 */ }

    @EventSourcingHandler
    public void on(AccountCreditedEvent event) { /* voir 7.1 */ }

    @CommandHandler
    public void handle(DebitAccountCommand command) { /* voir 7.3 */ }

    @EventSourcingHandler
    public void on(AccountDebitedEvent event) { /* voir 7.3 */ }

    @CommandHandler
    public void handle(UpdateAccountStatusCommand command) { /* voir 7.4 */ }

    @EventSourcingHandler
    public void on(AccountStatusUpdatedEvent event) { /* voir 7.4 */ }
}
```

### 7.6 Bilan de la partie Command

Une commande est envoyée à l'agrégat. Le `@CommandHandler` vérifie les règles métier et émet des événements. Les événements sont enregistrés dans l'**Event Store**, c'est-à-dire la base d'écriture. Le `@EventSourcingHandler` met ensuite à jour l'état de l'agrégat.

---

## 8. Partie QUERY (lecture)

Le **modèle de lecture** est une base relationnelle alimentée par les événements. C'est au modèle qui exploite ces données de **choisir les informations dont il a besoin**.

### 8.1 Entités JPA (package `query.entities`)

```java
public enum OperationType {
    CREDIT, DEBIT
}
```

```java
import jakarta.persistence.*;
import lombok.*;
import java.time.Instant;

@Entity
@Getter @Setter
@NoArgsConstructor @AllArgsConstructor
@Builder
public class Account {
    @Id
    private String id;
    private double balance;
    @Enumerated(EnumType.STRING)
    private AccountStatus status;
    private String currency;
    private Instant createdAt;   // d'abord Date, puis remplacé par Instant
}
```

```java
@Entity
@Getter @Setter
@NoArgsConstructor @AllArgsConstructor
@Builder
public class AccountOperation {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private Instant timestamp;
    private double amount;
    @Enumerated(EnumType.STRING)
    private OperationType type;
    private String currency;
    @ManyToOne
    private Account account;     // une opération concerne un compte
}
```

### 8.2 Repositories (package `query.repository`)

```java
public interface AccountRepository extends JpaRepository<Account, String> {
}
```

```java
public interface AccountOperationRepository extends JpaRepository<AccountOperation, Long> {
    List<AccountOperation> findByAccountId(String id);
}
```

### 8.3 Event handlers : projection des événements (package `query.handlers`)

Chaque méthode annotée **`@EventHandler`** s'abonne au bus d'événements. Dès qu'un événement du type voulu arrive, on le **projette** dans la base de lecture.

L'événement métier ne contient pas de date. On injecte donc un **`EventMessage`**, et on utilise `getTimestamp()`. C'est pour cette raison que les dates sont des `Instant`. L'`EventMessage` donne aussi accès aux données techniques, comme les métadonnées et l'identifiant de l'événement.

```java
import org.axonframework.eventhandling.EventHandler;
import org.axonframework.eventhandling.EventMessage;
import org.springframework.stereotype.Service;

@Service
@Slf4j
public class AccountEventHandler {

    private AccountRepository accountRepository;
    private AccountOperationRepository operationRepository;

    public AccountEventHandler(AccountRepository accountRepository,
                               AccountOperationRepository operationRepository) {
        this.accountRepository = accountRepository;
        this.operationRepository = operationRepository;
    }

    @EventHandler
    public void on(AccountCreatedEvent event, EventMessage eventMessage) {
        log.info("Query side : AccountCreatedEvent received");
        Account account = Account.builder()
                .id(event.getAccountId())
                .balance(event.getInitialBalance())
                .status(event.getStatus())
                .createdAt(eventMessage.getTimestamp())
                .currency(event.getCurrency())          // oublié au début, corrigé ensuite
                .build();
        accountRepository.save(account);
    }

    @EventHandler
    public void on(AccountActivatedEvent event) {
        log.info("Query side : AccountActivatedEvent received");
        Account account = accountRepository.findById(event.getAccountId()).get();
        account.setStatus(event.getStatus());
        accountRepository.save(account);
    }

    @EventHandler
    public void on(AccountStatusUpdatedEvent event) {
        log.info("Query side : AccountStatusUpdatedEvent received");
        Account account = accountRepository.findById(event.getAccountId()).get();
        account.setStatus(event.getStatus());
        accountRepository.save(account);
    }

    @EventHandler
    public void on(AccountDebitedEvent event, EventMessage eventMessage) {
        log.info("Query side : AccountDebitedEvent received");
        Account account = accountRepository.findById(event.getAccountId()).get();
        AccountOperation accountOperation = AccountOperation.builder()
                .amount(event.getAmount())
                .timestamp(eventMessage.getTimestamp())
                .type(OperationType.DEBIT)
                .currency(event.getCurrency())
                .account(account)
                .build();
        operationRepository.save(accountOperation);
        // Mise à jour du solde
        account.setBalance(account.getBalance() - accountOperation.getAmount());
        accountRepository.save(account);
    }

    @EventHandler
    public void on(AccountCreditedEvent event, EventMessage eventMessage) {
        log.info("Query side : AccountCreditedEvent received");
        Account account = accountRepository.findById(event.getAccountId()).get();
        AccountOperation accountOperation = AccountOperation.builder()
                .amount(event.getAmount())
                .timestamp(eventMessage.getTimestamp())
                .type(OperationType.CREDIT)
                .currency(event.getCurrency())
                .account(account)
                .build();
        operationRepository.save(accountOperation);
        // Mise à jour du solde
        account.setBalance(account.getBalance() + accountOperation.getAmount());
        accountRepository.save(account);
    }
}
```

Ce microservice traite **cinq handlers**, pour les événements qui le concernent.

### 8.4 Rejeu des événements passés

Au redémarrage, Axon constate que les événements n'ont **pas encore été traités** côté lecture. Il **rejoue tous les événements du passé** et les projette dans la base de lecture. Les tables `account` et `account_operation` apparaissent.

Une nouvelle table apparaît dans IntelliJ :

![img_17'.png](images/img_17%27.png)

Dans pgAdmin :

![img_17'''.png](images/img_17%27%27%27.png)

Dans la table `account`, on voit les données, avec la date de création et l'événement d'activation :

![img_17''.png](images/img_17%27%27.png)

Les événements de crédit et de débit :

![img_17.png](images/img_17.png)

#### Problème : la table `token_entry`

Après l'ajout des autres handlers, les anciens événements ne sont pas tous rejoués. Axon utilise une table **`token_entry`** côté lecture. Elle mémorise la position du **dernier événement traité** pour chaque groupe de handlers, ici le package `handlers`.

La solution du prof : passer `ddl-auto` à `create`, **vider les tables** (événements et autres), puis repartir de zéro. Après nettoyage :

- on crée un compte, et il y a 2 événements dans l'Event Store (created, activated) ;
- côté lecture, les 2 événements sont traités : la table `account` contient le compte avec son solde, sa date, son identifiant et le statut `ACTIVATED` ;
- on effectue un crédit et un débit (par exemple un débit de 1200 et un crédit de 5000) : les **opérations** apparaissent dans `account_operation`, et le solde est mis à jour.

#### Piège du `create`

Plus tard, la base de lecture est **vide après un redémarrage**, car `ddl-auto=create` écrase tout à chaque démarrage. Le prof remet donc :

```properties
spring.jpa.hibernate.ddl-auto=update
```

**Remarque personnelle :** je n'ai pas rencontré ce problème, car j'ai utilisé `update` dès le départ. Les données ont été conservées et la projection a fonctionné.

La table `token_entry` dans pgAdmin :

![img_17'''.png](images/img_17%27%27%27.png)

La table des opérations :

![img_16.png](images/img_16.png)

📸 **[TEST 14]** : la table `token_entry` (optionnel, pour illustrer le rejeu).

![img_17'.png](images/img_17%27.png)

📸 **[TEST 15]** : la table `account` avec les comptes projetés (solde, statut, date).

![img_17.png](images/img_17.png)

📸 **[TEST 16]** : la table `account_operation` avec les crédits et les débits.

![img_18.png](images/img_18.png)

### 8.5 Contrôleur de lecture (package `query.controllers`)

On utilise **`QueryGateway`** au lieu de `CommandGateway` :

```java
import org.axonframework.messaging.responsetypes.ResponseTypes;
import org.axonframework.queryhandling.QueryGateway;

@RestController
@RequestMapping("/query/account")
public class AccountQueryController {

    private QueryGateway queryGateway;

    public AccountQueryController(QueryGateway queryGateway) {
        this.queryGateway = queryGateway;
    }

    @GetMapping("/all")
    public CompletableFuture<List<Account>> getAllAccounts() {
        return queryGateway.query(new GetAllAccountsQuery(),
                ResponseTypes.multipleInstancesOf(Account.class));
    }
}
```

`multipleInstancesOf` sert pour une **liste**, et `instanceOf` pour **un seul objet**.

**Requête** (package `query.queries`) : une simple classe, sans paramètre.

```java
public class GetAllAccountsQuery {
}
```

**Query handler** (`@Component`) : il s'abonne au **bus de requêtes**.

```java
import org.axonframework.queryhandling.QueryHandler;
import org.springframework.stereotype.Component;

@Component
public class AccountQueryHandler {

    private AccountRepository accountRepository;
    private AccountOperationRepository operationRepository;

    public AccountQueryHandler(AccountRepository accountRepository,
                               AccountOperationRepository operationRepository) {
        this.accountRepository = accountRepository;
        this.operationRepository = operationRepository;
    }

    @QueryHandler
    public List<Account> on(GetAllAccountsQuery query) {
        return accountRepository.findAll();
    }
}
```

Le chemin est le suivant : le contrôleur envoie la requête au bus via `QueryGateway`, le `@QueryHandler` la traite en lisant la base de lecture, et la liste revient au contrôleur.

Je relance l'application et je teste. Le résultat s'affiche directement dans le navigateur, à l'adresse `http://localhost:8066/query/account/all`, et non dans Swagger :

📸 **[TEST 17]** : résultat de `GET /query/account/all`.

![img_19.png](images/img_19.png)

J'ajoute un autre compte pour vérifier que la liste se met à jour :

![img_20.png](images/img_20.png)

Le nouveau compte apparaît bien dans la liste :

![img_21.png](images/img_21.png)

### 8.6 Relevé de compte (`accountStatement`)

**DTO** (package des DTO de lecture), sous forme de `record` : un compte et la liste de ses opérations.

```java
public record AccountStatementResponseDTO(Account account, List<AccountOperation> operations) {}
```

**Requête**

```java
@Getter
@AllArgsConstructor
public class GetAccountStatementQuery {
    private String accountId;
}
```

**Contrôleur**

```java
@GetMapping("/accountStatement/{accountId}")
public CompletableFuture<AccountStatementResponseDTO> getAccountStatement(@PathVariable String accountId) {
    return queryGateway.query(new GetAccountStatementQuery(accountId),
            ResponseTypes.instanceOf(AccountStatementResponseDTO.class));
}
```

**Query handler** (à ajouter dans `AccountQueryHandler`)

```java
@QueryHandler
public AccountStatementResponseDTO on(GetAccountStatementQuery query) {
    Account account = accountRepository.findById(query.getAccountId()).get();
    List<AccountOperation> operations = operationRepository.findByAccountId(query.getAccountId());
    return new AccountStatementResponseDTO(account, operations);
}
```

**Test :** pour un compte sans opération, la liste est vide, ce qui est normal. Après un crédit puis un débit, le relevé affiche le compte avec son solde mis à jour, et les deux opérations : la première est de type crédit, la seconde de type débit.

Résultat dans le navigateur, avec la liste des opérations (crédits et débits) affichée avec le compte, à l'adresse :

`http://localhost:8066/query/account/accountStatement/6ec20c64-f84a-475a-a20f-09c9026440e0`


📸 **[TEST 18]** : `GET /query/account/accountStatement/{id}` avec le compte et ses opérations.
![img_22.png](images/img_22.png)

### 8.7 Synchronisation écriture et lecture (récapitulatif)

Une commande passe par l'agrégat (`@CommandHandler`), et les événements sont enregistrés dans l'**Event Store** (base d'écriture). Les `@EventHandler` côté lecture les reçoivent, puis les repositories les projettent dans la **base de lecture**. Dans une petite application, l'intérêt est limité. Il devient important avec des **microservices distribués**.

---

## 9. Suivi en temps réel (Subscription Query et SSE)

Le but est de **pousser** chaque nouvel événement vers le frontend.

### 9.1 Dépendance

On ajoute **Reactor Core**, pour utiliser `Flux`, sans importer tout Spring WebFlux :

```xml
<dependency>
    <groupId>io.projectreactor</groupId>
    <artifactId>reactor-core</artifactId>
</dependency>
```

### 9.2 Requête

```java
@Getter
@AllArgsConstructor
public class WatchEventQuery {
    private String accountId;
}
```

### 9.3 Contrôleur (Server-Sent Events)

On n'utilise plus `query`, mais **`subscriptionQuery`**. On récupère un **résultat initial**, puis on **concatène** chaque nouvel événement poussé, et on envoie le tout au frontend.

```java
import org.axonframework.queryhandling.SubscriptionQueryResult;
import org.springframework.http.MediaType;
import reactor.core.publisher.Flux;

@GetMapping(value = "/watch/{accountId}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<AccountOperation> watch(@PathVariable String accountId) {
    SubscriptionQueryResult<AccountOperation, AccountOperation> result =
            queryGateway.subscriptionQuery(
                    new WatchEventQuery(accountId),
                    ResponseTypes.instanceOf(AccountOperation.class),   // résultat initial
                    ResponseTypes.instanceOf(AccountOperation.class));  // mises à jour
    return result.initialResult().concatWith(result.updates());
}
```

### 9.4 Query handler : résultat initial

Au départ, on retourne une opération **vide**. Le prof montre seulement le principe. On pourrait aussi retourner une liste vide, ou un objet contenant les données initiales du compte.

```java
@QueryHandler
public AccountOperation on(WatchEventQuery query) {
    return AccountOperation.builder().build();
}
```

### 9.5 Event handler : pousser les événements

Dans `AccountEventHandler`, on injecte **`QueryUpdateEmitter`** dans le constructeur. Puis, dans les handlers de **débit** et de **crédit**, après `operationRepository.save(...)` :

```java
private QueryUpdateEmitter queryUpdateEmitter;   // + dans le constructeur

// dans on(AccountDebitedEvent ...) et on(AccountCreditedEvent ...)
AccountOperation saved = operationRepository.save(accountOperation);
// ...
queryUpdateEmitter.emit(WatchEventQuery.class, query -> true, saved);
```

`emit` reçoit une **condition** que la requête doit satisfaire pour recevoir l'événement. Ici, c'est `true` : il n'y a pas de condition, et le prof ne filtre pas par compte. Il reçoit aussi l'**objet à envoyer**, c'est-à-dire l'`AccountOperation` enregistrée en base.

### 9.6 Test

- On ouvre `/query/account/watch/{id}` dans un navigateur. On reçoit d'abord un objet **vide**, c'est le résultat initial.
- Depuis Swagger, on **débite** puis on **crédite**. À chaque opération, le navigateur reçoit un **événement** avec l'ID, la date, le montant et le type d'opération.
- Côté frontend, ces notifications se traitent avec un simple service d'événements.

📸 **[TEST 19]** : le navigateur sur `/query/account/watch/...` qui reçoit les événements en temps réel. L'idéal est d'avoir Swagger à côté, pendant un débit ou un crédit.

![img_23.png](images/img_23.png)

---

## 10. Passage à Axon Server (système distribué)

### 10.1 Pourquoi ?

Jusqu'ici, tout fonctionne dans une **application monolithique** : l'Event Store est dans la base de données. Dans un **système distribué**, il faut un **serveur** qui transmet les commandes, les événements et les requêtes entre les applications. C'est le rôle d'**Axon Server**, qui joue aussi celui d'**Event Store**.

### 10.2 Mise en place

**1. `pom.xml`** : on met l'exclusion en commentaire, puis on actualise Maven.

```xml
<!--
<exclusions>
    <exclusion>
        <groupId>org.axonframework</groupId>
        <artifactId>axon-server-connector</artifactId>
    </exclusion>
</exclusions>
-->
```

Sans serveur démarré, l'application affiche des exceptions, car elle cherche Axon Server sans le trouver. Il faut donc un serveur. On peut télécharger Axon Server en version communautaire, depuis le site d'AxonIQ, et le lancer avec `java -jar axonserver.jar`. Ici, j'utilise Docker.

**2. Démarrer Axon Server avec Docker.** On ajoute ce service au `docker-compose.yml` :

```yaml
  axon-server:
    image: axoniq/axonserver
    container_name: axon-server
    ports:
      - "8024:8024"     # interface web (dashboard)
      - "8124:8124"     # port gRPC utilisé par l'application
    networks:
      - account-net
```

> Dans la démo, le prof expose le port **8024** pour le dashboard. Le port **8124** est le port gRPC par défaut d'Axon Server, nécessaire à la connexion de l'application. Il faut vérifier qu'il est bien exposé dans votre fichier.

On relance ensuite `docker compose up`, puis l'application.

![img_24.png](images/img_24.png)

**3. Dashboard.** L'adresse est `http://localhost:8024`. Dans l'onglet **Overview**, l'application apparaît comme **connectée** à Axon Server. La communication se fait par **gRPC**, qui est réactif, en temps réel et bidirectionnel.



Le monitoring :

![img_26.png](images/img_26.png)

**4.** Les événements sont vides au départ, car ils se trouvaient dans la base de données. On crée un compte, puis on crédite et on débite. Dans le dashboard (onglet **Search**), on retrouve les événements, avec l'identifiant de l'événement, l'identifiant de l'agrégat, le type et le payload. Ils sont maintenant gérés par **un broker spécialisé**, et non plus par la base de données.

**5.** Ces événements alimentent toujours la partie lecture. Même si on **sépare l'écriture et la lecture** en deux applications distribuées, cela fonctionne grâce à Axon Server.

📸 **[TEST 20]** : le dashboard Axon Server (`localhost:8024`), onglet Overview, avec l'application connectée.
![img_25.png](images/img_25.png)
📸 **[TEST 21]** : le dashboard Axon Server, onglet recherche d'événements (event identifier, aggregate identifier, payload type).

![img_27.png](images/img_27.png)

Tous les événements créés pendant le TP (ajout, crédit et débit) sont visibles dans cette recherche.

---

## 11. Conclusion

- **Partie Command :** le contrôleur envoie la commande à `CommandGateway`. L'agrégat la traite avec `@CommandHandler` (règles métier), puis `@EventSourcingHandler` met à jour son état. Les événements sont enregistrés dans l'**Event Store**.
- **Partie Query :** les `@EventHandler` projettent les événements dans une **base relationnelle**. Le contrôleur envoie la requête via `QueryGateway`, et le `@QueryHandler` répond.
- **Temps réel :** `subscriptionQuery`, `QueryUpdateEmitter` et les Server-Sent Events (`Flux`).
- **Axon Server :** indispensable dans un système distribué.

**À retenir :**
- `@TargetAggregateIdentifier` (dans la commande) et `@AggregateIdentifier` (dans l'agrégat) sont obligatoires.
- Il ne faut pas oublier le **`@EventSourcingHandler`** de chaque événement, sinon l'état de l'agrégat n'est pas mis à jour.
- Les commandes, les DTO et les événements sont des **objets immuables**.
- `ddl-auto=create` écrase la base à chaque démarrage. Il faut utiliser `update`.
- La table `token_entry` mémorise l'avancement du traitement des événements côté lecture.

**Reste à faire :** le frontend (l'exemple Angular du dépôt GitHub) et l'activité pratique ou le projet.

---

## Annexe : dépendance `axon-server-connector` ajoutée manuellement

Lors de mes essais, j'ai ajouté cette dépendance :

```xml
<dependency>
    <groupId>org.axonframework</groupId>
    <artifactId>axon-server-connector</artifactId>
    <version>4.13.2</version>
</dependency>
```

**Point d'attention :** le starter est en version **4.10.3**, alors que le connecteur est en **4.13.2**. Des versions différentes d'Axon dans un même projet peuvent provoquer des conflits. Il faut donc utiliser la même version partout, ou bien supprimer la dépendance explicite, car le starter gère déjà le connecteur quand il n'est pas exclu.

# Guide TP4 : Axon Framework (CQRS + Event Sourcing) : à suivre pendant l'examen

> **Légende**
> - 🟢 = repris tel quel de ton guide
> - 🟡 = **ajouté** (absent de ton guide mais nécessaire pour que ça compile / tourne)
> - 🔧 = **corrigé** (petite correction par rapport à ton guide)
> - 🔁 = **à remplacer** si l'énoncé change (noms, champs, règles métier)
>
> Package utilisé partout : `net.tayebi.tp4axon` → 🔁 remplace par le package de l'examen.

---

## 0. Ordre à suivre (checklist rapide)

1. [ ] Créer le projet Spring Boot (dépendances ci-dessous)
2. [ ] Ajouter la dépendance Axon dans le `pom.xml` (+ reactor-core 🟡)
3. [ ] Créer `compose.yaml` puis `docker compose up -d`
4. [ ] Connecter IntelliJ à PostgreSQL
5. [ ] Créer l'arborescence des packages
6. [ ] `application.properties`
7. [ ] `enums` + `dto` 🟡
8. [ ] **Côté commande** : `commandes` → `events` → `aggregates` → `controllers`
9. [ ] **Côté query** : `entities` → `repository` → `queries` → `handlers` → `controllers`
10. [ ] Lancer l'appli et tester avec Swagger : `http://localhost:8066/swagger-ui.html`

**Principe à retenir (pour expliquer à l'oral)**

| Côté | Rôle | Flux |
|---|---|---|
| **Commande (write)** | Opérations d'écriture | Controller → CommandGateway → **Aggregate** (`@CommandHandler` décide) → **Event** → Event Store |
| **Query (read)** | Opérations de lecture (select) | Event → **EventHandler** (met à jour la base de lecture) ; Controller → QueryGateway → **QueryHandler** → Repository |

- `@CommandHandler` = **fonction de décision** (règles métier, émet un événement)
- `@EventSourcingHandler` = **fonction d'évolution** (modifie l'état de l'agrégat à partir de l'événement)
- `@EventHandler` = côté query, met à jour la base de lecture

---

## 1. Création du projet

### 1.1 Dépendances Spring Initializr 🟢

```
web
Lombok
jpa
h2
postgres
openapi
```

> 🟡 Utiliser **Spring Boot 3.x** (Axon 4.10 n'est pas compatible avec Spring Boot 4).

### 1.2 `pom.xml` : dépendance Axon 🟢

```xml
<dependency>
    <groupId>org.axonframework</groupId>
    <artifactId>axon-spring-boot-starter</artifactId>
    <version>4.10.3</version>
    <!-- Exclusion : on n'utilise PAS Axon Server pour l'instant -->
    <exclusions>
        <exclusion>
            <groupId>org.axonframework</groupId>
            <artifactId>axon-server-connector</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

### 1.3 `pom.xml` : reactor-core 🟡

Nécessaire pour `Flux` / `subscriptionQuery` dans le controller de query :

```xml
<dependency>
    <groupId>io.projectreactor</groupId>
    <artifactId>reactor-core</artifactId>
</dependency>
```

Puis recharger Maven (**Reload All Maven Projects**).

> **Axon Server ou pas ?**
> - Avec l'exclusion ci-dessus → **pas d'Axon Server** : les événements sont stockés dans PostgreSQL (table `domain_event_entry`). C'est le mode le plus simple.
> - Si l'énoncé demande Axon Server → **supprimer le bloc `<exclusions>`** et garder `axon.axonserver.*` dans les properties. Le conteneur `axonserver` du compose est alors utilisé (dashboard : `http://localhost:8024`).

---

## 2. Docker : `compose.yaml` 🟢

À la racine du projet :

```yaml
services:
  axonserver:
    image: 'axoniq/axonserver:latest'
    environment:
      - 'AXONIQ_AXONSERVER_STANDALONE=TRUE'
    ports:
      - '8024:8024'
      - '8124:8124'
  postgres:
    image: 'postgres:16'
    environment:
      - 'POSTGRES_DB=es-accounts_db'
      - 'POSTGRES_PASSWORD=1234'
      - 'POSTGRES_USER=admin'
    volumes:
      - es-accounts_data:/var/lib/postgresql/data
    ports:
      - '5432:5432'
    networks:
      - es-accounts-net
  pgadmin4:
    image: dpage/pgadmin4
    restart: always
    ports:
      - "8088:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: soso@gmail.com
      PGADMIN_DEFAULT_PASSWORD: azer
    volumes:
      - es-accounts_pgadmin_data:/var/lib/pgadmin
    networks:
      - es-accounts-net
volumes:
  es-accounts_data:
  es-accounts_pgadmin_data:

networks:
  es-accounts-net:
    driver: bridge
```

Lancer :

```bash
docker compose up -d
docker ps
```

Accès :
- PostgreSQL : `localhost:5432`
- pgAdmin : `http://localhost:8088` (email `soso@gmail.com`, mot de passe `azer`)
- Axon Server dashboard : `http://localhost:8024`

---

## 3. Connexion de la base PostgreSQL dans IntelliJ 🟢

**Database** (panneau de droite) → **+** → **Data Source** → **PostgreSQL** :

| Champ | Valeur |
|---|---|
| Name | `es-accounts_db@localhost` |
| Host | `localhost` |
| Port | `5432` |
| Authentication | User & Password |
| User | `admin` |
| Password | `1234` |
| Database | `es-accounts_db` |
| Save | Forever |

Cliquer sur **Test Connection** → doit afficher **Succeeded**  
(`DBMS: PostgreSQL (ver. 16.x)`, `Driver: PostgreSQL JDBC Driver`). Puis **Apply / OK**.

> Si IntelliJ propose de télécharger le driver, accepter.

---

## 4. Architecture des packages 🟢

```
net.tayebi.tp4axon
├── commande                  ← opérations d'ÉCRITURE
│   ├── aggregates
│   ├── commandes
│   ├── controllers
│   └── events
├── query                     ← opérations de LECTURE (select)
│   ├── controllers
│   ├── entities
│   ├── handlers
│   ├── queries
│   └── repository
├── dto
└── enums
```

---

## 5. `application.properties` 🟢

```properties
spring.application.name=tp4-axon
server.port=8066
#spring.datasource.url=jdbc:h2:mem:accounts-db
#spring.h2.console.enabled=true

spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/es-accounts_db}
spring.datasource.username=admin
spring.datasource.password=1234
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

axon.serializer.general=jackson
axon.serializer.events=jackson
axon.serializer.messages=xstream
axon.axonserver.enabled=true
axon.axonserver.servers=localhost:8124
```

> 🟡 Si tu gardes l'exclusion `axon-server-connector`, les 2 lignes `axon.axonserver.*` sont simplement ignorées (pas d'erreur).

---

## 6. Enums 🟡 (package `net.tayebi.tp4axon.enums`)

```java
package net.tayebi.tp4axon.enums;

public enum AccountStatus {
    CREATED, ACTIVATED, SUSPENDED
}
```

```java
package net.tayebi.tp4axon.enums;

public enum OperationType {
    DEBIT, CREDIT
}
```

> 🔁 Si l'énoncé a d'autres statuts/types, change-les ici.

---

## 7. DTOs 🟡 (package `net.tayebi.tp4axon.dto`)

Les noms/méthodes correspondent à ce qu'utilisent tes controllers (`getInitialBalance()` pour la création, `accountId()` / `amount()` / `currency()` / `status()` pour les records).

```java
package net.tayebi.tp4axon.dto;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class AddNewAccountRequestDTO {
    private double initialBalance;
    private String currency;
}
```

```java
package net.tayebi.tp4axon.dto;

public record CreditAccountRequestDTO(String accountId, double amount, String currency) {}
```

```java
package net.tayebi.tp4axon.dto;

public record DebitAccountRequestDTO(String accountId, double amount, String currency) {}
```

```java
package net.tayebi.tp4axon.dto;

import net.tayebi.tp4axon.enums.AccountStatus;

public record UpdateAccountStatusRequestDTO(String accountId, AccountStatus status) {}
```

```java
package net.tayebi.tp4axon.dto;

import net.tayebi.tp4axon.query.entities.Account;
import net.tayebi.tp4axon.query.entities.AccountOperation;

import java.util.List;

public record AccountStatementResponseDTO(Account account, List<AccountOperation> operations) {}
```

---

## 8. CÔTÉ COMMANDE (écriture)

### 8.1 Commandes (package `commande.commandes`)

**`AddAccountCommand`** 🟢

```java
package net.tayebi.tp4axon.commande.commandes;

import lombok.AllArgsConstructor;
import lombok.Getter;
import org.axonframework.modelling.command.AggregateIdentifier;
import org.axonframework.modelling.command.TargetAggregateIdentifier;

@Getter
@AllArgsConstructor
public class AddAccountCommand {
    @TargetAggregateIdentifier
    private String id;
    private double initialBalance;
    private String currency;
}
```

**`CreditAccountCommand`** 🟡

```java
package net.tayebi.tp4axon.commande.commandes;

import lombok.AllArgsConstructor;
import lombok.Getter;
import org.axonframework.modelling.command.TargetAggregateIdentifier;

@Getter
@AllArgsConstructor
public class CreditAccountCommand {
    @TargetAggregateIdentifier
    private String id;
    private double amount;
    private String currency;
}
```

**`DebitAccountCommand`** 🟡

```java
package net.tayebi.tp4axon.commande.commandes;

import lombok.AllArgsConstructor;
import lombok.Getter;
import org.axonframework.modelling.command.TargetAggregateIdentifier;

@Getter
@AllArgsConstructor
public class DebitAccountCommand {
    @TargetAggregateIdentifier
    private String id;
    private double amount;
    private String currency;
}
```

**`UpdateAccountStatusCommand`** 🟡

```java
package net.tayebi.tp4axon.commande.commandes;

import lombok.AllArgsConstructor;
import lombok.Getter;
import net.tayebi.tp4axon.enums.AccountStatus;
import org.axonframework.modelling.command.TargetAggregateIdentifier;

@Getter
@AllArgsConstructor
public class UpdateAccountStatusCommand {
    @TargetAggregateIdentifier
    private String id;
    private AccountStatus status;
}
```

> `@TargetAggregateIdentifier` = indique à Axon **quel agrégat** (quel compte) doit recevoir la commande.

### 8.2 Événements (package `commande.events`)

**`AccountCreatedEvent`** 🟢

```java
package net.tayebi.tp4axon.commande.events;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import net.tayebi.tp4axon.enums.AccountStatus;

@Getter
@NoArgsConstructor
@AllArgsConstructor
public class AccountCreatedEvent {
    private String accountId;
    private double initialBalance;
    private AccountStatus status;
    private String currency;
}
```

**`AccountActivatedEvent`** 🟡

```java
package net.tayebi.tp4axon.commande.events;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import net.tayebi.tp4axon.enums.AccountStatus;

@Getter
@NoArgsConstructor
@AllArgsConstructor
public class AccountActivatedEvent {
    private String accountId;
    private AccountStatus status;
}
```

**`AccountCreditedEvent`** 🟡

```java
package net.tayebi.tp4axon.commande.events;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;

@Getter
@NoArgsConstructor
@AllArgsConstructor
public class AccountCreditedEvent {
    private String accountId;
    private double amount;
    private String currency;
}
```

**`AccountDebitedEvent`** 🟡

```java
package net.tayebi.tp4axon.commande.events;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;

@Getter
@NoArgsConstructor
@AllArgsConstructor
public class AccountDebitedEvent {
    private String accountId;
    private double amount;
    private String currency;
}
```

**`AccountStatusUpdatedEvent`** 🟡

```java
package net.tayebi.tp4axon.commande.events;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import net.tayebi.tp4axon.enums.AccountStatus;

@Getter
@NoArgsConstructor
@AllArgsConstructor
public class AccountStatusUpdatedEvent {
    private String accountId;
    private AccountStatus status;
}
```

> `@NoArgsConstructor` est **obligatoire** sur les événements : Jackson en a besoin pour les relire depuis la base.

### 8.3 Agrégat (package `commande.aggregates`) 🟢🔧

```java
package net.tayebi.tp4axon.commande.aggregates;

import lombok.extern.slf4j.Slf4j;
import net.tayebi.tp4axon.commande.commandes.AddAccountCommand;
import net.tayebi.tp4axon.commande.commandes.CreditAccountCommand;
import net.tayebi.tp4axon.commande.commandes.DebitAccountCommand;
import net.tayebi.tp4axon.commande.commandes.UpdateAccountStatusCommand;
import net.tayebi.tp4axon.commande.events.*;
import net.tayebi.tp4axon.enums.AccountStatus;
import org.axonframework.commandhandling.CommandHandler;
import org.axonframework.eventsourcing.EventSourcingHandler;
import org.axonframework.modelling.command.AggregateIdentifier;
import org.axonframework.modelling.command.AggregateLifecycle;
import org.axonframework.spring.stereotype.Aggregate;

@Aggregate
@Slf4j
public class AccountAggregate {

    @AggregateIdentifier
    private String accountId;
    private double balance;
    private AccountStatus status;

    // Constructeur sans paramètre : obligatoire pour Axon, on n'y touche pas
    public AccountAggregate() {}

    // --- Fonction de décision ---
    @CommandHandler
    public AccountAggregate(AddAccountCommand command) {
        log.info("AddAccountCommand received");
        // Règle métier
        if (command.getInitialBalance() <= 0)
            throw new IllegalArgumentException("Balance must be positive");
        // Émission des événements
        AggregateLifecycle.apply(new AccountCreatedEvent(
                command.getId(), command.getInitialBalance(), AccountStatus.CREATED, command.getCurrency()));

        AggregateLifecycle.apply(new AccountActivatedEvent(command.getId(), AccountStatus.ACTIVATED));
    }

    // --- Fonction d'évolution ---
    @EventSourcingHandler
    public void on(AccountCreatedEvent event) {
        log.info("AccountCreatedEvent occurred");
        this.accountId = event.getAccountId();
        this.balance = event.getInitialBalance();
        this.status = event.getStatus();
    }

    @CommandHandler
    public void handle(CreditAccountCommand command) {
        log.info("CreditAccountCommand received");
        if (!status.equals(AccountStatus.ACTIVATED))
            throw new RuntimeException("Account " + accountId + " is not activated");
        if (command.getAmount() <= 0)
            throw new IllegalArgumentException("Amount should be positive");
        AggregateLifecycle.apply(new AccountCreditedEvent(
                command.getId(),
                command.getAmount(),
                command.getCurrency()
        ));
    }

    // 🔧 Dans ton guide ce bloc était commenté. Il doit être ACTIF :
    // sans lui, le solde de l'agrégat n'augmente pas après un crédit
    // et le contrôle "Balance not sufficient" du débit se base sur un solde faux.
    @EventSourcingHandler
    public void on(AccountCreditedEvent event) {
        log.info("AccountCreditedEvent occurred");
        this.balance += event.getAmount();   // le statut ne change pas
    }

    @EventSourcingHandler
    public void on(AccountActivatedEvent event) {
        log.info("AccountActivatedEvent occurred");
        this.accountId = event.getAccountId();
        this.status = event.getStatus();
    }

    @CommandHandler
    public void handle(DebitAccountCommand command) {
        log.info("DebitAccountCommand received");
        if (!status.equals(AccountStatus.ACTIVATED))
            throw new RuntimeException("Account " + accountId + " is not activated");
        if (balance < command.getAmount())
            throw new RuntimeException("Balance not sufficient Exception");
        if (command.getAmount() <= 0)
            throw new IllegalArgumentException("Amount should be positive");
        AggregateLifecycle.apply(new AccountDebitedEvent(
                command.getId(), command.getAmount(), command.getCurrency()));
    }

    @EventSourcingHandler
    public void on(AccountDebitedEvent event) {
        log.info("AccountDebitedEvent occurred");
        this.balance -= event.getAmount();
    }

    @CommandHandler
    public void handle(UpdateAccountStatusCommand command) {
        log.info("UpdateAccountStatusCommand received");
        if (this.status.equals(command.getStatus()))
            throw new RuntimeException("This account is already in " + command.getStatus() + " status");
        AggregateLifecycle.apply(new AccountStatusUpdatedEvent(
                command.getId(), command.getStatus()));
    }

    @EventSourcingHandler
    public void on(AccountStatusUpdatedEvent event) {
        log.info("AccountStatusUpdatedEvent occurred");
        this.status = event.getStatus();
    }
}
```

> 🔁 Les règles métier à adapter selon l'énoncé : solde initial > 0, compte actif pour créditer/débiter, montant > 0, solde suffisant, statut déjà identique.

### 8.4 Controller de commande (package `commande.controllers`) 🟢

```java
package net.tayebi.tp4axon.commande.controllers;

import net.tayebi.tp4axon.commande.commandes.AddAccountCommand;
import net.tayebi.tp4axon.commande.commandes.CreditAccountCommand;
import net.tayebi.tp4axon.commande.commandes.DebitAccountCommand;
import net.tayebi.tp4axon.commande.commandes.UpdateAccountStatusCommand;
import net.tayebi.tp4axon.dto.AddNewAccountRequestDTO;
import net.tayebi.tp4axon.dto.CreditAccountRequestDTO;
import net.tayebi.tp4axon.dto.DebitAccountRequestDTO;
import net.tayebi.tp4axon.dto.UpdateAccountStatusRequestDTO;
import org.axonframework.commandhandling.gateway.CommandGateway;
import org.axonframework.eventsourcing.eventstore.EventStore;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.UUID;
import java.util.concurrent.CompletableFuture;
import java.util.stream.Stream;

@RestController
@RequestMapping("/commands/accounts")

public class AccountCommandController {
    @Autowired
    private CommandGateway commandGateway;
    @Autowired
    private EventStore eventStore;

    @PostMapping("/add")
    public CompletableFuture<String> createAccount(@RequestBody AddNewAccountRequestDTO request){
        CompletableFuture<String> result = this.commandGateway.send(new AddAccountCommand(
                UUID.randomUUID().toString(),
                request.getInitialBalance(),
                request.getCurrency()
        ));
        return result;
    }
    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> exceptionHandler(Exception exception) {
        Throwable root = exception;
        while (root.getCause() != null) root = root.getCause();
        root.printStackTrace();
        return new ResponseEntity<>(root.toString(), HttpStatus.INTERNAL_SERVER_ERROR);
    }
    @GetMapping("/events/{accountId}")
    public Stream<?> eventStore(@PathVariable String accountId) {
        return eventStore.readEvents(accountId).asStream();
    }
    @PostMapping("/account/credit")
    public CompletableFuture<String> creditAccount(@RequestBody CreditAccountRequestDTO request) {
        return commandGateway.send(new CreditAccountCommand(
                request.accountId(),
                request.amount(),
                request.currency()
        ));
    }
    @PostMapping("/account/debit")
    public CompletableFuture<String> debitAccount(@RequestBody DebitAccountRequestDTO request) {
        return commandGateway.send(new DebitAccountCommand(
                request.accountId(), request.amount(), request.currency()));
    }
    @PutMapping("/account/updateStatus")
    public CompletableFuture<String> updateStatus(@RequestBody UpdateAccountStatusRequestDTO request) {
        return commandGateway.send(new UpdateAccountStatusCommand(
                request.accountId(), request.status()));
    }

}
```

URLs obtenues :

| Méthode | URL |
|---|---|
| POST | `/commands/accounts/add` |
| GET | `/commands/accounts/events/{accountId}` |
| POST | `/commands/accounts/account/credit` |
| POST | `/commands/accounts/account/debit` |
| PUT | `/commands/accounts/account/updateStatus` |

---

## 9. CÔTÉ QUERY (lecture)

### 9.1 Entités (package `query.entities`) 🟡

```java
package net.tayebi.tp4axon.query.entities;

import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.Id;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;
import net.tayebi.tp4axon.enums.AccountStatus;

import java.time.Instant;

@Entity
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Account {
    @Id
    private String id;
    private double balance;
    private Instant createdAt;
    @Enumerated(EnumType.STRING)
    private AccountStatus status;
    private String currency;
}
```

```java
package net.tayebi.tp4axon.query.entities;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;
import net.tayebi.tp4axon.enums.OperationType;

import java.time.Instant;

@Entity
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class AccountOperation {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private Instant timestamp;
    private double amount;
    @Enumerated(EnumType.STRING)
    private OperationType type;
    private String currency;
    @ManyToOne
    private Account account;
}
```

> `Account` ne contient **pas** de liste d'opérations (évite la boucle infinie JSON entre `Account` et `AccountOperation`).

### 9.2 Repositories (package `query.repository`) 🟡

```java
package net.tayebi.tp4axon.query.repository;

import net.tayebi.tp4axon.query.entities.Account;
import org.springframework.data.jpa.repository.JpaRepository;

public interface AccountRepository extends JpaRepository<Account, String> {
}
```

```java
package net.tayebi.tp4axon.query.repository;

import net.tayebi.tp4axon.query.entities.AccountOperation;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface AccountOperationRepository extends JpaRepository<AccountOperation, Long> {
    List<AccountOperation> findByAccountId(String accountId);
}
```

### 9.3 Queries (package `query.queries`)

**`GetAccountStatementQuery`** 🟢

```java
package net.tayebi.tp4axon.query.queries;

import lombok.AllArgsConstructor;
import lombok.Getter;

@Getter
@AllArgsConstructor
public class GetAccountStatementQuery {
    private String accountId;
}
```

**`GetAllAccountsQuery`** 🟡

```java
package net.tayebi.tp4axon.query.queries;

public class GetAllAccountsQuery {
}
```

**`WatchEventQuery`** 🟡

```java
package net.tayebi.tp4axon.query.queries;

import lombok.AllArgsConstructor;
import lombok.Getter;

@Getter
@AllArgsConstructor
public class WatchEventQuery {
    private String accountId;
}
```

### 9.4 Handlers (package `query.handlers`)

**`AccountEventHandler`** 🟢 (met à jour la base de lecture à chaque événement)

```java
package net.tayebi.tp4axon.query.handlers;

import lombok.extern.slf4j.Slf4j;
import net.tayebi.tp4axon.commande.events.*;
import net.tayebi.tp4axon.enums.OperationType;
import net.tayebi.tp4axon.query.entities.Account;
import net.tayebi.tp4axon.query.entities.AccountOperation;
import net.tayebi.tp4axon.query.queries.WatchEventQuery;
import net.tayebi.tp4axon.query.repository.AccountOperationRepository;
import net.tayebi.tp4axon.query.repository.AccountRepository;
import org.axonframework.eventhandling.EventHandler;
import org.axonframework.eventhandling.EventMessage;
import org.axonframework.queryhandling.QueryUpdateEmitter;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
@Slf4j
public class AccountEventHandler {
    @Autowired
    private AccountRepository accountRepository;
    @Autowired
    private AccountOperationRepository operationRepository;
    @Autowired
    private QueryUpdateEmitter queryUpdateEmitter;   // + dans le constructeur

    public AccountEventHandler(AccountRepository accountRepository,
                               AccountOperationRepository operationRepository) {
        this.accountRepository = accountRepository;
        this.operationRepository = operationRepository;
    }

    @EventHandler
    public void on(AccountCreatedEvent event, EventMessage eventMessage) {
        log.info("Query side : AccountCreatedEvent received");
        Account account = Account.builder()
                .id(event.getAccountId())
                .balance(event.getInitialBalance())
                .status(event.getStatus())
                .createdAt(eventMessage.getTimestamp())
                .currency(event.getCurrency())          // oublié au début, corrigé ensuite
                .build();
        accountRepository.save(account);
    }

    @EventHandler
    public void on(AccountActivatedEvent event) {
        log.info("Query side : AccountActivatedEvent received");
        Account account = accountRepository.findById(event.getAccountId()).get();
        account.setStatus(event.getStatus());
        accountRepository.save(account);
    }

    @EventHandler
    public void on(AccountStatusUpdatedEvent event) {
        log.info("Query side : AccountStatusUpdatedEvent received");
        Account account = accountRepository.findById(event.getAccountId()).get();
        account.setStatus(event.getStatus());
        accountRepository.save(account);
    }

    @EventHandler
    public void on(AccountDebitedEvent event, EventMessage eventMessage) {
        log.info("Query side : AccountDebitedEvent received");
        Account account = accountRepository.findById(event.getAccountId()).get();
        AccountOperation accountOperation = AccountOperation.builder()
                .amount(event.getAmount())
                .timestamp(eventMessage.getTimestamp())
                .type(OperationType.DEBIT)
                .currency(event.getCurrency())
                .account(account)
                .build();
        AccountOperation saved = operationRepository.save(accountOperation);
        // Mise à jour du solde
        account.setBalance(account.getBalance() - accountOperation.getAmount());
        accountRepository.save(account);
        queryUpdateEmitter.emit(WatchEventQuery.class, query -> true, saved);

    }

    @EventHandler
    public void on(AccountCreditedEvent event, EventMessage eventMessage) {
        log.info("Query side : AccountCreditedEvent received");
        Account account = accountRepository.findById(event.getAccountId()).get();
        AccountOperation accountOperation = AccountOperation.builder()
                .amount(event.getAmount())
                .timestamp(eventMessage.getTimestamp())
                .type(OperationType.CREDIT)
                .currency(event.getCurrency())
                .account(account)
                .build();
        AccountOperation saved = operationRepository.save(accountOperation);
        // Mise à jour du solde
        account.setBalance(account.getBalance() + accountOperation.getAmount());
        accountRepository.save(account);
        queryUpdateEmitter.emit(WatchEventQuery.class, query -> true, saved);


    }


}
```

**`AccountQueryHandler`** 🟢

```java
package net.tayebi.tp4axon.query.handlers;

import net.tayebi.tp4axon.dto.AccountStatementResponseDTO;
import net.tayebi.tp4axon.query.entities.Account;
import net.tayebi.tp4axon.query.entities.AccountOperation;
import net.tayebi.tp4axon.query.queries.GetAccountStatementQuery;
import net.tayebi.tp4axon.query.queries.GetAllAccountsQuery;
import net.tayebi.tp4axon.query.queries.WatchEventQuery;
import net.tayebi.tp4axon.query.repository.AccountOperationRepository;
import net.tayebi.tp4axon.query.repository.AccountRepository;
import org.axonframework.queryhandling.QueryHandler;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class AccountQueryHandler {

    private AccountRepository accountRepository;
    private AccountOperationRepository operationRepository;

    public AccountQueryHandler(AccountRepository accountRepository,
                               AccountOperationRepository operationRepository) {
        this.accountRepository = accountRepository;
        this.operationRepository = operationRepository;
    }

    @QueryHandler
    public List<Account> on(GetAllAccountsQuery query) {
        return accountRepository.findAll();
    }
    @QueryHandler
    public AccountStatementResponseDTO on(GetAccountStatementQuery query) {
        Account account = accountRepository.findById(query.getAccountId()).get();
        List<AccountOperation> operations = operationRepository.findByAccountId(query.getAccountId());
        return new AccountStatementResponseDTO(account, operations);
    }
    @QueryHandler
    public AccountOperation on(WatchEventQuery query) {
        return AccountOperation.builder().build();
    }
}
```

### 9.5 Controller de query (package `query.controllers`) 🟢

```java
package net.tayebi.tp4axon.query.controllers;

import net.tayebi.tp4axon.dto.AccountStatementResponseDTO;
import net.tayebi.tp4axon.query.entities.Account;
import net.tayebi.tp4axon.query.entities.AccountOperation;
import net.tayebi.tp4axon.query.queries.GetAccountStatementQuery;
import net.tayebi.tp4axon.query.queries.GetAllAccountsQuery;
import net.tayebi.tp4axon.query.queries.WatchEventQuery;
import org.axonframework.messaging.responsetypes.ResponseTypes;
import org.axonframework.queryhandling.QueryGateway;
import org.axonframework.queryhandling.SubscriptionQueryResult;
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;

import java.util.List;
import java.util.concurrent.CompletableFuture;

@RestController
@RequestMapping("/query/account")
public class AccountQueryController {

    private QueryGateway queryGateway;

    public AccountQueryController(QueryGateway queryGateway) {
        this.queryGateway = queryGateway;
    }

    @GetMapping("/all")
    public CompletableFuture<List<Account>> getAllAccounts() {
        return queryGateway.query(new GetAllAccountsQuery(),
                ResponseTypes.multipleInstancesOf(Account.class));
    }
    @GetMapping("/accountStatement/{accountId}")
    public CompletableFuture<AccountStatementResponseDTO> getAccountStatement(@PathVariable String accountId) {
        return queryGateway.query(new GetAccountStatementQuery(accountId),
                ResponseTypes.instanceOf(AccountStatementResponseDTO.class));
    }
    @GetMapping(value = "/watch/{accountId}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<AccountOperation> watch(@PathVariable String accountId) {
        SubscriptionQueryResult<AccountOperation, AccountOperation> result =
                queryGateway.subscriptionQuery(
                        new WatchEventQuery(accountId),
                        ResponseTypes.instanceOf(AccountOperation.class),   // résultat initial
                        ResponseTypes.instanceOf(AccountOperation.class));  // mises à jour
        return result.initialResult().concatWith(result.updates());
    }
}
```

URLs obtenues :

| Méthode | URL |
|---|---|
| GET | `/query/account/all` |
| GET | `/query/account/accountStatement/{accountId}` |
| GET | `/query/account/watch/{accountId}` (flux SSE) |

---

## 10. Tests 🟡

### 10.1 Démarrage

1. `docker compose up -d` (PostgreSQL doit tourner)
2. Lancer l'application (classe `Tp4AxonApplication`)
3. Ouvrir **Swagger** : `http://localhost:8066/swagger-ui.html`

### 10.2 Scénario de test (dans l'ordre)

**① Créer un compte** : `POST /commands/accounts/add`

```json
{
  "initialBalance": 1000,
  "currency": "MAD"
}
```
→ la réponse est l'**id du compte** (UUID). **Copie-le**, il sert pour toutes les étapes suivantes.

**② Voir les comptes** : `GET /query/account/all`  
→ le compte apparaît avec `status: ACTIVATED` et `balance: 1000`.

**③ Créditer** : `POST /commands/accounts/account/credit`

```json
{
  "accountId": "COLLE-ICI-L-ID",
  "amount": 500,
  "currency": "MAD"
}
```

**④ Débiter** : `POST /commands/accounts/account/debit`

```json
{
  "accountId": "COLLE-ICI-L-ID",
  "amount": 200,
  "currency": "MAD"
}
```

**⑤ Changer le statut** : `PUT /commands/accounts/account/updateStatus`

```json
{
  "accountId": "COLLE-ICI-L-ID",
  "status": "SUSPENDED"
}
```

**⑥ Voir l'historique des événements (Event Store)** : `GET /commands/accounts/events/{accountId}`  
→ liste : `AccountCreatedEvent`, `AccountActivatedEvent`, `AccountCreditedEvent`, `AccountDebitedEvent`, `AccountStatusUpdatedEvent`…

**⑦ Relevé du compte** : `GET /query/account/accountStatement/{accountId}`  
→ compte + liste des opérations. Solde attendu : 1000 + 500 − 200 = **1300**.

**⑧ Flux temps réel (SSE)** : ouvrir dans le navigateur `http://localhost:8066/query/account/watch/{accountId}` (pas dans Swagger), puis faire un crédit/débit depuis Swagger → l'opération apparaît en direct.

### 10.3 Cas d'erreur à montrer (règles métier)

| Test | Résultat attendu |
|---|---|
| Créer avec `initialBalance: -5` | `IllegalArgumentException: Balance must be positive` |
| Débiter plus que le solde | `Balance not sufficient Exception` |
| Créditer avec `amount: -10` | `Amount should be positive` |
| Créditer un compte `SUSPENDED` | `Account ... is not activated` |
| Passer au même statut | `This account is already in ... status` |

### 10.4 Vérifier en base (IntelliJ ou pgAdmin)

| Table | Contenu |
|---|---|
| `domain_event_entry` | **Event Store** : tous les événements (en JSON) |
| `account` | Base de lecture : comptes |
| `account_operation` | Base de lecture : opérations crédit/débit |
| `token_entry` | Suivi de lecture des événements par les handlers |

---

## 11. Erreurs fréquentes

| Symptôme | Cause / solution |
|---|---|
| `AggregateNotFoundException` | L'`accountId` envoyé n'existe pas (mauvais id copié) |
| `Cannot find a CommandHandler` | Agrégat sans `@Aggregate`, ou mauvais package / non scanné |
| `NullPointerException` sur `status` | Compte jamais créé / événements non rejoués → vérifier les `@EventSourcingHandler` |
| `Connection refused` sur 5432 | Docker non lancé : `docker compose up -d` |
| `NoClassDefFoundError: reactor...` | `reactor-core` manquant dans le `pom.xml` (§1.3) |
| Solde faux après crédit | `@EventSourcingHandler` de `AccountCreditedEvent` oublié dans l'agrégat |
| Erreur JSON à la relecture d'un événement | `@NoArgsConstructor` manquant sur l'événement |
| Boucle infinie JSON sur `Account` / `AccountOperation` | Ne pas mettre de liste `operations` dans `Account` |
| Swagger 404 | Dépendance `springdoc-openapi-starter-webmvc-ui` absente (choisir *OpenAPI* dans Initializr) |

---

## 12. Quoi remplacer si l'énoncé change 🔁

| Élément | Où |
|---|---|
| Nom du package (`net.tayebi.tp4axon`) | Tous les fichiers + dossier |
| Entité métier (`Account`) | `entities`, events, commandes, aggregate, handlers, DTO |
| Champs (`balance`, `currency`…) | Entité, événements, commandes, DTO |
| Statuts (`CREATED`, `ACTIVATED`, `SUSPENDED`) | `AccountStatus` |
| Règles métier | `@CommandHandler` de l'agrégat |
| Nom de la base / mot de passe | `compose.yaml` **et** `application.properties` **et** IntelliJ |
| Port (`8066`) | `application.properties` |
| Préfixes d'URL (`/commands/accounts`, `/query/account`) | `@RequestMapping` des controllers |

**Pour ajouter une nouvelle opération** (ex. « virement ») : toujours 5 fichiers dans cet ordre
1. **Commande** (`XxxCommand` avec `@TargetAggregateIdentifier`)
2. **Événement** (`XxxEvent`)
3. **Agrégat** : `@CommandHandler` (décision) + `@EventSourcingHandler` (évolution)
4. **Controller de commande** : endpoint + DTO
5. **Query side** : `@EventHandler` dans `AccountEventHandler` pour mettre à jour la base de lecture










