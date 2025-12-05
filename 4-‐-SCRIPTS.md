# MAIN

```dart
import 'package:flutter/material.dart';
import 'telas/pagina_pesquisa.dart';

void main() {
  runApp(const FilmeApp());
}

class FilmeApp extends StatelessWidget {
  const FilmeApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: BuscaPagina(),
    );
  }
}
```

- `main()` é o ponto de entrada de qualquer app Dart/Flutter.
`runApp()` injeta o widget raiz na árvore de widgets do Flutter.
const `FilmeApp()` cria uma instância imutável do widget principal da aplicação.

- A classe representa o widget raiz do app.
`Extende StatelessWidget`, pois não depende de estado interno.
Usa `const` para otimização, evitando recriações desnecessárias.

- A classe `BuscaPagina` representa a página de busca de filmes.
Ela é importada do arquivo telas/pagina_pesquisa.dart.

# Pagina_pesquisa

```dart
import 'package:flutter/material.dart';
import '../servicoapi/apiservico.dart';
import '../modelojson/modelojson.dart';
import 'pagina_informacoes.dart';

class BuscaPagina extends StatefulWidget {
  @override
  State<BuscaPagina> createState() => _PaginaPesquisa();
}

class _PaginaPesquisa extends State<BuscaPagina> {
  final titleController = TextEditingController();
  final yearController = TextEditingController();

  List<Filmes> results = [];
  bool loading = false;

  void procurar() async {
    setState(() => loading = true);

    results = await OmdbService().procurarFilme(
      titleController.text.trim(),
      yearController.text.trim(),
    );

    setState(() => loading = false);
  }

  @override
  Widget build(BuildContext context) {
    final largura = MediaQuery.of(context).size.width;
    final altura = MediaQuery.of(context).size.height;

    final bool isTablet = largura > 600;

    return Scaffold(
      backgroundColor: const Color(0xFFE6E4D6),
      body: SafeArea(
        child: LayoutBuilder(
          builder: (context, constraints) {
            return Padding(
              padding: EdgeInsets.symmetric(
                horizontal: isTablet ? largura * 0.2 : 20,
                vertical: 20,
              ),
              child: Column(
                children: [
                  SizedBox(height: altura * 0.03),

                  // Campo de Título
                  TextField(
                    controller: titleController,
                    style: TextStyle(fontSize: isTablet ? 20 : 16),
                    decoration: InputDecoration(
                      filled: true,
                      fillColor: Colors.white,
                      hintText: "Nome do filme",
                      hintStyle: TextStyle(fontSize: isTablet ? 20 : 16),
                      prefixIcon: const Icon(Icons.search),
                      border: OutlineInputBorder(
                        borderRadius: BorderRadius.circular(14),
                      ),
                    ),
                  ),
                  SizedBox(height: altura * 0.02),

                  // Campo de Ano
                  TextField(
                    controller: yearController,
                    style: TextStyle(fontSize: isTablet ? 20 : 16),
                    decoration: InputDecoration(
                      filled: true,
                      fillColor: Colors.white,
                      hintText: "Ano (opcional)",
                      hintStyle: TextStyle(fontSize: isTablet ? 20 : 16),
                      prefixIcon: const Icon(Icons.calendar_month),
                      border: OutlineInputBorder(
                        borderRadius: BorderRadius.circular(14),
                      ),
                    ),
                  ),

                  SizedBox(height: altura * 0.03),

                  // Botão
                  SizedBox(
                    width: double.infinity,
                    child: ElevatedButton(
                      style: ElevatedButton.styleFrom(
                        padding: EdgeInsets.symmetric(
                          vertical: isTablet ? 20 : 16,
                        ),
                        backgroundColor: const Color.fromARGB(255, 117, 77, 152),
                        shape: RoundedRectangleBorder(
                          borderRadius: BorderRadius.circular(14),
                        ),
                      ),
                      onPressed: procurar,
                      child: Text(
                        "Pesquisar",
                        style: TextStyle(
                          fontSize: isTablet ? 22 : 16,
                          color: Colors.white,
                        ),
                      ),
                    ),
                  ),

                  SizedBox(height: altura * 0.02),

                  // Loading
                  if (loading) const CircularProgressIndicator(),

                  // Lista
                  if (!loading)
                    Expanded(
                      child: results.isEmpty
                          ? const Center(child: Text("Nenhum resultado encontrado"))
                          : ListView.builder(
                              itemCount: results.length,
                              itemBuilder: (context, i) {
                                final movie = results[i];
                                return Card(
                                  shape: RoundedRectangleBorder(
                                    borderRadius: BorderRadius.circular(12),
                                  ),
                                  child: ListTile(
                                    leading: Image.network(
                                      movie.poster,
                                      width: isTablet ? 80 : 50,
                                      errorBuilder: (_, _, _) =>
                                          const Icon(Icons.movie),
                                    ),
                                    title: Text(
                                      movie.title,
                                      style: TextStyle(
                                        fontSize: isTablet ? 20 : 16,
                                      ),
                                    ),
                                    subtitle: Text(
                                      movie.year,
                                      style: TextStyle(
                                        fontSize: isTablet ? 18 : 14,
                                      ),
                                    ),
                                    onTap: () {
                                      Navigator.push(
                                        context,
                                        MaterialPageRoute(
                                          builder: (_) => PaginaInfo(movie: movie),
                                        ),
                                      );
                                    },
                                  ),
                                );
                              },
                            ),
                    ),
                ],
              ),
            );
          },
        ),
      ),
    );
  }
}
```


