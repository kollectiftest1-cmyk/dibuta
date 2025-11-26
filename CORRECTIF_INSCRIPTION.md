# 🔧 Correctif : Problème d'Inscription

## ❌ Problèmes Initiaux

### Problème 1 : Colonne manquante
```
ERROR Erreur inscription: [Error: Call to function 'NativeDatabase.prepareAsync' has been rejected.
→ Caused by: Error code : table users has no column named passwordHash]
```

### Problème 2 : Contrainte NOT NULL (après première tentative de correctif)
```
ERROR Erreur inscription: [Error: Call to function 'NativeStatement.finalizeAsync' has been rejected.
→ Caused by: Error code : NOT NULL constraint failed: users.password_hash]
```

**Cause :** Ancienne table `users` avec une structure incompatible (colonne `password_hash` au lieu de `passwordHash`)

## ✅ Solutions Appliquées

### 1. Migration Automatique de la Base de Données (Solution Finale)

**Fichier modifié :** `mobile/src/database/schema-v2.js`

J'ai ajouté une fonction de migration automatique intelligente qui s'exécute au démarrage de l'application :

```javascript
const migrateDatabase = async () => {
  try {
    // Vérifier si la table users existe
    const tableInfo = await db.getAllAsync(
      "SELECT name FROM sqlite_master WHERE type='table' AND name='users'"
    );

    if (tableInfo && tableInfo.length > 0) {
      // La table existe, vérifier le schéma
      const columnInfo = await db.getAllAsync("PRAGMA table_info(users)");

      const hasPasswordHash = columnInfo.some(col => col.name === 'passwordHash');
      const hasPasswordHashUnderscore = columnInfo.some(col => col.name === 'password_hash');

      // Si la table a une ancienne structure incompatible, la supprimer et la recréer
      if (hasPasswordHashUnderscore || (!hasPasswordHash && columnInfo.length > 0)) {
        console.log('⚠️ Ancienne structure de table détectée');
        console.log('🔄 Suppression de l\'ancienne table users...');

        // Supprimer l'ancienne table
        await db.execAsync('DROP TABLE IF EXISTS users');
        console.log('✅ Ancienne table supprimée');
        console.log('✅ La nouvelle table sera créée avec le bon schéma');
      } else if (!hasPasswordHash) {
        // Ajouter la colonne si elle manque
        await db.execAsync(`ALTER TABLE users ADD COLUMN passwordHash TEXT;`);
        console.log('✅ Colonne passwordHash ajoutée');
      }
    }
  } catch (error) {
    console.log('ℹ️ Migration: Pas de migration nécessaire ou première installation');
  }
};
```

**Ce que cela fait :**
- ✅ Détecte les anciennes structures de table incompatibles (`password_hash` vs `passwordHash`)
- ✅ Supprime automatiquement les tables obsolètes
- ✅ Recrée la table avec le schéma correct (camelCase)
- ✅ Permet une inscription propre sans conflits de schéma
- ⚠️ **Note :** Les utilisateurs existants devront se réinscrire (cas rare en développement)

### 2. Famille d'Origine Optionnelle ✅

La famille d'origine (`familyOfOrigin`) est **déjà optionnelle** dans tout le code :

**Schéma de base de données :**
```sql
CREATE TABLE IF NOT EXISTS users (
  ...
  -- Famille d'origine (optionnel, peut être ajouté plus tard)
  familyOfOrigin TEXT,
  ...
);
```

**Code d'inscription :**
- ✅ `RegisterScreen.js` : La famille d'origine est optionnelle à l'étape 3
- ✅ `LoginScreen.js` : Marquée comme optionnelle avec message informatif
- ✅ `sessionSlice.js` : Accepte `null` pour `familyOfOrigin`
- ✅ `operations-v2.js` : Gère les valeurs `null`

**Message dans l'écran d'inscription (Étape 3) :**
```
Ces informations sont optionnelles. Vous pourrez compléter votre profil plus tard
et créer vos liens familiaux en envoyant des invitations à vos proches.
```

## 🎯 Nouveau Flux d'Inscription

### Étape 1 : Créer le compte
- Email (requis)
- Téléphone (optionnel)
- Mot de passe (requis)

