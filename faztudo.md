# Estruturação do Projeto FazTudo

Com base na hierarquia fornecida, vou organizar a estrutura completa do projeto frontend e backend:

## Estrutura Frontend (React Native)

```
src/
├── App.ts
├── navigation/
│   ├── AppNavigator.ts
│   ├── AuthStackNavigator.ts
│   ├── MainTabNavigator.ts
│   ├── HomeStack.ts
│   ├── CreateStack.ts
│   ├── MessagesStack.ts
│   └── ProfileStack.ts
├── screens/
│   ├── auth/
│   │   ├── WelcomeScreen.ts
│   │   ├── LoginScreen.ts
│   │   └── RegisterScreen.ts
│   ├── main/
│   │   ├── FeedScreen.ts
│   │   └── VideoDetailScreen.ts
│   ├── create/
│   │   ├── MediaSourceSelectorScreen.ts
│   │   ├── CameraScreen.ts
│   │   ├── GalleryPickerScreen.ts
│   │   ├── CloudPickerScreen.ts
│   │   ├── VideoProcessorScreen.ts
│   │   ├── AnnouncementFormScreen.ts
│   │   └── PaymentScreen.ts
│   ├── messages/
│   │   ├── ConversationsScreen.ts
│   │   └── ChatScreen.ts
│   └── profile/
│       ├── ProfileScreen.ts
│       ├── MyAnnouncementsScreen.ts
│       ├── MyServicesScreen.ts
│       └── SettingsScreen.ts
├── components/
│   ├── common/
│   │   ├── Layout/
│   │   │   ├── Header.ts
│   │   │   ├── BottomTabBar.ts
│   │   │   └── LoadingOverlay.ts
│   │   ├── Video/
│   │   │   ├── VideoPlayer.ts
│   │   │   ├── VideoRecorder.ts
│   │   │   ├── VideoUploader.ts
│   │   │   └── VideoValidator.ts
│   │   ├── Forms/
│   │   │   ├── CategoryPicker.ts
│   │   │   ├── BudgetInput.ts
│   │   │   ├── LocationPicker.ts
│   │   │   └── ServiceTypeSelector.ts
│   │   ├── Cards/
│   │   │   ├── AnnouncementCard.ts
│   │   │   ├── ProfessionalCard.ts
│   │   │   └── ServiceCard.ts
│   │   ├── Modals/
│   │   │   ├── ErrorModal.ts
│   │   │   ├── ConfirmationModal.ts
│   │   │   └── FiltersModal.ts
│   │   └── UI/
│   │       ├── CustomButton.ts
│   │       ├── CustomInput.ts
│   │       ├── RatingStars.ts
│   │       └── ProgressBar.ts
│   └── context/
│       ├── AuthProvider.ts
│       ├── VideoProvider.ts
│       ├── PaymentProvider.ts
│       └── NotificationProvider.ts
├── services/
│   ├── api.ts
│   ├── auth.ts
│   ├── video.ts
│   ├── payment.ts
│   └── notifications.ts
├── utils/
│   ├── validators.ts
│   ├── formatters.ts
│   └── constants.ts
└── assets/
    ├── images/
    ├── icons/
    └── videos/
```

## Estrutura Backend (Microserviços)

