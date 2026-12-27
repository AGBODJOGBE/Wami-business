# WAMI Business

Application des établissements et organisateurs partenaires de WAMI : restaurants, lieux de loisirs,
hôtels, chambres, propriétaires, compagnies de bus, organisateurs d'événements.

| Dépôt | Rôle |
|---|---|
| **Wami-business** (ici) | Cette application |
| [Wami-core](https://github.com/AGBODJOGBE/Wami-core) | Socle partagé : design system, couche iOS / Android, réseau, erreurs |
| [wami-partner](https://github.com/AGBODJOGBE/wami-partner) | WAMI Pro (chauffeurs et livreurs) |

> ⚠️ **Code non compilé.** Il a été écrit sans SDK Flutter ; seules la syntaxe et la résolution
> des imports ont été vérifiées. Commencez par `flutter analyze` et corrigez ce qu'il signale.

## Fonctionnalités

Onglets **Tableau · Activité · Offre · Finances · Compte**. Un compte peut gérer plusieurs
établissements (restaurant, hôtel, chambres, maisons et appartements, compagnie de bus) ;
« Activité » et « Offre » changent selon le métier de l'établissement courant.

La version v2 (design orange, loisirs, organisateurs, scan, rôles) est sur la branche `v2`.

## Démarrer

Prérequis : Flutter ≥ 3.27 (Dart ≥ 3.6).

Les dossiers `android/` et `ios/` ne sont pas inclus : générez-les avec
`flutter create --org bj.wami --project-name wami_business --platforms android,ios .`
(l'identifiant `bj.wami` est **à valider**).

```bash
flutter pub get
flutter analyze
flutter test
flutter run          # faux backend : démo complète sans serveur
```

### Parcours de démo (faux backend)

| Code SMS | Autres codes |
|---|---|
| `1234` | check-in hôtel : `482193` · billet de bus : `300512` |

Les pièces envoyées sont validées 3 s plus tard. Le compte de démo gère plusieurs établissements :
touchez le nom en haut du Tableau pour changer. Noms, chiffres et numéros sont fictifs.

## Le socle Wami-core

Business importe le socle à une version figée (`ref: core-v0.2.0` dans `pubspec.yaml`).
Une modification du socle ne change rien ici tant que ce `ref` n'est pas mis à jour.

**Monter de version** : mettre le nouveau tag dans `ref`, puis `flutter pub upgrade wami_core`,
`flutter analyze`, `flutter test`, et committer `pubspec.yaml` et `pubspec.lock`.

**Travailler sur le socle en même temps** : cloner Wami-core à côté de ce dépôt, puis créer ici un fichier
`pubspec_overrides.yaml` (ignoré par git) :

```yaml
dependency_overrides:
  wami_core:
    path: ../Wami-core
```

Le socle n'accepte aucun plugin natif : tout plugin (caméra, scan, photos…) se déclare ici, dans
le `pubspec.yaml` de Business, avec ses permissions.

## Architecture

```
lib/
├── main.dart                 lecture de la config, injection, runApp
├── app.dart                  blocs globaux + MaterialApp.router
├── app/                      racine de composition (seule couche qui connaît toutes les features)
│   ├── di/injection.dart     get_it : sources → repositories → cas d'usage → cubits
│   ├── router/               go_router : redirections de session, onglets, pages plein écran
│   └── session/              SessionCubit : déconnecté / inscription / actif
├── shared/                   routes, accent, rôles, petits utilitaires
└── features/<feature>/
    ├── domain/               entités, contrat du repository, cas d'usage (règles métier)
    ├── data/                 sources Api + Fake, implémentation du repository
    └── presentation/         cubits, pages, widgets
```

- Une feature n'importe jamais une autre feature ni la couche `app/`.
- Les erreurs deviennent des `Result<T>` (`Ok` / `Err(Failure)`) dans le repository ; l'UI affiche `failure.message`.
- Chaque source existe en `…ApiDataSource` (HTTP, endpoints **à valider**) et `…FakeDataSource` (démo).

## Permissions et stores

Business ne demande que la caméra (scan, photos), les photos et les notifications.
**Aucune localisation.** Avant chaque publication : relire le manifeste Android fusionné
(Android Studio › *Merged Manifest*) et l'`Info.plist`, et remplir la fiche « Sécurité des données »
(Google) et les « Détails de confidentialité » (Apple) d'après ces seules permissions.

## Versions

Chaque publication sur les stores porte un tag `vX.Y.Z` correspondant à `version` dans `pubspec.yaml`.

## À valider

- Endpoints des sources `…ApiDataSource` (chemins, champs JSON) : Business est encore sur son faux backend.
- Commission 12 %, versement hebdomadaire, 3 min pour accepter une commande, préparation 5–90 min,
  embarquement 45 min avant le départ, prix plancher chambre 2 000 F.
- Pièces exigées à l'inscription selon le métier (RCCM, IFU…) et délai de vérification.
- Identifiant de store et nom de l'app.
