### Tela Enredo

<img width="413" height="741" alt="WhatsApp Image 2026-09-02 at 20 53 43" src="https://github.com/user-attachments/assets/0721ba7c-5415-4e22-aee5-59f675a429e7" />

Explicação enredo:
A tela apresenta o resumo da história do filme.

Apresentar o enredo do filme para que o usuário possa conhecer A História Sem Fim.

- Scaffold ciar a extrutura basica da tela usaremos para mudar a cor do fundo
- SingleChildScrollView usaremos pra criar uma barra de rolagem na tela
- Text usaremos para criar o titulo e os textos da pagina
- AppBar usaremos pra criar uma barra de navegação no topo da tela pra poder voltar a pagina anterior
- Row usaremos para por algumas imagens organizadas na horizontal
- Image.asset usaremos para por as imagens ilustrativas da pagina
- Column usaremos para deixar os elementos como os textos e imagens organizados na vertical
- Container usaremos pra criar uma caixa azul envolta dos textos do enredo

### classes

- Classe EnredoPage: É responsável pela tela de enredo.
- Método build(): É responsável por montar os elementos da tela.
- ModalRoute.of(context): É utilizado para receber o parâmetro enviado pela tela inicial.
- settings.arguments: É utilizado para receber o nome da tela enviado através do RouteSettings.
- Navigator / AppBar: A navegação de retorno é realizada pela estrutura padrão da AppBar.

### Código do enredo

import 'package:flutter/material.dart';

class EnredoPage extends StatelessWidget {
  const EnredoPage({super.key});

  @override
  Widget build(BuildContext context) {
    final String tituloRecebido =
        ModalRoute.of(context)!.settings.arguments as String;

    return Scaffold(
      appBar: AppBar(
        title: Text(tituloRecebido),
        backgroundColor: Color(0xFF153b6d),
        foregroundColor: Colors.white,
        elevation: 1,
      ),
      backgroundColor: const Color(0xFF0CC0DF),
      body: SingleChildScrollView(
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
          SizedBox(
            width: double.infinity,
            child: Image.asset(
              'img/telaEnredo.jpg',
              fit: BoxFit.contain,
            ),
          ),
            const SizedBox(height: 20),

            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 16.0),
              child: Container(
                decoration: BoxDecoration(
                  color: Color(0xFF153b6d),
                  borderRadius: BorderRadius.circular(15),
                ),
                padding: const EdgeInsets.all(12.0),
                child: const Text(
                  "Bastian Balthazar Bux é um garoto que encontra um livro misterioso chamado A História Sem Fim em uma livraria. Para fugir dos problemas que enfrenta, ele começa a ler o livro escondido no sótão da escola.\n\n"
                  "A história do livro apresenta um mundo fantástico de Fantasia, que está sendo destruído por uma força conhecida como 'Nada'.\n\n"
                  "Atreyu é um jovem guerreiro que recebe a missão de encontrar uma forma de salvar Fantasia e a Imperatriz Criança. Durante sua jornada, ele encontra diversas criaturas e enfrenta perigos enquanto tenta descobrir como impedir o avanço do Nada.\n\n"
                  "Enquanto Bastian continua lendo, percebe que a história do livro parece estar relacionada diretamente com ele. No final, ele descobre que sua própria imaginação é essencial para salvar Fantasia.",
                  textAlign: TextAlign.justify,
                  style: TextStyle(
                    color: Colors.white,
                    fontSize: 14,
                    height: 1.4,
                  ),
                ),
              ),
            ),

            const SizedBox(height: 30),
          ],
        ),
      ),
    );
  }
}

