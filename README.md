Gestion des Clients Bancaires en C++
📋 Description du Projet
Application console développée en C++ offrant un système complet de gestion de clients bancaires. Le programme utilise un fichier texte (Clients.txt) comme base de données persistante et propose une interface interactive pour toutes les opérations de gestion client.

✨ Fonctionnalités
📊 Affichage tabulaire des clients (numéro de compte, PIN, nom, téléphone, solde)

➕ Ajout de nouveaux clients avec enregistrement automatique

🗑️ Suppression sécurisée avec confirmation

✏️ Mise à jour complète des informations clients

🔍 Recherche rapide par numéro de compte

💾 Persistence des données dans un fichier texte

🛡️ Système CRUD complet (Create, Read, Update, Delete)

🗂️ Structure des Données
Format du Fichier Clients.txt
text
NumeroCompte#//#CodePin#//#NomClient#//#NumeroTele#//#Solde
Exemple :

text
A100#//#1234#//#Ahmed Karim#//#0654321987#//#1500.75
B200#//#7777#//#Fatima Zahra#//#0612345678#//#980.00
Structure sClient
cpp
struct sClient {
    string numeroCompte;
    string codePin;
    string nomClient;
    string numeroTele;
    double solde;
    bool MarkClient;  // Gestion des suppressions
};
🚀 Menu Principal
text
[1] Afficher la liste des clients
[2] Ajouter un nouveau client
[3] Supprimer un client
[4] Mettre à jour un client
[5] Rechercher un client
[6] Quitter l'application
🛠️ Compilation et Exécution
Compilation
bash
g++ -std=c++11 main.cpp -o gestion_clients
Exécution
bash
./gestion_clients
🎯 Objectifs Pédagogiques
Gestion des fichiers : Lecture/écriture, formats personnalisés

Structures de données : Structures, vecteurs, algorithmes STL

Programmation modulaire : Organisation en fonctions spécialisées

Interface utilisateur : Menus interactifs en console

Gestion d'erreurs : Validation des entrées et robustesse

Développement réel : Application fonctionnelle et réutilisable

📈 Améliorations Techniques
Le projet intègre les bonnes pratiques :

Séparation des responsabilités fonctionnelles

Gestion propre des ressources

Interface utilisateur claire

Système de persistance fiable

Validation des données d'entrée

🔮 Extensions Futures
Système d'authentification utilisateur

Historique des transactions

Interface graphique (Qt)

Export des données (PDF, Excel)

Sauvegarde automatique

