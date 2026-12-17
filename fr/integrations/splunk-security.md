---
id: splunk-security
title: "Intégration de la sécurité Splunk"
sidebarTitle: "Splunk"
icon: "/img/icons/splunk.svg"
sidebar_label: "Sécurité Splunk"
description: "Guide d'intégration : Connexion de Splunk SIEM à HiperAI via HTTP Event Collector (HEC)"
---
# Intégration de la sécurité Splunk

Guide d'intégration : Connecter Splunk SIEM à HiperAI

Ce guide décrit les étapes nécessaires pour configurer Splunk pour recevoir les journaux de sécurité de HiperAI via le HTTP Event Collector (HEC).

## Choisir le mode d'intégration

Vous pouvez intégrer Splunk à SecureAI de deux façons. Dans les deux cas, SecureAI envoie les événements au HTTP Event Collector (HEC) de votre Splunk : les étapes 1 à 6 de ce guide restent donc nécessaires. Ce qui change, c'est ce que Splunk fait de ces événements.

<Tabs>
<Tab title="Option 1 : App officielle (recommandée)">

Installez l'app [HiperAI SecureAI](https://splunkbase.splunk.com/app/10907) depuis Splunkbase. Hiper AI la publie, elle est gratuite et fonctionne sur Splunk Enterprise et Splunk Cloud, versions 9.0 à 10.6. L'app ajoute :

- L'extraction des champs pour tous les types de source `secureai:*`.
- Le mappage CIM (modèles Authentication, Alerts, Data Loss Prevention et Change), pour que Splunk Enterprise Security reprenne les alertes de SecureAI.
- Le tableau de bord **SecureAI Overview** : alertes de sécurité, blocages DLP, échecs de connexion, décisions de la passerelle SMLTP, usage de l'IA par utilisateur et activité de l'agent de poste de travail.
- Trois alertes d'exemple, désactivées à l'installation.

<div class="mac-window">
  ![App HiperAI SecureAI sur Splunkbase](/img/splunk%20images/0%20-%20Splunkbase%20listing.png)
</div>

Pour l'installer, dans Splunk, allez dans **Apps > Trouver plus d'apps**, cherchez `HiperAI SecureAI` et cliquez sur **Installer**. Vous pouvez aussi télécharger le paquet depuis [Splunkbase](https://splunkbase.splunk.com/app/10907) et l'envoyer dans **Apps > Gérer les apps > Installer une app à partir d'un fichier**.

L'app cherche dans l'index `secureai_logs` ; si vous en utilisez un autre, modifiez la macro `secureai_index` dans **Paramètres > Recherche avancée > Macros de recherche**.

Suivez ensuite les étapes 1 à 6 pour configurer le HEC.

</Tab>
<Tab title="Option 2 : HEC seul">

Vous n'installez rien dans Splunk. Les événements arrivent dans l'index en JSON et vous pouvez les chercher en SPL, mais sans mappage CIM, sans tableau de bord et sans alertes d'exemple.

Suivez les étapes 1 à 6 pour configurer le HEC. Si vous installez l'app plus tard, elle reprend les événements déjà présents dans l'index.

</Tab>
</Tabs>

## Étape 1 : Créer un nouvel index

Dans un premier temps, nous allons créer un espace dédié pour stocker les logs de l'application.

### A. Depuis l'écran d'accueil de Splunk, accédez à Paramètres > Index.

<div class="mac-window">
  ![Index des paramètres Splunk](/img/splunk%20images/1%20-%20Splunk%20Integration.png)
</div>

### B. Cliquez sur le bouton Nouvel index dans le coin supérieur droit.

### C. Configurez l'index :

- **Nom de l'index** : `secureai_logs` (la valeur par défaut de la console SecureAI et de l'app ; les captures montrent un autre nom)
- Laissez toutes les autres options avec leurs valeurs par défaut pour une configuration standard.
- Cliquez sur **Enregistrer**.

