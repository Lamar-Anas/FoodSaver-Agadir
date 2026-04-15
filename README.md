# FoodSaver Agadir

Application Android anti-gaspillage alimentaire pour la ville d'Agadir.
Inspirée de Too Good To Go — développée avec Kotlin, Firebase et Material Design 3.

---

## Structure du projet

```
com.foodsaver.agadir/
├── ui/
│   ├── auth/           → AuthActivity (Login + Register)
│   ├── client/         → Home, Détail, QR Code, Historique, Profil
│   └── merchant/       → Dashboard, Réservations reçues
├── viewmodel/          → AuthViewModel, PanierViewModel, ViewModelFactory
├── repository/         → AuthRepository, PanierRepository
├── model/              → User, Commerce, Panier, Reservation
├── data/
│   ├── local/          → Room Database + DAOs
│   └── remote/         → FirestoreService
└── util/               → QRCodeGenerator, Extensions, Constants, FCM
```

---

## Étapes pour lancer le projet

### 1. Firebase — Configuration

1. Aller sur https://console.firebase.google.com
2. Créer un nouveau projet : **FoodSaver Agadir**
3. Ajouter une app Android avec le package `com.foodsaver.agadir`
4. Télécharger `google-services.json` → le placer dans `/app/`
5. Activer **Authentication** → Email/Password + Google
6. Activer **Firestore Database** → démarrer en mode test
7. Dans Authentication → Settings → copier le **Web Client ID**
8. Remplacer dans `strings.xml` : `REMPLACER_PAR_WEB_CLIENT_ID_FIREBASE`

### 2. Peupler Firestore (script automatique)

```bash
cd seed/
npm install firebase-admin
```

Télécharger la clé de service :
→ Firebase Console → Project Settings → Service Accounts → Generate new private key
→ Renommer le fichier en `serviceAccountKey.json` → placer dans `/seed/`

```bash
node firestore_seed.js
```

✅ 10 commerces + 10 paniers d'Agadir ajoutés en quelques secondes.

### 3. Android Studio

1. Ouvrir le projet dans Android Studio Hedgehog+
2. Attendre la synchronisation Gradle
3. Lancer sur émulateur **Pixel 6 API 33** (avec Google Play)
4. ou sur vrai appareil Android (USB debugging activé)

---

## Fonctionnalités implémentées

| Fonctionnalité | Client | Commerçant |
|---|---|---|
| Inscription / Connexion Firebase | ✅ | ✅ |
| Connexion Google | ✅ | ✅ |
| Liste des paniers disponibles | ✅ | — |
| Filtrage par catégorie | ✅ | — |
| Détail panier | ✅ | — |
| Réservation + choix paiement | ✅ | — |
| QR Code complet | ✅ | — |
| Historique réservations | ✅ | — |
| Annulation réservation | ✅ | — |
| Dashboard paniers | — | ✅ |
| Ajouter/Modifier/Supprimer panier | — | ✅ |
| Voir réservations reçues | — | ✅ |
| Sync Firestore ↔ Room (offline) | ✅ | ✅ |
| Multilingue FR + AR | ✅ | ✅ |

---

## Modes de paiement

- **Cash** : paiement en espèces à la récupération
- **CIH Bank** : carte bancaire ou CIH Pay mobile

---

## Technologies utilisées

- **Kotlin** — langage principal
- **Firebase Auth** — authentification
- **Firestore** — base de données cloud temps réel
- **Room** — cache offline local
- **Navigation Component** — navigation entre fragments
- **ViewModel + LiveData** — architecture MVVM
- **Material Design 3** — interface utilisateur
- **ZXing** — génération QR Code
- **Coroutines** — appels asynchrones
