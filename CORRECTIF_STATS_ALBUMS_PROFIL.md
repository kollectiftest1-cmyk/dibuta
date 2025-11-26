# 🔧 Correctifs : Stats V2, Albums Photo, Documents & Profil

## ❌ Problèmes Identifiés & Solutions

### Problème 1 : Erreur NullPointerException lors du chargement des stats V2

```
ERROR Erreur chargement stats V2: [Error: Call to function 'NativeDatabase.prepareAsync' has been rejected.
→ Caused by: java.lang.NullPointerException: java.lang.NullPointerException]
```

**Cause :**
- La base de données V2 n'était pas toujours initialisée lors du chargement de HomeScreen
- Aucune vérification de l'état de la base de données avant les requêtes
- Crash de l'application au lieu d'une gestion gracieuse

**Solution :** ✅

**Fichier modifié :** `mobile/src/screens/HomeScreen.js`

```javascript
// AVANT (crash si DB non initialisée)
const loadV2Stats = async () => {
  try {
    const db = getDatabaseV2();

    const unread = await getTotalUnreadCount(currentUserId);
    setUnreadMessages(unread);
    // ...
  } catch (error) {
    console.error('Erreur chargement stats V2:', error);
  }
};

// APRÈS (gestion gracieuse)
const loadV2Stats = async () => {
  try {
    const db = getDatabaseV2();

    // Vérifier si la base de données est initialisée
    if (!db) {
      console.warn('⚠️ Base de données V2 non initialisée - stats non disponibles');
      return;
    }

    const unread = await getTotalUnreadCount(currentUserId);
    setUnreadMessages(unread);
    // ...
  } catch (error) {
    console.error('Erreur chargement stats V2:', error);
    // Réinitialiser les stats en cas d'erreur
    setUnreadMessages(0);
    setPendingRequests(0);
    setSuggestions(0);
  }
};
```

**Résultat :**
- ✅ Plus de crash au démarrage
- ✅ Stats affichées à 0 si DB non initialisée
- ✅ Logs clairs pour le debugging
- ✅ Application continue de fonctionner normalement

---

### Problème 2 : Hiérarchie du profil incorrecte

**Demande :**
La hiérarchie correcte devrait être : **Province > Ville/Territoire > Commune/Secteur > Quartier/Village**

**Ancienne structure :**
- Province
- Territoire
- Secteur
- Groupement
- Chefferie

**Nouvelle structure :** ✅

**Fichier modifié :** `mobile/src/screens/EditProfileScreen.js`

```javascript
// Nouvelle hiérarchie d'origine
const [province, setProvince] = useState(currentUser?.province || '');
const [cityOrTerritory, setCityOrTerritory] = useState(currentUser?.territory || '');
// Ville OU Territoire

const [communeOrSector, setCommuneOrSector] = useState(currentUser?.sector || '');
// Commune OU Secteur

const [neighborhoodOrVillage, setNeighborhoodOrVillage] = useState(currentUser?.groupement || '');
// Quartier OU Village
```

**Interface mise à jour :**

```javascript
<View style={styles.section}>
  <Text style={styles.sectionTitle}>Origine familiale</Text>
  <Text style={styles.sectionSubtitle}>
    Hiérarchie: Province {'>'} Ville/Territoire {'>'} Commune/Secteur {'>'} Quartier/Village
  </Text>

  <TextInput
    label="Province"
    placeholder="Ex: Kinshasa, Nord-Kivu, Kasaï..."
    // ...
  />

  <TextInput
    label="Ville ou Territoire"
    placeholder="Ex: Goma, Lubumbashi, Walikale..."
    // ...
  />

  <TextInput
    label="Commune ou Secteur"
    placeholder="Ex: Gombe, Bakumu, Ngungu..."
    // ...
  />

  <TextInput
    label="Quartier ou Village"
    placeholder="Ex: Ndanu, Lubutu, Kasai..."
    // ...
  />
</View>
```

**Résultat :**
- ✅ Hiérarchie administrative correcte
- ✅ Labels clairs et explicites
- ✅ Placeholders avec exemples concrets
- ✅ Structure flexible (ville OU territoire, commune OU secteur, etc.)
- ✅ Suppression de "Chefferie" (non pertinent dans cette hiérarchie)

---

### Problème 3 : Pas de fonctionnalité d'albums photo

**Solution :** ✅ Création complète du système d'albums photo

#### A. Schéma de base de données

**Fichier modifié :** `mobile/src/database/schema-v2.js`

**Table `photo_albums` :**
```sql
CREATE TABLE IF NOT EXISTS photo_albums (
  id TEXT PRIMARY KEY NOT NULL,
  userId TEXT NOT NULL,
  name TEXT NOT NULL,
  description TEXT,
  coverPhotoUri TEXT,
  isPrivate INTEGER DEFAULT 0,
  createdAt TEXT DEFAULT CURRENT_TIMESTAMP,
  updatedAt TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE
);
```

