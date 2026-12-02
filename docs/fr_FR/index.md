# Plugin GCE IPX800 V5

Ce plugin permet de piloter un **IPX800 V5** de GCE Electronics et ses extensions depuis Jeedom : commande des sorties et remontée des états des entrées, des sorties et des valeurs analogiques.

# Prérequis

- Un IPX800 V5 joignable depuis Jeedom sur le réseau local
- Une clé API créée dans l'interface de l'IPX800 V5
- Jeedom V4, sous Debian 11 ou Debian 12 (plugin version 1.2.0 ou supérieure)

# Configuration du plugin

Après installation depuis le Market, activez le plugin.

- **Fréquence en secondes des interrogations** : intervalle entre deux interrogations de l'IPX800 V5 par le démon (1 seconde par défaut). Augmentez cette valeur pour alléger la charge sur l'IPX800 V5.

> **Important**
>
> Après une modification de la fréquence, relancez le démon pour qu'elle soit prise en compte.

La page de configuration affiche aussi l'état du démon, qui interroge régulièrement les IPX800 V5.

# Ajout d'un équipement

Les équipements sont accessibles depuis le menu **Plugins > Protocole domotique > GCE IPX800V5**. Cliquez sur **Ajouter**, puis renseignez :

- **Nom de l'équipement IPX800** : nom de l'équipement dans Jeedom
- **Objet parent** : objet auquel l'équipement est rattaché
- **Activer** : rend l'équipement actif
- **Visible** : affiche l'équipement sur le dashboard
- **Catégorie** : catégories de l'équipement
- **IP** : adresse IP de l'IPX800 V5. Si l'IPX800 V5 n'utilise pas le port 80, ajoutez le port à la suite (exemple : `192.168.1.1:3552`)
- **Clef API** : « API Key » créée dans l'interface de l'IPX800 V5

Créez un équipement par IPX800 V5.

# Création automatique des commandes

L'onglet **Equipement** propose quatre blocs de cases à cocher :

- **Commandes IPX par défaut** : relais, entrées digitales, entrées analogiques, collecteurs ouverts de l'IPX800 V5
- **Commandes IPX800 V4 par défaut** : IPX800 V4 reliées à l'IPX800 V5
- **Commandes Objets par défaut** : Ping Watchdog, Thermostat, Compteur
- **Commandes Extensions par défaut** : X-8R, X-8D, X-24D, X-4VR, X-4FP, X-Dimmer, X-PWM, X-THL, X-010V, X-200, X-400. Pour chaque extension, cochez l'instance puis les canaux voulus (ou **Canal All**).

À la sauvegarde de l'équipement, le plugin interroge l'IPX800 V5 et crée les commandes correspondantes, nommées comme dans l'IPX800 V5. Les commandes d'action sur les sorties sont créées en mode **Toggle**.

> **Note**
>
> La création automatique ne fonctionne que si l'IPX800 V5 répond, que l'IP et la clé API sont valides, et que l'élément existe sur l'IPX800 V5. Exemple : en cochant X4VR, X4VR 0 et le canal 1, les commandes ne seront créées que si l'extension X-4VR n°0 est déclarée sur l'IPX800 V5.

> **Important**
>
> Depuis la version 1.2.1, les commandes existantes ne sont plus modifiées lors d'une sauvegarde de l'équipement ou d'une mise à jour du plugin : vous pouvez les renommer et changer leur type d'action (Toggle, Set On, Set Off) sans risque de perdre vos réglages.

> **Important**
>
> Décocher une case supprime les commandes correspondantes. Les scénarios et virtuels qui les utilisent devront être repris.

# Commandes manuelles

Dans l'onglet **Commandes**, vous pouvez aussi créer vos commandes à la main.

## Info

- **IO** : état d'une entrée/sortie TOR, avec son **IO id**
- **Analog** : valeur d'une entrée analogique, avec son **Analog ID**

## Action

- **IO** : commande d'une sortie, avec son **IO id** et le type d'action :
  - **Toggle** : inverse l'état de la sortie
  - **Set On** : met la sortie à 1
  - **Set Off** : met la sortie à 0
- **Analog** : affecte une **Valeur** à une variable analogique, avec son **Analog id**

Les identifiants (`_id`) des IO et des variables analogiques sont ceux de l'API de l'IPX800 V5 (`/api/core/io` et `/api/core/ana`).

# Support

Pour toute question, rendez-vous sur le [forum GCE Electronics](https://forum.gce-electronics.com), catégorie Cartes Ethernet IPX800.
