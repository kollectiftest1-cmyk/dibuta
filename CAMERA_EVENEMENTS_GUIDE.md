# 📸 Guide Complet - Système de Caméra pour Événements

## 🎯 Vue d'ensemble

Un système professionnel de capture photo intégré aux événements familiaux avec:
- **Caméra native en temps réel** avec contrôles avancés
- **Sauvegarde automatique** dans l'album de l'événement
- **Interface intuitive** avec aperçu et confirmation
- **Permissions gérées** de manière transparente

---

## 🚀 Fonctionnalités Implémentées

### 1. **EventCameraScreen.js** - Interface Caméra Professionnelle

#### Caractéristiques:
- ✅ **Caméra native** avec `expo-camera` (SDK 54)
- ✅ **Contrôles avancés**:
  - Basculement avant/arrière
  - Flash (Off/On/Auto)
  - Capture haute qualité (80%)
- ✅ **Aperçu photo** avant sauvegarde
- ✅ **Sauvegarde automatique** dans l'album événement
- ✅ **Gestion des permissions** avec UI élégante
- ✅ **Badge d'information** sur l'événement

#### Interface Utilisateur:
```
┌─────────────────────────────────┐
│  [<]  Nom de l'événement     [ ]│ ← Header
├─────────────────────────────────┤
│                                 │
│         [FLASH]                 │ ← Contrôles
│                                 │
│      CAMERA VIEW                │
│                                 │
│ 📸 Photos ajoutées à l'album   │ ← Badge info
│                                 │
│  [Flip]   [●]   [Gallery]      │ ← Actions
└─────────────────────────────────┘
```

#### Workflow:
```
1. Ouvrir caméra → 2. Capturer → 3. Aperçu → 4. Confirmer/Reprendre → 5. Sauvegardé
```

### 2. **EventDetailScreen.js** - Boutons d'Accès

#### Modifications:
- ✅ **Bouton "Capturer"** (principal, gros) - apparaît seulement si événement ACTIF
- ✅ **Bouton "Galerie"** (secondaire, petit) - toujours visible pour participants confirmés
- ✅ **Navigation directe** vers EventCameraScreen
- ✅ **FAB positionnés** de manière ergonomique

#### Logique d'affichage:
```javascript
// Si participant confirmé ET événement actif (entre startTime et endTime)
{eventIsActive && (
  <FAB icon="camera" label="Capturer" /> // Bouton principal
)}

// Toujours visible pour participants confirmés
<FAB icon="image" label="Galerie" size="small" />
```

### 3. **AppNavigator.js** - Route Caméra

```javascript
<Stack.Screen
  name="EventCamera"
  component={EventCameraScreen}
  options={{ headerShown: false }} // Plein écran pour meilleure expérience
/>
```

---

## 🔧 Installation & Configuration

### Packages Installés:
```bash
npx expo install expo-camera
```

### Dépendances Utilisées:
- `expo-camera` - Caméra native avec CameraView
- `expo-file-system` - Gestion des fichiers
- `react-native-paper` - Composants UI
- Déjà inclus: `expo-image-picker`, `expo-sharing`

### Permissions Requises:
Automatiquement gérées dans l'application:
- `CAMERA` - Accès caméra

---

## 📱 Flux Utilisateur Complet

### Scénario 1: Créateur d'Événement
```
1. HomeScreen → Bouton "Événements"
2. EventsListScreen → Bouton "+" Créer
3. CreateEventScreen → Formulaire (nom, date, heures, etc.)
4. Valider → Album auto-créé + Lien généré
5. EventDetailScreen → Copier/Partager lien
6. [Pendant l'événement] → Bouton "Capturer" apparaît
7. EventCameraScreen → Prendre photos
8. Photos sauvegardées automatiquement dans l'album
```

### Scénario 2: Participant Invité
```
1. Recevoir lien: "DIBUTA-XXXXXXXX"
2. Cliquer sur le lien → Ouvrir l'app
3. EventDetailScreen → Bouton "Participer"
4. Statut: "Confirmé"
5. [Pendant l'événement] → Bouton "Capturer" apparaît
6. EventCameraScreen → Prendre photos
7. Photos ajoutées à l'album partagé
8. Toutes les photos visibles par tous les participants
```

### Scénario 3: Capture Photo Pendant Événement
```
1. EventDetailScreen (événement actif)
2. Voir badge "EN COURS" en haut
3. Bouton "Capturer" visible (vert, gros)
4. Clic → EventCameraScreen
5. Permissions caméra demandées (première fois)
6. Interface caméra s'affiche
7. Ajuster contrôles (flash, flip)
8. Appuyer sur bouton capture (●)
9. Aperçu de la photo
10. "Enregistrer" → Photo dans album
11. Alert: "Prendre une autre photo" OU "Retour à l'événement"
```

---

## 🎨 Design & UX

### EventCameraScreen - Éléments Visuels:

