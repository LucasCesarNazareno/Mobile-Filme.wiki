### Tela Curiosidades

<img width="413" height="737" alt="WhatsApp Image 2026-09-02 at 20 54 15" src="https://github.com/user-attachments/assets/6b6eaa37-e0aa-42ad-b091-e488a57297b1" />

Explicação tela curiosidades:
A tela apresenta informações adicionais sobre o filme.

- Scaffold ciar a extrutura basica da tela usaremos para mudar a cor do fundo
- SingleChildScrollView usaremos pra criar uma barra de rolagem na tela
- Text usaremos para criar o titulo e os textos da pagina
- AppBar usaremos pra criar uma barra de navegação no topo da tela pra poder voltar a pagina anterior
- Image.asset usaremos para por as imagens das estrelas
- Row usaremos para organizar as imagens das estrelas e os textos na horizontal
- Column usaremos para deixar os elementos como os textos e imagens organizados na vertical
- Container usaremos pra criar uma caixa azul envolta dos textos do enredo
### Classes...
- Classe CuriosidadesPage: É responsável pela tela de curiosidades.
- Método build(): Monta os elementos visuais da tela.
- ModalRoute.of(context): Recebe os dados enviados pela tela inicial.
- settings.arguments: Recebe o parâmetro Curiosidades.

### Código das curiosidades 

import 'package:flutter/material.dart';

class CuriosidadesPage extends StatelessWidget {
  const CuriosidadesPage({super.key});

  @override
  Widget build(BuildContext context) {
    final String tituloRecebido =
        ModalRoute.of(context)!.settings.arguments as String;

    return Scaffold(
      appBar: AppBar(
        title: Text(tituloRecebido),
        backgroundColor: const Color(0xFF153b6d),
        foregroundColor: Colors.white,
        elevation: 1,
      ),
      backgroundColor: const Color(0xFF0CC0DF),
      body: SingleChildScrollView(
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Center(
              child: Image.asset(
                'img/telaCuriosidades.jpg',
              ),
            ),

            const SizedBox(height: 20),

            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0),
              child: Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Image.asset(
                    'img/estrela.png',
                    width: 60,
                    height: 60,
                  ),

                  const SizedBox(width: 10),

                  Expanded(
                    child: Container(
                      decoration: BoxDecoration(
                        color: const Color(0xFF153b6d),
                        borderRadius: BorderRadius.circular(15),
                      ),
                      padding: const EdgeInsets.all(12.0),
                      child: const Text(
                        "Foi dirigido por Wolfgang Petersen em seu primeiro filme em língua inglesa.",
                        textAlign: TextAlign.justify,
                        style: TextStyle(
                          color: Colors.white,
                          fontSize: 14,
                          height: 1.4,
                        ),
                      ),
                    ),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 15),

            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0),
              child: Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Image.asset(
                    'img/estrela.png',
                    width: 60,
                    height: 60,
                  ),

                  const SizedBox(width: 10),

                  Expanded(
                    child: Container(
                      decoration: BoxDecoration(
                        color: const Color(0xFF153b6d),
                        borderRadius: BorderRadius.circular(15),
                      ),
                      padding: const EdgeInsets.all(12.0),
                      child: const Text(
                        "O filme é baseado no romance de Michael Ende.",
                        textAlign: TextAlign.justify,
                        style: TextStyle(
                          color: Colors.white,
                          fontSize: 14,
                          height: 1.4,
                        ),
                      ),
                    ),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 15),

            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0),
              child: Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Image.asset(
                    'img/estrela.png',
                    width: 60,
                    height: 60,
                  ),

                  const SizedBox(width: 10),

                  Expanded(
                    child: Container(
                      decoration: BoxDecoration(
                        color: const Color(0xFF153b6d),
                        borderRadius: BorderRadius.circular(15),
                      ),
                      padding: const EdgeInsets.all(12.0),
                      child: const Text(
                        "A adaptação cinematográfica utiliza principalmente a primeira metade do livro.",
                        textAlign: TextAlign.justify,
                        style: TextStyle(
                          color: Colors.white,
                          fontSize: 14,
                          height: 1.4,
                        ),
                      ),
                    ),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 15),

            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0),
              child: Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Image.asset(
                    'img/estrela.png',
                    width: 60,
                    height: 60,
                  ),

                  const SizedBox(width: 10),

                  Expanded(
                    child: Container(
                      decoration: BoxDecoration(
                        color: const Color(0xFF153b6d),
                        borderRadius: BorderRadius.circular(15),
                      ),
                      padding: const EdgeInsets.all(12.0),
                      child: const Text(
                        "O filme teve duas continuações: The NeverEnding Story II: The Next Chapter e The NeverEnding Story III: Escape From Fantasia.",
                        textAlign: TextAlign.justify,
                        style: TextStyle(
                          color: Colors.white,
                          fontSize: 14,
                          height: 1.4,
                        ),
                      ),
                    ),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 15),

            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0),
              child: Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Image.asset(
                    'img/estrela.png',
                    width: 60,
                    height: 60,
                  ),

                  const SizedBox(width: 10),

                  Expanded(
                    child: Container(
                      decoration: BoxDecoration(
                        color: const Color(0xFF153b6d),
                        borderRadius: BorderRadius.circular(15),
                      ),
                      padding: const EdgeInsets.all(12.0),
                      child: const Text(
                        "A divisão da história: o filme famoso cobre apenas a primeira metade do livro. A segunda metade mostra a jornada de Bastian correndo o risco de perder todas as suas memórias à medida que faz desejos em Fantasia. Essa parte ficou restrita aos leitores e a uma sequência considerada mais fraca nos cinemas.",
                        textAlign: TextAlign.justify,
                        style: TextStyle(
                          color: Colors.white,
                          fontSize: 14,
                          height: 1.4,
                        ),
                      ),
                    ),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 30),
          ],
        ),
      ),
    );
  }
}