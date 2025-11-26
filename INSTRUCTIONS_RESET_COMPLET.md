# 🔥 RESET COMPLET DE LA BASE DE DONNÉES - INSTRUCTIONS

## ⚠️ PROBLÈME IDENTIFIÉ

Vous aviez **DEUX bases de données** qui tournaient en parallèle :
- `dibuta.db` (ancienne) avec les tables de `init.js`
- `dibuta_v2.db` (nouvelle) avec les tables de `schema-v2.js`

## ✅ SOLUTION APPLIQUÉE

**UNIFICATION COMPLÈTE** - Une seule base de données : `dibuta.db`

### Changements effectués :

1. ✅ **App.js** - N'initialise plus qu'UNE SEULE DB
2. ✅ **schema-v2.js** - Renommé les fonctions principales
   - `initDatabase()` au lieu de `initDatabaseV2()`
   - `getDatabase()` au lieu de `getDatabaseV2()`
   - Base de données : `dibuta.db` (plus `dibuta_v2.db`)
3. ✅ **operations.js** - Utilise maintenant `schema-v2.js`
4. ✅ **init.js** - DÉSACTIVÉ (renommé en `.DEPRECATED`)
5. ✅ **Migrations unifiées** - Toutes les tables dans une seule DB

## 🚨 ACTIONS REQUISES MAINTENANT

### Sur votre téléphone/émulateur (OBLIGATOIRE)

**VOUS DEVEZ DÉSINSTALLER COMPLÈTEMENT L'APPLICATION**

#### Android (Émulateur ou Physique)
```
1. Ouvrir les paramètres de l'appareil
2. Applications → DIBUTA (ou Expo Go)
3. Stockage → Effacer les données
4. Désinstaller l'application
```

#### iOS (Simulateur)
```
1. Longue pression sur l'icône DIBUTA
2. Supprimer l'app
3. Vider la corbeille du simulateur
```

### Sur votre ordinateur

```powershell
cd C:\Users\NZ\Desktop\Kollectif\Dibuta\mobile

# 1. Arrêter tous les processus
Stop-Process -Name "node" -Force -ErrorAction SilentlyContinue

# 2. Effacer TOUS les caches
Remove-Item -Recurse -Force .expo
Remove-Item -Recurse -Force node_modules\.cache

# 3. Attendre 3 secondes
Start-Sleep -Seconds 3

# 4. Redémarrer proprement
npx expo start --clear
```

## 📊 CE QUI VA SE PASSER

Quand vous relancerez l'app, vous verrez ces logs (DANS CET ORDRE) :

```
✅ LOGS CORRECTS À VOIR:
📂 Ouverture de la base de données unique...
🔄 Vérification des migrations...
📊 Version DB: 0 → Cible: 2
🔨 Migration V1: Tables de base unifiées
✅ Migration V1 terminée
🔨 Migration V2: Événements, Généalogie, Albums, Documents
✅ Migration V2 terminée
✅ Migrations terminées (v2)
✅ Base de données prête!
✅ Base de données initialisée avec succès
```

```
❌ ERREURS À NE PLUS VOIR:
- "no such column: creatorId"
- "no such column: receiverId"
- "no such column: eventDate"
- "no such column: isActive"
- "Base de données V1 initialisée"
- "Base de données V2 initialisée"
```

## 🏗️ NOUVELLE ARCHITECTURE

### UNE SEULE BASE DE DONNÉES: `dibuta.db`

```
📂 dibuta.db (BASE UNIQUE)
├── 📋 MIGRATION V1 (Tables de base)
│   ├── users (utilisateurs inscrits)
│   ├── members (membres famille - UNIFIÉE avec init.js)
│   ├── relationships (relations familiales)
│   ├── medical_records (dossiers médicaux)
│   ├── official_documents (documents officiels)
│   ├── compatibility_checks (vérifications)
│   ├── relationship_requests (demandes connexion)
│   ├── relationship_suggestions (suggestions IA)
│   ├── messages (messagerie)
│   ├── user_settings (paramètres)
│   └── sync_history (synchronisation future)
│
└── 📋 MIGRATION V2 (Fonctionnalités avancées)
    ├── family_events (événements familiaux)
    ├── event_participants (participants événements)
    ├── event_invitations (invitations avec liens)
    ├── genealogy_trees (arbres généalogiques)
    ├── genealogy_members (membres arbres)
    ├── genealogy_relationships (relations généalogiques)
    ├── genealogy_generations (numéros génération)
    ├── photo_albums (albums photo)
    ├── photos (photos)
    ├── document_folders (dossiers documents)
    └── documents (fichiers documents)
```

### Compatibilité Assurée