#### Header (Top):
- Bouton retour (←)
- Nom de l'événement (centre)
- Sous-titre: "Capture de photos"

#### Contrôles (Droite):
- Flash toggle (🔦)

#### Badge Information (Bas):
- "📅 Les photos seront ajoutées à l'album"
- Fond semi-transparent noir

#### Actions (Bas):
- **Flip Camera** (↻) - Gauche
- **Capture** (●) - Centre, gros bouton blanc
- **Gallery** (🖼️) - Droite

#### Aperçu Photo:
- Photo plein écran
- **Reprendre** (🔄) - Bouton gauche
- **Enregistrer** (✓) - Bouton droit (vert)

### Styles & Couleurs:
```javascript
- Background: Noir (#000) pour immersion
- Boutons: Semi-transparent rgba(0,0,0,0.4)
- Capture: Blanc avec bordure noire
- Badge: rgba(0,0,0,0.6)
- Success: colors.success (vert)
```

---

## 🔄 Intégration avec Albums

### Flux de Sauvegarde:
```javascript
// 1. Photo capturée
const photo = await cameraRef.current.takePictureAsync({ quality: 0.8 });

// 2. Copie dans stockage permanent
const filename = `event_${eventId}_${Date.now()}.jpg`;
const newPath = `${FileSystem.documentDirectory}${filename}`;
await FileSystem.copyAsync({ from: photo.uri, to: newPath });

// 3. Ajout à l'album de l'événement
await addPhotoToAlbum(
  event.albumId,      // Album créé automatiquement
  userId,             // Qui a pris la photo
  newPath,            // Chemin du fichier
  `Photo de ${event.name}`,  // Description
  event.location,     // Localisation
  new Date().toISOString()   // Timestamp
);
```

### Liaison Event → Album:
- Chaque événement a un `albumId` unique
- Album créé automatiquement lors de la création de l'événement
- Toutes les photos sont centralisées dans cet album
- Participants confirmés peuvent voir toutes les photos

---

## 🔐 Sécurité & Permissions

### Vérifications Implémentées:

#### 1. Statut Participant:
```javascript
// Seuls les participants confirmés voient les boutons photo
{myParticipation?.status === 'confirmed' && (
  <FAB ... />
)}
```

#### 2. Événement Actif:
```javascript
// Caméra seulement pendant l'événement (entre startTime et endTime)
export const isEventActive = async (eventId) => {
  const now = new Date();
  return now >= startDateTime && now <= endDateTime;
};
```

#### 3. Permissions Caméra:
```javascript
const [permission, requestPermission] = useCameraPermissions();

if (!permission.granted) {
  // UI pour demander permission
  return <PermissionScreen />;
}
```

---

## 📊 Structure de Données

### Tables Impliquées:

#### family_events:
```sql
- id (UUID)
- creatorId
- name
- eventDate
- startTime / endTime
- albumId (lien vers photo_albums)
- inviteLink (DIBUTA-XXXXXXXX)
```

#### event_participants:
```sql
- id (UUID)
- eventId
- userId
- status (pending/confirmed/declined)
```

#### photo_albums:
```sql
- id (UUID)
- creatorId
- name (Photos - [Nom Événement])
- isPrivate (0 pour événements)
```

#### photos:
```sql
- id (UUID)
- albumId
- userId
- uri (chemin fichier)
- description
- location
- capturedAt
```

---

## 🧪 Tests Recommandés

### Test 1: Permissions Caméra
```
1. Ouvrir EventCameraScreen (première fois)
2. Vérifier affichage écran permission
3. Accepter permissions
4. Vérifier ouverture caméra
```

### Test 2: Capture & Sauvegarde
```
1. Créer événement (date = aujourd'hui, heure = maintenant)
2. Ouvrir EventDetailScreen
3. Vérifier badge "EN COURS"
4. Cliquer "Capturer"
5. Prendre photo
6. Confirmer sauvegarde
7. Retour → Vérifier photo dans liste
```

### Test 3: Événement Inactif
```
1. Créer événement (date future)
2. Ouvrir EventDetailScreen
3. Vérifier que bouton "Capturer" n'apparaît PAS
4. Vérifier que bouton "Galerie" est visible
```

### Test 4: Participant Non-Confirmé
```
1. Joindre événement (ne pas confirmer)
2. Ouvrir EventDetailScreen
3. Vérifier qu'AUCUN bouton photo n'apparaît
```

### Test 5: Contrôles Caméra
```
1. Ouvrir caméra
2. Tester flip avant/arrière
3. Tester flash off/on/auto
4. Tester capture
5. Tester reprendre photo
```

---

## 🐛 Résolution des Problèmes

### Erreur: "creatorId column not found"
**Solution:**
```bash
cd mobile
Remove-Item -Recurse -Force .expo
Remove-Item -Recurse -Force node_modules\.cache
npx expo start --clear
```
→ Ceci déclenche la migration automatique qui crée toutes les tables manquantes.

