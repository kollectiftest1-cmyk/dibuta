# Correctif Caméra Universelle et Système d'Albums

## Date
2024 - Amélioration du système de capture photo

## Problèmes Résolus

### 1. ❌ Erreur `ep.addedAt` manquante
```
ERROR  Erreur chargement événement: [Error: no such column: ep.addedAt]
```

### 2. ❌ Bouton caméra manquant dans HomeScreen
- L'utilisateur ne pouvait capturer des photos que lors d'événements actifs
- Pas de bouton permanent pour la caméra

### 3. ❌ Pas de choix lors de l'enregistrement
- Les photos étaient enregistrées automatiquement dans l'album de l'événement
- Impossible de choisir l'album de destination
- Impossible d'enregistrer uniquement sur le téléphone

### 4. ❌ Confusion entre EventCameraScreen et EventCaptureScreen
- Deux écrans similaires avec des fonctionnalités différentes

---

## Solutions Appliquées

### 📋 1. Correction de la Base de Données

#### Ajout colonne `addedAt` dans `event_participants`

**Fichier:** `mobile/src/database/schema-v2.js`

```sql
CREATE TABLE IF NOT EXISTS event_participants (
  id TEXT PRIMARY KEY NOT NULL,
  eventId TEXT NOT NULL,
  userId TEXT NOT NULL,
  status TEXT DEFAULT 'pending' CHECK(status IN ('pending', 'confirmed', 'declined')),
  addedAt TEXT DEFAULT CURRENT_TIMESTAMP,     -- ✅ AJOUTÉ
  joinedAt TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (eventId) REFERENCES family_events(id) ON DELETE CASCADE,
  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
  UNIQUE(eventId, userId)
);
```

#### Ajout table `event_photos`

```sql
CREATE TABLE IF NOT EXISTS event_photos (
  id TEXT PRIMARY KEY NOT NULL,
  eventId TEXT NOT NULL,
  photoUri TEXT NOT NULL,
  uploadedBy TEXT NOT NULL,
  capturedAt TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (eventId) REFERENCES family_events(id) ON DELETE CASCADE,
  FOREIGN KEY (uploadedBy) REFERENCES users(id) ON DELETE CASCADE
);
```

#### Ajout des index

```sql
CREATE INDEX IF NOT EXISTS idx_event_photos_event ON event_photos(eventId);
CREATE INDEX IF NOT EXISTS idx_event_photos_uploader ON event_photos(uploadedBy);
```

---

### 📋 2. HomeScreen - Ajout Bouton Caméra

**Fichier:** `mobile/src/screens/HomeScreen.js`

#### Nouveau bouton "Capturer" en première position

```javascript
const quickActions = [
  {
    icon: 'camera',
    label: 'Capturer',
    color: '#4CAF50',
    onPress: () => navigation.navigate('UniversalCamera', { userId: currentUserId }),
    highlight: true,  // ✅ Mise en évidence
  },
  // ... autres actions
];
```

#### Style avec mise en évidence

```javascript
// Carte mise en évidence avec bordure verte
actionCardHighlight: {
  borderWidth: 2,
  borderColor: '#4CAF50',
},

// Label en gras et vert
actionLabelHighlight: {
  fontWeight: 'bold',
  color: '#4CAF50',
},
```

#### Fonction pour événement actif

```javascript
const handleActiveEventPress = () => {
  if (activeEvent) {
    navigation.navigate('EventCapture', {
      eventId: activeEvent.id,
      eventName: activeEvent.name,
      userId: currentUserId,
    });
  }
};
```

---

### 📋 3. Nouveau UniversalCameraScreen

**Fichier:** `mobile/src/screens/UniversalCameraScreen.js` ✨ NOUVEAU

#### Fonctionnalités

**Étape 1 - Capture:**
- ✅ Prendre une photo avec la caméra
- ✅ Choisir depuis la galerie
- ✅ Interface claire et simple

**Étape 2 - Choix de destination:**
- ✅ Enregistrer dans le téléphone uniquement
- ✅ Créer un nouvel album
- ✅ Choisir parmi les albums existants

#### Interface Étape 1 - Capture

```javascript
<TouchableOpacity style={styles.optionCard} onPress={takePhoto}>
  <View style={[styles.optionIcon, { backgroundColor: '#4CAF50' + '20' }]}>
    <MaterialCommunityIcons name="camera" size={48} color="#4CAF50" />
  </View>
  <View style={styles.optionContent}>
    <Text style={styles.optionTitle}>Prendre une photo</Text>
    <Text style={styles.optionDescription}>
      Ouvrir l'appareil photo pour capturer un moment
    </Text>
  </View>
</TouchableOpacity>

<TouchableOpacity style={styles.optionCard} onPress={pickFromGallery}>
  <View style={[styles.optionIcon, { backgroundColor: colors.primary + '20' }]}>
    <MaterialCommunityIcons name="image-multiple" size={48} color={colors.primary} />
  </View>
  <View style={styles.optionContent}>
    <Text style={styles.optionTitle}>Depuis la galerie</Text>
    <Text style={styles.optionDescription}>
      Sélectionner une photo existante
    </Text>
  </View>
</TouchableOpacity>
```

