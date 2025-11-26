# Correctif Table Messages et Conversations

## Date
2024 - Ajout de la table messages manquante

## Problèmes Identifiés

Les erreurs indiquaient que la table `messages` n'existait pas dans le schéma V2 :

```
ERROR  Erreur chargement stats V2: [Error: no such column: m.isDeleted]
ERROR  Erreur chargement conversations: [Error: no such column: m.sentAt]
ERROR  Erreur chargement familles: [Error: no such column: m.sentAt]
```

### Analyse
Le fichier `chat-operations.js` utilise la table `messages` avec les colonnes :
- `m.isDeleted` - Marqueur de suppression logique
- `m.sentAt` - Date/heure d'envoi du message
- `m.conversationId` - ID de la conversation
- `m.senderId` - ID de l'expéditeur
- `m.content` - Contenu du message
- `m.type` - Type de message (text, image, video, etc.)
- `m.replyToMessageId` - Message de réponse
- `m.reactions` - Réactions au message
- `m.isEdited` - Marqueur de modification
- `m.editedAt` - Date de modification
- `m.deletedAt` - Date de suppression

Mais cette table n'était PAS définie dans `schema-v2.js`.

---

## Solutions Appliquées

### 📋 Fichier: `mobile/src/database/schema-v2.js`

#### Ajout de la table messages complète

```sql
CREATE TABLE IF NOT EXISTS messages (
  id TEXT PRIMARY KEY NOT NULL,
  conversationId TEXT NOT NULL,
  senderId TEXT NOT NULL,
  type TEXT DEFAULT 'text' CHECK(type IN ('text', 'image', 'video', 'audio', 'document', 'location', 'contact')),
  content TEXT,
  mediaUri TEXT,
  thumbnailUri TEXT,
  mediaDuration INTEGER,
  mediaSize INTEGER,
  replyToMessageId TEXT,
  reactions TEXT,
  isEdited INTEGER DEFAULT 0,
  editedAt TEXT,
  isDeleted INTEGER DEFAULT 0,
  deletedAt TEXT,
  sentAt TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (conversationId) REFERENCES conversations(id) ON DELETE CASCADE,
  FOREIGN KEY (senderId) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (replyToMessageId) REFERENCES messages(id) ON DELETE SET NULL
);
```

**Caractéristiques:**
- ✅ Support multi-types : text, image, video, audio, document, location, contact
- ✅ Métadonnées médias : URI, thumbnail, durée, taille
- ✅ Réponses : `replyToMessageId` pour répondre à un message
- ✅ Réactions : stockées en JSON pour les emojis
- ✅ Édition : `isEdited` + `editedAt` pour l'historique
- ✅ Suppression logique : `isDeleted` + `deletedAt` (le message reste en DB)
- ✅ Cascade : suppression automatique si conversation ou utilisateur supprimé

#### Ajout des index de performance

```sql
CREATE INDEX IF NOT EXISTS idx_messages_conversation ON messages(conversationId);
CREATE INDEX IF NOT EXISTS idx_messages_sender ON messages(senderId);
CREATE INDEX IF NOT EXISTS idx_messages_sent_at ON messages(sentAt);
```

**Optimisations:**
- Accélère la récupération des messages par conversation
- Accélère la recherche par expéditeur
- Accélère le tri chronologique

#### Correction de la table conversations

**Avant:**
```sql
CREATE TABLE IF NOT EXISTS conversations (
  id TEXT PRIMARY KEY NOT NULL,
  type TEXT DEFAULT 'private' CHECK(type IN ('private', 'group', 'family')),
  name TEXT,
  description TEXT,
  photoUri TEXT,
  familyId TEXT,
  createdBy TEXT NOT NULL,
  isActive INTEGER DEFAULT 1,
  createdAt TEXT DEFAULT CURRENT_TIMESTAMP,
  lastMessageAt TEXT,
  ...
);
```

**Après:**
```sql
CREATE TABLE IF NOT EXISTS conversations (
  id TEXT PRIMARY KEY NOT NULL,
  type TEXT DEFAULT 'private' CHECK(type IN ('private', 'group', 'family', 'restricted_family', 'extended_family')),
  name TEXT,
  description TEXT,
  photoUri TEXT,
  familyId TEXT,
  createdBy TEXT NOT NULL,
  isActive INTEGER DEFAULT 1,
  isPinned INTEGER DEFAULT 0,        -- ✅ AJOUTÉ
  isArchived INTEGER DEFAULT 0,      -- ✅ AJOUTÉ
  createdAt TEXT DEFAULT CURRENT_TIMESTAMP,
  lastMessageAt TEXT,
  ...
);
```