- No início do script, são importadas as bibliotecas necessárias para montar a interface, acessar a API e abrir a página de informações do filme. A classe `BuscaPagina` é um `StatefulWidget` porque a tela precisa atualizar quando o usuário faz uma busca.

- Dentro do estado `_PaginaPesquisa`, são criados os controladores dos campos de texto e as variáveis que guardam os resultados e o estado de carregamento. O método `procurar()` ativa o loading, chama o serviço da API usando o título e o ano digitados, atualiza a lista de filmes encontrados e desativa o loading, atualizando a tela.

- No método `build`, o layout é montado usando a largura e altura da tela para ajustar a responsividade. A tela exibe os campos de texto para nome e ano do filme, um botão que chama o método de busca, um indicador de carregamento e a lista dos filmes retornados.

- Se não houver resultados, é exibida uma mensagem. Quando há filmes, cada item mostra o pôster, título e ano. Ao clicar no filme, o app abre a página de informações usando `Navigator.push`.

# Pagina_informação

```dart
import 'package:flutter/material.dart';
import '../modelojson/modelojson.dart';
import '../servicoapi/apiservico.dart';

class PaginaInfo extends StatelessWidget {
  final Filmes movie;

  const PaginaInfo({super.key, required this.movie});

  @override
  Widget build(BuildContext context) {
    final largura = MediaQuery.of(context).size.width;
    final altura = MediaQuery.of(context).size.height;

    final bool isTablet = largura > 600;

    return Scaffold(
      backgroundColor: const Color(0xFFE6E4D6),
      appBar: AppBar(
        backgroundColor: const Color(0xFFE6E4D6),
        elevation: 0,
        iconTheme: const IconThemeData(color: Colors.black),
        title: Text(
          movie.title,
          style: TextStyle(
            color: Colors.black,
            fontSize: isTablet ? 24 : 18,
          ),
        ),
      ),
      body: FutureBuilder(
        future: OmdbService().pegarInformacao(movie.imdbID),
        builder: (context, snap) {
          if (!snap.hasData) {
            return const Center(child: CircularProgressIndicator());
          }

          final m = snap.data!;

          return SingleChildScrollView(
            padding: EdgeInsets.symmetric(
              horizontal: isTablet ? largura * 0.15 : 20,
              vertical: 20,
            ),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.center,
              children: [
                // IMAGEM RESPONSIVA
                ClipRRect(
                  borderRadius: BorderRadius.circular(12),
                  child: Image.network(
                    m.poster,
                    height: isTablet ? altura * 0.55 : altura * 0.40,
                    width: double.infinity,
                    fit: BoxFit.cover,
                    errorBuilder: (_, _, _) =>
                        const Icon(Icons.movie, size: 100),
                  ),
                ),

                SizedBox(height: altura * 0.03),

                // TÍTULO RESPONSIVO
                Text(
                  m.title.toUpperCase(),
                  style: TextStyle(
                    fontSize: isTablet ? 32 : 24,
                    fontWeight: FontWeight.bold,
                    letterSpacing: 1.5,
                    color: Colors.black,
                  ),
                  textAlign: TextAlign.center,
                ),

                SizedBox(height: altura * 0.04),

                // INFO LIST
                infoTile("Ano", m.year, isTablet),
                infoTile("Classificação", m.rated, isTablet),
                infoTile("Lançamento", m.released, isTablet),
                infoTile("Duração", m.runtime, isTablet),
                infoTile("Gênero", m.genre, isTablet),
                infoTile("Diretor", m.director, isTablet),
                infoTile("Escritor", m.writer, isTablet),
                infoTile("Atores", m.actors, isTablet),

                SizedBox(height: altura * 0.04),

                Text(
                  "Sinopse",
                  style: TextStyle(
                    fontSize: isTablet ? 26 : 20,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                SizedBox(height: altura * 0.015),

                Text(
                  m.plot,
                  style: TextStyle(
                    fontSize: isTablet ? 20 : 16,
                    height: 1.4,
                  ),
                  textAlign: TextAlign.justify,
                ),
              ],
            ),
          );
        },
      ),
    );
  }

  Widget infoTile(String title, String value, bool isTablet) {
    return Padding(
      padding: const EdgeInsets.only(bottom: 12),
      child: Row(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            "$title: ",
            style: TextStyle(
              fontWeight: FontWeight.bold,
              fontSize: isTablet ? 20 : 16,
            ),
          ),
          Expanded(
            child: Text(
              value,
              style: TextStyle(fontSize: isTablet ? 20 : 16),
              softWrap: true,
            ),
          )
        ],
      ),
    );
  }
}
```

