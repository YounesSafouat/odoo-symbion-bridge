

## 🌍 Description du projet

Ce projet a pour objectif de **connecter le logiciel Odoo avec la plateforme Symbion.eu**, afin que les **factures créées dans Odoo puissent être transférées automatiquement** vers Symbion.

En résumé :  
👉 Lorsqu’une facture est validée dans Odoo, elle est envoyée automatiquement dans une petite base de données externe.  
👉 Symbion.eu se connecte ensuite à cette base pour récupérer les données et générer les factures officielles dans son interface.

---

## 🧠 Schéma du fonctionnement

```

Odoo → (Envoi automatique) → API odoo-symbion → Base MySQL → (Import manuel) → Symbion.eu

```

1. Une facture est validée dans **Odoo**.  
2. L’API du projet **odoo-symbion-bridge** reçoit les informations de la facture.  
3. Ces informations sont enregistrées dans une **base de données MySQL** (hébergée par nous).  
4. **Symbion.eu** lit cette base et crée les factures dans son interface.

---

## ⚙️ Les 4 éléments du système

| Élément | Rôle | Détails |
|----------|------|---------|
| 🧾 **Odoo** | C’est le logiciel des factures. | À la validation, les données sont envoyées automatiquement. |
| 🌐 **API odoo-symbion** | C’est un petit programme intermédiaire. | Il reçoit les données d’Odoo et les place dans la base MySQL. |
| 🗄️ **Base de données MySQL** | C’est le lieu de stockage temporaire. | Symbion y lit les factures à importer. |
| 💼 **Symbion.eu** | C’est la plateforme finale. | Elle récupère les données et génère les factures officielles. |

---

## 🧩 Étapes d’installation

### 1️⃣ Créer la base MySQL (environ 1 jour)
- Hébergez une petite base MySQL (par exemple sur un serveur ou hébergement cloud).   
- Autorisez l’accès à **l’adresse IP Symbion** :  
  `217.160.13.136`  
- Créez deux tables :  
  - `sym_head` (les informations générales de la facture)  
  - `sym_items` (les lignes de produits de la facture)

Symbion se connectera à cette base pour lire ces deux tables.

---

### 2️⃣ Mettre en place l’API (1 jour)
- Une petite application web (créée avec Python ou javascript) sera installée sur notre serveur.  
- Elle servira de lien entre **Odoo** et **MySQL**.  
- À chaque nouvelle facture, Odoo enverra les informations à cette API, qui les enregistrera dans la base.  

Cette API sera protégée par :
- Une **clé d’accès privée** (API key)
- Une **connexion sécurisée HTTPS**

---

### 3️⃣ Créer le module Odoo (1 jour)
- Un petit module sera ajouté dans Odoo.  
- Il enverra automatiquement la facture vers l’API quand elle sera validée.  
- Aucune action manuelle ne sera nécessaire.

---

### 4️⃣ Configurer Symbion.eu (30 minutes)
- Connectez-vous à votre compte Symbion.  
- Allez dans **Paramètres → Webshop Connection**.  
- Entrez les informations de votre base MySQL :
  - Adresse du serveur (ou IP)
  - Nom de la base de données
  - Nom d’utilisateur + mot de passe  

Ensuite, vous pourrez importer les factures directement depuis Symbion.

---

## 🕓 Durée totale estimée du projet

| Étape | Temps estimé |
|-------|---------------|
| Création de la base MySQL | ≈ 1 jour |
| Mise en place de l’API | ≈ 1 jour |
| Création du module Odoo | ≈ 1 jour |
| Configuration Symbion | ≈ 30 minutes |
| **Durée totale estimée** | **2 a 3 jours de travail** |


---