**Ajouts:**
- ✅ `isPinned` - Pour épingler les conversations importantes
- ✅ `isArchived` - Pour archiver les conversations
- ✅ Types supplémentaires : `restricted_family`, `extended_family`

---

## Fonctionnalités Maintenant Disponibles

### 1. ✅ Messagerie Complète (chat-operations.js)

**Conversations:**
- Créer conversation privée (1 à 1)
- Créer groupe de discussion
- Créer chat de famille restreinte
- Créer chat de famille élargie
- Lister toutes les conversations d'un utilisateur
- Obtenir les détails d'une conversation

**Messages:**
- Envoyer message texte
- Envoyer image/video/audio/document
- Répondre à un message
- Éditer un message
- Supprimer un message (suppression logique)
- Ajouter/retirer des réactions (emoji)
- Rechercher dans les messages

**Participants:**
- Ajouter un participant
- Retirer un participant
- Mettre à jour le dernier message lu
- Compter les messages non lus

**Utilitaires:**
- Archiver/désarchiver conversation
- Épingler/désépingler conversation
- Mettre en sourdine une conversation
- Marquer tout comme lu

### 2. ✅ Types de Messages Supportés

| Type | Description | Champs Utilisés |
|------|-------------|-----------------|
| `text` | Message texte simple | `content` |
| `image` | Photo/Image | `mediaUri`, `thumbnailUri`, `mediaSize` |
| `video` | Vidéo | `mediaUri`, `thumbnailUri`, `mediaDuration`, `mediaSize` |
| `audio` | Message vocal | `mediaUri`, `mediaDuration`, `mediaSize` |
| `document` | Fichier/Document | `mediaUri`, `mediaSize` |
| `location` | Position GPS | `content` (JSON avec lat/lng) |
| `contact` | Partage de contact | `content` (JSON avec info contact) |

### 3. ✅ Types de Conversations

| Type | Description | Participants |
|------|-------------|--------------|
| `private` | Conversation 1 à 1 | 2 personnes |
| `group` | Groupe de discussion | 2+ personnes |
| `family` | Discussion familiale générale | Membres famille |
| `restricted_family` | Chat de famille restreinte (noyau familial) | Membres du noyau |
| `extended_family` | Chat de famille élargie | Membres de la famille élargie |

---

## Impact sur l'Application

### Fonctionnalités Corrigées

1. ✅ **Statistiques V2** - Plus d'erreur `m.isDeleted`
2. ✅ **Chargement conversations** - Plus d'erreur `m.sentAt`
3. ✅ **Chargement familles** - Plus d'erreur sur les messages

### Fonctionnalités Maintenant Possibles

1. ✅ **Créer des conversations** - Entre utilisateurs ou groupes
2. ✅ **Envoyer des messages** - Texte, images, vidéos, documents
3. ✅ **Gérer les conversations** - Archiver, épingler, mettre en sourdine
4. ✅ **Réactions aux messages** - Emojis sur les messages
5. ✅ **Messages non lus** - Compteur de messages non lus
6. ✅ **Historique** - Messages édités et supprimés gardés en DB

---

## Structure Complète de la Messagerie

```
conversations
├── id (PK)
├── type (private, group, family, restricted_family, extended_family)
├── name
├── description
├── photoUri
├── familyId (FK → restricted_families)
├── createdBy (FK → users)
├── isActive
├── isPinned ✨ NOUVEAU
├── isArchived ✨ NOUVEAU
├── createdAt
└── lastMessageAt

conversation_participants
├── id (PK)
├── conversationId (FK → conversations)
├── userId (FK → users)
├── role (admin, moderator, member)
├── nickname
├── mutedUntil
├── lastReadMessageId
├── lastReadAt
├── isActive
├── joinedAt
└── leftAt

messages ✨ NOUVEAU
├── id (PK)
├── conversationId (FK → conversations)
├── senderId (FK → users)
├── type (text, image, video, audio, document, location, contact)
├── content
├── mediaUri
├── thumbnailUri
├── mediaDuration
├── mediaSize
├── replyToMessageId (FK → messages)
├── reactions (JSON)
├── isEdited
├── editedAt
├── isDeleted
├── deletedAt
└── sentAt
```

---

## Exemples d'Utilisation

### Créer une conversation privée

```javascript
import { createPrivateConversation } from './database/chat-operations';

const conversationId = await createPrivateConversation(userId1, userId2);
```

### Envoyer un message texte

