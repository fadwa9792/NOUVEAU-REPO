<h1 align="center">Authentification OAuth2 avec Google (Spring Boot)</h1>

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,html,css,maven" />
</p>

---

##  Description

Ce projet consiste à implémenter un système d’authentification moderne en utilisant **OAuth2 et OpenID Connect** avec Google comme fournisseur d’identité.

L’utilisateur ne se connecte pas directement à l’application, mais via Google. Après authentification, ses informations (nom, email, photo) sont récupérées et affichées dans une interface personnalisée.

---


<h3 align="center">Structure du projet</h3>
<p align="center">
  <img src="screens/img0.png" width="600"/>
</p>







##  Tests réalisés

###  1. Création du Client OAuth2


<p align="center">
  <img src="screens/google.png" width="300"/>
</p>


---

###  2. Connexion avec Google

URL testée :

```
http://localhost:8082
```

✔ Redirection vers Google


<p align="center">
  <img src="screens/8082.png" width="800"/>
</p>

---

###  3. Affichage du profil

URL :

```
http://localhost:8082/profile
```

✔ Nom affiché
✔ Email affiché
✔ Photo de profil affichée

<p align="center">
  <img src="screens/profil.png" width="800"/>
</p>


---

###  4. Déconnexion

URL :

```
http://localhost:8082/logout
```

✔ Déconnexion réussie
✔ Session supprimée


<p align="center">
  <img src="screens/logout.png" width="800"/>
</p>

---

## 🖼️ Interface utilisateur

* Page de profil moderne avec :

  * Photo utilisateur
  * Nom
  * Email
  * Bouton de déconnexion

---


## 🛡️ Sécurité

* Authentification déléguée à Google
* Tokens OAuth2 sécurisés
* Session gérée par Spring Security

---


## 👩‍💻 Auteur

* Nom : Fadwa BOUKARNAOUI

---