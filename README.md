# Room MVVM Demo

Application Android de démonstration de l'architecture **MVVM** avec **Room**, **LiveData**, **ViewModel** et **RecyclerView**.

---

## Architecture MVVM

```
┌─────────────────────────────────────────────────────────────┐
│                      MainActivity (Vue)                     │
│  - Capture les actions utilisateur                          │
│  - Observe les données via LiveData                         │
│  - Délègue la logique au ViewModel                          │
└──────────────────────┬──────────────────────────────────────┘
                       │ actions utilisateur
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                   NoteViewModel (ViewModel)                 │
│  - Conserve l'état de l'écran                               │
│  - Survit aux changements de configuration (rotation)       │
│  - Appelle le Repository pour les opérations                │
└──────────────────────┬──────────────────────────────────────┘
                       │ appels métier
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                   NoteRepository (Repository)               │
│  - Intermédiaire entre ViewModel et DAO                     │
│  - Exécute les opérations bloquantes sur un thread dédié    │
│  - Centralise l'accès aux données                           │
└──────────────────────┬──────────────────────────────────────┘
                       │ accès aux données
                       ▼
┌─────────────────────────────────────────────────────────────┐
│        NoteDao (DAO)            NoteDatabase                │
│  - Interface d'accès Room       - Point central SQLite      │
│  - Requêtes SQLite              - Pattern Singleton         │
│  - Retourne LiveData            - Migration destructive     │
└──────────────────────┬──────────────────────────────────────┘
                       │ persistance
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                        SQLite                               │
│                  notes_database.db                          │
│                    notes_table                              │
│  ┌──────┬──────────┬──────────────────────────────────┐     │
│  │  id  │  title   │          description             │     │
│  ├──────┼──────────┼──────────────────────────────────┤     │
│  │  1   │  Cours   │  Réviser le chapitre 5           │     │
│  │  2   │  Projet  │  Finaliser le rapport             │     │
│  └──────┴──────────┴──────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

**Flux descendant** : Actions utilisateur → Activity → ViewModel → Repository → DAO → SQLite

**Flux remontant** : SQLite → DAO (LiveData) → Repository → ViewModel → Activity (RecyclerView)

---

## Structure du projet

```
com.example.roommvvmdemo
│
├── data
│   ├── local
│   │   ├── Note.java                  # Entité Room (table notes_table)
│   │   ├── NoteDao.java               # Interface DAO (requêtes SQLite)
│   │   └── NoteDatabase.java          # Base Room (singleton)
│   └── NoteRepository.java            # Repository (couche intermédiaire)
│
├── ui
│   ├── MainActivity.java              # Activité principale (Vue)
│   └── NoteAdapter.java               # Adapter RecyclerView
│
└── viewmodel
    └── NoteViewModel.java             # ViewModel (logique de présentation)
```

---

## Rôle de chaque couche

### Entity (`Note.java`)
- Représente une table SQLite via l'annotation `@Entity`
- Chaque champ est une colonne : `id`, `title`, `description`
- `id` est auto-généré par Room

### DAO (`NoteDao.java`)
- Interface avec l'annotation `@Dao`
- Définit les opérations : `insert`, `delete`, `deleteAllNotes`, `getAllNotes`
- `getAllNotes()` retourne `LiveData<List<Note>>` pour l'observation automatique

### RoomDatabase (`NoteDatabase.java`)
- Classe abstraite qui étend `RoomDatabase`
- Point central de la base SQLite
- Implémente le pattern **Singleton** (thread-safe avec `synchronized`)

### Repository (`NoteRepository.java`)
- Intermédiaire entre le ViewModel et le DAO
- Exécute les opérations d'écriture sur un **thread secondaire** (via `ExecutorService`)
- Cache les détails d'implémentation de Room

### ViewModel (`NoteViewModel.java`)
- Étend `AndroidViewModel` pour accéder au `Application` context
- **Survit aux changements de configuration** (rotation, recréation de l'Activity)
- Expose les données à l'Activity

### LiveData
- Donnée **observable** qui respecte le cycle de vie
- Met à jour automatiquement l'interface lors des changements en base
- Évite les mises à jour inutiles quand l'écran n'est pas actif

### RecyclerView
- Affiche la liste des notes de façon performante
- Recycle les vues hors écran pour économiser la mémoire

---

## Fonctionnalités

- ➕ Ajout d'une note (titre + description)
- ❌ Suppression d'une note par **clic long**
- 🗑️ Suppression de toutes les notes
- 💾 **Persistance locale** via Room/SQLite
- 🔄 Mise à jour automatique de la liste via LiveData
- 📱 Survie aux **rotations d'écran** via ViewModel

---

## Dépendances

| Dépendance | Version | Rôle |
|---|---|---|
| Room Runtime | 2.8.4 | Moteur principal de Room |
| Room Compiler | 2.8.4 | Génération de code (annotation processor) |
| Room LiveData | 2.8.4 | Retour LiveData depuis le DAO |
| Lifecycle ViewModel | 2.9.3 | ViewModel et AndroidViewModel |
| Lifecycle LiveData | 2.9.3 | LiveData et observation |
| RecyclerView | 1.4.0 | Affichage performant des listes |
| CardView | 1.0.0 | Affichage des notes en cartes |

---

## Tests à réaliser

### Test 1 : Insertion simple
Ajouter trois notes → les trois notes s'affichent immédiatement dans la liste.

### Test 2 : Suppression
Clic long sur une note → la note disparaît de la liste.

### Test 3 : Persistance
Fermer complètement l'application puis la rouvrir → les notes sont toujours présentes.

### Test 4 : Rotation d'écran
Ajouter une note, puis tourner l'écran → la liste reste cohérente sans perte de données.

### Test 5 : Suppression globale
Cliquer sur "SUPPRIMER TOUTES LES NOTES" → la liste devient vide.

---

## Notes importantes

- Les opérations Room sont exécutées sur un **thread secondaire** via `ExecutorService` pour ne pas bloquer l'UI.
- Le ViewModel survit aux changements de configuration mais **ne remplace pas** la gestion du *process death* (utiliser Saved State Handle pour cela).
- `fallbackToDestructiveMigration()` est utilisé dans ce lab ; en production, préférer des **migrations explicites**.
- Le pattern Singleton pour la base de données évite les fuites mémoire et les ouvertures multiples.