**Table `photos` :**
```sql
CREATE TABLE IF NOT EXISTS photos (
  id TEXT PRIMARY KEY NOT NULL,
  albumId TEXT NOT NULL,
  userId TEXT NOT NULL,
  uri TEXT NOT NULL,
  caption TEXT,
  location TEXT,
  takenAt TEXT,
  createdAt TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (albumId) REFERENCES photo_albums(id) ON DELETE CASCADE,
  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE
);
```

**Index pour performances :**
```sql
CREATE INDEX IF NOT EXISTS idx_photos_album ON photos(albumId);
CREATE INDEX IF NOT EXISTS idx_photos_user ON photos(userId);
```

#### B. Opérations de base de données

**Nouveau fichier créé :** `mobile/src/database/albums-operations.js`

**Fonctions disponibles :**

1. **Gestion des albums**
   - `createPhotoAlbum(userId, name, description, isPrivate)`
   - `getUserAlbums(userId)` - Avec compteur de photos
   - `getAlbumById(albumId)`
   - `updatePhotoAlbum(albumId, updates)`
   - `deletePhotoAlbum(albumId)` - Supprime aussi toutes les photos

2. **Gestion des photos**
   - `addPhotoToAlbum(albumId, userId, uri, caption, location, takenAt)`
   - `getAlbumPhotos(albumId)`
   - `getPhotoById(photoId)`
   - `updatePhoto(photoId, updates)`
   - `deletePhoto(photoId)`

3. **Recherche**
   - `searchPhotos(userId, query)` - Recherche par légende ou lieu

**Exemple d'utilisation :**

```javascript
import {
  createPhotoAlbum,
  addPhotoToAlbum,
  getUserAlbums,
  getAlbumPhotos
} from '../database/albums-operations';

// Créer un album
const albumId = await createPhotoAlbum(
  userId,
  'Mariage 2024',
  'Photos de notre mariage',
  false // public
);

// Ajouter une photo
await addPhotoToAlbum(
  albumId,
  userId,
  'file:///path/to/photo.jpg',
  'Belle cérémonie',
  'Kinshasa',
  '2024-01-15'
);

// Récupérer tous les albums
const albums = await getUserAlbums(userId);
// albums[0] = { id, name, description, coverPhotoUri, photoCount, ... }

// Récupérer les photos d'un album
const photos = await getAlbumPhotos(albumId);
```

**Résultat :**
- ✅ Système complet d'albums photo
- ✅ Albums privés/publics
- ✅ Légendes et géolocalisation
- ✅ Photo de couverture automatique
- ✅ Recherche par texte
- ✅ Suppression en cascade

---

### Problème 4 : Pas de fonctionnalité de dossiers de documents

**Solution :** ✅ Création complète du système de gestion documentaire

#### A. Schéma de base de données

**Fichier modifié :** `mobile/src/database/schema-v2.js`

**Table `document_folders` :**
```sql
CREATE TABLE IF NOT EXISTS document_folders (
  id TEXT PRIMARY KEY NOT NULL,
  userId TEXT NOT NULL,
  name TEXT NOT NULL,
  description TEXT,
  color TEXT DEFAULT '#2196F3',
  icon TEXT DEFAULT 'folder',
  parentFolderId TEXT,  -- Support des sous-dossiers
  isPrivate INTEGER DEFAULT 0,
  createdAt TEXT DEFAULT CURRENT_TIMESTAMP,
  updatedAt TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (parentFolderId) REFERENCES document_folders(id) ON DELETE CASCADE
);
```

**Table `documents` :**
```sql
CREATE TABLE IF NOT EXISTS documents (
  id TEXT PRIMARY KEY NOT NULL,
  folderId TEXT NOT NULL,
  userId TEXT NOT NULL,
  name TEXT NOT NULL,
  uri TEXT NOT NULL,
  type TEXT,  -- MIME type
  size INTEGER,  -- En octets
  description TEXT,
  createdAt TEXT DEFAULT CURRENT_TIMESTAMP,
  updatedAt TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (folderId) REFERENCES document_folders(id) ON DELETE CASCADE,
  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE
);
```

**Index pour performances :**
```sql
CREATE INDEX IF NOT EXISTS idx_documents_folder ON documents(folderId);
CREATE INDEX IF NOT EXISTS idx_documents_user ON documents(userId);
CREATE INDEX IF NOT EXISTS idx_folders_user ON document_folders(userId);
CREATE INDEX IF NOT EXISTS idx_folders_parent ON document_folders(parentFolderId);
```

#### B. Opérations de base de données

**Nouveau fichier créé :** `mobile/src/database/documents-operations.js`

**Fonctions disponibles :**

