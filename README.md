# Rapport de Projet PPE : Système de Gestion de Parc Informatique et Support (Ticketing)

**Arif Jibril**


## 1. Contexte du Projet

**Objectifs atteints :**
* Modélisation conceptuelle et logique des données.
* Création du schéma physique sous PostgreSQL avec gestion des contraintes (Clés primaires/étrangères).
* Insertion d'un jeu de données de test.
* Élaboration de requêtes d'analyse métier et de vues SQL.



## 2. Modélisation de la Base de Données

La base de données s'articule autour de trois axes principaux :
1. **Les Utilisateurs** (Employés, Administrateurs).
2. **Les Appareils** (PC portables, serveurs, périphériques).
3. **Les Tickets d'intervention** (Liés à un utilisateur et éventuellement à un appareil).

![image](https://hackmd.io/_uploads/SJ44Ktlpzg.png)



## 3. Script de Création (DDL)

Voici le script SQL utilisé pour générer la structure de la base de données sous PostgreSQL. J'ai veillé à bien définir les types de données et les contraintes d'intégrité.

```sql
CREATE TABLE utilisateur (
    id_user SERIAL PRIMARY KEY,
    nom VARCHAR(50) NOT NULL,
    prenom VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    departement VARCHAR(50),
    role VARCHAR(20) DEFAULT 'employe'
);

CREATE TABLE appareil (
    id_appareil SERIAL PRIMARY KEY,
    type_appareil VARCHAR(50) NOT NULL,
    marque VARCHAR(50),
    modele VARCHAR(50),
    date_achat DATE,
    id_user INT,
    CONSTRAINT fk_user_appareil FOREIGN KEY (id_user) REFERENCES utilisateur(id_user) ON DELETE SET NULL
);

CREATE TABLE ticket (
    id_ticket SERIAL PRIMARY KEY,
    titre VARCHAR(100) NOT NULL,
    description TEXT,
    statut VARCHAR(20) DEFAULT 'Ouvert',
    date_creation TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    id_user INT NOT NULL,
    id_appareil INT,
    CONSTRAINT fk_user_ticket FOREIGN KEY (id_user) REFERENCES utilisateur(id_user) ON DELETE CASCADE,
    CONSTRAINT fk_appareil_ticket FOREIGN KEY (id_appareil) REFERENCES appareil(id_appareil) ON DELETE SET NULL
);
```
![image](https://hackmd.io/_uploads/B1b0Wje6Mg.png)


## 4. Jeu de Données (DML)
Pour tester la base, j'ai inséré un jeu de données fictif permettant de simuler l'activité de l'entreprise.

```sql
INSERT INTO utilisateur (nom, prenom, email, departement, role) VALUES
('Zongo', 'Josue', 'josue.zongo@entreprise.com', 'Ressources Humaines', 'employe'),
('Jaquet', 'Romain', 'romain.jaquet@entreprise.com', 'Direction', 'employe'),
('Jibril', 'Arif', 'arif.admin@entreprise.com', 'IT', 'admin');

INSERT INTO appareil (type_appareil, marque, modele, date_achat, id_user) VALUES
('Laptop', 'Dell', 'XPS 15', '2025-06-15', 1),
('Laptop', 'Apple', 'MacBook Pro', '2025-09-01', 2),
('Laptop', 'Gigabyte', 'A16 CVH', '2026-03-10', 3);

INSERT INTO ticket (titre, description, statut, id_user, id_appareil) VALUES
('Problème de batterie', 'La batterie du Dell ne tient plus la charge.', 'En cours', 1, 1),
('Demande de logiciel', 'Besoin de la licence Adobe.', 'Ouvert', 2, NULL),
('Écran bleu', 'Le PC crash au démarrage.', 'Ouvert', 2, 2),
('Mise à jour réseau', 'Configuration des VLAN terminée.', 'Résolu', 3, NULL);
```

![image](https://hackmd.io/_uploads/ry5FEolaGl.png)


## 5. Exploitation et Requêtes d'Analyse (DQL)
Afin de répondre aux besoins métiers, j'ai élaboré plusieurs requêtes SQL complexes.

### Requête 1 : Afficher tous les tickets avec le nom de l'utilisateur et l'appareil concerné
Cette requête utilise des jointures `LEFT JOIN` pour afficher les détails du ticket de manière lisible pour un humain.


```sql
SELECT 
    t.id_ticket, 
    t.titre, 
    t.statut, 
    u.prenom || ' ' || u.nom AS demandeur, 
    COALESCE(a.marque || ' ' || a.modele, 'Aucun appareil') AS appareil_concerne
FROM 
    ticket t
LEFT JOIN 
    utilisateur u ON t.id_user = u.id_user
LEFT JOIN 
    appareil a ON t.id_appareil = a.id_appareil;
```

![image](https://hackmd.io/_uploads/SkKKLilTfl.png)



### Requête 2 : Statistiques des tickets par département (GROUP BY)
Utile pour savoir quel département génère le plus de demandes au support IT.


```sql
SELECT 
    u.departement, 
    COUNT(t.id_ticket) AS nombre_de_tickets
FROM 
    ticket t
JOIN 
    utilisateur u ON t.id_user = u.id_user
GROUP BY 
    u.departement
ORDER BY 
    nombre_de_tickets DESC;
```
![image](https://hackmd.io/_uploads/HkeRIseTGx.png)



## 6. Création d'une Vue pour les Tableaux de Bord (Power BI)
Pour préparer les données à être exploitées dans un outil de BI, j'ai créé une vue SQL qui regroupe les informations essentielles des tickets non résolus.


```sql
CREATE VIEW vue_tickets_actifs AS
SELECT 
    t.id_ticket,
    t.titre,
    t.date_creation,
    u.email AS email_contact,
    a.type_appareil
FROM 
    ticket t
JOIN 
    utilisateur u ON t.id_user = u.id_user
LEFT JOIN 
    appareil a ON t.id_appareil = a.id_appareil
WHERE 
    t.statut != 'Résolu';
```


![image](https://hackmd.io/_uploads/BynDPjxTzg.png)
