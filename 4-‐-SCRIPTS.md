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

