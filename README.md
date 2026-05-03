# MvcMovie

MvcMovie é uma aplicação ASP.NET Core MVC para gerenciamento de um catálogo de filmes. O projeto demonstra uma estrutura MVC tradicional com Entity Framework Core, SQL Server LocalDB, views Razor fortemente tipadas, validações no modelo, dados iniciais e filtros por título e gênero.

## Funcionalidades

- Listagem de filmes
- Cadastro, edição, visualização e exclusão de filmes
- Filtro por título
- Filtro por gênero
- Views Razor fortemente tipadas
- Integração com Entity Framework Core
- Persistência em SQL Server LocalDB
- Validação de dados com Data Annotations
- Carga inicial de dados com seed
- Campos de título, data de lançamento, gênero, preço e classificação indicativa

## Tecnologias Utilizadas

- ASP.NET Core MVC
- .NET 10
- Entity Framework Core 10
- SQL Server LocalDB
- Razor Views
- Bootstrap, conforme o layout padrão do template MVC

## Estrutura do Projeto

```text
MvcMovie/
├── Controllers/              # Controllers gerados pelo template MVC
├── Data/                     # DbContext do Entity Framework Core
├── Models/                   # Modelos, view models, seed data e MoviesController
├── Views/                    # Views Razor
│   ├── Home/
│   ├── Movies/
│   └── Shared/
├── wwwroot/                  # Arquivos estáticos
├── appsettings.json          # Configurações da aplicação
├── Program.cs                # Configuração da aplicação, serviços e rotas
└── MvcMovie.csproj           # Arquivo do projeto e referências de pacotes
```

Observação: o arquivo `MoviesController.cs` está atualmente localizado na pasta `Models/`. Em uma aplicação ASP.NET Core MVC convencional, controllers geralmente ficam em `Controllers/`; ainda assim, o ASP.NET Core descobre controllers pelo tipo da classe, não apenas pelo nome da pasta.

## Requisitos

- .NET 10 SDK
- SQL Server LocalDB
- Visual Studio 2026, Visual Studio Code ou outro editor compatível com .NET

## Configuração

A string de conexão está configurada em `MvcMovie/appsettings.json`:

```json
"ConnectionStrings": {
  "MvcMovieContext": "Server=(localdb)\\mssqllocaldb;Database=MvcMovieContext-807f2b86-c537-4fb4-8ec7-764dc19dfc77;Trusted_Connection=True;MultipleActiveResultSets=true"
}
```

O contexto `MvcMovieContext` é registrado em `Program.cs` com o provedor SQL Server:

```csharp
builder.Services.AddDbContext<MvcMovieContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("MvcMovieContext")));
```

A aplicação executa a carga inicial de dados por meio do método `SeedData.Initialize`.

## Como Executar

A partir da pasta raiz do projeto:

```powershell
cd MvcMovie
dotnet restore
dotnet build
dotnet run
```

Após iniciar a aplicação, acesse a URL exibida no terminal. A listagem de filmes está disponível em:

```text
/Movies
```

## Modelo de Dados

O principal modelo de domínio é `Movie`:

```csharp
public class Movie
{
    public int Id { get; set; }
    public string? Title { get; set; }
    public DateTime ReleaseDate { get; set; }
    public decimal Price { get; set; }
    public string? Genre { get; set; }
    public string? Rating { get; set; }
}
```

O modelo utiliza Data Annotations para validação, exibição de campos e configuração do tipo da coluna no banco de dados.

## Filtros

A página de listagem de filmes permite filtrar por:

- Gênero
- Texto no título

O view model `MovieGenreViewModel` fornece os dados necessários para a view de listagem:

```csharp
public class MovieGenreViewModel
{
    public List<Movie>? Movies { get; set; }
    public SelectList? Genres { get; set; }
    public string? MovieGenre { get; set; }
    public string? SearchString { get; set; }
}
```

## Carga Inicial de Dados

A aplicação inclui uma rotina de seed em `Models/SeedData.cs`. Essa rotina cria o banco, caso necessário, verifica se já existem filmes cadastrados e insere registros iniciais quando a base está vazia.

## Observações de Desenvolvimento

- O projeto utiliza SQL Server LocalDB com Entity Framework Core.
- `SeedData.Initialize` chama `Database.EnsureCreated()` antes de consultar os registros existentes.
- Caso o projeto passe a usar migrations, recomenda-se substituir `EnsureCreated()` por uma estratégia baseada em `Database.Migrate()`.
- As views Razor devem permanecer fortemente tipadas aos modelos ou view models correspondentes.
- Para organização convencional do MVC, recomenda-se mover `MoviesController.cs` para a pasta `Controllers/` em uma etapa futura.

## Licença

Este repositório ainda não possui um arquivo de licença definido.
