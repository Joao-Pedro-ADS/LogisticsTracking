# Sistema de rastreabilidade logística

Aplicação para acompanhar caixas e veículos de uma distribuidora fictícia durante o recebimento, carregamento, expedição, entrega e retorno de mercadorias.

O sistema combina uma interface administrativa web com um aplicativo móvel para as operações de campo. Desenvolvido como Projeto Integrado Multidisciplinar IV de Análise e Desenvolvimento de Sistemas (UNIP, 2026).

## Funcionalidades

- Recebimento e entrada de mercadorias.
- Organização de pedidos e carregamentos.
- Registro de saída e retorno de veículos pela portaria.
- Acompanhamento de entregas e movimentações de caixas.
- Acesso por perfil de usuário.

## Arquitetura

```mermaid
flowchart TD
    Mobile["Flutter — operações de campo"] --> API["ASP.NET Core — Minimal API"]
    Web["ASP.NET Core MVC — administração"] --> Core["Pim.Core — entidades, serviços e dados"]
    API --> Core
    Core --> DB[(SQL Server)]
```

| Diretório | Responsabilidade |
| --- | --- |
| `src/Pim.Core` | Entidades, serviços de negócio, EF Core e migrations |
| `src/Pim.Web` | Interface administrativa ASP.NET Core MVC |
| `src/Pim.Api` | API REST com autenticação JWT e documentação OpenAPI |
| `app` | Aplicativo Flutter para operações logísticas |
| `testes` | Verificações de ponta a ponta e scripts de latência |

A API e a aplicação web compartilham serviços do núcleo para reutilizar regras de negócio entre as interfaces.

## Tecnologias

C#, .NET 10, ASP.NET Core MVC, Minimal API, Entity Framework Core, SQL Server, JWT, Flutter e Docker.

## Execução local

Requisitos: SDK .NET 10, Docker Compose e Flutter (para o aplicativo).

```bash
docker compose up -d
dotnet run --project src/Pim.Web
```

Em outro terminal:

```bash
dotnet run --project src/Pim.Api
```

Para executar o aplicativo:

```bash
cd app
flutter pub get
flutter run
```

Configure o endereço da API conforme o dispositivo ou emulador utilizado. Revise as configurações de banco e JWT antes de executar; os valores versionados destinam-se à demonstração local.

A aplicação inicializa o banco e os dados de demonstração. A documentação OpenAPI está disponível na API.

## Testes

A partir da raiz, em um ambiente com Bash:

```bash
./testes/rodar.sh web
./testes/rodar.sh api
./testes/rodar.sh latencia
```

Os scripts documentados verificam fluxos web e API e medem percentis de latência (p50, p95 e p99). O projeto também inclui testes no aplicativo Flutter. Os resultados dependem do ambiente e devem ser obtidos executando os testes localmente.

## Escopo

Projeto acadêmico de demonstração. As configurações de desenvolvimento, dados de teste e autenticação precisam ser revisados antes de qualquer implantação pública.