- No início do script são importados o modelo dos filmes, o serviço da API e os widgets do Flutter. A classe `PaginaInfo` recebe um objeto Filmes, que contém os dados básicos do filme que foi selecionado na tela anterior.

- Dentro do método `build`, o código pega a largura e altura da tela para ajustar tamanhos de textos e imagens de forma responsiva, detectando também se o dispositivo é um tablet. A tela é construída com um `Scaffold` que define o fundo e o `AppBar`, onde o título exibido é o nome do filme clicado anteriormente.

- O corpo da tela usa um `FutureBuilder,` que envia uma requisição para a API buscando informações mais completas do filme usando o imdbID. Enquanto os dados não chegam, é exibido um indicador de carregamento. Quando a resposta chega, o conteúdo da página é montado em um `SingleChildScrollView`.

# ApiServico

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import '../modelojson/modelojson.dart';

class OmdbService {
  final String apiKey = 'bf325c9';

  Future<List<Filmes>> procurarFilme(String title, String year) async {
    if (title.isEmpty) return [];

    final url = Uri.parse(
      'https://www.omdbapi.com/?apikey=$apiKey&s=$title${year.isNotEmpty ? '&y=$year' : ''}',
    );

    final res = await http.get(url);
    final data = jsonDecode(res.body);

    if (data['Search'] == null) return [];

    return (data['Search'] as List)
        .map((json) => Filmes.fromJson(json))
        .toList();
  }

