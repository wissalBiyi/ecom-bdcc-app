
# TP : Sécurisation des architectures Microservices avec Keycloak

## Partie 1 : Installation et configuration de Keycloak

**Technologies :** Keycloak, OAuth 2.0, OpenID Connect, JWT et Postman  
**Environnement :** Windows 11  
**Version utilisée :** Keycloak 26.0.8

---

## 1. Introduction

L'objectif de ce TP est de découvrir Keycloak, une solution Open Source de gestion des identités et des accès (IAM).

Keycloak permet de centraliser la gestion des utilisateurs, l'authentification, les rôles et les autorisations. Il permet également de générer des tokens JWT pour sécuriser les applications.

Cette première partie consiste à installer et configurer Keycloak, puis à tester les différents mécanismes d'authentification avec Postman.

## 2. Installation et démarrage de Keycloak

### 2.1. Téléchargement

Keycloak a été téléchargé sous forme d'une archive ZIP, puis extrait dans le répertoire suivant :

```text
C:\keycloak-26.0.8
```

### 2.2. Démarrage du serveur

Depuis le terminal Windows, accéder au dossier `bin` :

```cmd
cd C:\keycloak-26.0.8\bin
```

Démarrer Keycloak en mode développement :

```cmd
kc.bat start-dev
```

Le serveur démarre sur le port `8080`.

**URL :** http://localhost:8080

### Capture d'écran
![Démarrage de Keycloak](Images/img1.png)
## 3. Création du compte administrateur

Lors du premier démarrage, un compte administrateur temporaire a été créé afin d'accéder à la console d'administration Keycloak.

La console d'administration est accessible à l'adresse :

http://localhost:8080/admin/

Ce compte permet de gérer les Realms, les clients, les utilisateurs et les rôles.

### Capture d'écran

![Démarrage de Keycloak](Images/img2.png)

## 4. Création d'une Realm

Une Realm représente un espace indépendant de gestion des utilisateurs, des rôles, des clients et des paramètres d'authentification.

Une nouvelle Realm a été créée avec le nom :

```text
bdcc-realm
```

Cette Realm sera utilisée pour configurer les éléments nécessaires à la sécurisation de l'application.

### Capture d'écran

![Démarrage de Keycloak](Images/img3.png)

## 5. Création du Client

Un client représente une application qui utilise Keycloak pour authentifier ses utilisateurs.

Le client suivant a été créé :

| Paramètre | Valeur |
|---|---|
| Client ID | `app-bdcc` |
| Realm | `bdcc-realm` |
| Protocole | OpenID Connect |

### Capture d'écran

![Démarrage de Keycloak](Images/img4.png)

## 6. Création des utilisateurs

Dans la Realm `bdcc-realm`, deux utilisateurs ont été créés depuis la section **Users** de la console d'administration Keycloak.

### 6.1. Utilisateur user1

Les informations configurées sont :

- **Username :** `user1`
- **Email :** `user1@gmail.com`
- **First Name :** `WISSAL`
- **Last Name :** `BIYI`

### 6.2. Utilisateur user2

Les informations configurées sont :

- **Username :** `user2`
- **Email :** `user2@gmail.com`
- **First Name :** `Mohammed`
- **Last Name :** `Ali`

### Captures d'écran

