# Documentation du module Prestashop Lemonway

La documentation a pour but d'expliquer le fonctionnement du module.  
Les informations relative à prestashop se basent sur les versions 1.6 et supérieure.

## Création du wallet (compte) temporaire

Afin d'encaisser les paiements vous devez créer un wallet tampon depuis l'interface d'administration **Lemonway**.

Connecter vous au BO Lemonway puis cliquez sur le menu `Comptes => Clients`.  
Une fois sur la page des clients, cliquez sur `action => Création d'un nouveau compte de paiement` (en haut à doite).  
Remplissez le champs `Id ext.` avec la valeur de votre choix (Ex. wallet-marchand) ainsi que vos données personnelles.  
Garder en tête `Id ext.` vous en aurez besoin dans la configuration.

## Installation du module

Le module n'est pas encore disponible sur la place de marché des addons Prestashop.  
Vous devez installer l'archive fournie par Lemonway depuis votre interface d'administration Prestashop.

Pour cela, aller sur le menu `Module` puis en haut à droite cliquez sur `Ajouter un nouveau module`.  
Un champs vous invitant à uploader l'archive doit apparaitre. Cliquez dessus et sélectionnez l'archi fournie (.zip) puis cliquez sur `Charger le module`.

Une fois cela effectué, rechercher le module *Lemonway* dans la barre de recherche.  
Vous pouvez également le trouver dans la section **Paiement**.

Dés que vous l'avez trouvé, cliquez sur **installer**.  
Une fois installé, vous devez cliquer sur le bouton **Configurer**.

Les options de configurations sont décrites dans la section suivante. 

## Configuration

### Configuration de l'API

Ce sont les informations requises pour que la connection avec la plateforme Lemonway puisse s'établir.

| Nom | Description |   
| -------- | -------- |  
|Identifiant de l'API |Login de l'API fourni par Lemonway |
|Mot de passe de l'API|Mot de passe fourni par Lemonway|
|Identifiant du wallet marchand|Correspondant au wallet temporaire crédité. Si ce n'est pas déjà fait vous devez le créer dans le BO Lemonway.|  
|DIRECTKIT URL|Url de **production** de l'API **DIRECTKIT** fourni par lemonway|
|WEBKIT URL|Url de **production** de l'API **WEBKIT** fourni par lemonway|  
|DIRECTKIT URL TEST|Url de **TEST** de l'API  **DIRECTKIT** fourni par lemonway|
|WEBKIT URL TEST|Url de **TEST** de l'API **WEBKIT** fourni par lemonway| 
|Activer le mode test|Les appels à l'API se font sur les urls de tests|  


### Configuration de la méthode

Ce sont les informations modifiant le comportement fonctionnel du module.

| Nom | Description |   
| -------- | -------- |
|Activer le Oneclic |Affiche le formulaire Oneclic sur la page des méthodes de paiements|
|Url du css|https://www.lemonway.fr/mercanet_lw.css|  

## Oneclic

Le système de oneclic permet à vos client d'enregistrer une empreinte de carte afin de ne pas re-saisir les informations bancaires lors d'un prochain achat.   
Pour cela, une option leur est mise à disposition avant de valider le paiement.

## Personnalisation de la page de paiement

Vous pouvez personnaliser la page de paiement en renseignant l'url d'un fichier CSS.  
Cette url doit être sécurisée par SSL ou TLS.  
Exemple: https://www.lemonway.fr/mercanet_lw.css

## Effectuer un virement bancaire

Vous pouvez effectuer un virement bancaire depuis l'interface d'administration.  
Pour cela aller sur le menu `Lemonway => Virements bancaire`
Cette page liste vos virement effectués.

Pour effectuer un nouveau virement cliquez sur **Effectuer un nouveau virement** en haut à droite.

Ci-dessous la signification des éléments affichés: 

| Nom | Description |   
| -------- | -------- |
|Wallet|Nom du Wallet (Réf.ext) quid sera débité|  
|Porteur du wallet|Nom du propriétaire du Wallet|  
|Fonds disponibles |Le solde disponible sur le Wallet débiteur|  
|Statut du wallet|Statut actuel du wallet|  
|Iban|Iban correspondant au compte créditeur|  
|Montant|Montant à transférer en euro|

Une fois l'IBAN sélectionné et le montant saisi cliquez sur le bouton **Payer**

## Divers

Le wallet SC (principal) est alimenté automatiquement depuis le wallet temporaire.