### Erreur: "Camera permission denied"
**Solution:**
- L'app demande automatiquement les permissions
- Sur Android: Aller dans Paramètres → Apps → DIBUTA → Permissions → Activer Caméra
- Sur iOS: Paramètres → DIBUTA → Activer Caméra

### Erreur: "Photo not saving"
**Vérifications:**
1. `event.albumId` existe
2. Utilisateur est participant confirmé
3. Permissions fichiers accordées
4. Espace disque disponible

### Bouton "Capturer" n'apparaît pas
**Causes possibles:**
1. Événement pas actif (vérifier date/heures)
2. Utilisateur pas participant confirmé
3. `eventIsActive` retourne false

---

## 🎯 Avantages du Système

### Pour les Utilisateurs:
- ✅ **Expérience native** - Caméra fluide et réactive
- ✅ **Pas de confusion** - Photos directement dans l'album événement
- ✅ **Partage instantané** - Tous les participants voient les photos
- ✅ **Interface intuitive** - Contrôles familiers (style Instagram/Snapchat)

### Pour les Développeurs:
- ✅ **Code modulaire** - Écran caméra séparé et réutilisable
- ✅ **Gestion automatique** - Permissions, sauvegarde, navigation
- ✅ **Sécurité intégrée** - Vérifications statut participant et événement actif
- ✅ **Architecture propre** - Séparation des responsabilités

### Technique:
- ✅ **Performance optimisée** - Compression 80%, traitement async
- ✅ **Stockage permanent** - FileSystem pour éviter perte de données
- ✅ **UUID unique** - Pas de conflits de noms de fichiers
- ✅ **Timestamps précis** - Tri chronologique garanti

---

## 🔮 Améliorations Futures Possibles

### Court terme:
- [ ] Filtres photo (noir & blanc, sépia, etc.)
- [ ] Mode rafale (plusieurs photos rapides)
- [ ] Zoom pinch-to-zoom
- [ ] Grille de composition

### Moyen terme:
- [ ] Vidéos courtes (15-30s)
- [ ] Stickers/texte sur photos
- [ ] Reconnaissance faciale (tagging participants)
- [ ] Partage direct sur réseaux sociaux

### Long terme (avec synchronisation):
- [ ] Upload cloud automatique
- [ ] Compression intelligente selon réseau
- [ ] Albums collaboratifs en temps réel
- [ ] Notifications push "Nouvelle photo ajoutée"

---

## 📝 Notes Importantes

### Cache & Migration:
- Le cache a été effacé pour déclencher la migration
- Les tables `family_events`, `event_participants`, etc. seront créées automatiquement
- La migration détecte les tables manquantes et les crée avec le bon schéma

### Synchronisation Future:
L'architecture est **prête pour la synchronisation en ligne**:
- UUIDs pour identifiants uniques
- Timestamps pour résolution de conflits
- Structure normalisée compatible cloud (Firebase, Supabase)

### Performance:
- Photos compressées à 80% (bon compromis qualité/taille)
- Traitement asynchrone (pas de freeze UI)
- Nettoyage automatique des fichiers temporaires

---

## 🎬 Résumé Workflow Complet

```
CRÉATEUR
========
1. Créer événement → Album auto-créé
2. Partager lien DIBUTA-XXXXXXXX
3. [Pendant événement] Capturer photos via caméra
4. Photos visibles par tous les participants

PARTICIPANT
===========
1. Recevoir lien → Ouvrir app
2. Cliquer "Participer" → Statut confirmé
3. [Pendant événement] Capturer photos via caméra
4. Photos ajoutées à album partagé
5. Voir photos des autres participants

SYSTÈME
=======
- Détection auto événement actif (date + heures)
- Permissions caméra gérées automatiquement
- Sauvegarde permanente dans FileSystem
- Liaison automatique photo → album → événement
- Interface immersive plein écran
```

---

## ✅ Checklist de Déploiement

Avant de tester en production:

- [x] expo-camera installé
- [x] EventCameraScreen créé
- [x] EventDetailScreen mis à jour (boutons FAB)
- [x] AppNavigator route ajoutée
- [x] Cache effacé (.expo, node_modules/.cache)
- [ ] Tester sur appareil physique (caméra réelle)
- [ ] Vérifier permissions Android/iOS
- [ ] Tester capture + sauvegarde
- [ ] Vérifier événement actif/inactif
- [ ] Tester participant confirmé/non-confirmé

---

## 📞 Support

En cas de problème:
1. Vérifier les logs console
2. Vérifier que le cache est effacé
3. Vérifier que les migrations sont exécutées
4. Redémarrer l'app avec `npx expo start --clear`

**Version:** 1.0.0
**Date:** 2024
**Auteur:** Expert React Native
**Système:** DIBUTA - Application Familiale Multifonctions
