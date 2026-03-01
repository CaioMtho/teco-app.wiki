# TECO: Estrutura de Pastas do Projeto Flutter (Feature-First)

Esta seção apresenta a estrutura de pastas proposta para o projeto Flutter do **TECO**, seguindo a abordagem **Feature-First**. Esta organização visa modularizar o código, tornando-o mais fácil de entender, manter e escalar.

```
lib/
├── core/
│   ├── constants/             # Constantes globais (API keys, URLs, etc.)
│   │   └── app_constants.dart
│   ├── errors/                # Definições de erros e exceções customizadas
│   │   └── exceptions.dart
│   ├── services/              # Serviços globais (ex: SupabaseClient, Notificações)
│   │   └── supabase_service.dart
│   ├── utils/                 # Funções utilitárias e helpers genéricos
│   │   └── date_formatter.dart
│   └── widgets/               # Widgets reutilizáveis e genéricos (ex: AppBar customizada)
│       └── custom_app_bar.dart
├── features/                  # Módulos de funcionalidades específicas
│   ├── auth/                  # Autenticação (Login, Cadastro, Perfil)
│   │   ├── data/
│   │   │   ├── datasources/   # Fontes de dados (ex: AuthRemoteDataSource)
│   │   │   └── repositories/  # Implementações de repositórios
│   │   ├── domain/
│   │   │   ├── entities/      # Modelos de dados (ex: UserEntity)
│   │   │   ├── repositories/  # Contratos de repositórios
│   │   │   └── usecases/      # Regras de negócio (ex: SignInUseCase)
│   │   └── presentation/
│   │       ├── pages/         # Telas da funcionalidade (ex: LoginPage, ProfilePage)
│   │       ├── providers/     # Gerenciamento de estado (Riverpod/Bloc)
│   │       └── widgets/       # Widgets específicos da funcionalidade
│   ├── requests/              # Criação, listagem e detalhes de solicitações
│   │   ├── data/
│   │   ├── domain/
│   │   └── presentation/
│   ├── proposals/             # Envio, listagem e detalhes de propostas
│   │   ├── data/
│   │   ├── domain/
│   │   └── presentation/
│   ├── chat/                  # Funcionalidade de chat em tempo real
│   │   ├── data/
│   │   ├── domain/
│   │   └── presentation/
│   ├── payments/              # Processamento de pagamentos e escrow
│   │   ├── data/
│   │   ├── domain/
│   │   └── presentation/
│   ├── reviews/               # Avaliações e feedback
│   │   ├── data/
│   │   ├── domain/
│   │   └── presentation/
│   └── disputes/              # Gestão de disputas
│       ├── data/
│       ├── domain/
│       └── presentation/
├── main.dart                  # Ponto de entrada da aplicação
└── app.dart                   # Widget principal da aplicação, configuração de rotas
```

### Explicação da Estrutura:

*   **`lib/core/`**: Contém código que é global e não pertence a nenhuma funcionalidade específica. Isso inclui constantes, utilitários, serviços base (como o `SupabaseService` que encapsula a inicialização do cliente Supabase) e widgets genéricos que podem ser reutilizados em qualquer parte da aplicação.

*   **`lib/features/`**: Este é o coração da abordagem Feature-First. Cada subpasta aqui representa uma funcionalidade independente do aplicativo (ex: `auth`, `requests`, `chat`). Dentro de cada funcionalidade, a estrutura é dividida em:
    *   **`data/`**: Responsável por como os dados são obtidos e armazenados. Inclui `datasources` (que interagem diretamente com APIs, bancos de dados, etc.) e `repositories` (implementações concretas dos contratos definidos no `domain`).
    *   **`domain/`**: Contém a lógica de negócio pura, independente de qualquer framework ou tecnologia. Inclui `entities` (modelos de dados), `repositories` (interfaces/contratos que definem o que os repositórios devem fazer) e `usecases` (regras de negócio específicas).
    *   **`presentation/`**: Lida com a interface do usuário. Inclui `pages` (telas completas), `providers` (gerenciamento de estado, como Riverpod ou Bloc) e `widgets` (componentes de UI específicos daquela funcionalidade).

*   **`main.dart`**: O arquivo principal que inicializa o aplicativo Flutter.

*   **`app.dart`**: Onde a configuração global do aplicativo é feita, como a definição de temas, rotas (utilizando GoRouter, por exemplo) e injeção de dependências globais.

Esta estrutura promove a separação de responsabilidades, facilita a navegação no código e permite que diferentes desenvolvedores trabalhem em funcionalidades distintas com mínima interferência, acelerando o desenvolvimento e a manutenção do **TECO**.
