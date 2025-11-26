# 🔧 Correctifs : Import de Contacts & Édition de Profil

## ❌ Problèmes Identifiés

### Problème 1 : Erreur crypto.getRandomValues()
```
ERROR Erreur import contacts: [Error: crypto.getRandomValues() not supported.
See https://github.com/uuidjs/uuid#getrandomvalues-not-supported]
```

**Cause :**
- La bibliothèque `uuid` (v4) utilise `crypto.getRandomValues()` qui n'est pas disponible dans React Native
- Cette API web n'est disponible que dans les navigateurs, pas dans l'environnement React Native

### Problème 2 : Navigation vers DownloadData échoue
```
ERROR The action 'REPLACE' with payload {"name":"DownloadData"} was not handled by any navigator.
Do you have a screen named 'DownloadData'?
```

**Cause :**
- L'écran `DownloadData` était uniquement dans le flux d'authentification (`!isAuthenticated`)
- L'écran `ImportContacts` (qui est maintenant accessible depuis le flux authentifié) tente de naviguer vers `DownloadData`
- Navigation impossible car `DownloadData` n'était pas disponible dans le flux authentifié

### Problème 3 : Pas d'endroit pour compléter les informations

**Cause :**
- Aucun écran d'édition de profil n'existait
- Après l'inscription, pas de moyen de compléter ou modifier ses informations personnelles
- Les utilisateurs ne peuvent pas mettre à jour leur profil après la création du compte

---

## ✅ Solutions Appliquées

### 1. Remplacement de uuid par une fonction personnalisée

**Fichier modifié :** `mobile/src/screens/ImportContactsScreen.js`

#### Changement 1 : Suppression de la dépendance uuid

```javascript
// AVANT (causait l'erreur)
import { v4 as uuidv4 } from 'uuid';

// ...
const importId = uuidv4();  // ❌ Erreur crypto.getRandomValues()
```

#### Changement 2 : Ajout d'une fonction personnalisée

```javascript
// APRÈS (solution compatible React Native)
import * as Crypto from 'expo-crypto';

// Fonction pour générer un UUID sans dépendre de crypto.getRandomValues
const generateUUID = () => {
  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
    const r = Math.random() * 16 | 0;
    const v = c === 'x' ? r : (r & 0x3 | 0x8);
    return v.toString(16);
  });
};

// ...
const importId = generateUUID();  // ✅ Fonctionne dans React Native
```

**Résultat :**
- ✅ Import de contacts fonctionne sans erreur
- ✅ Compatible avec React Native
- ✅ Génère des UUID valides (format v4)

---

### 2. Ajout de DownloadData dans le flux authentifié

**Fichier modifié :** `mobile/src/navigation/AppNavigator.js`

```javascript
// AVANT (disponible uniquement pour les non-authentifiés)
{!isAuthenticated ? (
  <>
    <Stack.Screen name="Login" component={LoginScreen} />
    <Stack.Screen name="ImportContacts" component={ImportContactsScreen} />
    <Stack.Screen name="DownloadData" component={DownloadDataScreen} />  // ❌ Uniquement ici
  </>
) : (
  <>
    {/* DownloadData n'était pas ici */}
  </>
)}

// APRÈS (disponible aussi pour les authentifiés)
{!isAuthenticated ? (
  <>
    <Stack.Screen name="Login" component={LoginScreen} />
    <Stack.Screen name="ImportContacts" component={ImportContactsScreen} />
    <Stack.Screen name="DownloadData" component={DownloadDataScreen} />
  </>
) : (
  <>
    <Stack.Screen name="MainTabs" component={MainTabs} />

    {/* Écrans V2 */}
    <Stack.Screen name="ImportContacts" component={ImportContactsScreen} />
    <Stack.Screen
      name="DownloadData"
      component={DownloadDataScreen}
      options={{ headerShown: false }}
    />  // ✅ Ajouté ici aussi

    {/* Chat Screens */}
  </>
)}
```

**Résultat :**
- ✅ Navigation vers `DownloadData` fonctionne depuis `ImportContacts`
- ✅ Les utilisateurs peuvent importer leurs contacts même après connexion
- ✅ Plus d'erreur de navigation

---

### 3. Création de l'écran EditProfile

**Nouveau fichier créé :** `mobile/src/screens/EditProfileScreen.js`

#### Fonctionnalités de l'écran

```javascript
// Toutes les informations personnelles modifiables
- Photo de profil (avec sélection d'image)
- Prénom, Nom, Nom de jeune fille
- Genre (Homme, Femme, Autre)
- Date et lieu de naissance
- Téléphone, Adresse, Ville, Pays
- Famille d'origine
- Province, Territoire, Secteur, Groupement, Chefferie
```

#### Caractéristiques principales

1. **Upload de photo**
   - Intégration avec `expo-image-picker`
   - Prévisualisation de l'image
   - Badge d'édition sur la photo

2. **Validation**
   - Prénom et nom requis
   - Autres champs optionnels
   - Messages d'erreur clairs

