# 🏛️ Arquitetura Hexagonal - Documentação Completa

## Índice

1. [Introdução](#1-introdução)
2. [Conceitos Fundamentais](#2-conceitos-fundamentais)
3. [Estrutura do Projeto](#3-estrutura-do-projeto)
4. [O Núcleo da Aplicação (Application Core)](#4-o-núcleo-da-aplicação-application-core)
5. [Portas (Ports)](#5-portas-ports)
6. [Adaptadores (Adapters)](#6-adaptadores-adapters)
7. [Inversão de Dependência](#7-inversão-de-dependência)
8. [Fluxo de Dados](#8-fluxo-de-dados)
9. [Testes e Mocks](#9-testes-e-mocks)
10. [Benefícios e Trade-offs](#10-benefícios-e-trade-offs)
11. [Diagrama da Arquitetura](#11-diagrama-da-arquitetura)
12. [Guia de Extensibilidade](#12-guia-de-extensibilidade)

---

## 1. Introdução

### O que é Arquitetura Hexagonal?

A **Arquitetura Hexagonal**, também conhecida como **Ports and Adapters** (Portas e Adaptadores), foi proposta por **Alistair Cockburn** em 2005. O objetivo principal é criar aplicações **fracamente acopladas** que possam ser facilmente testadas e adaptadas a diferentes tecnologias.

### Por que "Hexagonal"?

O nome "hexagonal" vem da representação visual típica, onde a aplicação é desenhada como um hexágono. Cada lado do hexágono representa uma porta diferente através da qual a aplicação se comunica com o mundo externo. A forma hexagonal é arbitrária - o importante é que existem **múltiplas portas simétricas**, não apenas uma entrada e uma saída.

### Objetivos da Arquitetura

1. **Independência de tecnologia**: O núcleo da aplicação não conhece detalhes de frameworks, bancos de dados ou interfaces
2. **Testabilidade**: Facilita testes unitários e de integração através de mocks
3. **Substituibilidade**: Permite trocar componentes externos sem afetar a lógica de negócio
4. **Manutenibilidade**: Código mais organizado e fácil de entender

---

## 2. Conceitos Fundamentais

### 2.1 Os Três Anéis Concêntricos

```
┌─────────────────────────────────────────────────────────────┐
│                    ADAPTADORES (Adapters)                   │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                   PORTAS (Ports)                      │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │                                                 │  │  │
│  │  │           NÚCLEO DA APLICAÇÃO                   │  │  │
│  │  │         (Domain / Business Logic)               │  │  │
│  │  │                                                 │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Lado Primário vs Lado Secundário

| Aspecto | Lado Primário (Driving) | Lado Secundário (Driven) |
|---------|-------------------------|--------------------------|
| **Direção** | De fora para dentro | De dentro para fora |
| **Quem inicia** | Ator externo (usuário, API) | A aplicação |
| **Exemplos** | CLI, HTTP Handlers | Banco de dados, Email |
| **Neste projeto** | `adapters/cli`, `adapters/web` | `adapters/db` |

---

## 3. Estrutura do Projeto

```
fc2-arquitetura-hexagonal/
│
├── application/                    # 🎯 NÚCLEO DA APLICAÇÃO
│   ├── product.go                  # Entidade + Interfaces (Portas)
│   ├── product_service.go          # Serviço de Aplicação
│   ├── product_test.go             # Testes da entidade
│   ├── product_service_test.go     # Testes do serviço
│   └── mocks/
│       └── application.go          # Mocks gerados automaticamente
│
├── adapters/                       # 🔌 ADAPTADORES
│   ├── cli/                        # Adaptador Primário - Linha de Comando
│   │   ├── product.go
│   │   └── product_test.go
│   │
│   ├── web/                        # Adaptador Primário - HTTP/REST
│   │   ├── handler/
│   │   │   ├── product.go          # Handlers HTTP
│   │   │   ├── error_json.go       # Utilitário de erro
│   │   │   └── error_json_test.go
│   │   └── server/
│   │       └── server.go           # Configuração do servidor
│   │
│   ├── db/                         # Adaptador Secundário - Persistência
│   │   ├── product.go
│   │   └── product_test.go
│   │
│   └── dto/                        # Data Transfer Objects
│       └── product.go
│
├── cmd/                            # Composição e Bootstrap
│   ├── root.go                     # Comando raiz + Injeção de Dependências
│   ├── cli.go                      # Subcomando CLI
│   └── http.go                     # Subcomando HTTP
│
├── main.go                         # Ponto de entrada
├── go.mod                          # Dependências Go
├── db.sqlite                       # Banco de dados SQLite
├── Dockerfile                      # Containerização
└── docker-compose.yaml             # Orquestração
```

---

## 4. O Núcleo da Aplicação (Application Core)

O núcleo é o **coração da arquitetura hexagonal**. Ele contém toda a lógica de negócio e não possui nenhuma dependência de tecnologias externas.

### 4.1 Entidade de Domínio: Product

```go
// application/product.go

type Product struct {
    ID     string  `valid:"uuidv4"`
    Name   string  `valid:"required"`
    Price  float64 `valid:"float,optional"`
    Status string  `valid:"required"`
}
```

#### Características da Entidade:

- **Identidade única**: Cada produto possui um UUID v4
- **Estado encapsulado**: Status controlado por métodos específicos
- **Auto-validação**: Método `IsValid()` garante consistência
- **Regras de negócio incorporadas**: `Enable()` e `Disable()` contêm as regras

#### Regras de Negócio Implementadas:

| Regra | Descrição | Método |
|-------|-----------|--------|
| RN001 | Produto só pode ser habilitado se preço > 0 | `Enable()` |
| RN002 | Produto só pode ser desabilitado se preço = 0 | `Disable()` |
| RN003 | Status deve ser "enabled" ou "disabled" | `IsValid()` |
| RN004 | Preço não pode ser negativo | `IsValid()`, `ChangePrice()` |

### 4.2 Serviço de Aplicação: ProductService

O serviço orquestra as operações de negócio e coordena entre entidades e persistência:

```go
// application/product_service.go

type ProductService struct {
    Persistence ProductPersistenceInterface
}
```

#### Operações do Serviço:

| Método | Descrição | Fluxo |
|--------|-----------|-------|
| `Get(id)` | Busca produto por ID | Persistence → Product |
| `Create(name, price)` | Cria novo produto | NewProduct → Validate → Persistence |
| `Enable(product)` | Habilita produto | Enable() → Persistence |
| `Disable(product)` | Desabilita produto | Disable() → Persistence |

---

## 5. Portas (Ports)

As **portas** são **interfaces** que definem como o mundo externo pode interagir com a aplicação. Elas são definidas no núcleo da aplicação.

### 5.1 Portas de Entrada (Primary/Driving Ports)

Definem o que a aplicação **oferece** ao mundo externo:

```go
// application/product.go

// Porta para operações no Produto
type ProductInterface interface {
    IsValid() (bool, error)
    Enable() error
    Disable() error
    GetID() string
    GetName() string
    GetStatus() string
    GetPrice() float64
    ChangePrice(price float64) error
}

// Porta para o Serviço de Produto
type ProductServiceInterface interface {
    Get(id string) (ProductInterface, error)
    Create(name string, price float64) (ProductInterface, error)
    Enable(product ProductInterface) (ProductInterface, error)
    Disable(product ProductInterface) (ProductInterface, error)
}
```

### 5.2 Portas de Saída (Secondary/Driven Ports)

Definem o que a aplicação **precisa** do mundo externo:

```go
// application/product.go

// Porta para leitura de produtos
type ProductReader interface {
    Get(id string) (ProductInterface, error)
}

// Porta para escrita de produtos
type ProductWriter interface {
    Save(product ProductInterface) (ProductInterface, error)
}

// Porta combinada para persistência
type ProductPersistenceInterface interface {
    ProductReader
    ProductWriter
}
```

### 5.3 Diagrama de Portas

```
                    ┌─────────────────────────────────────┐
                    │                                     │
    ┌───────────────┤    ProductServiceInterface          │
    │               │    (Porta de Entrada)               │
    │               └─────────────────────────────────────┘
    │                              │
    │                              ▼
    │               ┌─────────────────────────────────────┐
    │               │                                     │
    │               │         ProductService              │
    │               │       (Núcleo/Aplicação)            │
    │               │                                     │
    │               └─────────────────────────────────────┘
    │                              │
    │                              ▼
    │               ┌─────────────────────────────────────┐
    │               │                                     │
    │               │   ProductPersistenceInterface       │
    │               │       (Porta de Saída)              │
    │               │                                     │
    └───────────────┴─────────────────────────────────────┘
```

---

## 6. Adaptadores (Adapters)

Os **adaptadores** implementam as portas, convertendo requisições externas para o formato que a aplicação entende e vice-versa.

### 6.1 Adaptador CLI (Primário/Driving)

Permite interação via linha de comando:

```go
// adapters/cli/product.go

func Run(
    service application.ProductServiceInterface,  // Recebe a porta
    action string,
    productId string,
    productName string,
    price float64,
) (string, error) {
    switch action {
    case "create":
        product, err := service.Create(productName, price)
        // ...
    case "enable":
        product, err := service.Get(productId)
        res, err := service.Enable(product)
        // ...
    case "disable":
        // ...
    default:
        // get
        res, err := service.Get(productId)
        // ...
    }
}
```

#### Responsabilidades do Adaptador CLI:

1. ✅ Parsear argumentos de linha de comando
2. ✅ Chamar o serviço apropriado
3. ✅ Formatar saída para o usuário
4. ❌ NÃO contém lógica de negócio

### 6.2 Adaptador Web/HTTP (Primário/Driving)

Expõe a aplicação via API REST:

```go
// adapters/web/handler/product.go

func MakeProductHandlers(
    r *mux.Router,
    n *negroni.Negroni,
    service application.ProductServiceInterface,  // Recebe a porta
) {
    r.Handle("/product/{id}/enable", n.With(
        negroni.Wrap(enableProduct(service)),
    )).Methods("PUT", "OPTIONS")
    
    r.Handle("/product/{id}/disable", n.With(
        negroni.Wrap(disableProduct(service)),
    )).Methods("PUT", "OPTIONS")
    
    r.Handle("/product/{id}", n.With(
        negroni.Wrap(getProduct(service)),
    )).Methods("GET", "OPTIONS")
    
    r.Handle("/product", n.With(
        negroni.Wrap(createProduct(service)),
    )).Methods("POST", "OPTIONS")
}
```

#### Endpoints REST:

| Método | Endpoint | Ação | Handler |
|--------|----------|------|---------|
| GET | `/product/{id}` | Buscar produto | `getProduct()` |
| POST | `/product` | Criar produto | `createProduct()` |
| PUT | `/product/{id}/enable` | Habilitar produto | `enableProduct()` |
| PUT | `/product/{id}/disable` | Desabilitar produto | `disableProduct()` |

### 6.3 Adaptador de Banco de Dados (Secundário/Driven)

Implementa a persistência usando SQLite:

```go
// adapters/db/product.go

type ProductDb struct {
    db *sql.DB
}

// Implementa ProductPersistenceInterface
func (p *ProductDb) Get(id string) (application.ProductInterface, error) {
    var product application.Product
    stmt, err := p.db.Prepare("select id, name, price, status from products where id=?")
    // ...
    return &product, nil
}

func (p *ProductDb) Save(product application.ProductInterface) (application.ProductInterface, error) {
    // Verifica se é INSERT ou UPDATE
    var rows int
    p.db.QueryRow("Select count(*) from products where id=?", product.GetID()).Scan(&rows)
    if rows == 0 {
        return p.create(product)
    }
    return p.update(product)
}
```

#### Características do Adaptador DB:

1. ✅ Implementa `ProductPersistenceInterface`
2. ✅ Conhece detalhes do SQLite
3. ✅ Traduz entre domínio e banco de dados
4. ❌ NÃO contém lógica de negócio

### 6.4 Data Transfer Objects (DTO)

Os DTOs facilitam a transferência de dados entre camadas:

```go
// adapters/dto/product.go

type Product struct {
    ID     string  `json:"id"`
    Name   string  `json:"name"`
    Price  float64 `json:"price"`
    Status string  `json:"status"`
}

func (p *Product) Bind(product *application.Product) (*application.Product, error) {
    // Mapeia DTO para entidade de domínio
    product.Name = p.Name
    product.Price = p.Price
    product.Status = p.Status
    _, err := product.IsValid()
    return product, err
}
```

---

## 7. Inversão de Dependência

### 7.1 O Princípio

A **Inversão de Dependência** (DIP - Dependency Inversion Principle) é fundamental na arquitetura hexagonal:

> "Módulos de alto nível não devem depender de módulos de baixo nível. Ambos devem depender de abstrações."

### 7.2 Aplicação no Projeto

```
                    DEPENDE DE
    ┌─────────────────────────────────────────────────┐
    │                                                 │
    │   ProductDb (Adaptador)                         │
    │           │                                     │
    │           ▼                                     │
    │   ProductPersistenceInterface (Porta/Abstração) │
    │           ▲                                     │
    │           │                                     │
    │   ProductService (Núcleo)                       │
    │                                                 │
    └─────────────────────────────────────────────────┘
```

### 7.3 Injeção de Dependência

A composição das dependências acontece no bootstrap da aplicação:

```go
// cmd/root.go

// Criação das instâncias concretas
var db, _ = sql.Open("sqlite3", "db.sqlite")
var productDb = dbInfra.NewProductDb(db)                    // Adaptador concreto
var productService = application.ProductService{
    Persistence: productDb,                                  // Injeta o adaptador
}
```

### 7.4 Diagrama de Dependências

```
┌──────────────────────────────────────────────────────────────────┐
│                          main.go                                 │
│                             │                                    │
│                             ▼                                    │
│                          cmd/                                    │
│                    ┌────────┴────────┐                           │
│                    ▼                 ▼                           │
│               cli.go             http.go                         │
│                    │                 │                           │
│                    └────────┬────────┘                           │
│                             ▼                                    │
│                         root.go                                  │
│                    (Injeção de Dependências)                     │
│                             │                                    │
│          ┌──────────────────┼──────────────────┐                 │
│          ▼                  ▼                  ▼                 │
│     adapters/cli      application/        adapters/db            │
│          │                  │                  │                 │
│          │                  ▼                  │                 │
│          └────────► Interfaces ◄───────────────┘                 │
│                    (Portas)                                      │
└──────────────────────────────────────────────────────────────────┘
```

---

## 8. Fluxo de Dados

### 8.1 Fluxo: Criar Produto via CLI

```
┌─────────┐    ┌─────────┐    ┌──────────────┐    ┌───────────┐    ┌────────┐
│  User   │───▶│   CLI   │───▶│ProductService│───▶│ ProductDb │───▶│ SQLite │
│         │    │Adapter  │    │   (Core)     │    │ (Adapter) │    │   DB   │
└─────────┘    └─────────┘    └──────────────┘    └───────────┘    └────────┘
     │              │                │                  │              │
     │   comando    │                │                  │              │
     │─────────────▶│                │                  │              │
     │              │  Create()      │                  │              │
     │              │───────────────▶│                  │              │
     │              │                │  NewProduct()    │              │
     │              │                │──────────┐       │              │
     │              │                │◀─────────┘       │              │
     │              │                │  IsValid()       │              │
     │              │                │──────────┐       │              │
     │              │                │◀─────────┘       │              │
     │              │                │    Save()        │              │
     │              │                │─────────────────▶│              │
     │              │                │                  │   INSERT     │
     │              │                │                  │─────────────▶│
     │              │                │                  │◀─────────────│
     │              │                │◀─────────────────│              │
     │              │◀───────────────│                  │              │
     │   resultado  │                │                  │              │
     │◀─────────────│                │                  │              │
```

### 8.2 Fluxo: Habilitar Produto via HTTP

```
┌─────────┐    ┌─────────┐    ┌──────────────┐    ┌───────────┐    ┌────────┐
│  HTTP   │───▶│  Web    │───▶│ProductService│───▶│ ProductDb │───▶│ SQLite │
│ Client  │    │ Handler │    │   (Core)     │    │ (Adapter) │    │   DB   │
└─────────┘    └─────────┘    └──────────────┘    └───────────┘    └────────┘
     │              │                │                  │              │
     │ PUT /enable  │                │                  │              │
     │─────────────▶│                │                  │              │
     │              │    Get()       │                  │              │
     │              │───────────────▶│                  │              │
     │              │                │    Get()         │              │
     │              │                │─────────────────▶│              │
     │              │                │                  │   SELECT     │
     │              │                │                  │─────────────▶│
     │              │                │                  │◀─────────────│
     │              │                │◀─────────────────│              │
     │              │◀───────────────│                  │              │
     │              │  Enable()      │                  │              │
     │              │───────────────▶│                  │              │
     │              │                │ product.Enable() │              │
     │              │                │──────────┐       │              │
     │              │                │◀─────────┘       │              │
     │              │                │    Save()        │              │
     │              │                │─────────────────▶│              │
     │              │                │                  │   UPDATE     │
     │              │                │                  │─────────────▶│
     │              │                │                  │◀─────────────│
     │              │                │◀─────────────────│              │
     │              │◀───────────────│                  │              │
     │    JSON      │                │                  │              │
     │◀─────────────│                │                  │              │
```

---

## 9. Testes e Mocks

### 9.1 Estratégia de Testes

A arquitetura hexagonal facilita diferentes níveis de testes:

| Nível | O que testa | Usa Mocks? | Arquivos |
|-------|-------------|------------|----------|
| **Unitário - Entidade** | Regras de negócio | Não | `product_test.go` |
| **Unitário - Serviço** | Orquestração | Sim | `product_service_test.go` |
| **Unitário - Adaptador CLI** | Formatação/Parsing | Sim | `cli/product_test.go` |
| **Integração - DB** | Persistência real | Não (usa DB em memória) | `db/product_test.go` |

### 9.2 Mocks Gerados

Os mocks são gerados automaticamente usando **GoMock**:

```go
// application/mocks/application.go

// Mock da entidade Product
type MockProductInterface struct { /* ... */ }

// Mock do serviço
type MockProductServiceInterface struct { /* ... */ }

// Mock da persistência
type MockProductPersistenceInterface struct { /* ... */ }
```

### 9.3 Exemplo: Teste do Serviço

```go
// application/product_service_test.go

func TestProductService_Create(t *testing.T) {
    ctrl := gomock.NewController(t)
    defer ctrl.Finish()
    
    // Cria mock do produto
    product := mock_application.NewMockProductInterface(ctrl)
    
    // Cria mock da persistência
    persistence := mock_application.NewMockProductPersistenceInterface(ctrl)
    
    // Define expectativa: Save será chamado e retornará o produto
    persistence.EXPECT().Save(gomock.Any()).Return(product, nil).AnyTimes()
    
    // Injeta mock no serviço
    service := application.ProductService{Persistence: persistence}
    
    // Executa e valida
    result, err := service.Create("Product 1", 10)
    require.Nil(t, err)
    require.Equal(t, product, result)
}
```

### 9.4 Teste de Integração com DB em Memória

```go
// adapters/db/product_test.go

func setUp() {
    // Usa SQLite em memória para testes
    Db, _ = sql.Open("sqlite3", ":memory:")
    createTable(Db)
    createProduct(Db)
}

func TestProductDb_Get(t *testing.T) {
    setUp()
    defer Db.Close()
    
    productDb := db.NewProductDb(Db)
    product, err := productDb.Get("abc")
    
    require.Nil(t, err)
    require.Equal(t, "Product Test", product.GetName())
}
```

### 9.5 Pirâmide de Testes

```
                    ┌─────────┐
                   ╱│   E2E   │╲           Poucos testes
                  ╱ └─────────┘ ╲          Lentos
                 ╱               ╲         Frágeis
                ╱ ┌─────────────┐ ╲
               ╱  │ Integração  │  ╲
              ╱   └─────────────┘   ╲
             ╱                       ╲
            ╱   ┌─────────────────┐   ╲
           ╱    │    Unitários    │    ╲    Muitos testes
          ╱     │   (com Mocks)   │     ╲   Rápidos
         ╱      └─────────────────┘      ╲  Estáveis
        └─────────────────────────────────┘
```

---

## 10. Benefícios e Trade-offs

### 10.1 Benefícios

#### ✅ Testabilidade Superior

```go
// Fácil de testar - basta injetar mocks
service := application.ProductService{
    Persistence: mockPersistence,  // Mock em vez de DB real
}
```

#### ✅ Independência Tecnológica

```go
// Trocar SQLite por PostgreSQL? Apenas crie novo adaptador:
type ProductPostgres struct { db *pgx.Conn }

func (p *ProductPostgres) Get(id string) (application.ProductInterface, error) { /* ... */ }
func (p *ProductPostgres) Save(product application.ProductInterface) (application.ProductInterface, error) { /* ... */ }
```

#### ✅ Múltiplas Interfaces Simultâneas

O mesmo núcleo serve CLI e HTTP:

```go
// cmd/cli.go
cli.Run(&productService, action, productId, productName, productPrice)

// cmd/http.go
server.Service = &productService
server.Serve()
```

#### ✅ Lógica de Negócio Protegida

As regras de negócio vivem no núcleo, protegidas de detalhes técnicos:

```go
// Regra de negócio pura - sem SQL, sem HTTP
func (p *Product) Enable() error {
    if p.Price > 0 {
        p.Status = ENABLED
        return nil
    }
    return errors.New("the price must be greater than zero to enable the product")
}
```

### 10.2 Trade-offs

#### ⚠️ Complexidade Adicional

- Mais interfaces para definir
- Mais arquivos para gerenciar
- Curva de aprendizado inicial

#### ⚠️ Overhead de Indireção

- Chamadas passam por múltiplas camadas
- Pode haver pequeno impacto de performance

#### ⚠️ Quando NÃO Usar

- Aplicações muito simples (CRUD básico)
- Protótipos/POCs
- Scripts únicos

---

## 11. Diagrama da Arquitetura

```
                              ARQUITETURA HEXAGONAL
                                   (Ports & Adapters)
    
    ┌─────────────────────────────────────────────────────────────────────────┐
    │                                                                         │
    │                        ADAPTADORES PRIMÁRIOS                            │
    │                         (Driving Adapters)                              │
    │                                                                         │
    │     ┌─────────────────┐                    ┌─────────────────┐          │
    │     │                 │                    │                 │          │
    │     │   CLI Adapter   │                    │   Web Adapter   │          │
    │     │  (adapters/cli) │                    │ (adapters/web)  │          │
    │     │                 │                    │                 │          │
    │     └────────┬────────┘                    └────────┬────────┘          │
    │              │                                      │                   │
    │              │  usa                            usa  │                   │
    │              ▼                                      ▼                   │
    │     ┌────────────────────────────────────────────────────────┐          │
    │     │                                                        │          │
    │     │            ProductServiceInterface                     │          │
    │     │              (PORTA DE ENTRADA)                        │          │
    │     │                                                        │          │
    │     └────────────────────────┬───────────────────────────────┘          │
    │                              │                                          │
    │                              │ implementa                               │
    │                              ▼                                          │
    │     ┌────────────────────────────────────────────────────────┐          │
    │     │ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │          │
    │     │ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │          │
    │     │ ░░░░░░░░░░░    NÚCLEO DA APLICAÇÃO    ░░░░░░░░░░░░░░░░ │          │
    │     │ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │          │
    │     │ ░░░░   ┌─────────────────────────────────┐   ░░░░░░░░░ │          │
    │     │ ░░░░   │         ProductService          │   ░░░░░░░░░ │          │
    │     │ ░░░░   │    (application/product_       │   ░░░░░░░░░ │          │
    │     │ ░░░░   │         service.go)             │   ░░░░░░░░░ │          │
    │     │ ░░░░   └───────────────┬─────────────────┘   ░░░░░░░░░ │          │
    │     │ ░░░░                   │                     ░░░░░░░░░ │          │
    │     │ ░░░░   ┌───────────────┴─────────────────┐   ░░░░░░░░░ │          │
    │     │ ░░░░   │           Product               │   ░░░░░░░░░ │          │
    │     │ ░░░░   │   (application/product.go)      │   ░░░░░░░░░ │          │
    │     │ ░░░░   │     • Enable() / Disable()      │   ░░░░░░░░░ │          │
    │     │ ░░░░   │     • IsValid()                 │   ░░░░░░░░░ │          │
    │     │ ░░░░   │     • ChangePrice()             │   ░░░░░░░░░ │          │
    │     │ ░░░░   └─────────────────────────────────┘   ░░░░░░░░░ │          │
    │     │ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │          │
    │     │ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │          │
    │     └────────────────────────┬───────────────────────────────┘          │
    │                              │                                          │
    │                              │ depende de                               │
    │                              ▼                                          │
    │     ┌────────────────────────────────────────────────────────┐          │
    │     │                                                        │          │
    │     │          ProductPersistenceInterface                   │          │
    │     │              (PORTA DE SAÍDA)                          │          │
    │     │                                                        │          │
    │     └────────────────────────┬───────────────────────────────┘          │
    │                              │                                          │
    │                              │ implementa                               │
    │                              ▼                                          │
    │     ┌────────────────────────────────────────────────────────┐          │
    │     │                                                        │          │
    │     │                   ProductDb                            │          │
    │     │               (adapters/db)                            │          │
    │     │                                                        │          │
    │     └────────────────────────┬───────────────────────────────┘          │
    │                              │                                          │
    │                        ADAPTADOR SECUNDÁRIO                             │
    │                         (Driven Adapter)                                │
    │                              │                                          │
    └──────────────────────────────┼──────────────────────────────────────────┘
                                   │
                                   ▼
                          ┌───────────────┐
                          │    SQLite     │
                          │   Database    │
                          └───────────────┘
```

---

## 12. Guia de Extensibilidade

### 12.1 Adicionando Novo Adaptador de Entrada

**Exemplo: Adicionar suporte a gRPC**

1. Crie o diretório `adapters/grpc/`
2. Implemente o handler que usa `ProductServiceInterface`:

```go
// adapters/grpc/product_handler.go
package grpc

import (
    "github.com/codeedu/go-hexagonal/application"
    pb "github.com/codeedu/go-hexagonal/adapters/grpc/proto"
)

type ProductHandler struct {
    pb.UnimplementedProductServiceServer
    service application.ProductServiceInterface
}

func NewProductHandler(service application.ProductServiceInterface) *ProductHandler {
    return &ProductHandler{service: service}
}

func (h *ProductHandler) GetProduct(ctx context.Context, req *pb.GetProductRequest) (*pb.Product, error) {
    product, err := h.service.Get(req.Id)
    if err != nil {
        return nil, err
    }
    return &pb.Product{
        Id:     product.GetID(),
        Name:   product.GetName(),
        Price:  product.GetPrice(),
        Status: product.GetStatus(),
    }, nil
}
```

### 12.2 Adicionando Novo Adaptador de Saída

**Exemplo: Adicionar suporte a PostgreSQL**

```go
// adapters/postgres/product.go
package postgres

import (
    "github.com/codeedu/go-hexagonal/application"
    "github.com/jackc/pgx/v4"
)

type ProductPostgres struct {
    conn *pgx.Conn
}

func NewProductPostgres(conn *pgx.Conn) *ProductPostgres {
    return &ProductPostgres{conn: conn}
}

// Implementa ProductPersistenceInterface
func (p *ProductPostgres) Get(id string) (application.ProductInterface, error) {
    var product application.Product
    err := p.conn.QueryRow(context.Background(),
        "SELECT id, name, price, status FROM products WHERE id = $1", id,
    ).Scan(&product.ID, &product.Name, &product.Price, &product.Status)
    return &product, err
}

func (p *ProductPostgres) Save(product application.ProductInterface) (application.ProductInterface, error) {
    _, err := p.conn.Exec(context.Background(),
        `INSERT INTO products (id, name, price, status) 
         VALUES ($1, $2, $3, $4)
         ON CONFLICT (id) DO UPDATE 
         SET name = $2, price = $3, status = $4`,
        product.GetID(), product.GetName(), product.GetPrice(), product.GetStatus(),
    )
    return product, err
}
```

### 12.3 Adicionando Nova Entidade

1. Defina a entidade e interfaces em `application/`
2. Crie o serviço correspondente
3. Implemente os adaptadores necessários

### 12.4 Checklist de Extensão

- [ ] A nova funcionalidade pertence ao núcleo (regra de negócio)?
- [ ] Preciso de uma nova porta (interface)?
- [ ] Qual adaptador implementará essa porta?
- [ ] Os testes cobrem o novo código?
- [ ] A injeção de dependência está configurada?

---

## Referências

1. **Alistair Cockburn** - "Hexagonal Architecture" (2005)
   - https://alistair.cockburn.us/hexagonal-architecture/

2. **Robert C. Martin** - "Clean Architecture" (2017)
   - Princípios SOLID e arquitetura limpa

3. **Eric Evans** - "Domain-Driven Design" (2003)
   - Conceitos de domínio e entidades

---

## Conclusão

A arquitetura hexagonal implementada neste projeto demonstra como criar aplicações **desacopladas**, **testáveis** e **flexíveis**. O núcleo da aplicação permanece puro e focado nas regras de negócio, enquanto os adaptadores lidam com as complexidades do mundo externo.

Os principais aprendizados são:

1. **Defina portas claras** - Interfaces bem definidas facilitam a manutenção
2. **Mantenha o núcleo puro** - Sem dependências de infraestrutura
3. **Use injeção de dependência** - Facilita testes e substituição de componentes
4. **Teste em múltiplos níveis** - Unitários, integração e E2E

Esta arquitetura é especialmente útil para projetos que:
- Precisam suportar múltiplas interfaces (CLI, HTTP, gRPC)
- Podem mudar de banco de dados ou tecnologias externas
- Requerem alta cobertura de testes
- Têm lógica de negócio complexa

---

*Documentação gerada a partir da análise do projeto fc2-arquitetura-hexagonal*

