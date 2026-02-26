# 3-Tier Python + PostgreSQL Application

Ce projet est une application web à 3 niveaux,l'idée est faire un Build de cette application. Elle est développée en Python pour le back-end, avec PostgreSQL comme base de données. L’application se compose d’une couche de présentation, d’une couche de logique métier et d’une couche d’accès aux données.

## Table des matières

* [Prérequis](#prerequisites)
* [Installation](#installation)
  * [1. Configuration de l’environnement virtuel Python](#1-setting-up-python-virtual-environment)
  * [2. Installation de PostgreSQL](#2-installing-postgresql)
  * [3. Configuration de la base de données PostgreSQL](#3-setting-up-postgresql-database)
* [Exécution de l’application](#running-the-application)


## Prérequis

Avant de configurer le projet, assurez-vous d’avoir les éléments suivants installés sur votre machine :

* Ubuntu (ou une autre distribution Linux compatible)
* Python 3.12 ou version supérieure
* PostgreSQL


## Installation

### 1. Configuration de l’environnement virtuel Python

1. **Installer le package d’environnement virtuel pour Python 3.12**

   ```bash
   sudo apt install python3.12-venv -y
   ```

2. **Créer un environnement virtuel:**

   ```bash
   python3 -m venv myenv
   ```

3. **Activer l’environnement virtuel:**

   ```bash
   source myenv/bin/activate
   ```

4. **Installer les bibliothèques Python requises à partir du fichier requirements.txt:**

   Tout d’abord, assurez-vous que pip est installé :

   ```bash
   sudo apt install python3-pip -y
   ```

   Ensuite, installez les bibliothèques requises :

   ```bash
   pip3 install -r requirements.txt
   ```

### 2. Installer PostgreSQL

Pour installer et configurer PostgreSQL, suivez les étapes suivantes :

1. **Installer PostgreSQL et les outils supplémentaires :**

   ```bash
   sudo apt-get install postgresql postgresql-contrib
   ```

2. **Démarrer le service PostgreSQL :**

   ```bash
   sudo systemctl start postgresql
   ```

3. **Activer PostgreSQL pour qu’il démarre automatiquement au démarrage ::**

   ```bash
   sudo systemctl enable postgresql
   ```

### 3. Configuration de la base de données PostgreSQL

1. **Se connecter en tant qu’utilisateur PostgreSQL:**

   ```bash
   sudo -i -u postgres

   
   psql
   ```

2. **Créer un nouvel utilisateur PostgreSQL:**

   ```sql
   CREATE USER root WITH PASSWORD 'root';
   ```

3. **Créer une nouvelle base de données PostgreSQL :**

   ```sql
   CREATE DATABASE my_database;
   ```

4. **Attribuer tous les privilèges sur la base de données au nouvel utilisateur:**

   ```sql
   GRANT ALL PRIVILEGES ON DATABASE my_database TO root;
   ```

5. **Se connecter à la nouvelle base de données:**

   ```sql
   \c my_database
   ```

6. **Attribuer tous les privilèges sur le schéma public à l’utilisateur:**

   ```sql
   GRANT ALL PRIVILEGES ON SCHEMA public TO root;
   ```

7. **Attribuer les privilèges de création sur la base de données à l’utilisateur:**

   ```sql
   GRANT CREATE ON DATABASE my_database TO root;
   ```

## Lancer l'application

Une fois l’environnement et la base de données configurés, vous pouvez exécuter l’application en suivant les étapes suivantes :

1. **Assurez-vous que votre environnement virtuel est activé.:**

   ```bash
   source myenv/bin/activate
   ```

2. **Lancer l'application:**

   ```bash
   python run.py
   ```
L’application démarrera, et vous pourrez y accéder via l’hôte et le port spécifiés dans votre configuration.


