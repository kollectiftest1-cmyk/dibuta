# 🔄 Guide de Réinitialisation Complète de la Base de Données

## Problème Résolu
L'erreur `no such column: creatorId` était causée par une base de données existante sans les nouvelles tables.

## Solution Implémentée

### 1. **Fermeture Avant Suppression**
La base de données doit être fermée avant d'être supprimée :

```javascript
// Fermer la base de données si elle est ouverte
if (db) {
  await db.closeAsync();
  db = null;
}

// Supprimer et recréer
await SQLite.deleteDatabaseAsync('dibuta_v2.db');
```

### 2. **Réinitialisation Automatique**
En cas d'erreur lors de l'initialisation, le système :
1. Ferme la DB ouverte
2. Supprime l'ancienne DB
3. Recrée une nouvelle DB avec toutes les tables

### 3. **Correction de l'Erreur `checkActiveEvents`**
La fonction était appelée avant d'être déclarée dans `useFocusEffect`. Elle a été déplacée avant son utilisation.

## Comment Réinitialiser Manuellement

### Option 1 : Via l'Application (Automatique)
L'application détecte automatiquement les erreurs et recrée la base de données.

### Option 2 : Suppression Manuelle (Recommandé)
```powershell
# 1. Arrêter l'application complètement
# 2. Effacer les caches
cd C:\Users\NZ\Desktop\Kollectif\Dibuta\mobile
Remove-Item -Recurse -Force .expo
Remove-Item -Recurse -Force node_modules\.cache

# 3. Sur Android (avec adb)
adb shell run-as host.exp.exponent rm -rf /data/data/host.exp.exponent/databases/

# 4. Redémarrer l'app
npx expo start --clear
```

### Option 3 : Réinstallation App (Le plus sûr)
Sur votre téléphone/émulateur :
1. Désinstaller l'app Expo Go ou l'app de développement
2. Réinstaller
3. Relancer avec `npx expo start --clear`

## Tables Créées Automatiquement

Lors de la réinitialisation, toutes ces tables sont créées :

### Tables Existantes (V1)
- `users`
- `members`
- `relationships`
- `relationship_requests`
- `relationship_suggestions`
- `messages`

### Tables Nouvelles (V2 - Événements & Généalogie)
- `family_events` - Événements familiaux
- `event_participants` - Participants aux événements
- `event_invitations` - Invitations avec liens
- `genealogy_trees` - Arbres généalogiques
- `genealogy_members` - Membres de l'arbre
- `genealogy_relationships` - Relations généalogiques
- `genealogy_generations` - Générations

### Tables Albums & Documents
- `photo_albums` - Albums photo
- `photos` - Photos dans albums
- `document_folders` - Dossiers de documents
- `documents` - Documents

## Logs à Surveiller

### Succès ✅
```
🔄 Tentative de recréation complète de la base de données...
🗑️ Ancienne base de données supprimée
✅ Base de données recréée avec succès
✅ Table créée: family_events
✅ Table créée: event_participants
...
```

### Erreur ❌
```
❌ Impossible de recréer la base de données: [Error: ...]
```

## Vérification Post-Réinitialisation

1. **Ouvrir l'app** - Pas d'erreur `creatorId`
2. **Créer un événement** - Doit fonctionner
3. **Créer un album** - Doit fonctionner
4. **Vérifier HomeScreen** - Badge d'événement actif si applicable

## Données Conservées vs Perdues

### ⚠️ Données PERDUES (Base de données SQLite locale)
- Événements créés
- Albums photo
- Documents
- Généalogie
- Messages (si stockés localement)

### ✅ Données CONSERVÉES (Redux/Mémoire)
- Session utilisateur actuel
- Membres chargés en mémoire

**Note:** C'est pourquoi la synchronisation en ligne est importante - elle permettra de sauvegarder ces données dans le cloud.

## Prévention Future

### Architecture pour Synchronisation
Le système est déjà prêt pour la synchronisation cloud :
- UUIDs uniques pour tous les enregistrements
- Timestamps pour résolution de conflits
- Structure normalisée

### Suggestions
1. **Backup réguliers** via synchronisation cloud
2. **Migration versionnée** pour updates futures
3. **Tests sur base de données vide** avant déploiement

---

**Date:** 2024
**Système:** DIBUTA V2 - React Native + SQLite
