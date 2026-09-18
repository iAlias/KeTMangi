# KeTMangi 🍝

**Un'app Flutter per la pianificazione dei pasti: prima pianifichi, poi fai la spesa in modo intelligente e riduci gli sprechi.**

[![Piattaforma](https://img.shields.io/badge/piattaforma-Flutter-02569B?logo=flutter)](https://flutter.dev/)
[![Linguaggio](https://img.shields.io/badge/linguaggio-Dart-0175C2?logo=dart)](https://dart.dev/)
[![Gestione stato](https://img.shields.io/badge/stato-Riverpod-1F2937)](https://riverpod.dev/)
[![Licenza](https://img.shields.io/badge/licenza-MIT-green)](LICENSE)

🇬🇧 [Read in English](README.md)

KeTMangi ribalta la solita routine della spesa. Invece di comprare cibo e poi
decidere cosa cucinare, pianifichi prima i pasti della settimana — l'app
costruisce automaticamente una lista della spesa ottimizzata e organizzata
per categorie, e ti aiuta a tenere traccia di cosa hai in dispensa per
ridurre gli sprechi.

## Funzionalità

- **🧙 Onboarding guidato** — configura preferenze alimentari, piatti abituali e preferenze giornaliere in un wizard a più passi
- **📅 Piano settimanale automatico** — generazione intelligente del piano pasti basata sulle tue preferenze
- **🛒 Lista della spesa** — aggregazione automatica degli ingredienti, organizzata per categoria del supermercato
- **🏠 Gestione dispensa** — traccia ingredienti e scadenze per ridurre gli sprechi
- **❌ Gestione imprevisti** — quando non cucini quanto pianificato, scegli cosa fare degli ingredienti già acquistati
- **📊 Dashboard** — metriche e statistiche su pasti completati e sprechi

## Tech stack

- **Flutter** 3.16+ / **Dart** 3.2+
- **Riverpod** (`flutter_riverpod`, `riverpod_annotation`, `riverpod_generator`) — gestione dello stato
- **GoRouter** — navigazione dichiarativa e bottom navigation
- **Hive** (`hive`, `hive_flutter`, `hive_generator`) — persistenza locale embedded
- **Dio** — client HTTP
- **Material Design 3** — componenti UI

> 📖 Per l'analisi completa Flutter vs React Native alla base delle scelte tecniche del progetto, vedi [TECH_DECISION.md](TECH_DECISION.md).

## Struttura del progetto

```
lib/
├── main.dart                    # App entry point
├── models/                      # Data models
│   ├── ingredient.dart          # Ingredient & RecipeIngredient
│   ├── recipe.dart              # Recipe & enums
│   ├── user_profile.dart        # UserProfile & preferences
│   ├── meal_plan.dart           # MealPlan & DayMeals
│   ├── shopping_list.dart       # ShoppingList & ShoppingItem
│   └── pantry_item.dart         # PantryItem & expiry tracking
├── services/                    # Business logic
│   ├── meal_plan_generator.dart # Weekly plan generation algorithm
│   ├── shopping_list_generator.dart # Shopping list aggregation
│   ├── pantry_service.dart      # Pantry management & flusso "Non cucino"
│   └── recipe_catalog.dart      # Predefined Italian recipes
├── providers/                   # Riverpod state management
│   └── app_providers.dart       # All app providers
├── router/                      # GoRouter configuration
│   └── app_router.dart          # Routes & bottom navigation
└── screens/                     # UI screens
    ├── onboarding/              # Multi-step setup wizard
    ├── meal_plan/               # Weekly plan view
    ├── shopping_list/           # Shopping list view
    ├── pantry/                  # Pantry management
    ├── dashboard/                # Home dashboard
    └── settings/                # App settings
```

## Per iniziare

1. **Prerequisiti**: Flutter SDK 3.16+ (Dart 3.2+)
2. **Installa le dipendenze**:
   ```bash
   flutter pub get
   ```
3. **Avvia l'app**:
   ```bash
   flutter run
   ```
4. **Esegui i test**:
   ```bash
   flutter test
   ```

Se modifichi un modello o un provider annotato per la generazione di codice
(`riverpod_generator`, `hive_generator`), rigenera i file generati con:

```bash
dart run build_runner build --delete-conflicting-outputs
```

## Catalogo ricette

L'app include 15+ ricette italiane predefinite organizzate per:
- **Difficoltà**: Veloce (<30 min), Medio (30-60 min), Elaborato (>60 min)
- **Tipo**: Primi, secondi, piatti unici
- **Restrizioni**: Vegetariano, vegano, senza glutine, ecc.

## Build web

La cartella `docs/` contiene una build web Flutter già compilata, usata per
pubblicare l'app tramite GitHub Pages. È output di build, non codice
sorgente — rigenerala con `flutter build web` e copia il contenuto di
`build/web/` in `docs/` per pubblicare una nuova versione.

## Test

I test unitari e widget si trovano in `test/`, e coprono i modelli dati
(`test/models/`), i servizi con la logica applicativa (`test/services/`) e il
widget radice (`test/widget_test.dart`).

```bash
flutter test
```

## Licenza

[MIT](LICENSE) © 2026 iAlias
