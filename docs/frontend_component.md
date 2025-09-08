# Hierarquia de Componentes Frontend e Backend

Esta hierarquia organiza todos os componentes frontend e backend de forma lógica e escalável, facilitando o desenvolvimento, manutenção e expansão da plataforma. A estrutura modular permite que diferentes times trabalhem em componentes específicos sem interferências, enquanto a clara separação de preocupações garante a consistência e confiabilidade do sistema como um todo.

## Árvore Hierárquica do Frontend (React Native)

```
App (Root Component)
├── NavigationContainer
│   ├── AuthStackNavigator (para usuários não autenticados)
│   │   ├── WelcomeScreen
│   │   ├── LoginScreen
│   │   └── RegisterScreen
│   └── MainTabNavigator (para usuários autenticados)
│       ├── HomeStack
│       │   ├── FeedScreen
│       │   └── VideoDetailScreen
│       ├── CreateStack
│       │   ├── MediaSourceSelectorScreen
│       │   ├── CameraScreen
│       │   ├── GalleryPickerScreen
│       │   ├── CloudPickerScreen
│       │   ├── VideoProcessorScreen
│       │   ├── AnnouncementFormScreen
│       │   └── PaymentScreen
│       ├── MessagesStack
│       │   ├── ConversationsScreen
│       │   └── ChatScreen
│       └── ProfileStack
│           ├── ProfileScreen
│           ├── MyAnnouncementsScreen
│           ├── MyServicesScreen
│           └── SettingsScreen
├── ContextProviders
│   ├── AuthProvider
│   ├── VideoProvider
│   ├── PaymentProvider
│   └── NotificationProvider
└── CommonComponents
    ├── Layout
    │   ├── Header
    │   ├── BottomTabBar
    │   └── LoadingOverlay
    ├── Video
    │   ├── VideoPlayer
    │   ├── VideoRecorder
    │   ├── VideoUploader
    │   └── VideoValidator
    ├── Forms
    │   ├── CategoryPicker
    │   ├── BudgetInput
    │   ├── LocationPicker
    │   └── ServiceTypeSelector
    ├── Cards
    │   ├── AnnouncementCard
    │   ├── ProfessionalCard
    │   └── ServiceCard
    ├── Modals
    │   ├── ErrorModal
    │   ├── ConfirmationModal
    │   └── FiltersModal
    └── UI
        ├── CustomButton
        ├── CustomInput
        ├── RatingStars
        └── ProgressBar
```

## Árvore Hierárquica do Backend (Microserviços)

```
Backend (API Gateway)
├── Auth Service
│   ├── Controllers
│   │   ├── AuthController
│   │   └── UserController
│   ├── Models
│   │   ├── User
│   │   └── Session
│   ├── Middleware
│   │   ├── Authentication
│   │   └── Authorization
│   └── Utilities
│       ├── PasswordHasher
│       └── TokenManager
├── Video Service
│   ├── Controllers
│   │   ├── VideoUploadController
│   │   ├── VideoProcessingController
│   │   └── FeedController
│   ├── Models
│   │   ├── Announcement
│   │   └── VideoMetadata
│   ├── Processing
│   │   ├── VideoTranscoder
│   │   ├── ThumbnailGenerator
│   │   └── VideoValidator
│   └── Storage
│       ├── CloudStorageAdapter
│       └── CacheManager
├── Matching Service
│   ├── Controllers
│   │   ├── MatchController
│   │   └── InterestController
│   ├── Models
│   │   ├── ServiceMatch
│   │   └── ProfessionalInterest
│   ├── Algorithms
│   │   ├── LocationBasedMatcher
│   │   ├── CategoryBasedMatcher
│   │   └── ReputationBasedMatcher
│   └── Notifications
│       ├── InterestNotifier
│       └── MatchNotifier
├── Payment Service
│   ├── Controllers
│   │   ├── PaymentController
│   │   └── TransactionController
│   ├── Models
│   │   ├── Transaction
│   │   └── EscrowAccount
│   ├── Processors
│   │   ├── PaymentProcessor
│   │   ├── EscrowManager
│   │   └── RefundProcessor
│   └── Integrations
│       ├── PIXIntegration
│       ├── CreditCardIntegration
│       └── BankingIntegration
├── Chat Service
│   ├── Controllers
│   │   ├── ConversationController
│   │   └── MessageController
│   ├── Models
│   │   ├── Conversation
│   │   └── Message
│   ├── RealTime
│   │   ├── WebSocketManager
│   │   └── MessageBroker
│   └── Storage
│       ├── MessageStore
│       └── AttachmentHandler
├── Notification Service
│   ├── Controllers
│   │   ├── NotificationController
│   │   └── PreferenceController
│   ├── Models
│   │   ├── Notification
│   │   └── UserPreference
│   ├── Channels
│   │   ├── PushNotifier
│   │   ├── EmailNotifier
│   │   └── SMSNotifier
│   └── Templates
│       ├── NotificationTemplates
│       └── LocalizationManager
└── Database Layer
    ├── PostgreSQL Database
    │   ├── Users Schema
    │   ├── Videos Schema
    │   ├── Transactions Schema
    │   └── Messages Schema
    ├── Redis Cache
    │   ├── Session Store
    │   ├── Feed Cache
    │   └── Real-time Data
    └── Message Queue
        ├── Video Processing Queue
        ├── Notification Queue
        └── Payment Processing Queue
```

## Detalhamento dos Componentes Principais

### Frontend - Componentes de Tela Principais

1. **FeedScreen**
   - VideoFeed (FlatList de vídeos)
   - VideoPlayer (componente para cada item)
   - VideoOverlay (informações sobre o anúncio)
   - FilterBar (filtros por categoria, localização, etc.)

2. **MediaSourceSelectorScreen**
   - SourceOptionCard (opções: Câmera, Galeria, Nuvem)
   - PermissionHandler (gerenciamento de permissões)
   - SourceInstructions (instruções por tipo de fonte)

3. **VideoProcessorScreen**
   - VideoPreview (pré-visualização do vídeo)
   - VideoValidator (validação de duração, qualidade)
   - CompressionSettings (opções de compressão)
   - MetadataExtractor (extrai metadados do vídeo)

4. **AnnouncementFormScreen**
   - CategorySelector (seleção de categoria)
   - BudgetInput (campo de orçamento)
   - LocationPicker (seleção de localização)
   - DescriptionInput (campo de descrição)
   - ServiceSpecificFields (campos específicos por categoria)

### Backend - Serviços Principais

1. **Video Processing Controller**
   - UploadHandler (gerencia uploads de diferentes fontes)
   - FormatValidator (valida formatos de vídeo)
   - DurationChecker (verifica duração do vídeo)
   - QualityAnalyzer (analisa qualidade do vídeo)

2. **Matching Algorithm**
   - LocationFilter (filtra por proximidade geográfica)
   - CategoryMatcher (correspondência por categoria)
   - ReputationScorer (pontua com base na reputação)
   - AvailabilityChecker (verifica disponibilidade)

3. **Payment Escrow System**
   - FundReserver (reserva valores para anúncios)
   - PaymentReleaser (libera pagamentos após aprovação)
   - DisputeHandler (gerencia disputas e contraprovas)
   - RefundProcessor (processa reembolsos)

4. **Real-time Chat System**
   - MessageDispatcher (envia mensagens em tempo real)
   - ConversationManager (gerencia threads de conversa)
   - AttachmentHandler (lida com anexos de mídia)
   - TypingIndicator (mostra quando usuário está digitando)