```
backend/
├── api-gateway/
│   ├── src/
│   │   ├── index.ts
│   │   ├── routes/
│   │   │   ├── auth.ts
│   │   │   ├── videos.ts
│   │   │   ├── matches.ts
│   │   │   ├── payments.ts
│   │   │   ├── chat.ts
│   │   │   └── notifications.ts
│   │   └── middleware/
│   │       ├── authentication.ts
│   │       └── authorization.ts
│   ├── package.tson
│   └── Dockerfile
├── auth-service/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── AuthController.ts
│   │   │   └── UserController.ts
│   │   ├── models/
│   │   │   ├── User.ts
│   │   │   └── Session.ts
│   │   ├── middleware/
│   │   │   ├── Authentication.ts
│   │   │   └── Authorization.ts
│   │   ├── utils/
│   │   │   ├── PasswordHasher.ts
│   │   │   └── TokenManager.ts
│   │   └── index.ts
│   ├── package.tson
│   └── Dockerfile
├── video-service/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── VideoUploadController.ts
│   │   │   ├── VideoProcessingController.ts
│   │   │   └── FeedController.ts
│   │   ├── models/
│   │   │   ├── Announcement.ts
│   │   │   └── VideoMetadata.ts
│   │   ├── processing/
│   │   │   ├── VideoTranscoder.ts
│   │   │   ├── ThumbnailGenerator.ts
│   │   │   └── VideoValidator.ts
│   │   ├── storage/
│   │   │   ├── CloudStorageAdapter.ts
│   │   │   └── CacheManager.ts
│   │   └── index.ts
│   ├── package.tson
│   └── Dockerfile
├── matching-service/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── MatchController.ts
│   │   │   └── InterestController.ts
│   │   ├── models/
│   │   │   ├── ServiceMatch.ts
│   │   │   └── ProfessionalInterest.ts
│   │   ├── algorithms/
│   │   │   ├── LocationBasedMatcher.ts
│   │   │   ├── CategoryBasedMatcher.ts
│   │   │   └── ReputationBasedMatcher.ts
│   │   ├── notifications/
│   │   │   ├── InterestNotifier.ts
│   │   │   └── MatchNotifier.ts
│   │   └── index.ts
│   ├── package.tson
│   └── Dockerfile
├── payment-service/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── PaymentController.ts
│   │   │   └── TransactionController.ts
│   │   ├── models/
│   │   │   ├── Transaction.ts
│   │   │   └── EscrowAccount.ts
│   │   ├── processors/
│   │   │   ├── PaymentProcessor.ts
│   │   │   ├── EscrowManager.ts
│   │   │   └── RefundProcessor.ts
│   │   ├── integrations/
│   │   │   ├── PIXIntegration.ts
│   │   │   ├── CreditCardIntegration.ts
│   │   │   └── BankingIntegration.ts
│   │   └── index.ts
│   ├── package.tson
│   └── Dockerfile
├── chat-service/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── ConversationController.ts
│   │   │   └── MessageController.ts
│   │   ├── models/
│   │   │   ├── Conversation.ts
│   │   │   └── Message.ts
│   │   ├── realtime/
│   │   │   ├── WebSocketManager.ts
│   │   │   └── MessageBroker.ts
│   │   ├── storage/
│   │   │   ├── MessageStore.ts
│   │   │   └── AttachmentHandler.ts
│   │   └── index.ts
│   ├── package.tson
│   └── Dockerfile
├── notification-service/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── NotificationController.ts
│   │   │   └── PreferenceController.ts
│   │   ├── models/
│   │   │   ├── Notification.ts
│   │   │   └── UserPreference.ts
│   │   ├── channels/
│   │   │   ├── PushNotifier.ts
│   │   │   ├── EmailNotifier.ts
│   │   │   └── SMSNotifier.ts
│   │   ├── templates/
│   │   │   ├── NotificationTemplates.ts
│   │   │   └── LocalizationManager.ts
│   │   └── index.ts
│   ├── package.tson
│   └── Dockerfile
├── database/
│   ├── postgresql/
│   │   ├── migrations/
│   │   ├── seeders/
│   │   └── models/
│   └── redis/
│       └── config.ts
├── message-queue/
│   ├── video-processing-queue.ts
│   ├── notification-queue.ts
│   └── payment-processing-queue.ts
└── docker-compose.yml
```

## Estrutura de Banco de Dados

### PostgreSQL Schema

```sql
-- Tabela de usuários
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(255),
    user_type VARCHAR(20) CHECK (user_type IN ('client', 'professional')),
    avatar_url VARCHAR(500),
    phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tabela de anúncios
CREATE TABLE announcements (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    title VARCHAR(255) NOT NULL,
    description TEXT,
    video_url VARCHAR(500) NOT NULL,
    thumbnail_url VARCHAR(500),
    budget DECIMAL(10,2) NOT NULL,
    category VARCHAR(100) NOT NULL,
    location GEOGRAPHY(POINT),
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tabela de matches/interesses
CREATE TABLE service_matches (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    announcement_id UUID REFERENCES announcements(id),
    professional_id UUID REFERENCES users(id),
    status VARCHAR(20) DEFAULT 'interested',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tabela de transações
CREATE TABLE transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    service_match_id UUID REFERENCES service_matches(id),
    amount DECIMAL(10,2) NOT NULL,
    status VARCHAR(20) DEFAULT 'reserved',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP
);

-- Tabela de conversas
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    announcement_id UUID REFERENCES announcements(id),
    client_id UUID REFERENCES users(id),
    professional_id UUID REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tabela de mensagens
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID REFERENCES conversations(id),
    sender_id UUID REFERENCES users(id),
    content TEXT NOT NULL,
    message_type VARCHAR(20) DEFAULT 'text',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Configuração do Docker

```yaml
# docker-compose.yml
version: '3.8'
services:
  postgres:
    image: postgres:14
    environment:
      POSTGRES_DB: faztudo
      POSTGRES_USER: faztudo
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  api-gateway:
    build: ./api-gateway
    ports:
      - "3000:3000"
    depends_on:
      - auth-service
      - video-service
      - matching-service
      - payment-service
      - chat-service
      - notification-service

  auth-service:
    build: ./auth-service
    ports:
      - "3001:3001"
    depends_on:
      - postgres

  video-service:
    build: ./video-service
    ports:
      - "3002:3002"
    depends_on:
      - postgres
      - redis

  # ... configurações similares para os outros serviços

volumes:
  postgres_data:
  redis_data:
```

## Scripts de Desenvolvimento

### Frontend (React Native)
```json
{
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios",
    "web": "expo start --web",
    "build:android": "expo build:android",
    "build:ios": "expo build:ios",
    "test": "jest",
    "lint": "eslint src/**/*.ts"
  }
}
```

### Backend (Cada microserviço)
```json
{
  "scripts": {
    "start": "node src/index.ts",
    "dev": "nodemon src/index.ts",
    "test": "jest",
    "lint": "eslint src/**/*.ts",
    "migrate": "knex migrate:latest",
    "seed": "knex seed:run"
  }
}
```