```javascript
// Ces deux syntaxes fonctionnent (alias créés)
import { initDatabase } from './database/schema-v2';  // ✅ NOUVEAU
import { initDatabaseV2 } from './database/schema-v2'; // ✅ COMPATIBLE

import { getDatabase } from './database/schema-v2';   // ✅ NOUVEAU
import { getDatabaseV2 } from './database/schema-v2';  // ✅ COMPATIBLE
```

## 🔍 VÉRIFICATION POST-INSTALLATION

### Test 1: Vérifier la version DB
```javascript
// Dans votre code (temporairement)
import { getDatabase } from './database/schema-v2';

const db = getDatabase();
const result = await db.getFirstAsync('PRAGMA user_version');
console.log('Version DB:', result.user_version); // Doit afficher: 2
```

### Test 2: Compter les tables
```javascript
const tables = await db.getAllAsync(
  "SELECT name FROM sqlite_master WHERE type='table' ORDER BY name"
);
console.log('Nombre de tables:', tables.length); // Doit afficher: ~21 tables
console.log('Tables:', tables.map(t => t.name));
```

### Test 3: Vérifier qu'il n'y a qu'UNE seule DB
```javascript
// Vérifier dans FileSystem
import * as FileSystem from 'expo-file-system';
const dbFiles = await FileSystem.readDirectoryAsync(
  FileSystem.documentDirectory + 'SQLite/'
);
console.log('Fichiers DB:', dbFiles);
// Doit afficher UNIQUEMENT: ['dibuta.db', 'dibuta.db-shm', 'dibuta.db-wal']
// PAS de 'dibuta_v2.db' !
```

## 📝 CHECKLIST FINALE

Cochez au fur et à mesure :

- [ ] ✅ Caches effacés sur ordinateur (.expo, node_modules/.cache)
- [ ] ✅ Application DÉSINSTALLÉE du téléphone/émulateur
- [ ] ✅ Processus node arrêtés (Stop-Process)
- [ ] ✅ App relancée avec `npx expo start --clear`
- [ ] ✅ App réinstallée sur appareil
- [ ] ✅ Logs montrent "Migration V1 terminée"
- [ ] ✅ Logs montrent "Migration V2 terminée"
- [ ] ✅ Logs montrent "Base de données prête!"
- [ ] ✅ Aucune erreur "no such column"
- [ ] ✅ Aucun log "Base de données V1" ou "V2"
- [ ] ✅ Un seul log "Base de données initialisée avec succès"

## 🎯 RÉSULTAT ATTENDU

```
📂 dibuta.db (UNIQUE)
├── Version: 2
├── Tables: 21
├── Mode: WAL
├── Foreign Keys: ON
└── Status: ✅ PRÊT
```

## ⚠️ SI VOUS VOYEZ ENCORE DES ERREURS

### Erreur: "no such column: XXX"

**Cause:** Ancienne DB toujours présente

**Solution:**
```powershell
# Option 1: Reset depuis l'app (ajouter temporairement)
import { resetDatabase } from './database/schema-v2';
// Dans un bouton: onPress={resetDatabase}

# Option 2: Suppression manuelle
# Sur émulateur iOS:
find ~/Library/Developer/CoreSimulator -name "dibuta.db*" -delete

# Sur appareil: DÉSINSTALLER l'app complètement
```

### Erreur: "Database V1" ou "V2" dans les logs

**Cause:** Code non rechargé

**Solution:**
```powershell
# Forcer rechargement complet
Stop-Process -Name "node" -Force
Remove-Item -Recurse -Force .expo
npx expo start --clear
```

## 🚀 PROCHAINES ÉTAPES

Une fois que tout fonctionne :

1. ✅ **Tester création événement**
2. ✅ **Tester badge événement actif**
3. ✅ **Tester caméra événement**
4. ✅ **Tester albums photo**
5. ✅ **Tester toutes les fonctionnalités**

## 📞 DEBUG AVANCÉ

Si problème persiste, ajouter ce code temporairement dans App.js :

```javascript
useEffect(() => {
  async function debugDB() {
    const db = getDatabase();

    // Afficher version
    const version = await db.getFirstAsync('PRAGMA user_version');
    console.log('🔍 DB Version:', version.user_version);

    // Lister toutes les tables
    const tables = await db.getAllAsync(
      "SELECT name FROM sqlite_master WHERE type='table'"
    );
    console.log('🔍 Tables:', tables.map(t => t.name).join(', '));

    // Vérifier table members
    const membersInfo = await db.getFirstAsync(
      "PRAGMA table_info(members)"
    );
    console.log('🔍 Structure members:', membersInfo);
  }

  debugDB();
}, []);
```

---

**Date:** Janvier 2025
**Version:** UNIFIÉE 2.0
**Status:** 🔴 DÉSINSTALLATION REQUISE
**Prochaine étape:** TESTER APRÈS RÉINSTALLATION