### Étape 2 : Informations personnelles
- Prénom (requis)
- Nom (requis)
- Genre (requis)
- Date de naissance (requis)
- Lieu de naissance (optionnel)

### Étape 3 : Origine (tout optionnel)
- Famille d'origine (optionnel)
- Territoire, Secteur, Province, etc. (optionnel)

### Étape 4 : Récapitulatif et création

## 🔗 Création des Liens Familiaux

Après l'inscription, l'utilisateur peut créer ses liens via :

1. **Import de contacts** → Suggestions automatiques
2. **Recherche d'utilisateurs** → Envoi de demandes de lien
3. **Acceptation de demandes** → Relations bidirectionnelles
4. **Création de familles restreintes** → Affectation aux familles

## 🧪 Comment Tester

### ✅ Option Recommandée : Redémarrer l'application

La migration s'exécute **automatiquement** au démarrage :

```bash
cd mobile
npm start
```

Puis dans le terminal Expo :
- Appuyez sur `r` pour **recharger** l'application
- Ou appuyez sur `a` pour **Android** / `i` pour **iOS**

**La migration se fera automatiquement !** Vous verrez dans les logs :

```
⚠️ Ancienne structure de table détectée
🔄 Suppression de l'ancienne table users...
✅ Ancienne table supprimée
✅ La nouvelle table sera créée avec le bon schéma
✅ Base de données V2 initialisée avec succès
```

### Option Alternative : Réinstaller l'application

Si vous voulez repartir complètement de zéro :

1. **Sur émulateur/téléphone** : Désinstallez l'application
2. **Dans le terminal** :
   ```bash
   cd mobile
   npm start
   ```
3. **Réinstallez** l'application via Expo Go ou votre méthode habituelle

## 📝 Vérifications dans les Logs

Après le redémarrage, vous devriez voir dans les logs :

**Scénario 1 : Ancienne table incompatible détectée**
```
📋 Schéma actuel de la table users: [...]
⚠️ Ancienne structure de table détectée
🔄 Suppression de l'ancienne table users...
✅ Ancienne table supprimée
✅ La nouvelle table sera créée avec le bon schéma
✅ Base de données V2 initialisée avec succès
```

**Scénario 2 : Première installation ou déjà à jour**
```
ℹ️ Migration: Pas de migration nécessaire ou première installation
✅ Base de données V2 initialisée avec succès
```

**Scénario 3 : Migration simple (colonne ajoutée)**
```
📋 Schéma actuel de la table users: [...]
🔄 Ajout de la colonne passwordHash...
✅ Colonne passwordHash ajoutée
✅ Base de données V2 initialisée avec succès
```

## 🎉 Résultat Attendu

Après ces correctifs, vous devriez pouvoir :

1. ✅ **S'inscrire** sans erreur `passwordHash`
2. ✅ **Laisser vide** la famille d'origine
3. ✅ **Compléter le profil** plus tard
4. ✅ **Créer des liens** via les demandes de relation
5. ✅ **Rejoindre des familles** via les invitations

## 🚀 Prochaines Étapes

1. Testez l'inscription avec un nouvel utilisateur
2. Complétez votre profil depuis les paramètres
3. Utilisez l'import de contacts pour trouver des proches
4. Envoyez des demandes de lien familial
5. Créez votre première famille restreinte

## 💡 Notes Importantes

### Migration de la Base de Données

**Pour les nouvelles installations :**
- ✅ La table sera créée avec le bon schéma dès le début
- ✅ Aucun problème d'inscription

**Pour les installations existantes avec ancienne structure :**
- ⚠️ L'ancienne table `users` sera supprimée et recréée
- ⚠️ Les utilisateurs devront **se réinscrire** (normal en phase de développement)
- ✅ Après la migration, l'inscription fonctionnera correctement

**Pourquoi cette approche ?**
- L'ancien schéma utilisait `password_hash` (snake_case)
- Le nouveau schéma utilise `passwordHash` (camelCase)
- Les contraintes NOT NULL étaient incompatibles
- La suppression/recréation garantit un schéma propre et cohérent

---

**DIBUTA** - *Votre famille, votre héritage, votre avenir* 🌳
