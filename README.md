---
title: "Configuration de FreePBX et mise-à-jour des modules"
description: "Activation du serveur FreePBX et mise-à-jour des modules."
show_toc: true
---

## Introduction

Dans cette ressource tu vas gérer l'activation et la mise-à-jour du serveur et des modules associés.

## 🤓 Objectifs

- ✅ Faire l'activation du serveur
- ✅ Effectuer la mise-à-jour des modules et du serveur
- ✅ Savoir se repérer dans les menus

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Installation de FreePBX"](https://simplonco.github.io/infra-installation-de-freepbx/)

---

## Mise en œuvre

### ✔️ Prérequis

Tu as besoin de :

* Une VM avec FreePBX d'installé et une carte réseau en mode `bridge`.

Les expérimentations pratiques ont été testées sur une distribution FreePBX Distro 16 64 bits (2302-1) contenant FreePBX 16.0.40 installée dans une machine virtuelle VirtualBox 7 tournant sur un système hôte Ubuntu 22.04 LTS.  
Elles peuvent être reproduites avec d'autres versions de FreePBX, sur d'autres distributions Linux, et sur d'autres environnements, mais des différences peuvent alors apparaître.
{:.alert-info}

### ⚙️ Démarrage et première configuration

Par l'interface web, connecte-toi en root sur la VM avec le mot de passe associé (à mettre 2 fois).  
Indique également une adresse mail pour les notifications et clique sur <kbd>Setup System</kbd>.

Dans la fenêtre, clique sur `FreePBX Administration` et reconnecte-toi en root.

![](images/freepbx-icone-administration.png)

Clique sur <kbd>Skip</kbd> pour sauter l'activation du serveur et toutes les offres commerciales qui s'affichent.

![](images/freepbx-fenetre-activation.png)

Laisse les langages par défaut et clique sur <kbd>Submit</kbd>.

![](images/freepbx-fenetre-langages.png)

À la fenêtre d'activation du firewall, clique sur <kbd>Abort</kbd> :

![](images/freepbx-activation-firewall.png)

À la fenêtre de l'essai de **SIP Station** clique sur <kbd>Not Now</kbd> :

![](images/freepbx-essai-sip-station.png)

Tu arrives sur le tableau de bord, clique sur <kbd>Apply Config</kbd> (en `rouge`) pour valider tout ce que tu viens de faire.

![](images/freepbx-tableau-de-bord.png)

### 💻 Activation du serveur

Cette activation n'est pas obligatoire, mais elle permet d'avoir accès à l'ensemble des fonctionnalités du serveur.  
Va dans le menu `Admin` puis `System Admin`.

![](images/freepbx-menu-admin.png)

Un message indique que le système n'est pas activé.

![](images/freepbx-systeme-non-active.png)

Clique sur `Activation` puis <kbd>Activate</kbd>

Dans la fenêtre qui s'affiche, clique sur <kbd>Activate</kbd>

![](images/freepbx-fenetre-activation.png)

Entre une adresse email et attends quelques instants.

![](images/freepbx-fenetre-portail.png)

Dans la fenêtre qui s'affiche, renseigne les différentes informations, et :

* Pour `Which best describes you` mets `I use your products and services with my Business(s) and do not want to resell it`
* Pour `Do you agree to receive product and marketing emails from Sangoma ?` coche `No`
* Clique sur <kbd>Create</kbd>

![](images/freepbx-fenetre-renseignements.png)

Dans la fenêtre d'activation, clique sur <kbd>Activate</kbd> et attends que l'activation se fasse.

![](images/freepbx-activation-en-cours.png)

Dans les fenêtres qui s'affichent, clique sur <kbd>Skip</kbd>.

![](images/freepbx-fenetre-a-passer.png)

### 🗓️ Update des modules du serveur

La fenêtre de mise-à-jour des modules va s'afficher automatiquement.  
Clique sur <kbd>Update Now</kbd>.

![](images/freepbx-fenetre-modules.png)

Attends la mise-à-jour de tous les modules.

![](images/freepbx-mise-a-jour-modules.png)

Une fois que tout est terminé, clique sur <kbd>Apply config</kbd>.

Il peut y avoir des erreurs sur le serveur suite à la mise-à-jour des modules et dans ce cas, l'accès au serveur ne se fait pas.  
Les modules incriminés sont précisés et il faut les réinstaller et les activer.
{:.alert-warning}

Dans ce cas, sur le serveur en CLI, exécute les commandes suivantes :

```
fwconsole ma install <module>
fwconsole ma enable <module>
```

Par exemple pour les modules `userman`, `voicemail`, et `sysadmin` :

```
fwconsole ma install userman
fwconsole ma enable userman
fwconsole ma install voicemail
fwconsole ma enable voicemail
fwconsole ma install sysadmin
fwconsole ma enable sysadmin
```

Va sur le serveur en CLI et exécute la commande `yum update` pour faire la mise-à-jour du serveur.  
Réponds `y` lorsque cela sera demandé.

Redémarre le serveur.

### 🗓️ Update complémentaire des modules

Connecte-toi en root via la console web, et va dans le **Dashboard** pour voir s'il te manque des modules.  
Va dans le menu `Admin` puis `Modules Admin`, et dans l'onglet `Module Update`.

Dans la fenêtre qui s'affiche, dans la colonne `Status`, sélectionne ceux qui sont en `Disabled; Pending Upgrade...` et qui ont une licence **GPL**.  
Sélectionne alors le bouton <kbd>Upgrade to ...</kbd>.

![](images/freepbx-module-update.png)

Les modules commerciaux ne peuvent être achetés que sur un serveur activé.
{:.alert-info}

Quand tu as géré tous les modules, clique sur <kbd>Process</kbd>.

Dans la fenêtre qui apparaît, clique sur <kbd>Confirm</kbd>.

![](images/freepbx-confirmation-mise-a-jour-modules.png)

Quand tout est terminé, clique sur <kbd>Apply config</kbd>.

### 🔎 Quelques menus intéressants pour l'administration

Dans les chapitres précédents, tu as vu les menus suivants :

* `Admin` --> `System Admin` --> `Activation`
* `Admin` --> `Updates` --> `Module Update`

Il y en a beaucoup d'autres !

**Menu System Admin**  
Va dans `Admin` --> `System Admin` et regarde à droite de la fenêtre, tu as différentes informations sur le serveur.

![](images/freepbx-menu-system-admin.png)

Regarde plus particulièrement celles-ci :

* **Activation** : Tu peux agir sur cette activation
* **DNS** : Ici tu peux mettre les adresses IP des autres serveurs DNS de ton réseau
* **Network Settings** : Le paramétrage IP (DHCP, ...)
* **Hostname** : Le nom de ton serveur
* **Time Zone** : Pour le fuseau horaire

**Menu Administrateurs**  
Va dans `Admin` --> `Administrators` et tu pourras gérer d'autres comptes administrateurs que root.

**Menu UCP**  
Va dans `UCP` pour avoir le portail qui permet aux utilisateurs d'avoir un contrôle plus direct sur leurs extensions de téléphonie.

## ☝️ Résumé

Comme tout serveur qui vient d'être installé, FreePBX doit d'abord être mis-à-jour.  
Cela se fait par l'interface web mais également en CLI.  
Les modules de FreePBX avec des licences GPL peuvent être mis-à-jour gratuitement, ceux avec une licence commerciale doivent être achetés auprès de la société Sangoma.  
Des problèmes de modules peuvent apparaître après des mises-à-jour, la résolution se fait en CLI.

## 💪 Challenge

Effectue correctement les configurations de mise-à-jour du serveur et des modules.
