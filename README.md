# Movie Catalog

> Catálogo de filmes por usuário, dividido em microsserviços.

| | |
|---|---|
| **Origem** | Faculdade (IFTM), disciplina de Projeto Back-End Microsserviços e NoSQL |
| **Situação** | Concluído (2021), com um erro conhecido na rota do catálogo |
| **Tecnologias** | Java 11 · Spring Boot 2.5 · Spring Cloud Netflix Eureka · API do TMDB |

## Sobre o projeto

Projeto para praticar microsserviços: em vez de um programa só, são quatro pequenos, cada um com uma tarefa, que conversam pela rede. A ideia é montar o catálogo de um usuário: pegar as notas que ele deu, buscar o título e a sinopse de cada filme e devolver tudo numa resposta.

O ponto principal é a **descoberta de serviços**: nenhum deles sabe o endereço do outro. Todos se registram no Eureka e se chamam pelo nome.

## Os serviços

| Serviço | Porta | O que faz |
|---|---|---|
| `discovery-server` | 8761 | Registro dos serviços (Eureka) |
| `movie-catalog-service` | 8081 | Junta as notas e os filmes |
| `movie-info-service` | 8082 | Busca título e sinopse no TMDB |
| `ratings-data-service` | 8083 | Notas dadas pelos usuários |

```mermaid
flowchart LR
    A[Pedido] --> B[movie-catalog-service]
    B -->|notas do usuário| C[ratings-data-service]
    B -->|dados de cada filme| D[movie-info-service]
    D --> E[API do TMDB]
    B & C & D -. se registram .-> F[discovery-server]
```

## Tecnologias

| Tecnologia | Para que serve aqui |
|---|---|
| Java 11 | Linguagem do projeto |
| Spring Boot | Sobe cada serviço |
| Eureka | Lista dos serviços no ar, para um achar o outro pelo nome |
| RestTemplate com `@LoadBalanced` | Chamadas entre os serviços |
| TMDB | Base pública de filmes, de onde vêm título e sinopse |

## Rotas

| Endereço | O que devolve |
|---|---|
| `http://localhost:8082/movies/550` | Título e sinopse de um filme, pelo número dele no TMDB |
| `http://localhost:8083/ratingsdata/movies/550` | A nota de um filme |
| `http://localhost:8083/ratingsdata/user/hugo` | As notas de um usuário |
| `http://localhost:8081/catalog/hugo` | O catálogo completo (veja [Limitações](#limitações)) |

## Como rodar

**Precisa de:** Java 11 e uma chave gratuita do [TMDB](https://www.themoviedb.org/).

1. Informe a chave no terminal: `export TMDB_API_KEY='sua-chave'`
2. Ligue os serviços, cada um num terminal e na pasta dele, **começando pelo `discovery-server`**:

   ```bash
   ./mvnw spring-boot:run -Dmaven.test.skip=true
   ```

   A opção no fim pula os testes: o do `discovery-server` não compila com as bibliotecas do projeto.

3. Abra `http://localhost:8761` e confira se os outros três aparecem na lista.

## Limitações

- **A rota do catálogo não funciona como está.** O `movie-catalog-service` chama `/ratingsdata/users` seguido do usuário, mas o serviço de notas atende em `/ratingsdata/user/`. Para corrigir, troque `users` por `user/` no controlador do catálogo.
- As notas são fixas no código, iguais para qualquer usuário: não há banco de dados.

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