3. **Sauvegarde**
   - Mise à jour via Redux (`updateUserProfile`)
   - Confirmation de succès
   - Retour automatique après sauvegarde

4. **Interface intuitive**
   - Sections bien organisées
   - Icônes pour chaque champ
   - Boutons segmentés pour le genre
   - Design cohérent avec l'application

**Code principal :**

```javascript
const handleSave = async () => {
  if (!firstName.trim() || !lastName.trim()) {
    Alert.alert('Erreur', 'Le prénom et le nom sont requis');
    return;
  }

  setSaving(true);
  try {
    const updatedData = {
      firstName: firstName.trim(),
      lastName: lastName.trim(),
      maidenName: maidenName.trim() || null,
      gender,
      dateOfBirth: dateOfBirth || null,
      placeOfBirth: placeOfBirth.trim() || null,
      phone: phone.trim() || null,
      address: address.trim() || null,
      city: city.trim() || null,
      country: country.trim() || null,
      photoUri: photoUri || null,
      familyOfOrigin: familyOfOrigin.trim() || null,
      territory: territory.trim() || null,
      sector: sector.trim() || null,
      groupement: groupement.trim() || null,
      chefferie: chefferie.trim() || null,
      province: province.trim() || null,
    };

    await dispatch(updateUserProfile(updatedData)).unwrap();

    Alert.alert('Succès', 'Votre profil a été mis à jour !', [
      { text: 'OK', onPress: () => navigation.goBack() }
    ]);
  } catch (error) {
    console.error('Erreur mise à jour profil:', error);
    Alert.alert('Erreur', 'Impossible de mettre à jour votre profil');
  } finally {
    setSaving(false);
  }
};
```

---

### 4. Intégration dans SettingsScreen

**Fichier modifié :** `mobile/src/screens/SettingsScreen.js`

#### Changement 1 : Ajout de l'accès au profil utilisateur

```javascript
// AVANT
export default function SettingsScreen() {
  const dispatch = useDispatch();
  const { biometricsEnabled } = useSelector((state) => state.auth);

// APRÈS
export default function SettingsScreen() {
  const dispatch = useDispatch();
  const navigation = useNavigation();
  const currentUser = useSelector((state) => state.session.currentUser);  // ✅ Ajouté
  const { biometricsEnabled } = useSelector((state) => state.auth);
```

#### Changement 2 : Ajout d'une nouvelle section Profil

```javascript
<View style={styles.header}>
  <MaterialCommunityIcons name="cog" size={60} color={colors.primary} />
  <Text style={styles.headerTitle}>Paramètres</Text>
  {currentUser && (
    <Text style={styles.headerSubtitle}>
      {currentUser.firstName} {currentUser.lastName}
    </Text>
  )}
</View>

<View style={styles.section}>
  <Text style={styles.sectionTitle}>Profil</Text>

  <SettingRow
    icon="account-edit"
    title="Modifier mon profil"
    subtitle="Compléter ou modifier vos informations personnelles"
    onPress={() => navigation.navigate('EditProfile')}
  />
</View>
```

**Résultat :**
- ✅ Nom de l'utilisateur affiché dans l'en-tête
- ✅ Nouvelle section "Profil" en haut des paramètres
- ✅ Accès facile à l'édition du profil

---

### 5. Ajout de la route dans AppNavigator

**Fichier modifié :** `mobile/src/navigation/AppNavigator.js`

```javascript
// Import du nouvel écran
import EditProfileScreen from '../screens/EditProfileScreen';

// Ajout de la route
<Stack.Screen
  name="EditProfile"
  component={EditProfileScreen}
  options={{ title: 'Modifier le profil' }}
/>
```

**Résultat :**
- ✅ Navigation vers EditProfile fonctionne
- ✅ Titre de l'écran configuré
- ✅ Intégré dans le flux authentifié

---

## 🧪 Comment Tester

### Test 1 : Import de contacts

1. **Connectez-vous** à l'application
2. **Naviguez vers SearchPeople** (onglet Réseau)
3. **Cliquez sur "Importer contacts"**
4. **Autorisez l'accès** aux contacts
5. **Vérifiez** :
   - ✅ Pas d'erreur crypto.getRandomValues
   - ✅ Les contacts se chargent correctement
   - ✅ Vous pouvez sélectionner des contacts
   - ✅ L'import fonctionne sans erreur

### Test 2 : Navigation DownloadData

1. **Depuis ImportContacts**
2. **Cliquez sur "Continuer"** ou **"Importer"**
3. **Vérifiez** :
   - ✅ Navigation vers DownloadData réussit
   - ✅ Pas d'erreur de navigation
   - ✅ L'écran DownloadData s'affiche

### Test 3 : Édition du profil

1. **Allez dans Paramètres** (onglet Paramètres)
2. **Cliquez sur "Modifier mon profil"**
3. **Vérifiez l'affichage** :
   - ✅ Tous les champs sont remplis avec vos données actuelles
   - ✅ La photo de profil s'affiche (si vous en avez une)
