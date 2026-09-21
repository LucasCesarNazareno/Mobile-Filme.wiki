### Tela Inicial

<img width="418" height="738" alt="WhatsApp Image 2026-09-02 at 20 53 22" src="https://github.com/user-attachments/assets/5c772726-032c-4e6b-ade5-6baf99cabb74" />

Explicação tela inicial: 

A tela inicial apresenta o título do filme e as opções de acesso às informações do filme.

Ela apresenta o aplicativo e permite que o usuário acesse as diferentes informações sobre o filme.

### Código da tela inicial


import 'package:flutter/material.dart';
import 'package:a_historia_sem_fim/elenco.dart';

import 'enredo.dart';
import 'dados.dart';
import 'curiosidades.dart';
import 'afins.dart';

void main() {
  runApp(
    const MaterialApp(
      debugShowCheckedModeBanner: false,
      title: "A Historia Sem Fim",
      home: MainApp(),
    ),
  );
}

class MainApp extends StatefulWidget {
  const MainApp({super.key});

  @override
  State<MainApp> createState() => _MainAppState();
}

class _MainAppState extends State<MainApp> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: LayoutBuilder(
        builder: (context, constraints) {
          return Stack(
            children: [
              Positioned.fill(
                child: Image.asset(
                  'img/fundoMenu.jpg',
                  fit: BoxFit.cover,
                ),
              ),

              Positioned(
                top: constraints.maxHeight * 0.07,
                left: 0,
                right: 0,
                child: Center(
                  child: Image.asset(
                    'img/Título.png',
                    width: constraints.maxWidth * 0.8,
                    fit: BoxFit.contain,
                  ),
                ),
              ),

              // ENREDO
              Positioned(
                top: constraints.maxHeight * 0.38,
                left: 0,
                right: 0,
                child: Center(
                  child: GestureDetector(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => const EnredoPage(),
                          settings: const RouteSettings(
                            arguments: 'Enredo',
                          ),
                        ),
                      );
                    },
                    child: Image.asset(
                      'img/enredo.jpg',
                      width: constraints.maxWidth * 0.4,
                      height: constraints.maxHeight * 0.075,
                      fit: BoxFit.fill,
                    ),
                  ),
                ),
              ),

              // DADOS
              Positioned(
                top: constraints.maxHeight * 0.47,
                left: 0,
                right: 0,
                child: Center(
                  child: GestureDetector(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => const DadosPage(),
                          settings: const RouteSettings(
                            arguments: 'Dados',
                          ),
                        ),
                      );
                    },
                    child: Image.asset(
                      'img/dados.jpg',
                      width: constraints.maxWidth * 0.4,
                      height: constraints.maxHeight * 0.075,
                      fit: BoxFit.fill,
                    ),
                  ),
                ),
              ),

              // ELENCO
              Positioned(
                top: constraints.maxHeight * 0.56,
                left: 0,
                right: 0,
                child: Center(
                  child: GestureDetector(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => const ElencoPage(),
                        ),
                      );
                    },
                    child: Image.asset(
                      'img/elenco.jpg',
                      width: constraints.maxWidth * 0.4,
                      height: constraints.maxHeight * 0.075,
                      fit: BoxFit.fill,
                    ),
                  ),
                ),
              ),

              // CURIOSIDADES
              Positioned(
                top: constraints.maxHeight * 0.65,
                left: 0,
                right: 0,
                child: Center(
                  child: GestureDetector(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => const CuriosidadesPage(),
                          settings: const RouteSettings(
                            arguments: 'Curiosidades',
                          ),
                        ),
                      );
                    },
                    child: Image.asset(
                      'img/curiosidades.jpg',
                      width: constraints.maxWidth * 0.4,
                      height: constraints.maxHeight * 0.075,
                      fit: BoxFit.fill,
                    ),
                  ),
                ),
              ),

              // AFINS
              Positioned(
                top: constraints.maxHeight * 0.74,
                left: 0,
                right: 0,
                child: Center(
                  child: GestureDetector(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => const AfinsPage(),
                          settings: const RouteSettings(
                            arguments: 'Afins',
                          ),
                        ),
                      );
                    },
                    child: Image.asset(
                      'img/afins.jpg',
                      width: constraints.maxWidth * 0.4,
                      height: constraints.maxHeight * 0.075,
                      fit: BoxFit.fill,
                    ),
                  ),
                ),
              ),
            ],
          );
        },
      ),
    );
  }
}


- Scaffold ciar a extrutura basica da tela usaremos para mudar a cor do fundo
- SingleChildScrollView usaremos pra criar uma barra de rolagem na tela
-Text usaremos para criar o titulo
- Column usaremos para deixar os elementos como os botoes na organizados na vertical
- Image.asset usaremos para por as imagens dos botoes do menu
- Navigator.push/MaterialPageRoute usaremos para clicar nas imagens do menu para navegarmos para a pagina escolida


### Classes...

- Classe MainApp: É a classe principal da tela inicial e é responsável por criar a tela que será apresentada quando o aplicativo for iniciado.


- Classe _MainAppState: É utilizada para construir a interface da tela inicial.

- Método build(): É responsável por montar os elementos visuais da tela.

- Navigator.push: É utilizado para realizar a navegação para outra tela quando o usuário toca em uma das opções do menu.
- MaterialPageRoute: É utilizado para definir qual página será aberta através do Navigator.push.
- RouteSettings: É utilizado em algumas das navegações para enviar o nome da tela como parâmetro.
