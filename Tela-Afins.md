

### Tela Link afins
<img width="419" height="741" alt="WhatsApp Image 2026-09-02 at 20 54 44" src="https://github.com/user-attachments/assets/86947573-5ee0-4a65-b213-9eef93faa9b3" />

Explicação tela afins:
A tela apresenta links relacionados ao filme e aos artistas, permitindo acessar páginas externas.

- Scaffold cria a estrutura basica da tela usaremos para mudar a cor do fundo
- SingleChildScrollView usaremos pra criar uma barra de rolagem na tela
- Text usaremos para criar o título da página
- AppBar usaremos pra criar uma barra de navegação no topo da tela pra poder voltar a página anterior
- Image.asset usaremos para por as imagens da página
- Column usaremos para deixar as imagens organizados na vertical
- Navigator.push/MaterialPageRoute usaremos para clicar nas imagens do menu para navegarmos para o link escolhido
### Classes...
- Classe AfinsPage: É responsável pela tela de links.
- Método mostrarLink(): Recebe o título e o endereço do link e apresenta essas informações dentro de um AlertDialog.
- O método recebe: BuildContext context, String titulo, String link
- showDialog(): É utilizado para abrir a janela com o link.
- Navigator.pop(): É utilizado no botão Fechar para fechar a janela.
- GestureDetector: Chama o método mostrarLink() quando o usuário toca em uma das imagens.

### Código de afins

import 'package:flutter/material.dart';

class AfinsPage extends StatelessWidget {
  const AfinsPage({super.key});

  void mostrarLink(BuildContext context, String titulo, String link) {
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: Text(titulo),
        content: SelectableText(link),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: const Text("Fechar"),
          ),
        ],
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Afins"),
        backgroundColor: const Color(0xFF153b6d),
        foregroundColor: Colors.white,
        elevation: 1,
      ),
      backgroundColor: const Color(0xFF0CC0DF),
      body: SingleChildScrollView(
        child: Column(
          children: [
            SizedBox(
              width: double.infinity,
              height: 250,
              child: Image.asset(
                'img/telaAfins.jpg',
                fit: BoxFit.cover,
              ),
            ),

            const SizedBox(height: 20),

            GestureDetector(
              onTap: () {
                mostrarLink(
                  context,
                  "Adoro Cinema",
                  "https://www.adorocinema.com/filmes/filme-27570/",
                );
              },
              child: Padding(
                padding: const EdgeInsets.symmetric(horizontal: 16),
                child: ClipRRect(
                  borderRadius: BorderRadius.circular(12),
                  child: Image.asset(
                    'img/cinema.jpg',
                    fit: BoxFit.cover,
                  ),
                ),
              ),
            ),

            const SizedBox(height: 20),

            GestureDetector(
              onTap: () {
                mostrarLink(
                  context,
                  "Livro Amazon",
                  "https://www.amazon.com.br/Hist%C3%B3ria-sem-Fim-Michael-Ende/dp/8580631165",
                );
              },
              child: Padding(
                padding: const EdgeInsets.symmetric(horizontal: 16),
                child: ClipRRect(
                  borderRadius: BorderRadius.circular(12),
                  child: Image.asset(
                    'img/livro.jpg',
                    fit: BoxFit.cover,
                  ),
                ),
              ),
            ),

            const SizedBox(height: 20),

            GestureDetector(
              onTap: () {
                mostrarLink(
                  context,
                  "Página Oficial",
                  "https://michaelende.de/film/die-unendliche-geschichte",
                );
              },
              child: Padding(
                padding: const EdgeInsets.symmetric(horizontal: 16),
                child: ClipRRect(
                  borderRadius: BorderRadius.circular(12),
                  child: Image.asset(
                    'img/página.jpg',
                    fit: BoxFit.cover,
                  ),
                ),
              ),
            ),

            const SizedBox(height: 20),

            GestureDetector(
              onTap: () {
                mostrarLink(
                  context,
                  "IMDb",
                  "https://www.imdb.com/title/tt0088323/?utm_so",
                );
              },
              child: Padding(
                padding: const EdgeInsets.symmetric(horizontal: 16),
                child: ClipRRect(
                  borderRadius: BorderRadius.circular(12),
                  child: Image.asset(
                    'img/nota.jpg',
                    fit: BoxFit.cover,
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