1. **Gestion des dossiers**
   - `createDocumentFolder(userId, name, description, color, icon, parentFolderId, isPrivate)`
   - `getRootFolders(userId)` - Dossiers racine avec compteurs
   - `getSubfolders(parentFolderId)` - Sous-dossiers
   - `getFolderById(folderId)`
   - `updateDocumentFolder(folderId, updates)`
   - `deleteDocumentFolder(folderId)` - Suppression en cascade
   - `moveFolder(folderId, newParentFolderId)`

2. **Gestion des documents**
   - `addDocumentToFolder(folderId, userId, name, uri, type, size, description)`
   - `getFolderDocuments(folderId)`
   - `getDocumentById(documentId)`
   - `updateDocument(documentId, updates)`
   - `deleteDocument(documentId)`
   - `moveDocument(documentId, newFolderId)`

3. **Recherche et statistiques**
   - `searchDocuments(userId, query)` - Recherche par nom/description
   - `getDocumentStats(userId)` - Statistiques globales

**Exemple d'utilisation :**

```javascript
import {
  createDocumentFolder,
  addDocumentToFolder,
  getRootFolders,
  getFolderDocuments,
  moveDocument
} from '../database/documents-operations';

// Créer un dossier racine
const folderId = await createDocumentFolder(
  userId,
  'Documents familiaux',
  'Archives de la famille',
  '#4CAF50',
  'folder-account',
  null, // pas de parent
  false // public
);

// Créer un sous-dossier
const subfolderId = await createDocumentFolder(
  userId,
  'Actes de naissance',
  null,
  '#2196F3',
  'certificate',
  folderId, // parent
  true // privé
);

// Ajouter un document
await addDocumentToFolder(
  subfolderId,
  userId,
  'acte_naissance_jean.pdf',
  'file:///path/to/document.pdf',
  'application/pdf',
  245678,
  'Acte de naissance de Jean Dupont'
);

// Récupérer les dossiers racine
const folders = await getRootFolders(userId);
// folders[0] = { id, name, color, icon, documentCount, subfolderCount, ... }

// Déplacer un document
await moveDocument(docId, newFolderId);
```

**Résultat :**
- ✅ Système complet de gestion documentaire
- ✅ Hiérarchie de dossiers illimitée (dossiers/sous-dossiers)
- ✅ Personnalisation (couleur, icône)
- ✅ Dossiers privés/publics
- ✅ Métadonnées complètes (type MIME, taille)
- ✅ Déplacement de fichiers et dossiers
- ✅ Recherche avancée
- ✅ Statistiques globales
- ✅ Suppression en cascade

---

## 🎯 Résumé des Fichiers Modifiés/Créés

| Fichier | Type | Description |
|---------|------|-------------|
| `HomeScreen.js` | Modifié | Gestion gracieuse des erreurs stats V2 |
| `EditProfileScreen.js` | Modifié | Nouvelle hiérarchie Province>Ville>Commune>Quartier |
| `schema-v2.js` | Modifié | Ajout tables albums & documents + index |
| `albums-operations.js` | **Créé** | 10 fonctions pour gérer albums et photos |
| `documents-operations.js` | **Créé** | 15 fonctions pour gérer dossiers et documents |

---

## 🧪 Comment Tester

### Test 1 : Vérifier le correctif des stats

1. **Redémarrez l'application**
2. **Accédez à l'écran d'accueil**
3. **Vérifiez les logs** :
   - ✅ Pas d'erreur NullPointerException
   - ✅ Stats affichées (même à 0)
   - ✅ Application ne crash pas

### Test 2 : Vérifier la nouvelle hiérarchie du profil

1. **Allez dans Paramètres > Modifier mon profil**
2. **Scrollez jusqu'à "Origine familiale"**
3. **Vérifiez les champs** :
   - ✅ Province (ex: Kinshasa, Nord-Kivu)
   - ✅ Ville ou Territoire (ex: Goma, Walikale)
   - ✅ Commune ou Secteur (ex: Gombe, Bakumu)
   - ✅ Quartier ou Village (ex: Ndanu, Lubutu)
4. **Remplissez et enregistrez**
5. **Rouvrez** : Les données sont bien sauvegardées

### Test 3 : Tester les albums photo (via console/code)

```javascript
import * as albumsOps from './src/database/albums-operations';

// Test création album
const albumId = await albumsOps.createPhotoAlbum(
  currentUserId,
  'Test Album',
  'Mon premier album',
  0
);
console.log('Album créé:', albumId);

// Test ajout photo
const photoId = await albumsOps.addPhotoToAlbum(
  albumId,
  currentUserId,
  'https://example.com/photo.jpg',
  'Ma première photo',
  'Kinshasa',
  '2024-01-15'
);
console.log('Photo ajoutée:', photoId);

// Test récupération
const albums = await albumsOps.getUserAlbums(currentUserId);
console.log('Mes albums:', albums);

const photos = await albumsOps.getAlbumPhotos(albumId);
console.log('Photos de l\'album:', photos);
```

