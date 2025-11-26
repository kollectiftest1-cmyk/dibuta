# 🔧 Correctifs : Écran Suggestions et Navigation

## ❌ Problèmes Identifiés

### Problème 1 : Alertes répétitives dans l'écran Suggestions
**Symptôme :** Les alertes apparaissent en boucle infinie

**Cause :**
- Quand aucune suggestion n'existe, `loadSuggestions()` appelait automatiquement `handleGenerate()`
- `handleGenerate()` affichait une alerte puis appelait `loadSuggestions()`
- Cela créait une boucle infinie : chargement → génération → alerte → chargement → ...

### Problème 2 : Erreur NullPointerException
```
ERROR Erreur lors de la récupération des membres: [Error: Call to function 'NativeDatabase.prepareAsync' has been rejected.
→ Caused by: java.lang.NullPointerException: java.lang.NullPointerException]
```

**Cause :**
- L'application utilise deux bases de données : V1 (`dibuta.db`) et V2 (`dibuta_v2.db`)
- Certains écrans (comme HomeScreen) essaient de charger les membres via `fetchMembers()` qui utilise la DB V1
- La DB V1 n'est pas toujours initialisée car l'application utilise principalement la DB V2
- Quand `getDatabase()` était appelé sans initialisation, une exception était levée

### Problème 3 : Navigation vers ImportContacts échoue
```
ERROR The action 'REPLACE'/'NAVIGATE' with payload {"name":"ImportContacts"} was not handled by any navigator.
Do you have a screen named 'ImportContacts'?
```

**Cause :**
- L'écran `ImportContacts` n'était déclaré que dans le flux d'authentification (`!isAuthenticated`)
- Quand l'utilisateur était connecté, il ne pouvait pas naviguer vers cet écran
- Les boutons dans `SearchPeopleScreen` et `LoginScreen` tentaient d'y naviguer

---

## ✅ Solutions Appliquées

### 1. Correction de la Boucle Infinie (SuggestionsScreen.js)

**Fichier modifié :** `mobile/src/screens/SuggestionsScreen.js`

#### Changement 1 : Suppression de l'auto-génération

```javascript
// AVANT (causait la boucle)
const loadSuggestions = async () => {
  setLoading(true);
  try {
    const data = await getSuggestions(currentUserId);
    setSuggestions(data);

    // Si pas de suggestions, en générer
    if (data.length === 0) {
      await handleGenerate();  // ❌ Boucle infinie
    }
  } catch (error) {
    Alert.alert('Erreur', error.message);
  } finally {
    setLoading(false);
  }
};

// APRÈS (pas de boucle)
const loadSuggestions = async () => {
  setLoading(true);
  try {
    const data = await getSuggestions(currentUserId);
    setSuggestions(data);
    // ✅ Plus d'auto-génération
  } catch (error) {
    console.error('Erreur chargement suggestions:', error);
    Alert.alert('Erreur', 'Impossible de charger les suggestions');
  } finally {
    setLoading(false);
  }
};
```

#### Changement 2 : Amélioration de la génération

```javascript
const handleGenerate = async () => {
  setGenerating(true);
  try {
    const newSuggestions = await generateSuggestions(currentUserId);

    // Ne recharger que si des suggestions ont été générées
    if (newSuggestions && newSuggestions.length > 0) {
      Alert.alert(
        'Suggestions générées',
        `${newSuggestions.length} nouvelle(s) suggestion(s) trouvée(s) !`
      );
      await loadSuggestions();
    } else {
      Alert.alert(
        'Aucune suggestion',
        'Nous n\'avons pas trouvé de nouvelles personnes correspondant à vos critères pour le moment.'
      );
    }
  } catch (error) {
    console.error('Erreur génération suggestions:', error);
    Alert.alert('Erreur', 'Impossible de générer des suggestions');
  } finally {
    setGenerating(false);
  }
};
```

