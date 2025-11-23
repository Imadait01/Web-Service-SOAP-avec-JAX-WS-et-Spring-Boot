# Service Web SOAP - Gestion de Comptes Bancaires

Application Spring Boot qui expose un service web SOAP pour gérer des comptes bancaires.

## Technologies

- Java 17
- Spring Boot 4.0.0
- Apache CXF 4.0.2 (SOAP)
- H2 Database (en mémoire)
- JUnit 5 + Mockito

## Prérequis

- Java JDK 17 ou supérieur
- Maven 3.6+

## Installation et Démarrage

```bash
# Cloner le projet
git clone <url-du-repo>
cd demo

# Compiler
mvn clean install

# Démarrer l'application
mvn spring-boot:run
```

## Accès au Service

Une fois l'application démarrée :

- **WSDL** : http://localhost:8080/services/BanqueWS?wsdl
- **Console H2** : http://localhost:8080/h2-console
  - JDBC URL: `jdbc:h2:mem:testdb`
  - Username: `sa`
  - Password: (laisser vide)

## API SOAP

Le service expose 4 opérations :

### 1. getComptes()
Récupère tous les comptes bancaires.

### 2. getCompteById(Long id)
Récupère un compte par son identifiant.

### 3. createCompte(double solde, TypeCompte type)
Crée un nouveau compte.  
Types disponibles : `COURANT`, `EPARGNE`, `ENTREPRISE`

### 4. deleteCompte(Long id)
Supprime un compte existant.

## Exemple de Requête SOAP

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" 
                  xmlns:ws="http://ws.demo.example.com/">
   <soapenv:Body>
      <ws:createCompte>
         <solde>1000.0</solde>
         <type>COURANT</type>
      </ws:createCompte>
   </soapenv:Body>
</soapenv:Envelope>
```

## Tests

```bash
# Exécuter tous les tests
mvn test
```

Le projet contient 20 tests (11 unitaires + 9 d'intégration).

## Structure du Projet

```
src/
├── main/
│   ├── java/com/example/demo/
│   │   ├── DemoApplication.java
│   │   ├── config/
│   │   │   └── CxfConfig.java
│   │   ├── entities/
│   │   │   ├── Compte.java
│   │   │   └── TypeCompte.java
│   │   ├── repositories/
│   │   │   └── CompteRepository.java
│   │   └── ws/
│   │       └── CompteSoapService.java
│   └── resources/
│       └── application.properties
└── test/
    └── java/com/example/demo/
        ├── ws/
        │   └── CompteSoapServiceTest.java
        └── integration/
            └── CompteSoapServiceIntegrationTest.java
```

## Configuration

Le fichier `application.properties` contient :

```properties
# Base de données H2
spring.datasource.url=jdbc:h2:mem:testdb
spring.h2.console.enabled=true

# Apache CXF
cxf.path=/services
```