#### Interface Étape 2 - Sélection Album

```javascript
// Téléphone uniquement
<TouchableOpacity
  style={[styles.albumCard, styles.phoneOnlyCard]}
  onPress={saveToPhoneOnly}
>
  <MaterialCommunityIcons name="cellphone" size={32} color="#FF9800" />
  <Text>Téléphone uniquement</Text>
  <Text>Enregistrer dans la galerie du téléphone</Text>
</TouchableOpacity>

// Créer un nouvel album
<TouchableOpacity
  style={[styles.albumCard, styles.newAlbumCard]}
  onPress={createNewAlbumAndSave}
>
  <MaterialCommunityIcons name="plus-circle" size={32} color={colors.success} />
  <Text>Créer un nouvel album</Text>
</TouchableOpacity>

// Albums existants
{albums.map((album) => (
  <TouchableOpacity
    key={album.id}
    style={styles.albumCard}
    onPress={() => saveToAlbum(album.id, album.name)}
  >
    <MaterialCommunityIcons name="image-album" size={32} />
    <Text>{album.name}</Text>
    <Text>{album.photoCount || 0} photos</Text>
  </TouchableOpacity>
))}
```

#### Fonctions principales

```javascript
// Prendre une photo
const takePhoto = async () => {
  const result = await ImagePicker.launchCameraAsync({
    mediaTypes: ImagePicker.MediaTypeOptions.Images,
    allowsEditing: true,
    aspect: [4, 3],
    quality: 0.8,
  });

  if (!result.canceled && result.assets[0]) {
    setCapturedPhoto(result.assets[0]);
    await loadUserAlbums();
    setStep('select_album');
  }
};

// Enregistrer dans un album
const saveToAlbum = async (albumId, albumName) => {
  await addPhotoToAlbum(
    albumId,
    userId,
    capturedPhoto.uri,
    'Photo ajoutée depuis la caméra',
    null,
    new Date().toISOString()
  );

  Alert.alert('✅ Photo enregistrée', `Ajoutée à "${albumName}"`);
};

// Enregistrer sur téléphone uniquement
const saveToPhoneOnly = async () => {
  const asset = await MediaLibrary.createAssetAsync(capturedPhoto.uri);
  Alert.alert('✅ Photo enregistrée', 'Dans votre galerie');
};

// Créer album et enregistrer
const createNewAlbumAndSave = () => {
  Alert.prompt('Nouvel album', 'Nom de l\'album', async (text) => {
    const albumId = generateUUID();
    await db.runAsync(
      `INSERT INTO photo_albums (id, creatorId, userId, name, description, isPrivate)
       VALUES (?, ?, ?, ?, ?, ?)`,
      [albumId, userId, userId, text.trim(), 'Créé depuis la caméra', 0]
    );
    await saveToAlbum(albumId, text.trim());
  });
};
```

---

### 📋 4. Mise à Jour Navigation

**Fichier:** `mobile/src/navigation/AppNavigator.js`

```javascript
// Import
import UniversalCameraScreen from '../screens/UniversalCameraScreen';

// Route
<Stack.Screen
  name="UniversalCamera"
  component={UniversalCameraScreen}
  options={{ headerShown: false }}
/>
```

---

### 📋 5. EventCaptureScreen Amélioré

**Fichier:** `mobile/src/screens/EventCaptureScreen.js` (déjà créé)

#### Utilisation pour événements actifs

- Accessible depuis le badge événement actif sur HomeScreen
- Capture rapide pour un événement spécifique
- Liste des photos de l'événement
- Utilise `ImagePicker` pour simplicité

---

## Architecture Complète du Système de Caméra

```
HomeScreen
├── Bouton "Capturer" (permanent) ──────> UniversalCameraScreen
│                                          ├── Prendre photo
│                                          ├── Galerie
│                                          └── Choix destination:
│                                              ├── Téléphone seulement
│                                              ├── Nouvel album
│                                              └── Albums existants
│
└── Badge Événement Actif ─────────────> EventCaptureScreen (événement spécifique)
                                          ├── Capture rapide
                                          └── Liste photos événement

EventDetailScreen ─────────────────────> EventCameraScreen (caméra native)
                                          ├── CameraView complète
                                          ├── Flash, flip, preview
                                          └── Enregistre dans album événement
```

