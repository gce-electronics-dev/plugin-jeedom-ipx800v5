# Changelog IPX 800 V5

>**IMPORTANT**
>
>Pour rappel s'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte

# Version 1.2.1 – décembre 2026

- Les commandes existantes ne sont plus modifiées lors d'une mise à jour du plugin ou de la sauvegarde d'un équipement : le nom, le type et le type d'action (Toggle, Set On, Set Off) que vous avez personnalisés sont conservés
- Seules les nouvelles commandes reçoivent le nom défini dans l'IPX800 V5 et le type d'action Toggle par défaut

# Version 1.2.0 – 19/09/2025

- Compatibilité Debian 12 / PHP 8 : correction de l'arrêt du démon (erreur « Non-static method GCE_IPX800V5::get() cannot be called statically »)
- Suppression d'un en-tête HTTP invalide dans les commandes envoyées à l'IPX800 V5

# 27/12/2023

- Correction du lancement du démon et du rafraîchissement manuel d'un équipement

# 26/01/2023

- Optimisation du rafraîchissement des valeurs
- Choix du type d'action sur les entrées/sorties : Toggle, Set On, Set Off

# 19/04/2022

- Correction de la remontée des valeurs analogiques

# 22/12/2021

- Prise en charge des IPX800 V4 reliées à l'IPX800 V5

# 17/12/2021

- Ajout des commandes On/Off sur les entrées/sorties
- Ajout de l'état On/Off du X-Dimmer
- Distinction entre commandes d'état et commandes d'action

# 26/11/2021

- Première version