![Création de l'utilisateur user1](Images/img5.png)

![Configuration de l'utilisateur user1](Images/img6.png)

## 7. Création des rôles

Deux rôles de type **Realm Roles** ont été créés :

| Rôle | Description |
|---|---|
| `ADMIN` | Rôle administrateur |
| `USER` | Rôle utilisateur standard |

Ces rôles permettent de différencier les autorisations des utilisateurs dans l'application.

### Capture d'écran

![Création des rôles](Images/img7.png)

## 8. Affectation des rôles aux utilisateurs

Les rôles ont été affectés depuis la console d'administration Keycloak, en suivant le chemin :

**Users → Sélectionner un utilisateur → Role mapping → Assign role**

Les rôles disponibles dans la Realm `bdcc-realm` sont notamment `ADMIN` et `USER`.

L'affectation réalisée est la suivante :

| Utilisateur | Rôle affecté |
|---|---|
| `user1` | `USER` |
| `user2` | `ADMIN` |

### 8.1. Affectation du rôle USER à user1

Le rôle `USER` a été attribué à l'utilisateur `user1`.

![Affectation du rôle USER à user1](Images/img8.png)

### 8.2. Affectation du rôle ADMIN/USER à user2

Le rôle `ADMIN / USER` a été attribué à l'utilisateur `user2`.

![Affectation du rôle ADMIN à user2](Images/img9.png)

## 9. Tests d'authentification avec Postman

Les tests ont été réalisés avec Postman en utilisant le protocole OpenID Connect de Keycloak.

L'endpoint utilisé pour récupérer les tokens est :

```http
POST http://localhost:8080/realms/bdcc-realm/protocol/openid-connect/token
```

Le corps des requêtes est envoyé au format `x-www-form-urlencoded`.

### 9.1. Authentification avec Username et Password

Ce test utilise le flux **Direct Access Grants (Password Grant)**.

Paramètres de la requête :

![Authentification avec username et password](Images/img10.png)

Lorsque l'authentification réussit, Keycloak retourne une réponse contenant notamment un Access Token et un Refresh Token.

### Capture d'écran

![Authentification avec username et password](Images/img11.png)
### 9.2. Analyse de l'Access Token et du Refresh Token

Les tokens retournés par Keycloak sont au format JWT.


#### A. Access Token

L'Access Token permet d'accéder aux ressources protégées.
![Analyse de l'Access Token](Images/img12.png)

#### B. Refresh Token
![Analyse du Refresh Token](Images/img13.png)


### 9.3. Authentification avec Refresh Token

Cette opération permet de renouveler l'Access Token à partir du Refresh Token obtenu précédemment.


Keycloak retourne un nouvel Access Token et, selon sa configuration, un nouveau Refresh Token.

### Capture d'écran

![Test avec Refresh Token](Images/img14.png)

### 9.4. Authentification avec Client ID et Client Secret

Ce test utilise le flux **Client Credentials**.

Il permet à une application de s'authentifier auprès de Keycloak avec ses propres identifiants, sans intervention d'un utilisateur.

Pour ce test, le client doit avoir les options suivantes activées :

- Client authentication.
- Service accounts roles.





Une réponse contenant un Access Token est retournée lorsque l'authentification réussit.

### Capture d'écran

![Test Client Credentials](Images/img15.png)
### 9.5. Modification des paramètres des tokens

Les paramètres de validité des tokens peuvent être consultés et modifiés depuis la console d'administration Keycloak.

**Chemin d'accès :**

Realm Settings → Tokens

Cette configuration permet notamment de définir la durée de validité de l'Access Token.

Après modification, de nouveaux tokens peuvent être générés afin d'observer les changements des claims temporels, notamment `exp`.





## 10. Conclusion

Cette première partie a permis de découvrir Keycloak et ses principales fonctionnalités de gestion des identités et des accès.

Les manipulations réalisées ont permis de :

- Installer et démarrer un serveur Keycloak.
- Créer et configurer une Realm.
- Créer un client.
- Créer des utilisateurs et des rôles.
- Affecter les rôles aux utilisateurs.
- Tester l'authentification avec Username et Password.
- Analyser les JWT Access Token et Refresh Token.
- Renouveler un Access Token avec un Refresh Token.
- Tester l'authentification avec Client ID et Client Secret.
- Modifier les paramètres de validité des tokens.

Ces connaissances constituent une base pour la deuxième partie du TP, qui consiste à sécuriser une architecture microservices Spring Boot et Angular avec Keycloak.

---


