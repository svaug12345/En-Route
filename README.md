# En Route !

Jeux d'ambiance où l'on se passe le téléphone, pour jouer en voiture en famille.
Appli Android, marque SV.

**Version actuelle :** 0.2.0 (voir [CHANGELOG.md](CHANGELOG.md)) · **État :** en construction. La gestion des joueurs
et la sélection avant une partie sont faites ; les jeux eux-mêmes (bruitages, espion, mots interdits) arrivent ensuite.
L'appli n'est pas encore publiée (ni Play Store, ni release GitHub).

## Technologies

- **Flutter** (Dart), pour Android (identifiant `com.svaug.en_route`, Android 7 minimum).
- Les cartes des jeux sont des fichiers JSON embarqués dans l'appli (`assets/data/`) ; les mêmes en CSV
  dans `assets/data/sheets/`, pour un Google Sheet.
- Les joueurs sont enregistrés sur le téléphone, rien ne part sur Internet.

## Installer et lancer

Il faut Flutter et Android Studio installés (`flutter doctor` doit être au vert), et un téléphone Android
branché ou un émulateur. À la racine du dépôt :

```bash
flutter pub get
flutter run
```

Pour lancer les tests :

```bash
flutter test
```

## Documents

- Cahier des charges et feuille de route : [CLAUDE.md](CLAUDE.md)
- Historique des versions : [CHANGELOG.md](CHANGELOG.md)
- Premiers pas (comment le projet a été démarré) : [DEMARRAGE.md](DEMARRAGE.md)

## Structure

| Dossier | Rôle |
|---|---|
| `lib/ecrans/` | écrans : accueil, joueurs, édition d'un joueur, à propos |
| `lib/jeux/` | catalogue des jeux |
| `lib/models/`, `lib/services/` | les joueurs et leur sauvegarde |
| `lib/theme/`, `lib/widgets/` | charte SV et éléments d'affichage communs |
| `assets/` | logos SV et cartes des jeux |
| `test/` | tests |