<div class="mac-window">
  ![Configuration de l'index Splunk](/img/splunk%20images/2%20-%20Splunk%20Integration.png)
</div>

Votre nouvel index est maintenant créé et prêt à recevoir des données.

## Étape 2 : Activer le collecteur d'événements HTTP (HEC)

Ensuite, nous veillerons à ce que Splunk écoute les demandes de données entrantes.

### A. Accédez à Paramètres > Entrées de données.

<div class="mac-window">
  ![Entrées de données Splunk](/img/splunk%20images/3%20-%20Splunk%20Integration.png)
</div>

### B. Sous « Entrées locales », cliquez sur HTTP Event Collector.

<div class="mac-window">
  ![Collecteur d'événements HTTP Splunk](/img/splunk%20images/4%20-%20Splunk%20Integration.png)
</div>

### C. Dans le coin supérieur droit, cliquez sur Paramètres globaux.

### D. Vérifiez la configuration suivante :

- **Tous les jetons** : doivent être activés.
- **Activer SSL** : (Facultatif) Ceci est recommandé pour les environnements de production mais peut être désactivé pour les tests initiaux.
- **Numéro de port HTTP** : assurez-vous que le port est 8088.
- Cliquez sur **Enregistrer**.

<div class="mac-window">
  ![Paramètres globaux Splunk HEC](/img/splunk%20images/5%20-%20Splunk%20Integration.png)
</div>

## Étape 3 : Créer le jeton HEC

Le jeton est la clé d'accès sécurisée que notre application utilisera pour s'authentifier auprès de Splunk.

### A. Revenez à la page HTTP Event Collector (Paramètres > Entrées de données > HTTP Event Collector).

### B. Cliquez sur le bouton Nouveau jeton.

<div class="mac-window">
  ![Bouton Splunk Nouveau jeton](/img/splunk%20images/6%20-%20Splunk%20Integration.png)
</div>

### C. Configuration du jeton (onglet 1) :

- **Nom** : `token_secureai_app`
- **Description** : (Facultatif) Ajoutez une brève description.
- **Activer la reconnaissance de l'indexeur** : **IMPORTANT** : assurez-vous que cette case n'est pas cochée.
- Cliquez sur **Suivant**.

<div class="mac-window">
  ![Configuration du jeton Splunk](/img/splunk%20images/7%20-%20Splunk%20Integration.png)
</div>

### D. Paramètres d'entrée (onglet 2) :

- **Type de source** : cliquez sur Sélectionner. Dans le champ de recherche, tapez `_json` et sélectionnez-le dans la liste. Cela indique à Splunk d'attendre des données au format JSON.
- **Index autorisés** : dans la colonne « Index disponibles », recherchez l'index que nous avons créé (`secureai_logs`) et cliquez dessus pour le déplacer vers la colonne « Index sélectionnés ».
- **Index par défaut** : Sélectionnez `secureai_logs` dans le menu déroulant.

<div class="mac-window">
  ![Paramètres d'entrée Splunk](/img/splunk%20images/8%20-%20Splunk%20Integration.png)
</div>

- Cliquez sur **Réviser**, puis sur **Soumettre**.

<div class="mac-window">
  ![Révision Splunk et soumission](/img/splunk%20images/9%20-%20Splunk%20Integration.png)
</div>

### E. Copiez la valeur du jeton !

Splunk affichera désormais la valeur du jeton. Copiez-le immédiatement et enregistrez-le dans un emplacement sécurisé. C'est le token que vous devrez configurer dans notre application.

<div class="mac-window">
  ![Valeur du jeton Splunk](/img/splunk%20images/10%20-%20Splunk%20Integration.png)
</div>

## Étape 4 : Finaliser et partager les informations

Vous avez presque terminé. Juste une dernière étape.

### A. Rassembler les informations

Pour terminer l'intégration, l'application a besoin des trois informations suivantes :

1. **URL HEC** : l'adresse de votre serveur Splunk et le port HEC (par exemple, `http://splunk.yourcompany.com:8088/services/collector`).
2. **Le jeton HEC** : la valeur que vous avez copiée à l'étape précédente.
3. **Le nom de l'index** : Le nom de l'index que vous avez créé (`secureai_logs`).

<div class="mac-window">
  ![Informations sur l'index Splunk](/img/splunk%20images/11%20-%20Splunk%20Integration.png)
</div>

### B. Vérifier les règles du pare-feu

Assurez-vous que tout pare-feu entre le serveur d'applications et votre serveur Splunk autorise le trafic sur le port HEC (généralement TCP 8088).

## Étape 5 : Remarque sur le format des données (type de source)

SecureAI fixe le type de source de chaque événement selon son type : `secureai:<type_d_evenement>`, par exemple `secureai:policy_violation` ou `secureai:audit_log`. Cette valeur remplace le `_json` choisi pour le jeton ; vous n'avez rien d'autre à faire.

Pour chercher tous les événements SecureAI, utilisez `sourcetype="secureai:*"`, ou la macro `` `secureai_events` `` si vous avez installé l'app. Chaque événement porte sa propre heure dans `_time` (le moment où il s'est produit, pas celui de son arrivée) et l'index saisi dans la console.

## Étape 6 : Vérifiez l'intégration

Une fois que vous avez saisi les détails d'intégration dans l'application SecureAI, vous pouvez vérifier que la connexion fonctionne correctement.

### A. Testez la connexion

Utilisez le bouton "Test de connexion" au sein de notre application. Cela enverra un événement de test à votre index Splunk.

<div class="mac-window">
  ![Test de connexion Splunk](/img/splunk%20images/12%20-%20Splunk%20Integration.png)
</div>

Vous verrez un message de réussite si l'événement a été envoyé correctement ou un message d'erreur si l'une des données fournies est incorrecte.

### B. Rechercher l'événement test dans Splunk

Pour voir si l’événement est arrivé dans Splunk, accédez à l’application Search & Reporting.

Dans la barre de recherche, lancez une recherche sur votre index (par exemple, `index="secureai_logs"`).

Définissez la plage horaire sur « Dernières 24 heures ». Vous devriez voir le journal du test apparaître dans les résultats.

<div class="mac-window">
  ![Résultats de recherche Splunk](/img/splunk%20images/13%20-%20Splunk%20Integration.png)
</div>

**Remarque** : En fonction du trafic réseau et de la charge du système, l'affichage des journaux dans Splunk peut parfois prendre jusqu'à 10 minutes.

## Terminé !

Avec ces étapes, votre instance Splunk est entièrement configurée pour s'intégrer à SecureAI 😎.