---

## Différences entre les 3 Écrans de Caméra

| Écran | Quand l'utiliser | Technologie | Choix destination |
|-------|------------------|-------------|-------------------|
| **UniversalCameraScreen** | Capture générale depuis HomeScreen | ImagePicker | ✅ Oui (album ou téléphone) |
| **EventCaptureScreen** | Capture rapide pour événement actif | ImagePicker | ❌ Non (album événement) |
| **EventCameraScreen** | Capture pro pour événement | CameraView native | ❌ Non (album événement) |

---

## Système d'Albums pour Événements

### Création Automatique d'Album

**Fichier:** `mobile/src/database/events-operations.js`

```javascript
export const createFamilyEvent = async (
  creatorId,
  name,
  description,
  // ... autres params
) => {
  const db = getDatabaseV2();
  const eventId = generateUUID();
  const inviteLink = generateInviteLink();

  // ✅ Créer automatiquement un album pour l'événement
  const albumId = await createPhotoAlbum(
    creatorId,
    `Photos - ${name}`,
    `Album automatique pour l'événement ${name}`,
    0 // Public pour les participants
  );

  await db.runAsync(
    `INSERT INTO family_events (
      id, creatorId, name, description, eventDate, startTime, endTime,
      location, eventType, albumId, inviteLink, maxParticipants, isPublic
    ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`,
    [
      eventId, creatorId, name, description, eventDate, startTime, endTime,
      location, eventType,
      albumId,  // ✅ Lien vers l'album créé
      inviteLink, maxParticipants, isPublic
    ]
  );

  return { eventId, inviteLink, albumId };
};
```

### Bénéfices

1. ✅ **Album dédié** - Chaque événement a son propre album
2. ✅ **Photos centralisées** - Tous les participants ajoutent au même album
3. ✅ **Accès automatique** - Les participants peuvent voir les photos
4. ✅ **Organisation** - Facile de retrouver les photos d'un événement

---

## Flux Utilisateur Complet

### Scénario 1: Capture Générale (Sans Événement)

```
1. Utilisateur ouvre l'app
2. Voit bouton "Capturer" sur HomeScreen (mis en évidence)
3. Clique sur "Capturer"
4. Choisit: "Prendre une photo" ou "Depuis la galerie"
5. Capture/sélectionne la photo
6. Voit 3 options:
   - Téléphone uniquement (galerie)
   - Créer un nouvel album
   - Choisir un album existant
7. Sélectionne la destination
8. Photo enregistrée ✅
```

### Scénario 2: Capture pour Événement Actif

```
1. Utilisateur participe à un événement en cours
2. Badge "EN COURS" visible sur HomeScreen
3. Clique sur le badge avec icône caméra
4. Écran EventCaptureScreen s'ouvre
5. Boutons: "Prendre photo" ou "Galerie"
6. Photo capturée
7. Enregistrée automatiquement dans l'album de l'événement ✅
```

### Scénario 3: Capture Professionnelle pour Événement

```
1. Utilisateur consulte EventDetailScreen
2. Bouton "Caméra" disponible
3. Ouvre EventCameraScreen (caméra native)
4. Interface complète: flash, flip, preview
5. Prend photo
6. Prévisualisation
7. "Enregistrer" → ajoutée à l'album événement ✅
```

### Scénario 4: Création d'Événement

```
1. Utilisateur crée un événement
2. Remplit: nom, date, heure, lieu
3. Clique "Créer"
4. Système:
   - Crée l'événement ✅
   - Crée automatiquement album "Photos - [Nom événement]" ✅
   - Lie l'album à l'événement ✅
   - Génère lien d'invitation ✅
5. Album prêt pour recevoir des photos! 📸
```

---

## Permissions Requises

### Android/iOS

```javascript
// Caméra
import * as ImagePicker from 'expo-image-picker';
await ImagePicker.requestCameraPermissionsAsync();

// Galerie (lecture)
await ImagePicker.requestMediaLibraryPermissionsAsync();