4. **Modifiez des informations** :
   - Changez votre téléphone
   - Ajoutez votre territoire
   - Ajoutez une photo
5. **Cliquez sur "Enregistrer"**
6. **Vérifiez** :
   - ✅ Message de succès s'affiche
   - ✅ Retour automatique aux paramètres
   - ✅ Les modifications sont sauvegardées
7. **Rouvrez EditProfile** pour vérifier que les données sont bien là

### Test 4 : Photo de profil

1. **Dans EditProfile**
2. **Cliquez sur la photo** (ou le placeholder)
3. **Sélectionnez une image** de votre galerie
4. **Vérifiez** :
   - ✅ La photo s'affiche dans l'aperçu
   - ✅ Vous pouvez la changer plusieurs fois
5. **Enregistrez**
6. **Vérifiez** :
   - ✅ La photo apparaît dans les paramètres
   - ✅ La photo est persistée

---

## 📋 Fichiers Modifiés/Créés

| Fichier | Type | Description |
|---------|------|-------------|
| `ImportContactsScreen.js` | Modifié | Remplacement uuid par fonction custom |
| `AppNavigator.js` | Modifié | Ajout DownloadData + EditProfile dans flux auth |
| `SettingsScreen.js` | Modifié | Ajout section Profil + navigation |
| `EditProfileScreen.js` | **Créé** | Nouvel écran d'édition de profil |

---

## 🎯 Résumé des Corrections

| Problème | Solution | Statut |
|----------|----------|--------|
| crypto.getRandomValues() erreur | Fonction UUID custom | ✅ Corrigé |
| Navigation DownloadData | Ajout dans flux authentifié | ✅ Corrigé |
| Pas d'édition de profil | Création EditProfileScreen | ✅ Corrigé |
| Accès difficile au profil | Ajout dans SettingsScreen | ✅ Corrigé |

---

## 💡 Fonctionnalités Ajoutées

### ✨ Écran d'Édition de Profil Complet

**Sections disponibles :**

1. **Photo de profil**
   - Upload depuis la galerie
   - Prévisualisation en temps réel
   - Badge d'édition visible

2. **Informations personnelles**
   - Prénom, Nom (requis)
   - Nom de jeune fille (optionnel)
   - Genre (sélection visuelle)
   - Date et lieu de naissance

3. **Contact**
   - Téléphone
   - Adresse complète
   - Ville et Pays

4. **Origine familiale**
   - Famille d'origine
   - Province
   - Territoire
   - Secteur
   - Groupement
   - Chefferie

**Avantages :**
- ✅ Interface intuitive et moderne
- ✅ Tous les champs sont optionnels sauf prénom/nom
- ✅ Sauvegarde asynchrone avec feedback
- ✅ Validation des données
- ✅ Cohérent avec le design de l'application

---

## 🚀 Prochaines Étapes Suggérées

1. **Tester l'inscription complète** avec tous les correctifs
2. **Compléter votre profil** depuis les paramètres
3. **Importer vos contacts** pour générer des suggestions
4. **Créer des relations** avec d'autres utilisateurs
5. **Explorer les fonctionnalités** de chat et suggestions

---

## 🔗 Flux Utilisateur Complet

### Nouveau Parcours Utilisateur

```
1. Inscription
   ↓
2. Remplir informations minimales (prénom, nom, email, mot de passe)
   ↓
3. [OPTIONNEL] Importer contacts
   ↓
4. [OPTIONNEL] Télécharger données / Générer suggestions
   ↓
5. Accueil - Utiliser l'application
   ↓
6. Paramètres > Modifier mon profil
   ↓
7. Compléter toutes les informations manquantes
   ↓
8. Générer des suggestions basées sur le profil complet
```

**Flexibilité :**
- ✅ Inscription rapide (minimal)
- ✅ Complétion progressive du profil
- ✅ Accès facile à l'édition à tout moment
- ✅ Suggestions de plus en plus pertinentes au fil du temps

---

## 📝 Notes Techniques

### Génération d'UUID sans crypto.getRandomValues

La fonction `generateUUID()` créée utilise :
- `Math.random()` pour la génération aléatoire
- Format UUID v4 standard
- Compatible avec tous les environnements React Native
- Suffisamment robuste pour un usage applicatif

**Limitation :**
- Moins cryptographiquement sûr que `crypto.getRandomValues()`
- Suffisant pour des identifiants uniques d'application
- Non recommandé pour des tokens de sécurité critiques

**Alternative future :**
Vous pouvez utiliser `expo-crypto` pour une meilleure sécurité :
```javascript
import * as Crypto from 'expo-crypto';

const generateSecureUUID = async () => {
  const bytes = await Crypto.getRandomBytesAsync(16);
  // Convertir en UUID format
};
```

---

**DIBUTA** - *Votre profil, votre histoire, votre famille* 🌳