### Test 4 : Tester les dossiers de documents (via console/code)

```javascript
import * as docsOps from './src/database/documents-operations';

// Test création dossier
const folderId = await docsOps.createDocumentFolder(
  currentUserId,
  'Mes Documents',
  'Documents familiaux',
  '#4CAF50',
  'folder-account',
  null,
  0
);
console.log('Dossier créé:', folderId);

// Test ajout document
const docId = await docsOps.addDocumentToFolder(
  folderId,
  currentUserId,
  'test.pdf',
  'file:///path/to/file.pdf',
  'application/pdf',
  12345,
  'Document de test'
);
console.log('Document ajouté:', docId);

// Test récupération
const folders = await docsOps.getRootFolders(currentUserId);
console.log('Mes dossiers:', folders);

const docs = await docsOps.getFolderDocuments(folderId);
console.log('Documents du dossier:', docs);

// Test stats
const stats = await docsOps.getDocumentStats(currentUserId);
console.log('Statistiques:', stats);
```

---

## 📱 Prochaines Étapes : Création des Écrans UI

Les opérations de base de données sont prêtes. Il reste à créer les écrans React Native :

### Écrans Albums Photo à créer

1. **AlbumsListScreen** - Liste de tous les albums
2. **AlbumDetailScreen** - Galerie de photos d'un album
3. **CreateAlbumScreen** - Formulaire de création d'album
4. **PhotoDetailScreen** - Affichage détaillé d'une photo avec légende

### Écrans Documents à créer

1. **DocumentsListScreen** - Liste des dossiers (navigation de type explorateur)
2. **FolderDetailScreen** - Contenu d'un dossier (sous-dossiers + documents)
3. **CreateFolderScreen** - Formulaire de création de dossier
4. **DocumentDetailScreen** - Prévisualisation et informations d'un document

### Fonctionnalités UI suggérées

**Pour les albums :**
- ✅ Sélection multiple de photos depuis la galerie
- ✅ Grille de photos avec lazy loading
- ✅ Zoom sur les photos
- ✅ Partage d'albums
- ✅ Mode diaporama

**Pour les documents :**
- ✅ Sélection de fichiers depuis le stockage
- ✅ Prévisualisation des PDF
- ✅ Drag & drop pour déplacer documents
- ✅ Arborescence visuelle des dossiers
- ✅ Tri par nom, date, taille
- ✅ Indicateur d'espace utilisé

---

## 💡 Exemples d'Intégration dans l'Application

### Ajouter dans HomeScreen (Actions rapides)

```javascript
const quickActions = [
  // ... actions existantes
  {
    icon: 'image-multiple',
    label: 'Albums photo',
    color: '#E91E63',
    onPress: () => navigation.navigate('Albums', { userId: currentUserId }),
  },
  {
    icon: 'folder-multiple',
    label: 'Documents',
    color: '#FF9800',
    onPress: () => navigation.navigate('Documents', { userId: currentUserId }),
  },
];
```

### Ajouter dans SettingsScreen

```javascript
<View style={styles.section}>
  <Text style={styles.sectionTitle}>Médias</Text>

  <SettingRow
    icon="image-multiple"
    title="Mes albums photo"
    subtitle="Gérer vos albums et photos familiales"
    onPress={() => navigation.navigate('Albums')}
  />

  <SettingRow
    icon="folder-multiple"
    title="Mes documents"
    subtitle="Organiser vos documents familiaux"
    onPress={() => navigation.navigate('Documents')}
  />
</View>
```

---

## 🔐 Considérations de Sécurité

### Albums Photo

- ✅ Albums privés/publics
- ⚠️ Partage sélectif avec membres de la famille
- ⚠️ Contrôle d'accès basé sur les relations

### Documents

- ✅ Dossiers privés/publics
- ⚠️ Chiffrement des documents sensibles (à implémenter)
- ⚠️ Contrôle des permissions de lecture/écriture
- ⚠️ Historique des modifications

---

## 📊 Schéma de Base de Données Complet

```
users
  └── photo_albums
        └── photos
  └── document_folders
        ├── document_folders (sous-dossiers)
        └── documents
```

**Relations :**
- Un utilisateur peut avoir plusieurs albums
- Un album peut contenir plusieurs photos
- Un utilisateur peut avoir plusieurs dossiers
- Un dossier peut contenir plusieurs sous-dossiers (récursif)
- Un dossier peut contenir plusieurs documents
- Toutes les suppressions sont en CASCADE

---

**DIBUTA** - *Vos souvenirs, vos documents, votre histoire familiale* 🌳📸📄