// Galerie (écriture) - pour "Téléphone uniquement"
import * as MediaLibrary from 'expo-media-library';
await MediaLibrary.requestPermissionsAsync();
```

Ces permissions sont demandées automatiquement par UniversalCameraScreen.

---

## Améliorations Futures Recommandées

### 1. Album "Appareil Photo" par Défaut

Créer un album "Mes Photos" automatique pour chaque utilisateur:

```javascript
export const createDefaultCameraAlbum = async (userId) => {
  const albumId = generateUUID();
  await db.runAsync(
    `INSERT INTO photo_albums (id, creatorId, userId, name, description, isPrivate)
     VALUES (?, ?, ?, ?, ?, ?)`,
    [albumId, userId, userId, 'Mes Photos', 'Album par défaut', 1]
  );
  return albumId;
};
```

### 2. Filtres et Effets

Ajouter filtres photo avant enregistrement:
- Noir et blanc
- Sépia
- Vintage
- etc.

### 3. Partage Direct

Depuis UniversalCameraScreen, permettre de:
- Partager la photo sur les chats
- Envoyer à un membre spécifique
- Publier dans un groupe familial

### 4. Géolocalisation

Enregistrer la position GPS avec chaque photo:
```sql
ALTER TABLE photos ADD COLUMN latitude REAL;
ALTER TABLE photos ADD COLUMN longitude REAL;
```

### 5. Reconnaissance Faciale

Identifier automatiquement les personnes dans les photos et suggérer de les taguer.

### 6. Albums Partagés

Permettre de créer des albums collaboratifs:
```sql
CREATE TABLE album_collaborators (
  id TEXT PRIMARY KEY,
  albumId TEXT,
  userId TEXT,
  role TEXT CHECK(role IN ('viewer', 'contributor', 'admin')),
  FOREIGN KEY (albumId) REFERENCES photo_albums(id),
  FOREIGN KEY (userId) REFERENCES users(id)
);
```

---

## Résumé des Modifications

### Fichiers Modifiés

1. ✅ `mobile/src/database/schema-v2.js`
   - Ajout colonne `addedAt` dans `event_participants`
   - Ajout table `event_photos`
   - Ajout 2 index pour performance

2. ✅ `mobile/src/screens/HomeScreen.js`
   - Ajout bouton "Capturer" en première position
   - Style de mise en évidence
   - Fonction `handleActiveEventPress()`

3. ✅ `mobile/src/screens/UniversalCameraScreen.js` ✨ NOUVEAU
   - Écran complet de capture universelle
   - Choix de destination
   - Gestion albums

4. ✅ `mobile/src/screens/EventCaptureScreen.js` (déjà créé)
   - Capture simple pour événements
   - Utilise ImagePicker

5. ✅ `mobile/src/navigation/AppNavigator.js`
   - Ajout route `UniversalCamera`
   - Ajout route `EventCapture`
   - Import des nouveaux écrans

6. ✅ `mobile/src/database/events-operations.js` (déjà fonctionnel)
   - Création automatique d'album lors d'événement
   - Lien album ↔ événement

### Aucune Erreur de Linting

Tous les fichiers ont été vérifiés et sont propres! ✨

---

## Instructions pour l'Utilisateur

### 1. Arrêter et Supprimer l'Ancienne DB

```bash
# Ctrl+C pour arrêter
# Désinstaller l'app du téléphone/émulateur
```

### 2. Relancer l'Application

```bash
npm start
```

### 3. Tester les Nouvelles Fonctionnalités

**Test 1 - Bouton Capturer:**
1. Ouvrir l'app
2. Sur HomeScreen, voir le bouton "Capturer" (bordure verte, en haut)
3. Cliquer dessus
4. Choisir "Prendre une photo" ou "Galerie"
5. Capturer/sélectionner une photo
6. Choisir:
   - "Téléphone uniquement"
   - "Créer un nouvel album"
   - Un album existant
7. Vérifier que la photo est enregistrée ✅

**Test 2 - Événement avec Album:**
1. Créer un événement
2. Vérifier qu'un album est créé automatiquement
3. Accéder à EventDetailScreen
4. Cliquer sur le bouton caméra
5. Prendre une photo
6. Vérifier qu'elle est dans l'album de l'événement ✅

**Test 3 - Événement Actif:**
1. Créer un événement aujourd'hui avec heure actuelle
2. Retourner sur HomeScreen
3. Voir le badge "EN COURS" avec bouton caméra
4. Cliquer dessus
5. Capturer une photo
6. Vérifier qu'elle est dans l'album événement ✅

---

## Conclusion

### ✅ Problèmes Résolus

1. ✅ Erreur `ep.addedAt` corrigée
2. ✅ Bouton caméra permanent ajouté
3. ✅ Choix de destination implémenté
4. ✅ Système d'albums automatique pour événements
5. ✅ 3 écrans de caméra selon le contexte
6. ✅ Table `event_photos` créée
7. ✅ Navigation complète

### 📸 Système Complet

- **Capture universelle** - Depuis n'importe où
- **Choix flexible** - Album ou téléphone
- **Albums automatiques** - Créés avec événements
- **Interface intuitive** - Facile à utiliser
- **Performances optimisées** - Index de base de données

**L'application dispose maintenant d'un système de caméra complet et flexible! 🎉**
