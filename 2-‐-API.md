# URL da API e URL de acesso

https://www.omdbapi.com/

```dart
http://www.omdbapi.com/?apikey=[yourkey]&
```

# Métodos e dados de Autenticação

A autenticação é feita via chave de API (API Key).

- Método: String <br>
- Parâmetro: apikey

## Como obter:

- Se registrar em https://www.omdbapi.com/apikey.aspx

- Escolher o plano gratuito (ou pago caso queira/seja nescessário)

- A chave é enviada por e-mail

## Exemplo
```dart
 https://www.omdbapi.com/?t=Labyrinth&apikey=12345678 
```

# Métodos disponíveis (endpoints) na API
Os links foram simplificados para melhor compreensão de como eles funcionam

```?t=``` = Busca filme/série pelo título completo. <br>
**EXEMPLO:** ` https://www.omdbapi.com/?t=Labyrinth `

```?i=``` = Busca filme/série pelo ID do IMDb. <br>
**EXEMPLO:** ` https://www.omdbapi.com/?i=tt0091369 `

```?s=``` = Busca múltiplos filmes/séries pelo termo de busca. <br>
**EXEMPLO:** ` https://www.omdbapi.com/?s=Labyrinth `

# Atributos Solicitados

## Método Titulo (`?t=`)

| Nome | Identificação | Tipo | Descrição |
|------|----------------|------|-----------|
| `t` | título | String | Nome completo do filme/série |
| `y` | ano | String (opcional) | Ano de lançamento |
| `plot` | resumo | String (short/full) | Define o tamanho do resumo |
| `apikey` | chave | String | Chave de acesso |

## Método IMDbID (`?i=`)

| Nome | Identificação | Tipo | Descrição |
|------|----------------|------|-----------|
| `i` | IMDbID | String | Identificador no IMDb |
| `plot` | Resumo | String (short/full) | Define o tamanho do resumo |
| `apikey` | Chave | String | Chave de acesso |

## Método Busca Múltipla (`?s=`)

| Nome | Identificação | Tipo | Descrição |
|------|----------------|------|-----------|
| `s` | Termo | String | Palavra Chave para a busca |
| `y` | Ano | String (opcional) | Ano de lançamento |
| `type` | tipo | String | define se é uma série, filme ou episódio |
| `page` | Pagina | Int | Define a Pagina da busca |
| `apikey` | Chave | String | Chave de acesso |

# Dicionário de Dados

## Métodos Titulo e IMDbID

| Parâmetros | Tipo | Descrição |
|--------|------|-----------|
| `Title` | String | Nome do filme/série |
| `Year` | String | Ano de lançamento |
| `Genre` | String | Gênero(s) |
| `Rated` | String | Faixa Etária |
| `Director` | String | Diretor(es) |
| `Actors` | String | Elenco principal |
| `Plot` | String | Sinopse |
| `Poster` | String (URL) | Link do pôster |
| `imdbID` | String | Identificação IMDb |
| `Runtime` | String | Tempo |
| `Type` | String | Tipo de mídia (movie/series/episode) |
| `Response` | Boolean (string) | “True” se a busca foi bem-sucedida |

## Método Busca Multipla

| Parâmetros | Tipo | Descrição |
|--------|------|-----------|
| `Search` | Array | Lista de resultados |
| `Title` | String | Título do filme/série |
| `Year` | String | Ano de lançamento |
| `imdbID` | String | Identificação IMDb |
| `Poster` | String (URL) | Imagem do pôster |
| `totalResults` | String | Quantidade total de resultados |
| `Response` | String | Indica sucesso ou falha |
