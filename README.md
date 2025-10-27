<div align="center">

# ⛪ Plateforme de Gestion Paroissiale  
### Une application Laravel moderne pour centraliser la vie de la paroisse

<img src="https://img.shields.io/badge/Laravel-12.x-red?logo=laravel" alt="Laravel Badge" />
<img src="https://img.shields.io/badge/Database-MySQL%20|%20SQLite-blue?logo=mysql" alt="DB Badge" />
<img src="https://img.shields.io/badge/Frontend-Inertia.js%20|%20React-61dafb?logo=react" alt="Frontend Badge" />
<img src="https://img.shields.io/badge/Status-En%20développement-yellow" alt="Status Badge" />

</div>

---

## 📖 À propos du projet

Cette application a pour objectif de **digitaliser la gestion d’une paroisse**, en offrant une plateforme complète et intuitive permettant de :
- Gérer les **comptes paroissiens** et leur appartenance aux groupes  
- Organiser les **événements** paroissiaux (retraites, concerts, activités de groupe, etc.)  
- Suivre les **budgets**, **projets** et **dépenses** de la paroisse  
- Centraliser les **photos et vidéos** dans une médiathèque organisée  
- Conserver la **mémoire et l’histoire** de la paroisse à travers les années  

---

## 🧩 Fonctionnalités principales

| Module | Description |
|--------|--------------|
| 👥 **Gestion des comptes** | Inscription avec e-mail unique, profil paroissien, rôles (Curé, Responsable, Membre, etc.) |
| 🏷️ **Groupes paroissiaux** | Suivi des membres, postes, activités et mini-blog interne |
| 💰 **Budgets & Projets** | Création de projets, suivi des dépenses, pièces justificatives |
| 📅 **Événements** | Gestion des retraites, concerts, réunions, avec validation par le curé |
| 🖼️ **Médiathèque** | Photos et vidéos classées par date, lieu et groupe |
| 📜 **Histoire de la paroisse** | Chronologie, liste des curés, réalisations et événements marquants |

---

## ⚙️ Technologies utilisées

<div align="center">

| Backend | Frontend | Base de données | Outils |
|----------|-----------|------------------|--------|
| 🧠 Laravel 12.x | ⚛️ React.js (Inertia.js) | 🗄️ SQLite / MySQL | 🐘 PHP 8.3 |
| | | | 🧰 Vite, Composer, NPM |

</div>

---

## 🚀 Installation et configuration

```bash
# 1️⃣ Cloner le projet
git clone https://github.com/<ton-utilisateur>/<ton-repo>.git

# 2️⃣ Installer les dépendances
composer install
npm install

# 3️⃣ Créer le fichier d'environnement
cp .env.example .env

# 4️⃣ Générer la clé d'application
php artisan key:generate

# 5️⃣ Lancer les migrations
php artisan migrate

# 6️⃣ Démarrer le serveur
php artisan serve
npm run dev
🧠 Structure simplifiée de la base de données
bash
Copier le code
users           → comptes paroissiens  
roles           → rôles et permissions  
groups          → groupes paroissiaux  
group_user      → lien membres-groupes  
projects        → projets et budgets  
expenses        → dépenses liées  
events          → événements paroissiaux  
media           → photos & vidéos  
histories       → histoire de la paroisse  
💡 Objectif du projet
Créer un outil simple, fiable et moderne permettant à chaque paroisse de gérer sa communauté, ses finances et sa mémoire dans un seul espace numérique.

🧑‍💻 Auteur
Emmanuel Michel ZANGNA
🎓 Ingénieur des travaux en informatique – Génie logiciel
💻 Passionné par le développement web, Laravel et la transformation digitale communautaire
📍 Cameroun

<div align="center">
✨ "Servir la communauté avec le code, c’est aussi une forme de ministère." ✨

</div> ```