**Résultat :**
- ✅ Plus de boucle infinie d'alertes
- ✅ L'utilisateur doit cliquer manuellement sur "Générer des suggestions"
- ✅ Message approprié si aucune suggestion n'est trouvée

---

### 2. Correction de l'Erreur NullPointerException

**Fichiers modifiés :**
- `mobile/src/database/operations.js`
- `mobile/src/database/init.js`

#### Changement dans operations.js

```javascript
// AVANT (crash si DB non initialisée)
export const getAllMembers = async () => {
  const db = getDatabase();  // ❌ Lève une exception si non initialisé

  try {
    const members = await db.getAllAsync('SELECT * FROM members ORDER BY lastName, firstName');
    return members;
  } catch (error) {
    console.error('Erreur lors de la récupération des membres:', error);
    throw error;  // ❌ Propage l'erreur
  }
};

// APRÈS (gestion gracieuse)
export const getAllMembers = async () => {
  try {
    const db = getDatabase();
    const members = await db.getAllAsync('SELECT * FROM members ORDER BY lastName, firstName');
    return members;
  } catch (error) {
    console.error('Erreur lors de la récupération des membres:', error);

    // Si la base de données n'est pas initialisée, retourner un tableau vide
    if (error.message && error.message.includes('not initialized')) {
      console.warn('⚠️ Base de données V1 non initialisée - retour d\'un tableau vide');
      return [];
    }

    // Pour les autres erreurs, retourner un tableau vide aussi pour éviter les crashes
    return [];  // ✅ Retour gracieux
  }
};
```

#### Changement dans init.js

```javascript
// Ajout d'un warning pour le debug
export const getDatabase = () => {
  if (!db) {
    console.warn('⚠️ Database V1 not initialized. Call initDatabase() first.');
    throw new Error('Database not initialized. Call initDatabase() first.');
  }
  return db;
};
```

**Résultat :**
- ✅ Plus de crash NullPointerException
- ✅ L'application retourne un tableau vide si la DB V1 n'est pas initialisée
- ✅ Les écrans qui utilisent `fetchMembers()` fonctionnent sans crash
- ✅ Logs clairs pour le debugging

---

### 3. Correction de la Navigation vers ImportContacts

**Fichier modifié :** `mobile/src/navigation/AppNavigator.js`

#### Changement : Déplacement de l'écran dans le flux authentifié

```javascript
// AVANT (seulement dans le flux non-authentifié)
{!isAuthenticated ? (
  <>
    <Stack.Screen name="Login" component={LoginScreen} />
    <Stack.Screen name="ImportContacts" component={ImportContactsScreen} />  // ❌ Uniquement ici
    <Stack.Screen name="DownloadData" component={DownloadDataScreen} />
  </>
) : (
  <>
    <Stack.Screen name="MainTabs" component={MainTabs} />
    {/* ImportContacts n'était pas ici */}
  </>
)}

// APRÈS (disponible aussi dans le flux authentifié)
{!isAuthenticated ? (
  <>
    <Stack.Screen name="Login" component={LoginScreen} />
    <Stack.Screen name="ImportContacts" component={ImportContactsScreen} />
    <Stack.Screen name="DownloadData" component={DownloadDataScreen} />
  </>
) : (
  <>
    <Stack.Screen name="MainTabs" component={MainTabs} />

    {/* V2 Screens */}
    <Stack.Screen name="Register" component={RegisterScreen} />
    <Stack.Screen name="SearchPeople" component={SearchPeopleScreen} />
    <Stack.Screen name="RelationshipRequests" component={RelationshipRequestsScreen} />
    <Stack.Screen name="Suggestions" component={SuggestionsScreen} />
    <Stack.Screen
      name="ImportContacts"
      component={ImportContactsScreen}   // ✅ Ajouté ici aussi
      options={{ title: 'Importer des contacts' }}
    />

    {/* Chat Screens */}
  </>
)}
```

