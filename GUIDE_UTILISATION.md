# Guide d'Utilisation de Bitcoin Core 🚀

Ce document explique comment compiler, configurer et utiliser votre propre nœud Bitcoin à partir de ce dépôt.

## 1. Compilation du Nœud

Pour transformer le code source en programmes utilisables, vous devez le compiler.

### Prérequis (Ubuntu/Debian)
```bash
sudo apt-get install build-essential cmake pkgconf python3 libevent-dev libboost-dev libsqlite3-dev
```

### Étapes de construction
1. **Préparer l'environnement de build :**
   ```bash
   cmake -B build
   ```
2. **Lancer la compilation :**
   ```bash
   cmake --build build -j $(nproc)
   ```
   *Note : Cela peut prendre du temps selon votre processeur.*

## 2. Les différents programmes

Une fois compilé, vous trouverez les exécutables dans le dossier `build/src/` :
- **`bitcoind`** : Le "démon" Bitcoin. C'est le cœur du nœud qui tourne en arrière-plan.
- **`bitcoin-cli`** : L'outil de ligne de commande pour envoyer des ordres à `bitcoind`.
- **`bitcoin-qt`** : (Optionnel) L'interface graphique.

## 3. Lancer votre Nœud

Pour démarrer la synchronisation du réseau :
```bash
./build/src/bitcoind
```
Par défaut, il va créer un dossier `.bitcoin` dans votre répertoire personnel (`$HOME`) et commencer à télécharger la blockchain (plus de 500 Go).

### Mode Élagage (Pruning)
Si vous n'avez pas assez d'espace disque, lancez-le avec l'option d'élagage (conserve seulement les derniers Go) :
```bash
./build/src/bitcoind -prune=550
```

## 4. Interagir avec le Nœud

Pendant que `bitcoind` tourne, ouvrez un autre terminal pour utiliser `bitcoin-cli`.

### Vérifier l'état de la synchronisation
```bash
./build/src/bitcoin-cli getblockchaininfo
```

### Voir les informations réseau
```bash
./build/src/bitcoin-cli getnetworkinfo
```

### Arrêter le nœud proprement
```bash
./build/src/bitcoin-cli stop
```

## 5. Configuration

Vous pouvez créer un fichier `bitcoin.conf` dans votre répertoire de données (par défaut `~/.bitcoin/`) pour automatiser vos réglages :

```ini
# Exemple de bitcoin.conf
server=1          # Autorise les commandes RPC (pour bitcoin-cli)
txindex=1         # (Optionnel) Indexe toutes les transactions
prune=2000        # Limite le stockage à 2Go
```

## 6. Utilisation du Portefeuille (Wallet)

Par défaut, le portefeuille peut être désactivé ou nécessiter une création manuelle :
```bash
./build/src/bitcoin-cli createwallet "mon_portefeuille"
./build/src/bitcoin-cli getnewaddress
```

---
*Attention : Ne partagez jamais vos clés privées ou votre fichier `wallet.dat`.*