  Future<FilmesInfo> pegarInformacao(String imdbID) async {
    final url = Uri.parse(
      'https://www.omdbapi.com/?apikey=$apiKey&i=$imdbID&plot=full',
    );

    final res = await http.get(url);
    final data = jsonDecode(res.body);

    return FilmesInfo.fromJson(data);
  }
}
```

- No início do script são importadas as bibliotecas necessárias: o http para fazer requisições à API, o `jsonDecode` para converter as respostas em mapas utilizáveis, e os modelos que representam os dados dos filmes. A classe `OmdbService` é responsável por toda a comunicação com a API OMDb e armazena a chave de acesso dentro da variável `apiKey`.

- O método `procurarFilme` funciona como a busca principal. Ele recebe o título e o ano do filme. Primeiro verifica se o título está vazio; se estiver, retorna uma lista vazia. Em seguida, monta a URL da requisição, incluindo a chave da API, o título e o ano (caso tenha sido informado). Depois envia a requisição HTTP e decodifica a resposta. Se a API não retornar a chave `Search`, significa que não há resultados, então uma lista vazia é devolvida. Caso contrário, cada item da lista é transformado em um objeto Filmes usando o método `fromJson`.

- Já o método `pegarInformacao` recebe o imdbID do filme selecionado e monta uma URL específica para buscar informações completas, incluindo a sinopse. Ele envia a requisição, decodifica o JSON retornado e transforma tudo em um objeto `FilmesInfo`, que contém todos os detalhes necessários para a tela de informações.

# modelojson

```dart
class Filmes {
  final String title;
  final String year;
  final String imdbID;
  final String poster;

  Filmes({
    required this.title,
    required this.year,
    required this.imdbID,
    required this.poster,
  });

  factory Filmes.fromJson(Map<String, dynamic> json) {
    return Filmes(
      title: json['Title'] ?? '',
      year: json['Year'] ?? '',
      imdbID: json['imdbID'] ?? '',
      poster: json['Poster'] ?? '',
    );
  }
}

class FilmesInfo {
  final String title;
  final String year;
  final String rated;
  final String released;
  final String runtime;
  final String genre;
  final String director;
  final String writer;
  final String actors;
  final String plot;
  final String poster;

  FilmesInfo({
    required this.title,
    required this.year,
    required this.rated,
    required this.released,
    required this.runtime,
    required this.genre,
    required this.director,
    required this.writer,
    required this.actors,
    required this.plot,
    required this.poster,
  });

  factory FilmesInfo.fromJson(Map<String, dynamic> json) {
    return FilmesInfo(
      title: json['Title'] ?? '',
      year: json['Year'] ?? '',
      rated: json['Rated'] ?? '',
      released: json['Released'] ?? '',
      runtime: json['Runtime'] ?? '',
      genre: json['Genre'] ?? '',
      director: json['Director'] ?? '',
      writer: json['Writer'] ?? '',
      actors: json['Actors'] ?? '',
      plot: json['Plot'] ?? '',
      poster: json['Poster'] ?? '',
    );
  }
}
```


- No início do script são definidas duas classes responsáveis por armazenar os dados retornados da API OMDb. A primeira é a classe `Filmes`, que representa as informações básicas de um filme exibido na lista de resultados, como título, ano, ID do IMDb e pôster. Cada atributo é obrigatório e é inicializado no construtor. Logo abaixo, o método `fromJson` funciona como um conversor: ele recebe o JSON retornado da API e transforma automaticamente em um objeto `Filmes`, garantindo que, caso algum campo venha nulo, ele seja substituído por uma string vazia.

- A segunda classe é `FilmesInfo`, que representa os detalhes completos do filme quando o usuário abre a página de informações. Essa classe contém mais atributos, como classificação indicativa, data de lançamento, duração, gênero, diretor, escritor, atores, sinopse e o pôster. Assim como na classe anterior, o construtor recebe todos os valores obrigatórios, e o método `fromJson` converte o mapa de dados da API em um objeto `FilmesInfo`, garantindo que nenhum valor nulo quebre o aplicativo.