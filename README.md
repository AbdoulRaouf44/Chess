# Chess

Un moteur d'échecs UCI moderne en C# avec recherche alpha-beta, tables de transposition et livre d'ouverture intégré.

## 📋 Description

Chess est un moteur d'échecs performant implémentant le protocole UCI (Universal Chess Interface). Le moteur utilise des algorithmes avancés de recherche et d'évaluation pour analyser les positions et choisir les meilleurs coups.

### Caractéristiques principales

- **Recherche Alpha-Beta** : Algorithme de recherche optimisé avec élagage
- **Tables de transposition** : Cache intelligent des positions déjà évaluées (64 MB)
- **Livre d'ouverture** : Base de données intégrée des ouvertures classiques
- **Évaluation avancée** :
  - Valeurs matérielles des pièces
  - Tables de pièce-case (Piece-Square Tables)
  - Évaluation de la structure de pions (pions passés, isolés)
  - Bouclier de pions pour la sécurité du roi
  - Détection de fin de partie
- **Bitboards** : Représentation efficace de l'échiquier avec Magic Bitboards
- **Ordonnancement des coups** : Optimisation de l'exploration avec MVV-LVA
- **Détection de répétitions** : Table de répétition pour éviter les boucles
- **Support UCI complet** : Compatible avec les interfaces d'échecs standard

### Performance

- ~2600 ELO sur Lichess
- Recherche itérative avec approfondissement
- Gestion du temps automatique selon le temps restant

## 🚀 Installation

### Prérequis

- [.NET 6.0 SDK](https://dotnet.microsoft.com/download/dotnet/6.0) ou supérieur
- Un système d'exploitation compatible : Windows, Linux ou macOS

### Compilation

```bash
# Cloner le repository
git clone <url-du-repo>
cd Chess

# Compiler en mode Release
dotnet build Chess.sln --configuration Release

# Ou compiler et exécuter
dotnet run --project Chess/Chess.csproj --configuration Release
```

L'exécutable sera généré dans `Chess/bin/Release/net6.0/`

## 💻 Utilisation

### Mode UCI (Interface de commande)

Le moteur fonctionne via le protocole UCI standard. Vous pouvez l'utiliser avec n'importe quelle interface graphique compatible UCI (Arena, ChessBase, etc.)

```bash
# Lancer le moteur
dotnet run --project Chess/Chess.csproj

# Ou exécuter directement
./Chess/bin/Release/net6.0/Chess.exe
```

### Commandes UCI principales

```text
uci              - Initialiser le mode UCI
isready          - Vérifier si le moteur est prêt
ucinewgame       - Démarrer une nouvelle partie
position startpos moves e2e4 e7e5  - Définir une position
go               - Lancer la recherche
stop             - Arrêter la recherche
quit             - Quitter le programme
```

### Exemple de session

```text
> uci
uciok
> isready
readyok
> position startpos moves e2e4
> go movetime 3000
bestmove e7e5
> quit
```

## 🏗️ Architecture du projet

```text
Chess/
├── src/
│   ├── Program.cs              # Point d'entrée
│   ├── Bot.cs                  # Logique principale du bot
│   ├── EngineUCI.cs           # Interface UCI
│   └── Core/
│       ├── Board/
│       │   ├── Board.cs       # Représentation de l'échiquier
│       │   ├── Move.cs        # Gestion des coups
│       │   ├── Piece.cs       # Définition des pièces
│       │   ├── Zobrist.cs     # Hachage de positions
│       │   └── ...
│       ├── Search/
│       │   ├── Searcher.cs    # Algorithme de recherche alpha-beta
│       │   ├── TranspositionTable.cs  # Cache des positions
│       │   ├── MoveOrdering.cs        # Ordonnancement des coups
│       │   └── RepetitionTable.cs     # Détection de répétitions
│       ├── Evaluation/
│       │   ├── Evaluation.cs          # Fonction d'évaluation
│       │   └── PieceSquareTable.cs    # Tables pièce-case
│       ├── Move Generation/
│       │   ├── MoveGenerator.cs       # Génération de coups légaux
│       │   └── Magics/                # Magic Bitboards
│       ├── Opening Book/
│       │   └── OpeningBook.cs         # Livre d'ouverture
│       └── Helpers/
│           ├── FenUtility.cs          # Parsing FEN
│           ├── BoardHelper.cs         # Utilitaires échiquier
│           └── ...
├── Properties/
│   └── Resources.resx          # Ressources (livre d'ouverture)
└── resources/
    └── Book.txt                # Base de données d'ouvertures
```

## 🔧 Configuration

Le moteur peut être configuré via les constantes dans `Bot.cs` :

```csharp
const bool useOpeningBook = true;     // Activer/désactiver le livre d'ouverture
const int maxBookPly = 16;            // Profondeur max dans le livre
const bool useMaxThinkTime = false;   // Limiter le temps de réflexion
const int maxThinkTimeMs = 2500;      // Temps max par coup (ms)
```

## 🎯 Algorithmes implémentés

- **Alpha-Beta Pruning** : Optimisation de minimax
- **Iterative Deepening** : Recherche progressive en profondeur
- **Quiescence Search** : Recherche des positions calmes
- **Null Move Pruning** : Élagage avec coup nul
- **Transposition Tables** : Mémorisation avec remplacement Zobrist
- **Move Ordering** : MVV-LVA (Most Valuable Victim - Least Valuable Attacker)
- **Magic Bitboards** : Génération rapide de coups

## 📊 Évaluation

### Valeurs des pièces

- Pion : 100
- Cavalier : 300
- Fou : 320
- Tour : 500
- Dame : 900
- Roi : Infini

### Facteurs d'évaluation

- Position des pièces (Piece-Square Tables)
- Structure de pions (passés, doublés, isolés)
- Sécurité du roi
- Mobilité des pièces
- Contrôle du centre
- Phase de jeu (ouverture/milieu/finale)

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à :

1. Fork le projet
2. Créer une branche pour votre fonctionnalité
3. Commiter vos changements
4. Pousser vers la branche
5. Ouvrir une Pull Request

## 📝 License

Ce projet est basé sur le travail de Sebastian Lague (Coding Adventure).

## 🔗 Ressources

- [UCI Protocol Specification](http://wbec-ridderkerk.nl/html/UCIProtocol.html)
- [Chess Programming Wiki](https://www.chessprogramming.org/)
- [Stockfish Chess Engine](https://stockfishchess.org/)

## 📧 Contact

Pour toute question ou suggestion, n'hésitez pas à ouvrir une issue.

---

**Note** : Ce moteur est une implémentation UCI sans interface graphique. Pour jouer contre le moteur, utilisez une interface compatible UCI comme Arena, ChessBase, ou Lichess Bot.
