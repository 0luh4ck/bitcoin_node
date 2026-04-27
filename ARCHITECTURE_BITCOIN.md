# Architecture de Bitcoin Core 🏗️

Ce document explique le fonctionnement interne du logiciel Bitcoin Core et comment ses différents composants interagissent pour maintenir le réseau Bitcoin.

## 1. Vue d'ensemble

Bitcoin Core est un nœud complet (*Full Node*). Son rôle est de :
1. Se connecter à d'autres nœuds (Réseau P2P).
2. Recevoir et valider les nouvelles transactions.
3. Recevoir et valider les nouveaux blocs.
4. Maintenir une copie locale de la blockchain.
5. (Optionnel) Gérer un portefeuille de clés privées.

## 2. Composants Principaux

### A. Le Réseau P2P (`src/net.cpp`, `src/net_processing.cpp`)
C'est la couche de communication. Elle gère les connexions avec les autres nœuds, l'échange d'adresses IP et la transmission des données (blocs et transactions).

### B. Le Moteur de Validation (`src/validation.cpp`)
C'est le "cerveau" du nœud. Il vérifie que chaque bloc et chaque transaction respecte les règles du consensus (ex: pas de double dépense, signatures valides, récompense de minage correcte).

### C. Le Mempool (`src/txmempool.cpp`)
Le *Memory Pool* est une zone de stockage temporaire en RAM. Il contient les transactions valides qui ont été reçues mais qui ne sont pas encore incluses dans un bloc.

### D. La Base de Données (`src/dbwrapper.cpp`, `src/txdb.cpp`)
Bitcoin Core utilise **LevelDB** pour stocker :
- **Chainstate** : L'état actuel des UTXO (*Unspent Transaction Outputs*). C'est ce qui permet de savoir rapidement si quelqu'un a les fonds qu'il veut dépenser.
- **Block Index** : Un index pointant vers l'emplacement des blocs sur le disque.

### E. Le Stockage des Blocs (`src/flatfile.cpp`)
Les blocs eux-mêmes sont stockés dans des fichiers bruts nommés `blkNNNNN.dat` dans le dossier `blocks/`.

## 3. Flux d'une Transaction

1. **Réception** : Un nœud voisin envoie une transaction.
2. **Validation** : Le nœud vérifie la signature et les fonds.
3. **Mempool** : Si elle est valide, elle est ajoutée au Mempool.
4. **Relais** : La transaction est renvoyée aux autres voisins.
5. **Inclusion** : Un mineur finit par l'inclure dans un bloc.
6. **Confirmation** : Le nœud reçoit le nouveau bloc, valide tout le contenu, met à jour son *Chainstate* et supprime la transaction du Mempool.

## 4. Outils de l'Écosystème

- **`bitcoind`** : Le processus principal sans interface.
- **`bitcoin-cli`** : Utilise l'interface **RPC** (Remote Procedure Call) pour communiquer avec `bitcoind`.
- **`bitcoin-qt`** : Une interface graphique construite au-dessus du moteur de `bitcoind`.

## 5. Sécurité et Consensus

Le code est conçu pour être extrêmement robuste. Toute divergence par rapport aux règles de consensus entre les nœuds peut entraîner un "fork" (scission du réseau). C'est pourquoi chaque changement dans `src/validation.cpp` est examiné avec une attention particulière par la communauté mondiale.

---
*Pour aller plus loin, consultez les commentaires dans le code source de `src/init.cpp`, qui détaille le processus de démarrage du nœud.*