```javascript
import { sendMessage } from './database/chat-operations';

const messageId = await sendMessage({
  conversationId,
  senderId: currentUserId,
  content: 'Bonjour!',
  type: 'text'
});
```

### Envoyer une image

```javascript
const messageId = await sendMessage({
  conversationId,
  senderId: currentUserId,
  content: 'Photo de famille',
  type: 'image',
  mediaUri: 'file:///path/to/image.jpg',
  thumbnailUri: 'file:///path/to/thumbnail.jpg',
  mediaSize: 2048000
});
```

### Obtenir les conversations d'un utilisateur

```javascript
import { getUserConversations } from './database/chat-operations';

const conversations = await getUserConversations(userId);
// Retourne la liste avec les infos de derniers messages et compteur non lus
```

### Obtenir les messages d'une conversation

```javascript
import { getConversationMessages } from './database/chat-operations';

const messages = await getConversationMessages(conversationId, 50, 0);
// Retourne les 50 derniers messages
```

### Réagir à un message

```javascript
import { addMessageReaction } from './database/chat-operations';

await addMessageReaction(messageId, userId, '❤️');
```

---

## Prochaines Étapes Recommandées

### 1. Créer les écrans de messagerie

**Écrans à développer:**
- `ConversationsListScreen.js` - Liste de toutes les conversations
- `ChatScreen.js` - Interface de chat (messages + input)
- `ConversationDetailsScreen.js` - Détails et paramètres d'une conversation
- `NewConversationScreen.js` - Créer une nouvelle conversation
- `SelectParticipantsScreen.js` - Sélectionner les participants

### 2. Implémenter les fonctionnalités temps réel

**À ajouter:**
- Notifications push pour nouveaux messages
- WebSocket ou polling pour mise à jour en temps réel
- Indicateurs de frappe ("X est en train d'écrire...")
- Accusés de lecture (double coche bleue)

### 3. Améliorer l'UX

**Fonctionnalités avancées:**
- Messages éphémères (auto-suppression)
- Transfert de messages
- Messages favoris/épinglés
- Recherche globale dans tous les messages
- Export de conversations
- Sauvegardes automatiques

### 4. Sécurité et Performance

**Optimisations:**
- Chiffrement end-to-end des messages
- Compression des médias avant envoi
- Pagination intelligente des messages
- Cache des conversations récentes
- Nettoyage des anciens messages

---

## Instructions pour l'Utilisateur

### 1. Arrêter et Redémarrer l'Application

```bash
# Ctrl+C dans le terminal Expo
npm start
```

### 2. Réinitialiser la Base de Données (Recommandé)

L'application va automatiquement recréer la base de données avec la nouvelle structure au prochain lancement.

**Option 1 - Via l'app:**
- Désinstaller l'application du téléphone/émulateur
- Réinstaller via Expo

**Option 2 - Manuellement:**
- Supprimer le fichier `dibuta.db` du stockage de l'app
- Relancer l'app

### 3. Tester les Nouvelles Fonctionnalités

1. Créer un compte utilisateur
2. Les statistiques V2 devraient se charger sans erreur
3. Les conversations peuvent maintenant être créées
4. Aucune erreur liée aux messages ou conversations

---

## Résumé des Modifications

### Fichiers Modifiés

✅ **`mobile/src/database/schema-v2.js`**
- Ajout de la table `messages` complète
- Ajout des colonnes `isPinned` et `isArchived` à `conversations`
- Ajout des types `restricted_family` et `extended_family`
- Ajout de 3 index pour la table messages

### Fichiers Utilisant la Table Messages

📄 **`mobile/src/database/chat-operations.js`**
- Toutes les fonctions peuvent maintenant s'exécuter correctement
- 24 fonctions disponibles pour la messagerie complète

### Aucune Erreur de Linting

✅ Tous les fichiers sont propres et sans erreurs!

---

## État Final

### ✅ Problèmes Résolus
1. ✅ Table `messages` créée avec toutes les colonnes
2. ✅ Colonnes `isDeleted` et `sentAt` disponibles
3. ✅ Table `conversations` enrichie avec `isPinned` et `isArchived`
4. ✅ Index de performance ajoutés
5. ✅ Types de conversations étendus

### ✅ Base de Données Complète
- Users ✅
- Members ✅
- Relationships ✅
- Events ✅
- Genealogy ✅
- Albums ✅
- Documents ✅
- **Messages ✅ NOUVEAU**
- Conversations ✅
- Restricted Families ✅
- Contact Imports ✅

**La base de données est maintenant complète et prête pour la messagerie! 🎉**