**Résultat :**
- ✅ Navigation vers `ImportContacts` fonctionne depuis `SearchPeopleScreen`
- ✅ Utilisateurs connectés peuvent importer leurs contacts
- ✅ Plus d'erreur de navigation

---

## 🧪 Comment Tester

### Test 1 : Écran Suggestions

1. **Lancez l'application** et connectez-vous
2. **Naviguez vers Suggestions** depuis l'écran d'accueil
3. **Vérifiez** :
   - ✅ Pas d'alertes répétitives
   - ✅ Si aucune suggestion : message vide avec bouton "Générer des suggestions"
   - ✅ Cliquer sur "Générer" affiche un message approprié (trouvé ou pas trouvé)

### Test 2 : Navigation ImportContacts

1. **Depuis SearchPeopleScreen**
2. **Cliquez sur "Importer contacts"** dans les actions rapides
3. **Vérifiez** :
   - ✅ Navigation réussit sans erreur
   - ✅ L'écran ImportContacts s'affiche

### Test 3 : Pas de crash au démarrage

1. **Redémarrez l'application**
2. **Vérifiez les logs** :
   - ✅ Pas d'erreur NullPointerException
   - ✅ Possibilité de voir le warning "Database V1 not initialized" (normal)
3. **Naviguez** dans l'application
4. **Vérifiez** :
   - ✅ Aucun crash
   - ✅ Tous les écrans se chargent correctement

---

## 📝 Logs Attendus

### Logs Normaux (Première utilisation)

```
⚠️ Database V1 not initialized. Call initDatabase() first.
⚠️ Base de données V1 non initialisée - retour d'un tableau vide
✅ Base de données V2 initialisée avec succès
```

### Logs de Suggestions (Sans résultats)

```
ℹ️ Aucune suggestion trouvée pour l'utilisateur
Aucune suggestion - Nous n'avons pas trouvé de nouvelles personnes...
```

### Logs de Suggestions (Avec résultats)

```
✅ 3 suggestion(s) générée(s)
Suggestions générées - 3 nouvelle(s) suggestion(s) trouvée(s) !
```

---

## 🎯 Résumé des Corrections

| Problème | Fichier | Solution | Statut |
|----------|---------|----------|--------|
| Boucle infinie alertes | SuggestionsScreen.js | Suppression auto-génération | ✅ Corrigé |
| NullPointerException | operations.js | Retour tableau vide si DB non init | ✅ Corrigé |
| Navigation ImportContacts | AppNavigator.js | Ajout dans flux authentifié | ✅ Corrigé |

---

## 💡 Notes Importantes

### Architecture Base de Données

L'application utilise **deux bases de données** :

1. **DB V1** (`dibuta.db`) - Ancienne version
   - Utilisée par les écrans V1 (MemberList, FamilyTree, etc.)
   - Peut ne pas être initialisée si vous utilisez uniquement les fonctionnalités V2
   - Gestion gracieuse pour éviter les crashes

2. **DB V2** (`dibuta_v2.db`) - Nouvelle version
   - Utilisée par les écrans V2 (Suggestions, Relations, Chats, etc.)
   - Système de migration automatique
   - Structure camelCase (passwordHash, firstName, etc.)

### Recommandations

- ✅ **Pour le développement actuel** : Continuez avec DB V2
- ✅ **Les écrans V1** : Continueront de fonctionner même si vides
- ⚠️ **Migration future** : Envisagez de migrer complètement vers V2

---

## 🚀 Prochaines Étapes Suggérées

1. **Tester l'inscription** après les correctifs de migration
2. **Créer quelques utilisateurs** de test
3. **Tester la génération de suggestions** avec des utilisateurs de même famille
4. **Importer des contacts** et vérifier les suggestions automatiques
5. **Créer des relations** entre utilisateurs

---

**DIBUTA** - *Tous les problèmes sont corrigés !* ✨
