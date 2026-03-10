# 🌱 Projet Java — Injection de Dépendances avec Spring

## 📋 Description

Ce projet démontre l’utilisation de **Spring Framework** pour appliquer :

* 🔄 **Inversion de Contrôle (IoC)**
* 🔗 **Injection de Dépendances (DI)**

L'application est organisée en **trois couches principales** :

* **DAO** : accès aux données
* **Métier** : logique de l'application
* **Présentation** : point d'exécution du programme

Spring permet d'injecter automatiquement les dépendances entre ces couches.

---

## 🏗️ Structure du projet

```
src
├── dao
│   ├── IDao.java
│   ├── DaoImpl.java
│   ├── DaoImpl2.java
│   └── DaoImpl3.java
│
├── metier
│   ├── IMetier.java
│   └── MetierImpl.java
│
└── presentation
    └── Presentation2.java
```

---

## ⚙️ Fonctionnement

L'application utilise **Spring** pour créer et connecter les objets automatiquement.

Selon le **profil actif**, une implémentation différente du DAO est utilisée :

| Profil | Implémentation | Résultat |
| ------ | -------------- |----------|
| `prod` | `DaoImpl`      | 200.0      |
| `dev`  | `DaoImpl2`     | 300.0    |


La couche métier effectue un calcul simple :

```
résultat = valeur × 2
```

---

## 🧩 Interfaces

### IDao

```java
public interface IDao {
    double getValue();
}
```

### IMetier

```java
public interface IMetier {
    double calcul();
}
```

---

## ▶️ Exécution

![img.png](img.png)
![img_1.png](img_1.png)